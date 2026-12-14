---
title: "Extension Footprint Reference — Which Telemetry Events Identify an Extension (and Which Dimensions to Trust)"
category: event-interpretation
tags: [extension-footprint, event-reference, dimensions, extensionPublisher, extensionId, appId, attribution, operation_Id, publisher, isv, pte, appsource]
eventIds: [RT0008, RT0019, RT0029, RT0030, RT0053, AL0000EJA, LC0024, LC0056, LC0065, LC0200, LC0201, LC0202, LC0203, CL0001, CL0003, CL0005]
appliesTo: "BC Online (SaaS). Documented behavior from the Learn event catalog; version requirements are listed per event."
author: Gerardo Renteria
created: 2026-12-10
updated: 2026-12-14
---

Before you can say *"this extension does X in this environment"*, you need to know which telemetry rows belong to that extension. The [Telemetry Event IDs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/administration/telemetry-event-ids) catalog documents the custom dimensions of every event, but the dimensions that identify an app are named differently from one event to another, some are documented only partially, and a few behave differently from the documentation.

This article is the reference behind the **Extension Footprint family**: which events carry an extension identity, under which names, and where the data can differ from the documentation.

> **The Extension Footprint family** (all four share the tag `extension-footprint`). Entry point for a question about an extension as a whole: `get_knowledge({ tags: ["extension-footprint-start"] })`.
>
> | # | Article | Answers | Queries |
> | --- | --- | --- | --- |
> | 1 | [extension-footprint-inventory-and-usage](../query-patterns/extension-footprint-inventory-and-usage.md) | Which apps are there, how were they deployed, who uses them, which objects run, one-row summary | 1–5 |
> | 2 | [extension-footprint-integrations-and-health](../query-patterns/extension-footprint-integrations-and-health.md) | Who calls it, whom it calls, where it fails, what it costs | 6–9 |
> | 3 | [extension-footprint-change-impact](../query-patterns/extension-footprint-change-impact.md) | What breaks if it changes or goes: next major, structure, background work, dependencies, idle apps | 10–15 |
> | ref | **this article** | Which events identify an extension and which dimensions to trust | — |
>
> **How to use it.** This article is a reference, not data: it holds nothing about a specific extension. To get numbers for one, run the queries of the family with `query_telemetry`, starting from the entry point above. Use this reference to decide which events and dimensions to trust.
>
> **How it was built.** The detail page of every event in the Learn catalog (page updated 2026-10-01) was read to extract its custom dimensions. **Documented** means what Learn says. The section "Where data can differ from the documentation" lists behavior that can differ in Application Insights data. Check any such behavior on your own tenant before relying on it.

---

## The rule that matters most: the dimensions describe the emitter, not the subject

An `extensionName` / `extensionPublisher` on a row tells you **whose code emitted or owns that signal**, not necessarily what the event is *about*.

- On a **slow SQL query**, a **web service call** or a **report run**, the extension is the owner of the AL object involved. That is what you want.
- On a **job queue** event or an **outgoing HTTP call**, the extension is the platform component that emitted the event (for example System Application). The extension you are looking for is not in the dimensions.
- Many events carry an extension ID, name or publisher, but a large part of them describe Microsoft components. Always filter by publisher or app ID. The presence of the dimension is not enough.

---

## Five ways an extension shows up

| Family | Dimensions | Table | Typical events |
| --- | --- | --- | --- |
| `extension*` | `extensionId`, `extensionName`, `extensionPublisher`, `extensionVersion` | `traces` | Most lifecycle, validation, web service, performance, error and report events |
| `app*` | `appId`, `appName`, `appPublisher`, `appVersion` | `pageViews`, `traces`, `exceptions` | CL0001 (page opened), CL0003 (client action), CL0005 (control add-in exception). CL0002 has no `appPublisher` |
| `alCaller*` | `alCallerAppId`, `alCallerAppName`, `alCallerPublisher`, `alCallerAppVersion` | `traces` | Feature Telemetry and many `AL0000…` events. Learn defines them as the extension that emitted the telemetry. AL0000G7K documents `alCallerAppPublisher` instead of `alCallerPublisher`; use `coalesce` on both |
| Single keys | `profileAppId`, `parentExtensionId`, `dependencyExtension*`, `alPermissionSetAppId`, `alChecklistItemExtension*`, `alRegisterExtensionId`, `authAppId` | `traces` | Profiles (LC0046–LC0055), dependency events (LC0026, LC0027, LC0166), permission assignments, onboarding |
| JSON identity | `mainExtension`, `dependentExtensions` (JSON with `Id`, `Name`, `Publisher`, `Version`) | `traces` | PTE submission validation (LC0200–LC0203) and LC0227 |

Plus an indirect case: events that only carry an **AL object** (`alObjectType/Id/Name`, `alJobQueueObject*`, `codeunitObjectId`). They are attributed by object key, call stack or correlation (see [Attribution techniques](#attribution-techniques)).

---

## Events that identify an extension (documented)

### Direct identity (`extension*`)

| Area | Event IDs | Notes |
| --- | --- | --- |
| Extension lifecycle | LC0010–LC0023, LC0056 | Install, sync, publish, unpublish, compile, uninstall, update. Per Learn, the publish, unpublish and compile events (LC0014–LC0021) are recorded only for extensions published in tenant scope (per-tenant extensions), not for Microsoft or Marketplace extensions |
| Dependencies | LC0026, LC0027 | Installed or uninstalled as a dependency. Also carries `parentExtensionId` |
| Admin center and API operations | LC0161–LC0167, LC0173 | App operation scheduled, started, succeeded or failed |
| Hotfixes | LC0155–LC0160 | Environment app hotfix scheduled, failed, cancelled, started, applied |
| Upgrade code | RT0010, AL0000EJ9, AL0000EJA | Upgrade failure and upgrade tags. RT0010 has no publisher |
| Environment validation (next major) | LC0224–LC0227 | LC0224 starts for each extension in the environment, LC0225 succeeds, LC0226 fails with `failureReason`, LC0227 is a diagnostic with `mainExtension` |
| Per-tenant extension validation | LC0204–LC0210 | Validation of a per-tenant extension. LC0206 and LC0209 report failures, LC0210 is a diagnostic with `diagnosticCode`, `diagnosticMessage` and `diagnosticSeverity` |
| Schema, indexes, permissions | LC0065, LC0024, LC0025, LC0058 | Column-limit warning, index enabled / disabled, permission set changed by an extension |
| Incoming web services | RT0008 | API pages, OData and SOAP endpoints |
| Outgoing web services | RT0019, RT0052 | RT0052 (invalid server certificate) requires BC 2025 release wave 1 (v26) or later |
| Reports | RT0006, RT0007, RT0011 | Report rendered (RT0006), cancellation (RT0007), cancelled but a commit occurred (RT0011). RT0007 has no publisher |
| Performance | RT0005, RT0009, RT0012, RT0013, RT0018, RT0027, RT0028 | Slow SQL, executed SQL statement (RT0009), slow AL method, lock timeouts and snapshots, deadlocks. RT0005, RT0012, RT0013 and RT0028 are documented without publisher |
| Errors | RT0031 | Permission error shown. RT0030 is documented with `alObject*` only (see below) |
| Open in Excel, AI consumption | RT0056, RT0055 | |
| Feature Telemetry | `AL…` custom events, AL0000G7K | Custom IDs are defined by the extension. AL0000G7K is logged to environment telemetry when an app of a publisher sends telemetry and no logger is registered for that publisher |

### Partial identity

| Events | What you get |
| --- | --- |
| LC0059–LC0062 (metadata embeddings) | `extensionId` and `extensionVersion` only |
| LC0168–LC0171, LC0174 | `extensionId` only (plus versions and scope) |
| LC0046–LC0055 (profiles) | `profileAppId` (and `newProfileAppId` for LC0050 and LC0051) |
| LC0166 | The app being updated **and** the new `dependencyExtension*` it pulls in |
| AL0000E2C, AL0000E2D | `alPermissionSetAppId` |
| AL0000EIR, AL0000EIV, AL0000EIW | `alChecklistItemExtension*`, `alRegisterExtensionId` |
| RT0029 (StopSession) | `extensionName` documented, plus `alObject*` and `alStackTrace` marked as conditional |
| RT0054 (MCP server tool called) | `authAppId` only |

### Identity in JSON

| Events | What you get |
| --- | --- |
| LC0200–LC0203 (PTE submission validation) | `mainExtension` (`Id`, `Name`, `Publisher`, `Version`). LC0201 documents `dependentExtensions` |
| LC0227 | `mainExtension` in addition to the `extension*` dimensions |

### Object only (no extension dimensions)

| Events | Object dimensions |
| --- | --- |
| RT0030 (error dialog shown) | `alObjectId`, `alObjectType` documented |
| RT0053 (deprecated endpoint called, BC 26.0+) | `alObjectType/Id/Name`. Learn describes SOAP calls on Microsoft UI pages, with `depricationMessage` giving the reason |
| RT0032 (dependency cycle in permission sets), RT0020 / RT0021 (web service key authentication) | `alObject*` or `alObjectId` |
| Job queue (AL0000E24 and the other job queue events) | `alJobQueueObject*` |
| Task scheduler LC0040–LC0045, LC0057 | `codeunitObjectId`, `failureCodeunitObjectId` |
| LC0063, LC0064 (index enabled / disabled at runtime) | `alObjectId`, `alObjectName` |

### Not usable to attribute an extension from the environment resource

| Events | Reason (Learn) |
| --- | --- |
| RT0014–RT0017 | App Key Vault. Sent to the extension's own Application Insights resource, not the environment's |
| LC0230–LC0237 | Marketplace breaking-changes validation. Emitted to the partner's Application Insights resource |
| LC0028–LC0037 | Marketplace submission validation. Recorded in Application Insights only if the app is set up for it, and it describes the partner's submission, not your environment |
| The other 58 `Environment` area events, company, cloud migration, configuration package, field monitoring, retention policy, business events, web service publishing | No extension dimensions |

---

## Where data can differ from the documentation

The table lists differences between what Learn documents and what can arrive in Application Insights. They depend on the BC version and on how the extension is built, so check them on your own tenant before relying on them.

| # | Event / table | Documented | What can happen |
| --- | --- | --- | --- |
| 1 | **RT0008** | `extensionId` is the app ID of the object's app | On `Soap` rows `extensionId` can hold the **name** and `extensionName` the **GUID** (swapped), while API and OData rows are correct. Normalize with a GUID test (Query 1 of `extension-footprint-inventory-and-usage`) |
| 2 | **RT0030** | `alObject*` only | Extension dimensions can also be present. The error text can be in `failureReason`, `alErrorMessage` or `alEnglishLanguageDiagnosticsMessage` (v22.0, backported to 21.4), depending on the row |
| 3 | **RT0005, RT0012, RT0013, RT0028** | No `extensionPublisher` | The publisher can be present, but not on every row (RT0013 in particular). Keep an app-ID fallback |
| 4 | **RT0019** (outgoing HTTP) | Extension dimensions and `alStackTrace` | The publisher can be a platform component (for example the objects `Http Client Handler` or `Email - Outlook API Client`), and `alStackTrace` is not always present, so the calling extension may not be in the event. Recover it by correlation on `operation_Id` (Query 7b of `extension-footprint-integrations-and-health`) |
| 5 | **RT0029** | `extensionName`; `alObject*` and `alStackTrace` conditional | The conditional dimensions can be absent, so do not rely on RT0029 to attribute a stopped session |
| 6 | **AL0000EJA** | Extension dimensions | `extension*` can identify the **extension that set the upgrade tag** (for example a per-tenant app) rather than System Application |
| 7 | **LC0200–LC0203** | `mainExtension` | `mainExtension` and `dependentExtensions` are JSON strings: parse them with `parse_json(tostring(...))`. Learn words `dependentExtensions` as the extensions the main one depends on, but the list can hold the apps that depend on `mainExtension`: compare it with LC0019 (see Query 13 of `extension-footprint-change-impact`). LC0200 can also carry `dependentExtensions` |
| 8 | **LC0024 / LC0025** | "Index enabled / disabled" | They fire when an index is **enabled or disabled**, with `keyName`, `keyFields` and `keyMaintainSQLIndex` |
| 9 | **LC0065** | Column count exceeded for an object | `totalColumnCount` / `columnLimit` can be the same for every app that works on the table, so they describe the **whole table**, not what one extension adds |
| 10 | **LC0012, LC0056** | `extensionScope` and `extensionPublishedAs` | They can be missing on some LC0012 rows and on LC0056 |
| 11 | **LC0156 / LC0157** (hotfix failed / cancelled) | `extensionId`, `extensionName`, `extensionPublisher` | `extensionId` can be the only identity. LC0155, LC0158 and LC0159 carry the full identity |
| 12 | **CL0001 (pageViews)** | `appPublisher` | Pages that do not belong to an app can carry the literal text `null`. Filter on `!= "null"` as well as `isnotempty` |
| 13 | **CL0005** | `appId`, `appName`, `appPublisher` | Requires BC 2025 release wave 1 (v26) or later. Client-side JavaScript exceptions in the `exceptions` table can arrive without `eventId` or `app*` dimensions |
| 14 | **Job queue events** (AL0000E24/25/26, AL0000HE7, AL0000JRG) | Extension dimensions of the emitter | `extension*` can be the platform component that emitted the event (System Application). Attribute by `alJobQueueObjectType` + `alJobQueueObjectId` instead |
| 15 | **Task scheduler** (LC0040, LC0043, LC0045) | `codeunitObjectId` | No extension dimension; attribute by object key |
| 16 | **`alObjectType` casing** | — | `CodeUnit` in some events and `Codeunit` in others (for example `alJobQueueObjectType` and RT0008). Compare in lower case |
| 17 | **RT0008, SOAP rows** | `httpStatusCode`, `httpMethod`, `httpHeaders` | `httpStatusCode` and `httpHeaders` can be missing on SOAP rows, while API and OData rows carry them |

---

## Attribution techniques

1. **Direct.** Filter on `extensionPublisher` (or `appPublisher`, `alCallerPublisher`).
2. **By app ID or name.** For events that only carry an ID, first collect the publisher's app IDs and names from events that carry the publisher, then filter on them.
3. **By object key.** Build the set of `objectType|objectId` the publisher's apps were seen running, then match job queue and task scheduler events against it. Compare in lower case (see row 16).
4. **By call stack.** AL stack frames end with `- <App name> by <Publisher> version x.y.z`. Searching for `" by <Publisher>"` finds publisher code anywhere in the stack, for example a subscriber that slows down a Base Application operation.
5. **By correlation on `operation_Id`.** Events that do not name the caller (outgoing HTTP) can be joined, in the same operation, with events that do. The result is the **set of apps that took part in the operation**, not necessarily the exact caller. If only one app is in the set, the attribution is exact.

---

## Notes and limits

- **Documentation gaps are real.** Learn is the starting point, not the last word. Run `get_event_field_samples` (or `take 5 | project customDimensions`) on your tenant.
- **Thresholds.** Learn states that RT0005 is emitted for SQL queries that take longer than 750 milliseconds. For RT0018, Learn states that online it is enabled with a threshold that the service sets case by case.
- **Version requirements.** Confirmed in Learn: RT0052 and CL0005 require BC 2025 release wave 1 (v26) or later; RT0053 is available from 26.0. Check the detail page of the event you use for the rest.
- **Environments.** One Application Insights resource can receive several environments. Filter or group on `environmentName`, otherwise counts add up across Production, sandboxes and backups.
- **Signals the extension scopes to its own resource** (`TelemetryScope::ExtensionPublisher`) never arrive in the environment resource.
- **Tables.** Extension signals are written to `traces`, `pageViews` and `exceptions`.
- **Events that only appear when something specific happens** (a failed validation, a disabled index, a profile change, Copilot credit consumption, publisher telemetry, a certificate error). No rows means the event did not occur in the window, not that the query is wrong.

## Related

- [Extension Footprint 1](../query-patterns/extension-footprint-inventory-and-usage.md): inventory, lifecycle, usage, live objects and a one-row-per-extension dossier.
- [Extension Footprint 2](../query-patterns/extension-footprint-integrations-and-health.md): incoming and outgoing integrations, failures and performance cost.
- [Extension Footprint 3](../query-patterns/extension-footprint-change-impact.md): next-major readiness, structural footprint, background work, dependencies, abandonment.
