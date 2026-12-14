---
title: "Extension Footprint 1 — Inventory, Lifecycle and Usage of an Extension"
category: query-pattern
tags: [extension-footprint, extension-footprint-start, extension, extensions, isv, appsource, pte, publisher, footprint, inventory, lifecycle, usage, dossier, decommissioning]
eventIds: [LC0010, LC0011, LC0012, LC0013, LC0014, LC0015, LC0016, LC0018, LC0019, LC0020, LC0021, LC0022, LC0023, LC0026, LC0027, LC0056, LC0161, LC0162, LC0163, LC0164, LC0165, LC0166, LC0167, LC0168, LC0169, LC0170, LC0171, LC0173, LC0174, LC0204, LC0205, LC0206, LC0207, LC0208, LC0209, LC0210, RT0010, RT0006, RT0056, CL0001, CL0003, RT0005, RT0008, RT0018, RT0030, RT0031, LC0225, LC0226]
appliesTo: "BC Online (SaaS). Version requirements are listed per event."
author: Gerardo Renteria
created: 2026-12-10
updated: 2026-12-14
---

You inherit an environment with third-party or per-tenant extensions and no source code, or you simply need to know what an extension is really doing. Symbols tell you what it *can* do. Telemetry tells you what it **does**: how often, for whom, since when.

These queries scope the environment telemetry to **one publisher or one extension** and answer: which apps are there, how did they get here, who uses them, which of their objects run, and what does the whole picture look like in one row per app.

## Start here: "how is my extension doing?"

This is the entry point of the **Extension Footprint family** (four articles, all tagged `extension-footprint`; this one also carries the tag `extension-footprint-start`). When someone asks about an extension, for example *"how is [app] doing?"*, *"what does [publisher] do in this environment?"* or *"what is the impact of [app]?"*, run the queries and present the answer **by group, in this order**:

| # | Group | What it tells you | Queries | Article |
| --- | --- | --- | --- | --- |
| 1 | Identity and timeline | Which apps, which versions, how they were deployed, since when | 1, 2 | this one |
| 2 | Usage | Who uses it, how much, which pages, reports and exports | 3 | this one |
| 3 | Live objects | Which of its objects actually run | 4 | this one |
| 4 | Integrations | Who calls it and whom it calls | 6, 7 | [integrations-and-health](extension-footprint-integrations-and-health.md) |
| 5 | Failures | Where it fails | 8 | [integrations-and-health](extension-footprint-integrations-and-health.md) |
| 6 | Performance | What it costs in slow code, slow SQL and deadlocks | 9 | [integrations-and-health](extension-footprint-integrations-and-health.md) |
| 7 | Structure | Tables, indexes, permission sets, profiles | 11 | [change-impact](extension-footprint-change-impact.md) |
| 8 | Background work | Job queues and scheduled tasks | 12 | [change-impact](extension-footprint-change-impact.md) |
| 9 | Readiness and exit | Next major, dependencies, idle apps, own telemetry | 10, 13, 14, 15 | [change-impact](extension-footprint-change-impact.md) |
| — | One-row summary | Everything above that fits in one pass | 5 | this one |

### How to run and present it

**This article is a query pattern, not data.** The knowledge base holds nothing about any specific extension: the answer is in the telemetry. Run the queries with `query_telemetry`, filling in the parameters. Do not stop because a search for the extension name finds nothing in the knowledge base, and do not ask the user for a publisher you can look up (lookup below).

1. Confirm the exact publisher, extension and environment names. If you only know the app name, use the lookup below; then run **Query 1** with the publisher. If several apps or environments match, ask which one.
2. Run **Query 5** (dossier) for the quick answer, then go group by group, **only** with the queries the question needs.
3. Write **one short section per group**, in the order above: what was found, the window and environment used, and the limit that applies. A group with no rows means *no signal in the window*, not *it does not do it*.
4. End with the assumptions (window, environment, attribution technique), what was **not** investigated, and two or three follow-up questions that point to the groups not covered yet.
5. Never mix environments (Production, sandboxes, backups) in one count.

**Lookup: only the app name is known.** It returns the exact `publisher` and `environmentName` to use as parameters. It is short (7 days) on purpose.

```kusto
let searchName = "Contoso Conn";   // any part of the app name (case-insensitive)
union
    (traces
        | where timestamp > ago(7d)
        | where tostring(customDimensions.extensionName) contains searchName or tostring(customDimensions.extensionId) contains searchName
        | project timestamp, appName = tostring(customDimensions.extensionName), appId = tostring(customDimensions.extensionId), publisher = tostring(customDimensions.extensionPublisher), environmentName = tostring(customDimensions.environmentName)),
    (pageViews
        | where timestamp > ago(7d)
        | where tostring(customDimensions.appName) contains searchName
        | project timestamp, appName = tostring(customDimensions.appName), appId = tostring(customDimensions.appId), publisher = tostring(customDimensions.appPublisher), environmentName = tostring(customDimensions.environmentName))
| summarize signals = count(), lastSeen = max(timestamp) by appName, appId, publisher, environmentName
| order by signals desc
```

Use it only to discover the publisher and the environment. It searches both `extensionName` and `extensionId` on purpose: rows whose name arrives swapped with the app ID (see the event reference) show up with the name in `appId` and a GUID in `appName`. Both rows are the same app. Once you have the publisher, filter on it and normalize with the GUID test. An empty result means the app emitted no signal in 7 days; widen the window before concluding it is not there.

**Make your assistant use this.** An assistant does not always consult the knowledge base on its own, and may write its own queries instead. If you want it to follow this family for every question about an extension, add one line to your workspace instructions (for example `.github/copilot-instructions.md`):

> For any question about what an extension does, who uses it, its integrations, errors, performance or removal, first call `get_knowledge({ tags: ["extension-footprint-start"] })` and run the queries it describes with `query_telemetry`.

*Search terms: extension footprint, extension impact, extension behavior, extension usage, extension health, extension performance, extension errors, extension integrations, extension dependencies, installed extensions, remove an extension, uninstall an extension, third-party app, ISV app, AppSource app, per-tenant extension (PTE), publisher.*

> **The family**
>
> | # | Article | Answers | Queries |
> | --- | --- | --- | --- |
> | 1 | **this article** | Which apps are there, how were they deployed, who uses them, which objects run, one-row summary | 1–5 |
> | 2 | [extension-footprint-integrations-and-health](extension-footprint-integrations-and-health.md) | Who calls it, whom it calls, where it fails, what it costs | 6–9 |
> | 3 | [extension-footprint-change-impact](extension-footprint-change-impact.md) | What breaks if it changes or goes: next major, structure, background work, dependencies, idle apps | 10–15 |
> | ref | [extension-footprint-event-reference](../event-interpretations/extension-footprint-event-reference.md) | Which events identify an extension and which dimensions to trust. Read it once before trusting any count | — |
>
> **Related.** [tenant-activity-footprint](tenant-activity-footprint.md) answers *what do users do in this tenant*. This family answers *what does this extension do* and reuses its usage signals (pages, reports, Open in Excel) only where they carry the extension's identity.
>
> **Prerequisite.** Environment telemetry must be enabled (Application Insights connection string on the environment in the admin center). Signals an extension scopes to its own resource (`TelemetryScope::ExtensionPublisher`) never reach you.
>
> **Parameters used by every query**
>
> ```kusto
> let publisher   = "Contoso ISV";   // exact value of extensionPublisher / appPublisher
> let extension   = "";              // optional, exact extension name; empty = all apps of the publisher
> let environment = "";              // optional, exact environmentName; empty = all environments
> let lookback    = 30d;
> ```
>
> Run Query 1 first and copy the exact `extensionName`, `extensionPublisher` and `environmentName` values.
>
> **Filters that keep the queries cheap.** One environment can emit a very large number of web service rows in 30 days. Every query filters on `eventId` **first**, then on the publisher, and only then computes anything. Use `environment` as soon as you know which one you need.

---

## When to use this

- You take over an environment with extensions you did not write and want evidence of their behavior
- You must document what an extension does before a migration, a re-implementation or an exit
- You need real usage (pages, reports, exports) before deciding anything
- You want a one-row-per-extension dossier for a handover document
- A customer asks "can we remove extension X?"

## When NOT to use this

- **You have the source code** → read the code. Telemetry is a sample, not a trace.
- **Telemetry is not enabled** → nothing to query. Check: `traces | where timestamp > ago(1d) | count`.
- **You want to prove an extension is *not* doing something** → absence of telemetry is not proof of absence (thresholds, sampling, signals scoped to the publisher's resource).
- **Per-tenant extensions you develop yourself** → use your own app's telemetry, which receives far more detail.
- **You want to clone an extension** → out of scope. This pattern documents behavior for continuity and exit planning.

---

## How an extension is identified

Not every event names the extension the same way, and some do not name it at all.

1. **Names differ.** `extension*` (most events), `app*` (page views, client actions), `alCaller*` (Feature Telemetry), single keys (profiles, dependencies) and JSON (PTE validation).
2. **The dimensions describe who emitted the event**, not what it is about.
3. **The data can differ from the documentation.** For example, `extensionId` and `extensionName` can arrive **swapped** on RT0008 rows of category `Soap`. Query 1 and every query that reads RT0008 (4, 5, 6, 7b, 12 and 14) normalize them with a GUID test. The other known differences are in the event reference.
4. **Five attribution techniques** cover what the dimensions do not: direct (publisher), by app ID, by object key, by call stack and by correlation on `operation_Id`. Each query says which one it uses.

The GUID test that makes the swap harmless:

```kusto
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
// extensionId   = tolower(trim(@"[{}]", case(isGuid(rawId), rawId, isGuid(rawName), rawName, "")))
// extensionName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName)
```

---

## Events used

| Query | Events | Table |
| --- | --- | --- |
| 1 Inventory | any event with `extensionPublisher`; CL0001; CL0005 | `traces`, `pageViews`, `exceptions` |
| 2 Lifecycle | LC0010–LC0023, LC0026/27, LC0056, LC0161–LC0171, LC0173/74, LC0204–LC0210, RT0010 | `traces` |
| 3 Usage | CL0001, RT0006, RT0056, CL0003 | `pageViews`, `traces` |
| 4 Live objects | RT0008, RT0018, RT0005, RT0030, RT0031, RT0006, CL0001 | `traces`, `pageViews` |
| 5 Dossier | RT0005/06/08/12/18/28/30/31/56, CL0001, CL0003, LC0225/26 | `traces`, `pageViews` |

The publish, unpublish and compile events (LC0014–LC0021) are recorded only for per-tenant extensions. LC0169–LC0171 and LC0174 carry only `extensionId`. CL0005 (v26+) is covered in the integrations-and-health article (Query 8).

---

## Query 1 — Inventory: which apps of the publisher show up, in which versions, since when

*Technique: direct, normalized. Also covers apps seen only through page views.*

```kusto
let publisher   = "Contoso ISV";
let environment = "";
let lookback    = 30d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
union
    (traces
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.extensionPublisher) == publisher
        | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
        | extend extensionId   = tolower(trim(@"[{}]", case(isGuid(rawId), rawId, isGuid(rawName), rawName, ""))),
                 extensionName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName)
        | project timestamp, source = tostring(customDimensions.eventId), extensionId, extensionName,
            extensionVersion = tostring(customDimensions.extensionVersion),
            environmentName  = tostring(customDimensions.environmentName)),
    (pageViews
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, source = "CL0001",
            extensionId      = tolower(trim(@"[{}]", tostring(customDimensions.appId))),
            extensionName    = tostring(customDimensions.appName),
            extensionVersion = tostring(customDimensions.appVersion),
            environmentName  = tostring(customDimensions.environmentName)),
    (exceptions
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, source = "CL0005",
            extensionId      = tolower(trim(@"[{}]", tostring(customDimensions.appId))),
            extensionName    = tostring(customDimensions.appName),
            extensionVersion = tostring(customDimensions.appVersion),
            environmentName  = tostring(customDimensions.environmentName))
| where isnotempty(extensionName)
| where isempty(environment) or environmentName == environment
| summarize
    firstSeen   = min(timestamp),
    lastSeen    = max(timestamp),
    signalCount = count(),
    eventIds    = make_set(source, 40)
    by environmentName, extensionName, extensionId, extensionVersion
| order by environmentName asc, extensionName asc, lastSeen desc
```

**What to look for:** One row per app **version** per environment. `firstSeen` / `lastSeen` of consecutive versions give an approximate upgrade timeline. `eventIds` tells you which kinds of signals the app produces. An app that shows **only** lifecycle and validation events is installed but has no other observable footprint in the window (see the abandonment query, Query 14, in the change-impact article). Keep the `extensionId` values for later queries.

---

## Query 2 — Lifecycle: installs, updates, publishes, validations and failures

*Technique: direct and by app ID (events that carry only `extensionId`).*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 90d;
let publisherApps = traces
    | where timestamp > ago(lookback)
    | where tostring(customDimensions.eventId) startswith "LC"
    | where tostring(customDimensions.extensionPublisher) == publisher
    | extend extensionId = tolower(trim(@"[{}]", tostring(customDimensions.extensionId)))
    | where isnotempty(extensionId)
    | distinct extensionId, knownName = tostring(customDimensions.extensionName);
traces
| where timestamp > ago(lookback)
| extend eventId = tostring(customDimensions.eventId)
| where eventId in ("LC0010","LC0011","LC0012","LC0013","LC0056","LC0014","LC0015","LC0016","LC0017","LC0018","LC0019","LC0020","LC0021",
                    "LC0022","LC0023","LC0026","LC0027","LC0161","LC0162","LC0163","LC0164","LC0165","LC0166","LC0167","LC0168","LC0169","LC0170","LC0171","LC0173","LC0174",
                    "LC0204","LC0205","LC0206","LC0207","LC0208","LC0209","LC0210","RT0010")
| extend extensionId = tolower(trim(@"[{}]", tostring(customDimensions.extensionId)))
| lookup kind=leftouter publisherApps on extensionId
| extend extensionName = coalesce(tostring(customDimensions.extensionName), knownName)
| where tostring(customDimensions.extensionPublisher) == publisher or isnotempty(knownName)
| where isempty(extension) or extensionName == extension
| extend environmentName = tostring(customDimensions.environmentName)
| where isempty(environment) or environmentName == environment
| extend outcome = case(
    eventId == "LC0010", "Installed",           eventId == "LC0011", "Install FAILED",
    eventId == "LC0012", "Synchronized",        eventId == "LC0013", "Sync FAILED",
    eventId == "LC0056", "Already synchronized",
    eventId == "LC0014", "Published",           eventId == "LC0015", "Publish FAILED",
    eventId == "LC0018", "Unpublished",         eventId == "LC0019", "Unpublish FAILED",
    eventId == "LC0020", "Compiled",            eventId == "LC0021", "Compile FAILED",
    eventId == "LC0016", "Uninstalled",         eventId == "LC0017", "Uninstall FAILED",
    eventId == "LC0022", "Updated",             eventId == "LC0023", "Update FAILED",
    eventId == "LC0026", "Installed as dependency", eventId == "LC0027", "Uninstalled as dependency",
    eventId == "LC0166", "Update needs a new dependency app",
    eventId in ("LC0204","LC0207"), "PTE validation started",
    eventId in ("LC0205","LC0208"), "PTE validation passed",
    eventId in ("LC0206","LC0209"), "PTE validation FAILED",
    eventId == "LC0210", "PTE validation diagnostic",
    eventId == "RT0010", "Upgrade code exception",
    eventId == "LC0169", "Admin/API update started",
    eventId == "LC0170", "Admin/API update succeeded",
    eventId == "LC0171", "Admin/API update FAILED",
    eventId in ("LC0162","LC0165","LC0168","LC0174"), "Admin/API operation FAILED",
    "Admin/API operation")
| project timestamp, environmentName, eventId, outcome, extensionName,
    extensionVersion   = tostring(customDimensions.extensionVersion),
    destinationVersion = tostring(customDimensions.extensionDestinationVersion),
    failureReason      = tostring(customDimensions.failureReason)
| order by timestamp desc
| take 200
```

**What to look for:** The cadence of releases, failed updates (`Update FAILED`, `Sync FAILED`) and the `failureReason` that explains them. `Update needs a new dependency app` (LC0166) names a dependency the update dragged in, which is part of the real footprint. `Installed as dependency` / `Uninstalled as dependency` show apps that exist only because another one needs them. A burst of `Published` / `Compiled` / `Unpublished` / `Synchronized` / `Updated` rows within seconds is one deployment of a per-tenant extension.
> LC0169–LC0171 and LC0174 carry only `extensionId`. The name comes from the lookup against the other lifecycle events, so an app that produced none of those in the window shows no name.

---

## Query 3 — Usage: who uses it and how much

*Technique: direct (`extension*` for reports and Open in Excel, `app*` for pages and client actions).*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
union
    (pageViews
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, signal = "CL0001 page opened",
            extensionName   = tostring(customDimensions.appName),
            environmentName = tostring(customDimensions.environmentName)),
    (traces
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.eventId) in ("RT0006", "RT0056")
        | where tostring(customDimensions.extensionPublisher) == publisher
        | project timestamp, user_Id,
            signal          = iff(tostring(customDimensions.eventId) == "RT0006", "RT0006 report run", "RT0056 open in Excel"),
            extensionName   = tostring(customDimensions.extensionName),
            environmentName = tostring(customDimensions.environmentName)),
    (traces
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.eventId) == "CL0003"
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, signal = "CL0003 client action",
            extensionName   = tostring(customDimensions.appName),
            environmentName = tostring(customDimensions.environmentName))
| where isempty(extension) or extensionName == extension
| where isempty(environment) or environmentName == environment
| summarize
    occurrences = count(),
    activeDays  = dcount(bin(timestamp, 1d)),
    uniqueUsers = dcountif(user_Id, isnotempty(user_Id)),
    firstSeen   = min(timestamp),
    lastSeen    = max(timestamp)
    by extensionName, signal, environmentName
| order by extensionName asc, occurrences desc
```

**What to look for:** `activeDays` against the window separates a daily-use app from one used on a few days. A very high `occurrences` with a low `uniqueUsers` is one person, a job or a batch (for example thousands of report runs from a scheduled task), not broad adoption. An app whose only signals are report runs, with no page opens, is used through reports or jobs rather than interactively. `uniqueUsers` counts telemetry IDs (`user_Id`). Users without a Telemetry ID cannot be identified (see the prerequisite in [tenant-activity-footprint](tenant-activity-footprint.md)), so the number is a lower bound.

**3b — Daily trend.** Replace the last two lines of the `summarize` with:

```kusto
| summarize interactions = count(), uniqueUsers = dcountif(user_Id, isnotempty(user_Id)) by bin(timestamp, 1d), extensionName
| order by timestamp asc, extensionName asc
```

> Pages whose owner is not an app carry the literal text `null` in `appPublisher`. They never match a real publisher, so they do not appear here.

---

## Query 4 — Live objects: which of its objects actually run

*Technique: direct, normalized.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 7d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
union
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("RT0008", "RT0018", "RT0005", "RT0030", "RT0031", "RT0006")
        | where tostring(customDimensions.extensionPublisher) == publisher
        | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
        | project timestamp, user_Id, eventId,
            extensionName   = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName),
            environmentName = tostring(customDimensions.environmentName),
            objectType      = tostring(customDimensions.alObjectType),
            objectId        = tostring(customDimensions.alObjectId),
            objectName      = tostring(customDimensions.alObjectName)),
    (pageViews
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, eventId = "CL0001",
            extensionName   = tostring(customDimensions.appName),
            environmentName = tostring(customDimensions.environmentName),
            objectType      = "Page",
            objectId        = tostring(customDimensions.alObjectId),
            objectName      = tostring(customDimensions.alObjectName))
| where isempty(extension) or extensionName == extension
| where isempty(environment) or environmentName == environment
| summarize
    observations = count(),
    uniqueUsers  = dcountif(user_Id, isnotempty(user_Id)),
    asApiOrWs    = countif(eventId == "RT0008"),
    asPageOpen   = countif(eventId == "CL0001"),
    asReport     = countif(eventId == "RT0006"),
    asSlowCode   = countif(eventId in ("RT0018", "RT0005")),
    asErrorSite  = countif(eventId in ("RT0030", "RT0031")),
    lastSeen     = max(timestamp)
    by extensionName, objectType = tolower(objectType), objectId, objectName
| order by observations desc
| take 50
```

**What to look for:** The objects that matter for the dossier, each with the role it was seen in. An object only in `asApiOrWs` is an API surface. One only in `asSlowCode` is a hot codeunit or table. One in `asErrorSite` is where users hit errors. One that shows up only in `asPageOpen` is used interactively and not by integrations.

---

## Query 5 — Dossier: one row per extension

*Technique: direct, normalized. Combines usage, errors, performance and next-major status.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
let validation = traces
    | where timestamp > ago(60d)
    | where tostring(customDimensions.eventId) in ("LC0225", "LC0226")
    | where tostring(customDimensions.extensionPublisher) == publisher
    | summarize passed = countif(tostring(customDimensions.eventId) == "LC0225"),
                failed = countif(tostring(customDimensions.eventId) == "LC0226")
        by extensionName = tostring(customDimensions.extensionName)
    | extend nextMajor = case(failed > 0, "BLOCKS", passed > 0, "OK", "unknown")
    | project extensionName, nextMajor;
union
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("RT0008", "RT0018", "RT0005", "RT0012", "RT0028", "RT0030", "RT0031", "RT0006", "RT0056")
        | where tostring(customDimensions.extensionPublisher) == publisher
        | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
        | project timestamp, user_Id, eventId,
            extensionName    = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName),
            extensionVersion = tostring(customDimensions.extensionVersion),
            environmentName  = tostring(customDimensions.environmentName)),
    (traces
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.eventId) == "CL0003"
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, eventId = "CL0003",
            extensionName    = tostring(customDimensions.appName),
            extensionVersion = tostring(customDimensions.appVersion),
            environmentName  = tostring(customDimensions.environmentName)),
    (pageViews
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, user_Id, eventId = "CL0001",
            extensionName    = tostring(customDimensions.appName),
            extensionVersion = tostring(customDimensions.appVersion),
            environmentName  = tostring(customDimensions.environmentName))
| where isempty(extension) or extensionName == extension
| where isempty(environment) or environmentName == environment
| summarize
    versionsSeen     = make_set_if(extensionVersion, isnotempty(extensionVersion), 10),
    usersSeen        = dcountif(user_Id, isnotempty(user_Id)),
    pageOpens        = countif(eventId == "CL0001"),
    reportRuns       = countif(eventId == "RT0006"),
    excelExports     = countif(eventId == "RT0056"),
    uiActions        = countif(eventId == "CL0003"),
    apiOrWsCalls     = countif(eventId == "RT0008"),
    userErrors       = countif(eventId == "RT0030"),
    permissionErrors = countif(eventId == "RT0031"),
    slowMethods      = countif(eventId == "RT0018"),
    slowQueries      = countif(eventId == "RT0005"),
    lockTimeouts     = countif(eventId == "RT0012"),
    deadlocks        = countif(eventId == "RT0028"),
    firstSignal      = min(timestamp),
    lastSignal       = max(timestamp)
    by extensionName
| join kind=leftouter validation on extensionName
| extend nextMajor = coalesce(nextMajor, "unknown")
| project-away extensionName1
| order by extensionName asc
```

**What to look for:** One line per app, ready to paste into a handover document. `apiOrWsCalls` counts calls, not successes: SOAP rows can carry no `httpStatusCode`, and `userErrors` counts only error dialogs shown to users (RT0030). An app that is mostly SOAP can show zero errors here and still fail; say so instead of calling it stable. `nextMajor` uses a 60-day window of its own because the next-major validation (LC0224–LC0226) does not run every day, and a short window would show `unknown`. Add the outgoing hosts and the integrations from Queries 6 and 7, and the background jobs and structural items from Queries 11 and 12: they need other attribution techniques and do not fit one pass. `versionsSeen` lists the versions in the window; it does not say which is the latest.

---

## Example questions

Replace `[publisher]`, `[app]` and `[environment]`.

- "Which apps of [publisher] show up in [environment], in which versions, and since when?" → Query 1
- "Show me the deployment and update history of [app] and any failures" → Query 2
- "Who uses [app], how much, and since when? Pages, reports, Excel exports?" → Query 3
- "Which objects of [app] actually run in [environment]?" → Query 4
- "Give me a one-row-per-app summary of [publisher] for my handover document" → Query 5
- "Who calls [app], whom does it call, where does it fail, what does it cost?" → Queries 6–9 (integrations-and-health)
- "Will [publisher]'s apps block the next major update? Which apps are idle? What breaks if we remove one?" → Queries 10–15 (change-impact)

---

## Adjusting the time range

Replace `let lookback = 30d;`. Query 2 uses 90 days because lifecycle events are rare; Query 4 uses 7 days because its volume is high.

| Pattern | Meaning |
| --- | --- |
| `7d` / `30d` / `90d` | Last N days |
| `timestamp between (datetime(2026-11-01) .. datetime(2026-12-01))` | Fixed range. Replace the `timestamp > ago(lookback)` line |

> **Timezone note:** Application Insights stores timestamps in **UTC**. Add `| extend localTime = datetime_utc_to_local(timestamp, 'Europe/Madrid')` when presenting results.

---

## Limitations

- **Telemetry is not a trace.** It records what crosses a threshold, what fails, or what the runtime or the extension decides to emit. An extension can do a lot without leaving a row.
- **Several environments share one resource.** Production, sandboxes and backups often report into the same Application Insights resource. Use `environment`.
- **Counts of users are a lower bound.** `user_Id` is an anonymous telemetry ID that exists only for users who have one. Never try to resolve it to a person from telemetry.
- **Retention and sampling** affect every count. Lifecycle events older than the retention window are gone. Export Queries 1 and 2 early after taking over an environment.
- **Signals scoped to the extension's own resource** never arrive here. Marketplace validation (LC0230–LC0237) goes to the partner and App Key Vault events (RT0014–RT0017) to the extension's resource.
- **Complements, does not replace:** page 9510 *Event Subscriptions*, the Event Recorder, the in-client profiler (`.alcpuprofile`), downloaded symbols and the table data.
- **Heavy queries.** On a tenant with a very high web service volume the dossier (Query 5) can be slow. Use `extension` and `environment` to narrow it.
- **Verify on your tenant.** Behavior can depend on the BC version and on how each extension is built. AppSource (global) apps and the `BLOCKS` branch of the next-major status depend on what your environment emits.
