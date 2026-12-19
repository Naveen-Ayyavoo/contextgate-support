# Privacy Policy — ContextGate

**Effective Date:** December 19, 2026  
**App Name:** ContextGate  
**Applies To:** ContextGate for Jira — Production Version `2.0.0`  
**Forge App ID:** `ari:cloud:ecosystem::app/63af16a3-db10-4620-ad13-ff2b67254967`  
**Platform:** Atlassian Forge (`nodejs26.x`, native UI Kit 2, Runs on Atlassian eligible)  
**Product Compatibility:** Jira Cloud (`required: true`), Confluence Cloud (`required: false`)  
**Privacy & Support Contact:** [https://github.com/Naveen-Ayyavoo/contextgate-support/issues](https://github.com/Naveen-Ayyavoo/contextgate-support/issues)

> **Public Issue Tracker Warning:** The support link above is a **public GitHub issue tracker**. **Do NOT post sensitive or confidential information in public issues**, including personal data, names, email addresses, Atlassian `accountId` values, Jira or Confluence URLs, tenant hostnames, issue keys/summaries, restricted page titles, screenshots containing customer data, logs with private identifiers, tokens, or credentials.

---

## 1. Overview

ContextGate is an on-demand Atlassian Forge application that helps Jira users check whether a Jira issue's current assignee can access the primary issue and discovered same-site linked context (linked Jira issues and supported linked Confluence pages), and submit governed, human-controlled access requests.

ContextGate:
- Runs exclusively on **Atlassian Forge** with **zero external servers**, **zero external egress**, and **zero third-party AI/analytics services**.
- Operates **on demand** when a user opens the Jira Issue Panel, clicks **Re-verify**, interacts with an access request, or opens the Jira Project Hub (no background triggers or scheduled jobs).
- **Never** automatically grants, edits, or removes Jira or Confluence permissions.

This policy describes the actual technical data handling implemented in ContextGate `production v2.0.0`. It is an operational transparency document and does **not** constitute legal advice or assert independent compliance certifications (such as SOC 2, ISO 27001, or HIPAA).

---

## 2. Manifest Scopes & Data Accessed

ContextGate declares **8 Atlassian Forge scopes** in `manifest.yml`:

| Scope | Execution Context | Exact APIs Called in `v2.0.0` | Purpose |
|---|---|---|---|
| `storage:app` | Forge backend | `@forge/kvs` Custom Entity `access-request` and Forge Secret Storage (`sys:action-ref-key`) | Store opaque access-request tracking records and the installation-local signing key for short-lived action tokens. |
| `read:jira-work` | `asUser()` only | `GET /rest/api/3/issue/{id}?fields=summary,description,issuelinks,assignee,reporter,project,security`, `GET /rest/api/3/issue/{id}?fields=project`, `GET /rest/api/3/serverInfo`, `GET /rest/api/3/issue/{id}/remotelink`, `GET /rest/api/3/issue/{id}/comment?orderBy=-created&startAt=...&maxResults=...` (max 2 pages / 100 latest visible comments), `POST /rest/api/3/search/jql`, `GET /rest/api/3/mypermissions` | Verify caller browse/admin permissions, determine site host, discover same-site links from descriptions/remote links/comments/`issuelinks`, and revalidate live project membership in Project Hub and cleanup. |
| `read:jira-user` | `asUser()` only | User profile fields (`assignee.accountId`, `assignee.displayName`, `reporter.accountId`, `reporter.displayName`) returned by `GET /rest/api/3/issue/{id}` *(Note: `GET /rest/api/3/user` is not called.)* | Identify the current assignee and reporter so permission checks target the saved assignee and the UI displays the assignee's name. |
| `read:permission:jira` | `asApp()` (viewer-gated) & `asUser()` | `POST /rest/api/3/permissions/check` (`asApp`), `GET /rest/api/3/mypermissions` (`asUser`) | Check whether the saved assignee can browse the primary issue and viewer-authorized linked Jira issues; check caller's `BROWSE_PROJECTS` and `ADMINISTER_PROJECTS` permissions. |
| `write:jira-work` | `asUser()` only | `POST /rest/api/3/issue/{id}/comment` (opt-in only) | Post a strictly neutral, audience-safe Jira comment when a user explicitly checks the comment option while submitting an access request. ContextGate never edits or deletes Jira comments. |
| `read:confluence-content.permission` | `asApp()` (viewer-gated) & `asUser()` | `POST /wiki/rest/api/content/{id}/permission/check` | Check whether the current assignee has `read` permission on discovered supported Confluence pages (`asUser()` when viewer is the assignee; `asApp()` only after `asUser()` confirms the viewer can read the page). |
| `read:page:confluence` | `asUser()` only | `GET /wiki/api/v2/pages/{id}` | Verify viewer read authorization before any cross-user check and retrieve transient display metadata (`title`, `spaceId`, `ownerId`/`authorId`) for authorized viewers only. Never called via `asApp()`. |
| `read:space:confluence` | `asUser()` only | `GET /wiki/api/v2/spaces/{id}/permissions?limit=50` (max 5 unique spaces per evaluation) | Identify a suggested individual Confluence space administrator (or detect group-based administration without enumerating group members) when a page is confirmed restricted. |

**Data NOT accessed or collected by ContextGate:**
- User email addresses, passwords, phone numbers, or billing/payment data.
- Confluence page bodies, attachments, macros, comments, or restriction lists (`/restriction*`).
- Jira worklogs, attachments, or hidden comments outside the invoking user's native Jira visibility.
- Blog posts, whiteboards, databases, or folders in Confluence (classified as unsupported types without fetching content).
- External/third-party URLs (skipped without outbound requests).
- Free-text user notes on access requests (not supported in `v2.0.0`).

---

## 3. Persisted Data vs. Transient Processing

### A. Data Processed Transiently (NOT Stored in ContextGate Storage)

The following data is processed strictly in memory during a single resolver invocation and is **not** persisted to Forge KVS or written to ContextGate logs:
- Jira issue `summary` (returned in API responses; linked issue summaries are displayed only to authorized viewers), `description` ADF, and visible Jira comments (up to 100 latest comments traversed for same-site links).
- Jira `security` metadata, remote link payloads, and `issuelinks`.
- Jira `assignee.displayName` and `reporter.displayName`.
- Confluence page `title`, `spaceId`, `ownerId`, `authorId`, and space permission entries (used solely for viewer-authorized display and `SUGGESTED_ONLY` contact guidance).
- Live permission verification verdicts (`CONFIRMED_ACCESSIBLE`, `CONFIRMED_RESTRICTED`, etc.) and computed `overallStatus` rollups (recomputed live on every check; never cached).
- Encrypted, HMAC-authenticated `actionRef` tokens (AES-256-GCM + HMAC-SHA256, 15-minute TTL, bound to `viewerAccountId`, `issueId`, `targetAssigneeAccountId`, `resourceType`, and `resourceId`), returned transiently to the UI Kit 2 panel.
- One ephemeral per-container in-memory cache (`siteHostCache`) mapping `cloudId` to the site's HTTPS hostname (lost when the Forge container recycles).

### B. Data Persisted in Forge-Hosted Storage (`storage:app`)

ContextGate persists data **only** inside Atlassian Forge's hosted storage for the installation — specifically:

1. **Forge KVS Custom Entity: `access-request`** (created only when a user submits an access request):
   - **Record key:** `slot:<sha256(issueId|resourceType|resourceId|targetAssigneeAccountId)>` (deterministic hash key; one active slot per tuple).
   - **Indexes:** `by-issue` (`issueId`, sorted by `updatedAt`), `by-project` (`projectId`, sorted by `updatedAt`), and default `by-key`.
   - **Stored attributes (all 15):**
     - `requestId` (generated UUID for the request lifecycle cycle)
     - `issueId` (numeric Jira issue ID)
     - `projectId` (numeric Jira project ID)
     - `resourceType` (`confluence_page`, `jira_issue`, or `primary_jira_issue`)
     - `resourceId` (numeric internal Jira issue ID or Confluence page ID)
     - `targetAssigneeAccountId` (Atlassian `accountId` of the target Jira assignee)
     - `requesterAccountId` (Atlassian `accountId` of the user who submitted the request)
     - `status` (`OPEN`, `REVERIFIED_RESOLVED`, `SUPERSEDED`, or `CANCELLED`)
     - `supersededReason` (`ASSIGNEE_CHANGED`, `LINK_REMOVED`, or sentinel `NONE` when unset)
     - `version` (monotonic integer for conditional concurrency control)
     - `commentState` (`NOT_REQUESTED`, `PENDING_POST`, `POSTED`, `SKIPPED_NO_PERMISSION`, `FAILED_DEFINITE`, or `UNCERTAIN_TIMEOUT`)
     - `jiraCommentId` (Jira comment ID if posted, or sentinel `NONE` when unset)
     - `createdAt`, `updatedAt`, `resolvedAt` (ISO-8601 timestamps; `resolvedAt` uses sentinel `NONE` when unset)
   - **Code-enforced exclusion list:** Storage serialization explicitly rejects the keys `title`, `displayTitle`, `summary`, `body`, `note`, `url`, `canonicalUrl`, and `sources` so resource titles, summaries, bodies, URLs/slugs, free-text notes, and comment provenance are never written to KVS.

2. **Forge Secret Storage:**
   - One installation-local random 32-byte (64-hex-character) secret key named `sys:action-ref-key`, generated lazily with `FAIL_IF_EXISTS` and used solely to encrypt and authenticate `actionRef` tokens.

---

## 4. Personal Identifiers

The **only** personal identifiers persisted by ContextGate are Atlassian **`accountId` strings** (`targetAssigneeAccountId` and `requesterAccountId`) stored inside `access-request` records when an access request is created.

- Display names (`displayName`) are read transiently from Jira API responses and are **not** stored in Forge KVS or written to operational logs.
- Email addresses, avatars, and profile details are **not** accessed, stored, or logged by ContextGate.
- ContextGate stores no personal identifiers in its structured logs.

---

## 5. Processing Purposes

ContextGate processes the data above solely to:
1. Verify whether a Jira issue's current assignee has read access to the primary issue and discovered same-site linked Jira issues and Confluence pages.
2. Enforce viewer-gated confidentiality and redact restricted resource metadata from unauthorized viewers.
3. Track governed access requests (preventing duplicate open requests, tracking lifecycle status, and verifying resolution upon re-check).
4. Post an optional, user-initiated, neutral Jira comment when explicitly opted in by the requester.
5. Provide a neutral, project-scoped request management view (**Project Hub**) and Project Admin KVS-only cleanup control.

ContextGate does **not** use customer data for advertising, profiling, analytics monetization, or AI/ML model training.

---

## 6. Optional Jira Comments

When submitting an access request, the user may optionally check **"Also post audience-safe Jira comment"** (unchecked by default):
- Posted via `api.asUser()` on the requesting user's behalf (`POST /rest/api/3/issue/{id}/comment`, zero automatic retries).
- Uses a fixed, neutral server-generated Atlassian Document Format (ADF) template containing **only**:
  - An opaque reference ID (`Ref: <requestId>`),
  - A Jira `@mention` of the current assignee's `accountId`, and
  - A generic phrase (`a linked Confluence page`, `a linked Jira issue`, or `this primary Jira issue`).
- **Never** includes Confluence page titles, URLs or URL slugs, space names/keys, linked Jira issue keys/summaries, numeric `resourceId` values, restriction error keys, or free-text notes.
- Unverified suggested contacts (Confluence page owners, space admins, or unverified reporters) are **not** `@mentioned` in Jira comments.
- **Audience & delivery notice:** Any posted Jira comment is visible to **every user who can browse that Jira issue** (which may be broader than the audience of a restricted linked page). ContextGate does **not** verify or guarantee email or in-app notification delivery.
- **Storage & deletion:** Posted comments live in Jira Cloud under your site's Jira permissions and retention settings; ContextGate never edits or deletes Jira comments, including during Project Hub KVS cleanup.

---

## 7. Permission Enforcement & Confidentiality Safeguards

ContextGate implements the following technical controls in application code:
- **Fail-closed trusted context binding:** Caller identity (`req.context.accountId`) and issue/project IDs (`req.context.extension`) are derived exclusively from Forge's server-provided context. Client payloads undergo strict allowlist validation rejecting forged `issueId`, `projectId`, `accountId`, `resourceId`, `siteUrl`, and `note` fields.
- **Viewer authorization gate (`asUser()` first):** Every issue resolver confirms `asUser()` `GET /rest/api/3/issue/{id}` returns `200 OK` before calling Forge KVS or any `asApp()` API. Non-assignee `asApp()` cross-user permission checks run **only** after `asUser()` confirms the viewer can read the target Jira issue or Confluence page. Links discovered only in visibility-restricted Jira comments skip `asApp()` cross-user probing for non-assignees.
- **Unified output redaction:** Restricted items strip `resourceId`, `canonicalUrl`, `reasonKey`, `suggestedContact`, and comment provenance (`sources: ["linked_context"]`), displaying neutral placeholders instead. Project Hub **never** hydrates Confluence titles, linked Jira keys/summaries, or raw resource IDs.
- **Restricted `asApp()` surface:** Privileged `asApp()` calls are limited exclusively to `POST /rest/api/3/permissions/check` (Jira) and `POST /wiki/rest/api/content/{id}/permission/check` (Confluence). ContextGate never calls `asApp()` page retrieval, restriction-list endpoints, or JQL search.
- **Pre-mutation revalidation & concurrency:** Creating a request requires a valid, unexpired (15-minute), context-bound encrypted+HMAC `actionRef` and live revalidation of assignee, link, viewer access, and blocked status. Cancelling requires the caller to be the original requester or hold `ADMINISTER_PROJECTS` on the issue's live project. All KVS writes use conditional transactions (`version`, plus `status`, `requestId`, and/or `projectId` guards).
- **Project Hub isolation:** Requires `BROWSE_PROJECTS` before reading KVS, treats `asUser()` JQL only as candidate discovery, re-verifies every candidate via fresh direct `asUser()` `GET /rest/api/3/issue/{id}?fields=project`, and omits hidden/scanned/filtered record counts.
- **Known operational boundaries (transparency):**
  - Users who **already** hold read access to a linked resource and native Jira permissions to edit links or reassign issues can learn the binary readiness status for the current assignee (bounded by viewer authorization, assignee binding, and Jira's native audit trail).
  - Because Forge KVS and Jira REST are separate systems without distributed transactions (2PC), a narrow race window exists between live Jira checks and subsequent KVS mutations, and comment timeouts produce an explicit `UNCERTAIN_TIMEOUT` state with zero automatic retries.
  - Coarse pagination cursor indicators (`hasMore` / `nextCursor`) can appear when a project contains more than 20 raw records in a KVS partition.

---

## 8. Forge-Hosted Storage & External Data Transfers

- **Zero external data transfers:** ContextGate declares **no** `external:` permissions, **no** `webtrigger` modules, and **no** outbound `fetch` calls. All API requests stay inside Atlassian Cloud (`@forge/api` `requestJira` / `requestConfluence`).
- **Storage hosting & residency:** Persisted `access-request` records and `sys:action-ref-key` reside exclusively in Atlassian Forge-hosted storage (`storage:app`). Infrastructure encryption at rest, tenant segregation, platform backups, and any applicable Atlassian data residency handling are provided and governed by Atlassian under the Forge platform architecture (see [Atlassian Forge Data Residency](https://developer.atlassian.com/platform/forge/data-residency/) and [Atlassian Privacy Policy](https://www.atlassian.com/legal/privacy-policy)).

---

## 9. Operational Logs

ContextGate emits structured JSON logs exclusively through its centralized logger (`app/src/security/logger.js`) to the Atlassian Forge platform logging pipeline.

- **Allowlisted keys only:** `timestamp`, `level`, `event`, `resolver`, `requestId`, `status`, `httpStatus`, `durationMs`, `apiCallCount`, `errorCode`, `overallStatus`, `discoveryStatus`.
- **Automatic sanitization:** Non-allowlisted keys are dropped. String values exceeding 120 characters or matching sensitive patterns (URLs, `atlassian.net/`, token formats, 64-character hex secrets, authorization/cookie headers, `"title"`, `"summary"`, `"body"`) are replaced with `[REDACTED]`.
- **Excluded from logs:** `accountId` values, display names, email addresses, URLs, page titles, issue keys/summaries, descriptions, comments, raw API error bodies, and secrets.
- **Log retention & access:** Operational logs are hosted and retained by Atlassian Forge according to Atlassian's Forge logging policies and are accessible to authorized app developers via Forge tooling for troubleshooting and reliability monitoring.

---

## 10. Retention and Deletion

ContextGate does **not** implement an automatic expiration timer (TTL) for persisted `access-request` records in Forge KVS. Records remain stored until removed by one of the following mechanisms:

1. **Project Admin KVS-Only Cleanup:** Users holding Jira `ADMINISTER_PROJECTS` permission on a project can run **Clear Project KVS History** in the Project Hub (requires explicit confirmation; processes batches of up to 20 records per run).
   - Deletes records for issues **freshly verified via `asUser()`** to currently belong to that project.
   - **Migrates** records for issues freshly verified to have moved to another project (rather than deleting another project's records).
   - **Conservatively retains** records for issues that are inaccessible, hidden by Issue Security Levels, permanently deleted, or fail live verification (because `asUser()` cannot distinguish permanently deleted issues from security-hidden issues).
   - **Never deletes Jira comments.**
2. **App Uninstallation:** If a site administrator uninstalls ContextGate, Forge-hosted app storage (including `access-request` records and `sys:action-ref-key`) and platform disaster-recovery backups are retained and disposed of according to Atlassian's Forge platform data retention and disposal policies.
3. **Individual User Erasure & Jira Content:** ContextGate `v2.0.0` does **not** include an automated per-`accountId` self-service deletion endpoint or Atlassian user-deletion webhook handler. Requests involving personal identifiers stored in `access-request` records should be coordinated with your Jira site/project administrator (for KVS cleanup or uninstallation) and, if needed, raised via the support contact below without sharing sensitive data publicly. Posted Jira comments are governed by Jira Cloud's native deletion and retention controls.

---

## 11. Shared Responsibility Model

Data protection for ContextGate operates under Atlassian's Forge shared responsibility model:

- **Atlassian (Platform Provider):** Secures the Forge runtime and network isolation, encrypts Forge-hosted storage at rest, isolates tenant data, manages platform backups and data residency mechanics, hosts Forge logs, and enforces platform disposal policies after uninstallation.
- **App Developer (ContextGate):** Maintains application source code, enforces least-privilege scopes, minimizes stored fields, implements authorization/redaction/concurrency controls, avoids external data transfers, and maintains this privacy policy.
- **Customer / Site Administrator:** Manages Atlassian Cloud user accounts, Jira/Confluence permissions and Issue Security Levels, optional Jira comment visibility/deletion, Project Hub cleanup executions, and app installation/uninstallation decisions.

---

## 12. Changes & Privacy Contact

If ContextGate's data access, manifest scopes, storage schema, or external transfer behavior changes in a future version, this document will be updated alongside that release.

**Privacy & Support Contact:**  
[https://github.com/Naveen-Ayyavoo/contextgate-support/issues](https://github.com/Naveen-Ayyavoo/contextgate-support/issues)

**Reminder:** Because this issue tracker is **public**, do **not** include personal data, `accountId` values, emails, names, tenant URLs, issue keys, restricted page titles, private logs, screenshots with customer data, or secrets in an issue. Submit only high-level questions or sanitized problem descriptions.
