---
title: "Extension Footprint 2 — Integrations, Failures and Performance of an Extension"
category: query-pattern
tags: [extension-footprint, publisher, isv, pte, integrations, web-services, api, outgoing-http, errors, permission-errors, performance, deadlocks, operation_Id, attribution]
eventIds: [RT0008, RT0019, RT0052, RT0030, RT0031, CL0005, RT0018, RT0005]
appliesTo: "BC Online (SaaS). RT0052 and CL0005 require BC 2025 release wave 1 (v26) or later."
author: Gerardo Renteria
created: 2026-12-10
updated: 2026-12-14
---

Once you know which apps are in the environment, these queries answer the operational questions about an **extension**: **who calls it, whom does it call, where does it fail and what does it cost.** Together they are the integration inventory, the error profile and the performance bill of one publisher or one extension.

> **The Extension Footprint family** (all four share the tag `extension-footprint`). Entry point for a question about an extension as a whole: `get_knowledge({ tags: ["extension-footprint-start"] })`.
>
> | # | Article | Answers | Queries |
> | --- | --- | --- | --- |
> | 1 | [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md) | Which apps are there, how were they deployed, who uses them, which objects run, one-row summary | 1–5 |
> | 2 | **this article** | Who calls it, whom it calls, where it fails, what it costs | 6–9 |
> | 3 | [extension-footprint-change-impact](extension-footprint-change-impact.md) | What breaks if it changes or goes: next major, structure, background work, dependencies, idle apps | 10–15 |
> | ref | [extension-footprint-event-reference](../event-interpretations/extension-footprint-event-reference.md) | Which events identify an extension and which dimensions to trust | — |
>
> Read the [event reference](../event-interpretations/extension-footprint-event-reference.md) first if the counts surprise you. Some events do not name the calling extension (outgoing HTTP), and some dimensions can arrive swapped.
>
> **Related.** These queries are scoped to **one publisher or one extension**. For the traffic of the whole tenant, filter the same events (RT0008, RT0019) without the publisher.
>
> **How to use it.** These are query patterns, not data: the knowledge base holds nothing about a specific extension. Run the queries with `query_telemetry` and fill in the parameters. If you only know the app name, get the publisher with the lookup in [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md) (section "How to run and present it") instead of asking the user.
>
> **Parameters used by every query**
>
> ```kusto
> let publisher   = "Contoso ISV";   // exact value of extensionPublisher
> let extension   = "";              // optional, exact extension name; empty = all apps of the publisher
> let environment = "";              // optional, exact environmentName; empty = all environments
> let lookback    = 30d;
> ```
>
> **Filters that keep the queries cheap.** Web service events can be very numerous in 30 days. Every query filters on `eventId` first, then on the publisher. Use a short `lookback` (7d) for Queries 6 and 7b, and `environment` as soon as you know which one you need.

---

## When to use this

- You need the list of external systems that call an extension, or that it calls (security review, firewall, data-processing inventory, exit plan)
- You suspect an extension behind errors, permission errors, slow postings, locks or deadlocks
- You need to know what an integration depends on before changing or removing it

## When NOT to use this

- **You want usage by people** (pages, reports, exports) → [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md), Query 3.
- **You need to prove the absence of calls** → thresholds, sampling and signals scoped to the publisher's resource mean absence is not proof.
- **Telemetry is not enabled on the environment** → nothing to query.

---

## Events used

| Query | Events | Table | Attribution |
| --- | --- | --- | --- |
| 6 Incoming web services | RT0008 | `traces` | direct |
| 7 Outgoing HTTP | RT0019, RT0052 | `traces` | direct, or correlation on `operation_Id` |
| 8 Failures | RT0030, RT0031, CL0005 | `traces`, `exceptions` | direct and call stack |
| 9 Performance | RT0018, RT0005, RT0028 | `traces` | direct, app ID and call stack |

RT0052 (invalid server certificate) and CL0005 (control add-in exception) require BC 2025 release wave 1 (v26) or later.

---

## Query 6 — Incoming web services and APIs: who calls it

*Technique: direct. Every row is an endpoint of one of the publisher's own objects (API page, API query, OData or SOAP endpoint).*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";              // optional, exact app name; empty = all apps of the publisher
let environment = "";
let lookback    = 7d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
traces
| where timestamp > ago(lookback)
| where tostring(customDimensions.eventId) == "RT0008"
| where tostring(customDimensions.extensionPublisher) == publisher
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
| extend extensionName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName)
| where isempty(extension) or extensionName == extension
| extend headers   = parse_json(tostring(customDimensions.httpHeaders))
| extend userAgent = coalesce(tostring(headers['ms-dyn-useragent']), tostring(headers['User-Agent']))
| summarize
    calls     = count(),
    failures  = countif(toint(customDimensions.httpStatusCode) >= 400),
    p95Ms     = percentile(totimespan(customDimensions.serverExecutionTime) / 1ms, 95),
    callers   = make_set(userAgent, 10),
    firstCall = min(timestamp),
    lastCall  = max(timestamp)
    by extensionName,
       category   = tostring(customDimensions.category),
       endpoint   = tostring(customDimensions.endpoint),
       objectType = tolower(tostring(customDimensions.alObjectType)),
       objectId   = tostring(customDimensions.alObjectId),
       objectName = tostring(customDimensions.alObjectName)
| order by calls desc
| take 50
```

**What to look for:** Every row is an **external system depending on the extension's API, OData or SOAP objects**: removing or changing the extension affects that integration. A high `p95Ms` is a slow integration. `callers` is the `User-Agent` (or `ms-dyn-useragent`) the caller sends, so it is only filled when the calling system sets one. If the caller sets neither header, `client_IP` shows `0.0.0.0` and `user_Id` holds a single value, the caller cannot be identified from telemetry. An empty `callers` is a result, not an error. State it as "caller not identifiable" and, if you name a likely system from the endpoint names, label it as an inference.
> **`failures` and `callers` only work for API and OData rows.** `httpStatusCode` and `httpHeaders` can be missing on SOAP rows, so for SOAP the columns can be 0 and empty.
> Never copy `httpHeaders` into documentation: it can carry authorization data.
> **RT0053** (deprecated endpoint called, BC 26.0+) is defined in Learn for SOAP calls on Microsoft UI pages, with the reason in `depricationMessage` (the dimension name is spelled that way in the payload). It does not describe an extension's objects, so it is not part of this query.

---

## Query 7 — Outgoing HTTP: whom it calls

Outgoing calls (RT0019) are emitted by the platform HTTP client. The publisher on the row can be a platform component (for example the objects `Http Client Handler`), and `alStackTrace`, which Learn documents, is not always present. A filter on the publisher can therefore return **nothing** even though the app makes many calls. Run 7a first. If it is empty, use 7b.

### 7a — By publisher (direct)

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
traces
| where timestamp > ago(lookback)
| extend eventId = tostring(customDimensions.eventId)
| where eventId in ("RT0019", "RT0052")
| where tostring(customDimensions.extensionPublisher) == publisher
| extend extensionName = tostring(customDimensions.extensionName)
| where isempty(extension) or extensionName == extension
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| extend endpoint       = tostring(customDimensions.endpoint)
| extend host           = coalesce(tostring(parse_url(endpoint).Host), endpoint)
| extend httpMethod     = toupper(tostring(customDimensions.httpMethod))
| extend httpStatusCode = toint(customDimensions.httpStatusCode)
| extend durationMs     = totimespan(customDimensions.serverExecutionTime) / 1ms
| summarize
    calls        = countif(eventId == "RT0019"),
    failedCalls  = countif(eventId == "RT0019" and (isnull(httpStatusCode) or httpStatusCode > 299)),
    certFailures = countif(eventId == "RT0052"),
    statusCodes  = make_set_if(httpStatusCode, eventId == "RT0019", 10),
    p50Ms        = percentile(durationMs, 50),
    p95Ms        = percentile(durationMs, 95),
    firstCall    = min(timestamp),
    lastCall     = max(timestamp)
    by extensionName, host, httpMethod
| order by calls desc
```

> There is no `percentileif` function in the query language: filter first and use `percentile` on the filtered set, as above.

### 7b — By correlation on the operation

*Technique: correlation on `operation_Id`. Joins each outgoing call with events of the same operation that do name the app.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 7d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
let ownerOps = traces
    | where timestamp > ago(lookback)
    | where tostring(customDimensions.eventId) in ("RT0008", "RT0018", "RT0005", "RT0030", "RT0006")
    | where tostring(customDimensions.extensionPublisher) == publisher
    | where isnotempty(operation_Id) and operation_Id != "N/A"
    | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
    | extend ownerName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName)
    | summarize ownerApps = tostring(make_set(ownerName, 5)) by operation_Id;
traces
| where timestamp > ago(lookback)
| where tostring(customDimensions.eventId) == "RT0019"
| where isnotempty(operation_Id) and operation_Id != "N/A"
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| extend endpoint       = tostring(customDimensions.endpoint)
| extend host           = coalesce(tostring(parse_url(endpoint).Host), endpoint)
| extend httpMethod     = toupper(tostring(customDimensions.httpMethod))
| extend httpStatusCode = toint(customDimensions.httpStatusCode)
| extend durationMs     = totimespan(customDimensions.serverExecutionTime) / 1ms
| join kind=inner ownerOps on operation_Id
| where isempty(extension) or ownerApps contains strcat("\"", extension, "\"")
| summarize
    calls       = count(),
    failedCalls = countif(isnull(httpStatusCode) or httpStatusCode > 299),
    statusCodes = make_set(httpStatusCode, 10),
    p50Ms       = percentile(durationMs, 50),
    p95Ms       = percentile(durationMs, 95),
    firstCall   = min(timestamp),
    lastCall    = max(timestamp)
    by ownerApps, host, httpMethod
| order by calls desc
| take 50
```

**What to look for:** `host` is your **external-dependency inventory** (marketplaces, e-invoicing gateways, licensing servers, cloud storage, serverless endpoints), the list for the firewall, the data-processing agreement and the exit plan. `statusCodes` with 429 or 4xx and a non-zero `failedCalls` show an integration that is being throttled or rejected. A high `p95Ms` on a call made from the interactive client is time users wait.
> **Read `ownerApps` carefully.** It is the **set of apps that took part in the operation**, not necessarily the one that made the call. The `extension` filter is applied after the join precisely so that the set stays complete. If the set has a single app, the attribution is exact. If it has several, the hosts belong to the group and must not be assigned to one of them: when several apps of the publisher take part in the same operation, asking for each of them returns the same numbers. Calls from operations that contain no event naming the app (nothing slow, nothing failing, no API call) cannot be attributed this way.

---

## Query 8 — Where it fails: errors, permission errors and control add-in crashes

*Technique: direct, plus call stack. RT0030 and RT0031 are attributed by the object's publisher or by publisher code in the stack.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
union
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("RT0030", "RT0031")
        | extend extensionPublisher = tostring(customDimensions.extensionPublisher)
        | extend alStackTrace       = tostring(customDimensions.alStackTrace)
        | where extensionPublisher == publisher or alStackTrace contains strcat(" by ", publisher)
        | project timestamp, user_Id, eventId,
            extensionName   = tostring(customDimensions.extensionName),
            environmentName = tostring(customDimensions.environmentName),
            attribution     = iff(extensionPublisher == publisher, "Publisher object", "Publisher code in call stack"),
            failureSite     = strcat(tostring(customDimensions.alObjectType), " ", tostring(customDimensions.alObjectId), " ", tostring(customDimensions.alObjectName)),
            detail          = iff(eventId == "RT0030",
                                  coalesce(tostring(customDimensions.alEnglishLanguageDiagnosticsMessage), tostring(customDimensions.alErrorMessage), tostring(customDimensions.failureReason)),
                                  strcat("Missing ", tostring(customDimensions.permissionType), " (", tostring(customDimensions.permissionArea), ")")),
            alStackTrace),
    (exceptions
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.eventId) == "CL0005"
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, eventId = "CL0005",
            extensionName   = tostring(customDimensions.appName),
            environmentName = tostring(customDimensions.environmentName),
            attribution     = "Control add-in on publisher page",
            failureSite     = strcat(tostring(customDimensions.alObjectType), " ", tostring(customDimensions.alObjectId), " / ", tostring(customDimensions.controlAddInName)),
            detail          = coalesce(outerMessage, tostring(customDimensions.message)),
            alStackTrace    = "")
| where isempty(environment) or environmentName == environment
| where isempty(extension) or extensionName == extension or alStackTrace contains strcat(extension, " by ", publisher)
| summarize
    occurrences = count(),
    uniqueUsers = dcountif(user_Id, isnotempty(user_Id)),
    firstSeen   = min(timestamp),
    lastSeen    = max(timestamp),
    sampleStack = take_any(substring(alStackTrace, 0, 200))
    by eventId, attribution, extensionName, failureSite, detail
| order by occurrences desc
| take 50
```

**What to look for:**

- **RT0030 `Publisher object`** is the app's own validations and failures; many are intentional business validations. `Dialog` is the `failureReason` of an error shown as a dialog; the query shows it as `detail` only when the row has no message text, so open `sampleStack` for the method and the line.
- **RT0030 `Publisher code in call stack`** are errors raised elsewhere (often in Base Application) while the app's subscribers ran: the app's code is in the stack, so it is part of the cause chain. The owner can also be **another app of the same publisher** whose code is in the stack. Report them as "involved", name the emitting app (`extensionName`) and keep them apart from the errors the app raises itself (`attribution = Publisher object`); neither merging nor dropping them is correct.
- **RT0031** are permission errors shown to users inside the app's processes (`permissionArea`, `permissionType`, the object accessed). Check which permission sets the affected users have. The app's permission sets are also what you must recreate on exit.
- **CL0005** are JavaScript errors in the app's control add-ins. They never show up as AL errors.

> The text of an RT0030 error is in `failureReason`, `alErrorMessage` or `alEnglishLanguageDiagnosticsMessage`, depending on the row. The query takes the first one that exists. Per Learn, `alErrorMessage` is in the user's client language and `alEnglishLanguageDiagnosticsMessage` is in English regardless of it (v22.0, backported to 21.4).
> CL0005 requires BC 2025 release wave 1 (v26) or later. Validate it on your tenant.

---

## Query 9 — Performance cost: slow AL, slow SQL and deadlocks

*Technique: direct, by app ID and by call stack. The `attribution` column says which one matched each row.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
let publisherAppIds = traces
    | where timestamp > ago(lookback)
    | where tostring(customDimensions.eventId) startswith "LC"
    | where tostring(customDimensions.extensionPublisher) == publisher
    | extend extensionId = tolower(trim(@"[{}]", tostring(customDimensions.extensionId)))
    | where isnotempty(extensionId)
    | distinct extensionId;
traces
| where timestamp > ago(lookback)
| extend eventId = tostring(customDimensions.eventId)
| where eventId in ("RT0018", "RT0005", "RT0028")
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| extend extensionId  = tolower(trim(@"[{}]", tostring(customDimensions.extensionId)))
| extend alStackTrace = tostring(customDimensions.alStackTrace)
| extend attribution  = case(
    tostring(customDimensions.extensionPublisher) == publisher, "Publisher object",
    extensionId in (publisherAppIds), "Publisher app by ID",
    alStackTrace contains strcat(" by ", publisher), "Publisher code in call stack",
    "")
| where isnotempty(attribution)
| extend extensionName = tostring(customDimensions.extensionName)
| where isempty(extension) or extensionName == extension or attribution == "Publisher code in call stack"
| extend durationMs = totimespan(customDimensions.executionTime) / 1ms
| summarize
    occurrences = count(),
    totalSec    = round(sum(durationMs) / 1000, 1),
    p95Ms       = percentile(durationMs, 95),
    maxMs       = max(durationMs),
    clientTypes = make_set(tostring(customDimensions.clientType), 5),
    notBackground   = countif(tostring(customDimensions.clientType) != "Background"),
    notBackgroundMaxMs = maxif(durationMs, tostring(customDimensions.clientType) != "Background"),
    sampleStack = take_any(substring(alStackTrace, 0, 200))
    by eventId, attribution, extensionName,
       objectType = tolower(tostring(customDimensions.alObjectType)),
       objectId   = tostring(customDimensions.alObjectId),
       objectName = tostring(customDimensions.alObjectName)
| order by totalSec desc
| take 50
```

**What to look for:** Sort by `totalSec` (cumulative cost), not by `maxMs`: one very long call is an incident, many medium calls are a workload. A row owned by another publisher with `attribution = Publisher code in call stack` means the app **triggers** heavy base queries. `clientTypes = Background` is cost users do not feel directly but that competes for the same locks and SQL resources. `notBackground` and `notBackgroundMaxMs` count the occurrences that came from an interactive or service client and their longest duration: this is the part users wait for, and it can be a tiny share of the total and still be what users complain about. Report both; do not summarise a group as "all background" from `clientTypes` alone. **RT0028** rows are deadlocks where the app was involved; the victim object and stack show which process lost.
> Lock timeouts are covered by `lock-timeout-investigation` and `lock-timeout-deep-triage`. To scope them to one publisher, add `tostring(customDimensions.extensionPublisher) == publisher` on the **blocker** side (RT0013 with `sqlLockRequestStatus == "GRANT"`). RT0013 does not always carry the publisher, so scoping on it can miss part of the rows.

---

## Example questions

Replace `[publisher]`, `[app]` and `[environment]`.

- "Which external systems call [app]'s APIs or web services?" → Query 6
- "Which external services does [app] call, how often and how fast?" → Query 7a, then 7b if it is empty
- "What errors and permission errors involve [publisher]'s code in [environment]?" → Query 8
- "Is [app] slow, or involved in deadlocks?" → Query 9

---

## Limitations

- **Outgoing HTTP can be attributed to the platform instead of the calling extension.** Query 7b recovers it by correlation, with the limits explained above.
- **The text of an error** is in different dimensions depending on the row. The query covers the three dimensions that can hold it.
- **RT0005, RT0012 and RT0028 are documented without `extensionPublisher`**, but it can be present. Query 9 keeps the app-ID fallback for versions that do not carry it.
- **Thresholds.** Per Learn, RT0005 is emitted only for SQL queries that take longer than 750 milliseconds, and online RT0018 is enabled with a threshold that the service sets case by case. A slow app below those thresholds is invisible.
- **Several environments share one resource.** Use `environment`, otherwise counts add up across Production, sandboxes and backups.
- **Heavy queries.** On a tenant with a very high web service volume, Query 7b can be slow. Keep `lookback` short for it.
- **Verify on your tenant.** CL0005, RT0052 and Query 7a depend on the BC version and on how the platform attributes the call.
