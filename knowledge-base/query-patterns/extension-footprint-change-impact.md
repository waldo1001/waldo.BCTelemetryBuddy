---
title: "Extension Footprint 3 — Change Impact: Upgrade Readiness, Dependencies and Exit of an Extension"
category: query-pattern
tags: [extension-footprint, publisher, isv, pte, upgrade-readiness, next-major, schema, indexes, permissions, job-queue, task-scheduler, dependencies, abandonment, feature-telemetry, decommissioning, exit-planning, change-impact]
eventIds: [LC0224, LC0225, LC0226, LC0227, LC0210, LC0065, LC0024, LC0025, LC0045, LC0058, LC0046, LC0047, LC0052, LC0053, LC0054, LC0055, AL0000JRG, LC0040, LC0043, LC0200, LC0201, LC0202, LC0203, AL0000G7K, RT0055]
appliesTo: "BC Online (SaaS). Environment validation telemetry (LC0224–LC0227) is emitted from September 2023."
author: Gerardo Renteria
created: 2026-12-10
updated: 2026-12-14
---

These queries answer the questions you need before you **decide something about an extension**: will it survive the next major update, what does it change in the schema, what does it run in the background, what depends on it, and is anyone still using it. They are the evidence for an upgrade, a replacement or an exit.

> **The Extension Footprint family** (all four share the tag `extension-footprint`). Entry point for a question about an extension as a whole: `get_knowledge({ tags: ["extension-footprint-start"] })`.
>
> | # | Article | Answers | Queries |
> | --- | --- | --- | --- |
> | 1 | [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md) | Which apps are there, how were they deployed, who uses them, which objects run, one-row summary | 1–5 |
> | 2 | [extension-footprint-integrations-and-health](extension-footprint-integrations-and-health.md) | Who calls it, whom it calls, where it fails, what it costs | 6–9 |
> | 3 | **this article** | What breaks if it changes or goes: next major, structure, background work, dependencies, idle apps | 10–15 |
> | ref | [extension-footprint-event-reference](../event-interpretations/extension-footprint-event-reference.md) | Which events identify an extension and which dimensions to trust | — |
>
> Read the [event reference](../event-interpretations/extension-footprint-event-reference.md) for the attribution techniques. Several queries here rely on **attribution by object key**, which has real gaps.
>
> **How to use it.** These are query patterns, not data: the knowledge base holds nothing about a specific extension. Run the queries with `query_telemetry` and fill in the parameters. If you only know the app name, get the publisher with the lookup in [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md) (section "How to run and present it") instead of asking the user.
>
> **Parameters used by every query**
>
> ```kusto
> let publisher   = "Contoso ISV";   // exact value of extensionPublisher
> let extension   = "";              // optional, exact extension name; empty = all apps of the publisher
> let environment = "";              // optional, exact environmentName; empty = all environments
> let lookback    = 60d;             // each query sets its own default
> ```

---

## When to use this

- You need to know **before the next major update** whether an extension will block it
- You need the tables, indexes, permission sets and profiles an extension adds or changes
- You need the jobs and scheduled tasks an extension runs, or the apps that depend on it
- You want to identify extensions that nobody uses before deciding what to keep

## When NOT to use this

- **You need user-level usage, errors or integrations** → [extension-footprint-inventory-and-usage](extension-footprint-inventory-and-usage.md) and [extension-footprint-integrations-and-health](extension-footprint-integrations-and-health.md).
- **You need to prove an extension does nothing** → absence of telemetry is not proof of absence.
- **Your job is to clone an extension** → out of scope.

---

## Events used

| Query | Events | Attribution |
| --- | --- | --- |
| 10 Next-major readiness | LC0224–LC0227, LC0210 | direct |
| 11 Structural footprint | LC0065, LC0024/25, LC0058, LC0046–LC0055 | direct and by app ID |
| 12 Background work | AL0000E24/25/26, AL0000HE7, AL0000JRG, LC0040, LC0043, LC0045 | object key, call stack |
| 13 Dependencies and validation | LC0200–LC0203 (`mainExtension`, `dependentExtensions`) | JSON |
| 14 Abandonment | lifecycle + usage signals | direct |
| 15 The ISV's own signals | custom `AL…` events, AL0000G7K, RT0055 | `alCaller*` and direct |

---

## Query 10 — Will the extension block the next major update?

*Technique: direct.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 60d;
traces
| where timestamp > ago(lookback)
| extend eventId = tostring(customDimensions.eventId)
| where eventId in ("LC0224", "LC0225", "LC0226", "LC0227", "LC0210")
| where tostring(customDimensions.extensionPublisher) == publisher
| extend extensionName = tostring(customDimensions.extensionName)
| where isempty(extension) or extensionName == extension
| extend environmentName = tostring(customDimensions.environmentName)
| where isempty(environment) or environmentName == environment
| summarize
    validationRuns    = countif(eventId == "LC0224"),
    passed            = countif(eventId == "LC0225"),
    failed            = countif(eventId == "LC0226"),
    diagnostics       = countif(eventId in ("LC0210", "LC0227")),
    targetVersions    = make_set(tostring(customDimensions.targetVersion), 5),
    lastValidation    = max(timestamp),
    lastFailureReason = take_anyif(tostring(customDimensions.failureReason), eventId == "LC0226"),
    sampleDiagnostics = make_set_if(strcat(tostring(customDimensions.diagnosticSeverity), " ", tostring(customDimensions.diagnosticCode), ": ", tostring(customDimensions.diagnosticMessage)), eventId in ("LC0210", "LC0227"), 10)
    by environmentName, extensionName, extensionVersion = tostring(customDimensions.extensionVersion)
| extend status = case(failed > 0, "WILL BLOCK next major", passed > 0, "Compiles on next major", "No result yet")
| order by failed desc, extensionName asc
```

**What to look for:** This is the most important query for an exit plan. Per Learn, the service validates each extension in the environment against the next major version: LC0224 starts the validation, then LC0225 reports success, or LC0210 (diagnostic) and LC0226 (completed with failures, with `failureReason`). `WILL BLOCK next major` with `diagnosticCode` values (AL compiler codes) tells you *why*. Pass the codes to the publisher and ask for a date; with no answer, start the exit plan. Validation does not run every day, so use a window of at least 60 days, because a short one shows `No result yet`.
> Learn frames this validation around incompatible partner apps (per-tenant extensions) that can block the upgrade, and states that LC0224 occurs for each extension in the environment. **Environment-level** results (LC0220 started, LC0222 passed, LC0223 failed, LC0221 and LC0227 diagnostics) carry no extension identity beyond LC0227's `mainExtension`.
> The `WILL BLOCK` branch and the diagnostic fields (LC0226, LC0227, LC0210) follow the Learn documentation: check them on your tenant when a validation fails. LC0210 also appears in the validation of per-tenant extensions at publish time (Query 2 and Query 13).

---

## Query 11 — Structural footprint: tables, indexes, permissions and profiles

*Technique: direct and by app ID.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 180d;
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
| where eventId in ("LC0065", "LC0024", "LC0025", "LC0058", "LC0046", "LC0047", "LC0052", "LC0053", "LC0054", "LC0055")
| extend appId = tolower(trim(@"[{}]", coalesce(tostring(customDimensions.extensionId), tostring(customDimensions.profileAppId))))
| lookup kind=leftouter publisherApps on $left.appId == $right.extensionId
| where tostring(customDimensions.extensionPublisher) == publisher or isnotempty(knownName)
| extend extensionName = coalesce(tostring(customDimensions.extensionName), knownName)
| where isempty(extension) or extensionName == extension
| extend environmentName = tostring(customDimensions.environmentName)
| where isempty(environment) or environmentName == environment
| extend area = case(
    eventId == "LC0065", "Table over the column limit (total for the whole table)",
    eventId == "LC0024", "Index enabled",
    eventId == "LC0025", "Index disabled",
    eventId == "LC0058", "Permission set changed by the extension",
    "Profile")
| extend item = case(
    eventId == "LC0065", strcat(tostring(customDimensions.alObjectType), " ", tostring(customDimensions.alObjectId), " ", tostring(customDimensions.alObjectName), " (", tostring(customDimensions.totalColumnCount), "/", tostring(customDimensions.columnLimit), " columns)"),
    eventId in ("LC0024", "LC0025"), strcat(tostring(customDimensions.alObjectName), " → ", tostring(customDimensions.keyName), " [", tostring(customDimensions.keyFields), "]"),
    eventId == "LC0058", strcat(tostring(customDimensions.permissionSetName), " ← ", tostring(customDimensions.permissionSetExtensionObjectName)),
    strcat("Profile ", tostring(customDimensions.profileId)))
| summarize occurrences = count(), firstSeen = min(timestamp), lastSeen = max(timestamp) by extensionName, area, eventId, item
| order by extensionName asc, area asc, occurrences desc
| take 200
```

**What to look for:**

- **Table over the column limit.** `totalColumnCount` / `columnLimit` describe the table as a whole, not what this extension adds: every app that works on a table can report the same total. It tells you the extension works on a table that is already over the recommended limit. Do not write that removing the extension relieves the limit: how many columns it adds is not in the event.
- **Index enabled / disabled** shows keys the extension adds to base tables: performance you lose, or gain back, when it is removed.
- **Permission set changed** lists the permission sets the extension changed through a permission set extension. A permission set extension belongs to the app, so check which roles and users rely on those permissions before removing it.
- **Profile** rows show role centers the extension ships. Users assigned to them need a new profile on exit.

> These rows can appear only around the app's synchronizations and updates, not continuously, so a long `lookback` is the point. `LC0059`–`LC0062` (metadata embeddings) carry only `extensionId` and `extensionVersion`, so they are left out.

---

## Query 12 — Hidden background work: job queues and scheduled tasks

*Technique: by object key and call stack. Neither job queue nor task scheduler events say which app owns the object they run. The owner is normalized with a GUID test.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 7d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
let publisherObjects = traces
    | where timestamp > ago(lookback)
    | where tostring(customDimensions.eventId) in ("RT0008", "RT0018", "RT0005", "RT0030", "RT0006", "RT0012", "RT0013", "RT0028", "LC0065", "LC0024")
    | where tostring(customDimensions.extensionPublisher) == publisher
    | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
    | extend ownerName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName)
    | where isempty(extension) or ownerName == extension
    | extend objectKey = strcat(tolower(tostring(customDimensions.alObjectType)), "|", tostring(customDimensions.alObjectId))
    | distinct objectKey;
union
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("AL0000E24", "AL0000E25", "AL0000E26", "AL0000HE7", "AL0000JRG")
        | extend objectKey = strcat(tolower(tostring(customDimensions.alJobQueueObjectType)), "|", tostring(customDimensions.alJobQueueObjectId))
        | project timestamp, eventId, mechanism = "Job queue", objectKey,
            objectName      = tostring(customDimensions.alJobQueueObjectDescription),
            execMs          = toreal(customDimensions.alJobQueueExecutionTimeInMs),
            stack           = tostring(customDimensions.alJobQueueStacktrace),
            environmentName = tostring(customDimensions.environmentName)),
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("LC0040", "LC0043", "LC0045")
        | project timestamp, eventId, mechanism = "Task scheduler",
            objectKey       = strcat("codeunit|", tostring(customDimensions.codeunitObjectId)),
            objectName      = "",
            execMs          = totimespan(customDimensions.serverExecutionTime) / 1ms,
            stack           = tostring(customDimensions.failureReason),
            environmentName = tostring(customDimensions.environmentName))
| where isempty(environment) or environmentName == environment
| where objectKey in (publisherObjects) or stack contains strcat(" by ", publisher)
| summarize
    scheduled = countif(eventId in ("AL0000E24", "LC0040")),
    started   = countif(eventId == "AL0000E25"),
    succeeded = countif(eventId in ("AL0000E26", "LC0043")),
    failed    = countif(eventId in ("AL0000HE7", "AL0000JRG", "LC0045")),
    avgMs     = round(avg(execMs), 0),
    maxMs     = max(execMs),
    firstSeen = min(timestamp),
    lastSeen  = max(timestamp)
    by mechanism, objectKey, objectName
| order by succeeded desc
| take 50
```

**What to look for:** `succeeded` per day is how often the app polls or synchronizes: the invisible workload you must re-create or switch off on exit. The same codeunit can appear in several rows with different `objectName` values: those are different job queue entries that run the same object, with their descriptions. **Task scheduler** tasks are not job queue entries, so they do not appear on the Job Queue Entries page; this query is how you see them.
> **How the attribution works, and where it fails.** A job or a task is attributed only if its object was also seen **running** in another event of the publisher (web service, slow method, error, report). A job whose codeunit never shows up anywhere else is invisible here unless it fails with the publisher in the stack. Cross-check the Job Queue Entries and Scheduled Tasks pages in BC. The job queue events themselves carry the extension dimensions of the **emitter** (System Application), so filtering them by publisher returns nothing. For job duration trends over time, see `job-queue-health-check`.
> RT0029 (StopSession) is not used: its extension and object dimensions are conditional, so it cannot be relied on to attribute a session.

---

## Query 13 — Dependencies and validation submissions

*Technique: JSON identity. PTE validation events carry the uploaded extension as JSON (`mainExtension`) and the apps that depend on it (`dependentExtensions`).*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";              // optional, exact app name; empty = every relation that involves the publisher
let environment = "";
let lookback    = 60d;
traces
| where timestamp > ago(lookback)
| where tostring(customDimensions.eventId) in ("LC0200", "LC0201", "LC0202", "LC0203")
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| where tostring(customDimensions.mainExtension) has publisher or tostring(customDimensions.dependentExtensions) has publisher
| extend main = parse_json(tostring(customDimensions.mainExtension))
| extend deps = parse_json(tostring(customDimensions.dependentExtensions))
| mv-expand dep = deps to typeof(dynamic)
| extend mainApp = tostring(main.Name), mainPublisher = tostring(main.Publisher), depName = tostring(dep.Extension.Name), depPublisher = tostring(dep.Extension.Publisher)
| where mainPublisher == publisher or depPublisher == publisher
| where isempty(extension) or mainApp == extension or depName == extension
| summarize validationRequests = dcount(tostring(customDimensions.submissionOperationId)), lastSeen = max(timestamp), mainVersions = make_set(tostring(main.Version), 10)
    by mainApp, mainPublisher, eventId = tostring(customDimensions.eventId), depName, depPublisher
| order by mainApp asc, lastSeen desc
| take 100
```

**What to look for:** each row says that `depName` **depends on** `mainApp`, and `mainVersions` lists the versions of `mainApp` that were uploaded and validated: when `mainApp` is uploaded, each dependent app is validated against it (LC0207 to LC0209). `LC0200` is the start of a submission validation, `LC0202` its success and `LC0203` its failure (Learn). The publisher can be on either side, so a partner app that depends on another publisher's app shows up too. With `extension` set, rows where it is `mainApp` are the apps that break if you change or retire it, and rows where it is `depName` are the apps it needs.
> **Check the direction.** Learn describes the list as the extensions the main one depends on, but it can hold the apps that depend on the main one: compare it with LC0019 (`Extension failed to un-publish`), whose reason lists the apps that *require* the extension ("cannot be unpublished because it is required by the following apps"). If the names match, treat `dependentExtensions` as the apps that depend on `mainApp`, and confirm with the installed-apps list of the environment.
> **Direct evidence of who needs an app.** LC0019 (`Extension failed to un-publish`, in Query 2 of `extension-footprint-inventory-and-usage`) carries a `failureReason` that can list the apps requiring it, or only the tenants using it when no app does. It does not need an upload in the window, but it appears only when an unpublish was attempted, for example when an update replaces the previous version. An app whose LC0019 names only tenants suggests no dependent app at that moment; an app with no LC0019 and not seen as `mainApp` is simply not covered.
> **Coverage limit:** these events exist only when a per-tenant extension is uploaded (Learn: validation of an upload from Extension Management). Only apps uploaded in the window appear as `mainApp`. To ask "who depends on X", set `extension` to X and read the rows where it is `mainApp`; to ask "what does X depend on", read the rows where it is `depName` (the app to look at is `mainApp`). An empty result means no upload in the window saw that relation, not that none exists. Confirm in the installed-apps list of the environment before removing anything.
> For installs and updates that pull in a new dependency, see `Update needs a new dependency app` (LC0166) and `Installed as dependency` (LC0026/LC0027) in Query 2 of `extension-footprint-inventory-and-usage`. `dependentExtensions` is documented for LC0201 but can also arrive on LC0200. Parsing it on a row that lacks it returns no dependency rows; it does not fail.

---

## Query 14 — Abandonment: installed apps with no observable use

*Technique: direct, normalized. Counts pages, reports, Excel exports and client actions as use, not only integrations and errors.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 90d;
let idleDays    = 60d;
let isGuid = (s:string) { s matches regex @"^\{?[0-9a-fA-F]{8}-([0-9a-fA-F]{4}-){3}[0-9a-fA-F]{12}\}?$" };
union
    (traces
        | where timestamp > ago(lookback)
        | extend eventId = tostring(customDimensions.eventId)
        | where eventId in ("LC0010", "LC0022", "LC0026", "LC0016", "LC0027", "LC0224", "LC0225", "LC0226",
                            "RT0008", "RT0018", "RT0019", "RT0030", "RT0031", "RT0006", "RT0056", "RT0055")
        | where tostring(customDimensions.extensionPublisher) == publisher
        | extend rawId = tostring(customDimensions.extensionId), rawName = tostring(customDimensions.extensionName)
        | project timestamp, eventId, extensionName = case(isGuid(rawId), rawName, isGuid(rawName), rawId, rawName), environmentName = tostring(customDimensions.environmentName)),
    (traces
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.eventId) == "CL0003"
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, eventId = "CL0003", extensionName = tostring(customDimensions.appName), environmentName = tostring(customDimensions.environmentName)),
    (pageViews
        | where timestamp > ago(lookback)
        | where tostring(customDimensions.appPublisher) == publisher
        | project timestamp, eventId = "CL0001", extensionName = tostring(customDimensions.appName), environmentName = tostring(customDimensions.environmentName))
| where isempty(extension) or extensionName == extension
| where isempty(environment) or environmentName == environment
| summarize
    lastInstalledEvidence = maxif(timestamp, eventId in ("LC0010", "LC0022", "LC0026", "LC0224", "LC0225", "LC0226")),
    lastUninstall         = maxif(timestamp, eventId in ("LC0016", "LC0027")),
    lastUsage             = maxif(timestamp, eventId in ("RT0008", "RT0018", "RT0019", "RT0030", "RT0031", "RT0006", "RT0056", "RT0055", "CL0003", "CL0001")),
    usageSignals          = countif(eventId in ("RT0008", "RT0018", "RT0019", "RT0030", "RT0031", "RT0006", "RT0056", "RT0055", "CL0003", "CL0001"))
    by environmentName, extensionName
| where isnull(lastUninstall) or lastUninstall < lastInstalledEvidence
| extend daysSinceUsage = iff(isnull(lastUsage), real(null), round((now() - lastUsage) / 1d, 0))
| where isnull(lastUsage) or lastUsage < ago(idleDays)
| order by environmentName asc, daysSinceUsage desc
```

**What to look for:** Apps the service still sees as installed (installs, updates, environment validation) but with **no use signal** in `idleDays`. `usageSignals = 0` means the app was never seen doing anything in the window. These are candidates to investigate, **not to uninstall blindly**: an app used only through code paths that never cross a threshold, or only by users without a Telemetry ID, leaves little or no trace. Before deciding, check Query 11 (permission sets and profiles), 12 (scheduled work) and 13 (dependencies). A small `idleDays` (for example 14) suits a window of a few weeks; use a larger one for apps that are used rarely.
> `lastInstalledEvidence` and `lastUninstall` are per environment. An app uninstalled in one sandbox and still installed in production appears only for the environment where it still exists.
> The app name is normalized with a GUID test because on some rows (for example SOAP calls) the name and the app ID can arrive swapped. If you write your own query on these events, an app ID in the name column is the same app, not an additional one: group by the normalized name before counting apps.

---

## Query 15 — The extension's own signals: Feature Telemetry, custom events and AI consumption

*Technique: `alCaller*` first, `extension*` as fallback. Learn defines `alCaller*` as the extension that emitted the telemetry.*

```kusto
let publisher   = "Contoso ISV";
let extension   = "";
let environment = "";
let lookback    = 30d;
traces
| where timestamp > ago(lookback)
| extend eventId = tostring(customDimensions.eventId)
| where (eventId startswith "AL" and not(eventId startswith "AL0000")) or eventId in ("AL0000G7K", "RT0055")
| extend effectivePublisher = coalesce(tostring(customDimensions.alCallerPublisher), tostring(customDimensions.alCallerAppPublisher), tostring(customDimensions.extensionPublisher))
| where effectivePublisher == publisher
| where isempty(environment) or tostring(customDimensions.environmentName) == environment
| extend extensionName = coalesce(tostring(customDimensions.alCallerAppName), tostring(customDimensions.extensionName))
| where isempty(extension) or extensionName == extension
| extend signal = case(
    eventId == "AL0000G7K", "App of the publisher sends telemetry, no logger registered for it",
    eventId == "RT0055",    "AI consumption (Copilot credits)",
    tostring(customDimensions.alCategory) == "FeatureTelemetry", "Feature Telemetry (attributed by alCaller*)",
    "Custom signal (LogMessage)")
| summarize
    occurrences    = count(),
    copilotCredits = sumif(toreal(customDimensions.copilotCredits), eventId == "RT0055"),
    maxSeverity    = max(severityLevel),
    firstSeen      = min(timestamp),
    lastSeen       = max(timestamp),
    sampleMessage  = take_any(substring(message, 0, 120)),
    featureNames   = make_set(tostring(customDimensions.alFeatureName), 5)
    by signal, eventId, extensionName
| order by occurrences desc
| take 50
```

**What to look for:** Custom signals are the most business-meaningful data an extension chose to share (documents processed, synchronizations, license checks). `featureNames` shows the features the extension reports; build follow-up queries on the `al*` dimensions the publisher defined. `AL0000G7K` is logged to environment telemetry when an app of the publisher sends Feature Telemetry and no telemetry logger is registered for that publisher (Learn). `RT0055` means the extension runs agents that **consume Copilot credits**, a cost line for the dossier.
> ISV event IDs that start with `AL0000` are not covered by the prefix filter; add them if the publisher documents any. Results depend on what the publisher chooses to emit, and many publishers send no custom or Feature Telemetry events.

---

## Example questions

Replace `[publisher]`, `[app]` and `[environment]`.

- "Will [publisher]'s apps block the next major update of [environment]? Why?" → Query 10
- "Which tables, indexes, permission sets and profiles does [app] touch?" → Query 11
- "What does [app] run in the background: job queues and scheduled tasks?" → Query 12
- "Which apps depend on [app], and what were they validated against?" → Query 13
- "Which of [publisher]'s apps show no activity in the last 60 days?" → Query 14
- "Does [publisher] send its own telemetry or consume Copilot credits?" → Query 15
- "If we remove [app], what breaks?" → Queries 11, 12, 13, plus Query 6 (callers) of the integrations article

---

## Limitations

- **Attribution by object key has gaps.** Query 12 only sees what is also seen elsewhere. See the note under the query.
- **Readiness telemetry** applies to the validation of the environment against the next major version. Environment-level results (LC0220–LC0223) have no extension identity.
- **Structural events** appeared together with the app's synchronizations and updates, not continuously. A short window can show nothing.
- **Environments.** Production and sandboxes often share one resource. Use `environment`.
- **Telemetry is not a trace.** Absence of a signal is not proof that an extension does not do something.
- **Events that only appear when something specific happens** (a failed validation, a disabled index, a profile change, Copilot credit consumption, publisher telemetry). No rows means the event did not occur in the window, not that the query is wrong.
