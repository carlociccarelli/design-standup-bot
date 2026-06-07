# Third-Party Service Compliance — Design Standup

**Last reviewed:** 7 June 2026

This document tracks how Design Standup complies with the Developer Terms of
each external service it integrates with. Update when the app changes how it
uses those services or when their terms change materially.

---

## Figma — Developer Policy

**Reference:**
- Developer Terms: <https://www.figma.com/developers/terms>
- API Docs: <https://www.figma.com/developers/api>

| Requirement | Our compliance |
|-------------|----------------|
| Use Personal Access Tokens responsibly (don't share, store securely) | ✅ Token stored in macOS Data Protection Keychain with `kSecAttrAccessibleAfterFirstUnlock` and a `keychain-access-group` scoped to this app. Never logged, never transmitted off `api.figma.com` |
| Respect rate limits | ✅ Sequential file fetching with 1-second delay between requests (`FigmaService.Constant.rateLimitDelayBetweenFilesNanos`). Per-file failures are caught + logged but don't retry-spam |
| Do not bulk-export or resell Figma data | ✅ Only fetches **comments where the current user is mentioned**, displayed locally, never persisted beyond a 30-day local cache, never transmitted to any third party |
| Respect file permissions | ✅ Uses the user's own PAT; only sees files that PAT can access. 403 responses are caught + surfaced as "missing scope" without retrying |
| Display Figma branding correctly | ✅ Uses the official name "Figma" and a neutral SF Symbol in service cards. No misuse of Figma logos |
| Do not impersonate Figma | ✅ App is named "Design Standup" — no Figma branding in the app name, icon, or marketing |
| Honor user consent and revocation | ✅ User-initiated Disconnect deletes credentials immediately (Keychain + UserDefaults) |

---

## Atlassian (Jira Cloud) — API Terms

**Reference:**
- Developer Terms: <https://developer.atlassian.com/platform/marketplace/atlassian-developer-terms/>
- REST API Docs: <https://developer.atlassian.com/cloud/jira/platform/rest/v3/>

| Requirement | Our compliance |
|-------------|----------------|
| Use API tokens responsibly | ✅ Token stored in macOS Keychain. Basic auth header sent only to the user-configured `{tenant}.atlassian.net` |
| Do not exceed rate limits | ✅ Single JQL request per refresh (no per-issue fanout). Default `maxResults: 50` cap. Scheduler runs at minimum 15-minute interval |
| Read-only access only (no writes) | ✅ App makes only `GET /rest/api/3/myself` and `GET /rest/api/3/search/jql`. No mutations |
| Honor Jira permissions model | ✅ Uses the user's PAT; only sees issues the user can already access. 403 responses surface as `missingPermissions` error |
| Do not bulk-export | ✅ Fetches only assigned + recently-watched issues for the current user. Local 30-day cache only |
| Do not impersonate Atlassian | ✅ App is clearly named "Design Standup". Generic SF Symbol used for the service card icon |
| JQL queries are user-scoped | ✅ JQL always begins with `assignee = currentUser() OR (watcher = currentUser() AND updated >= -7d)` — never queries unrelated users' data |

---

## Atlassian (Confluence Cloud) — API Terms

**Reference:**
- Developer Terms: <https://developer.atlassian.com/platform/marketplace/atlassian-developer-terms/>
- REST API Docs: <https://developer.atlassian.com/cloud/confluence/rest/v1/>

| Requirement | Our compliance |
|-------------|----------------|
| Use API tokens responsibly | ✅ The same Atlassian API token works for Jira and Confluence on the same site; both are stored in the macOS Keychain under separate slots so users can configure one without the other. Basic auth header sent only to the user-configured `{tenant}.atlassian.net` |
| Read-only access only | ✅ App makes only `GET /wiki/rest/api/user/current`, `GET /wiki/rest/api/search`, and `GET /wiki/rest/api/inlinetasks/search`. No mutations (no comments, no page edits, no task completions) |
| Honor Confluence permissions model | ✅ Uses the user's own token; only sees content the user can already access. 403 responses surface as `missingPermissions` |
| Do not bulk-export | ✅ CQL query is scoped to `mention = currentUser() and lastModified >= now("-7d")` with `limit = 50`. Inline tasks are filtered to `assignee = <currentAccountId> and status = incomplete` |
| Graceful failure on undocumented endpoints | ✅ The inline-tasks API is sparsely documented; a failure there falls back to mentions-only without surfacing an error banner, by design |
| Do not impersonate Atlassian | ✅ Service card uses the neutral SF Symbol `doc.text`, not Confluence's logo |

---

## GitHub — Developer Terms

**Reference:**
- Developer Terms: <https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features>
- REST API Docs: <https://docs.github.com/en/rest>

| Requirement | Our compliance |
|-------------|----------------|
| Use Personal Access Tokens responsibly | ✅ Token stored in macOS Keychain. Bearer-auth header sent only to `api.github.com` (or the user's Enterprise host) |
| Respect rate limits | ✅ Single Search Issues query per refresh, partitioned across `assignee:@me` and `mentions:@me` only when both are needed. Scheduler runs at minimum 15-minute interval |
| Read-only access only | ✅ App requests the minimum scopes (`repo` for private repo visibility; `read:user` is implicit). No `write:*` scopes are ever requested. Code paths only call `GET` |
| Respect repo allow-list | ✅ When the user provides an `owner/repo` allow-list, the Search query is restricted to those repos — the app never enumerates outside that list |
| Do not bulk-export | ✅ Caps at 50 results per query, local 30-day cache only |
| Do not impersonate GitHub | ✅ Generic SF Symbol used for the service icon; the official name "GitHub" appears in service cards without using GitHub's logo |

---

## Trello (Atlassian) — Developer Terms

**Reference:**
- Developer Terms: <https://developer.atlassian.com/cloud/trello/>
- API Docs: <https://developer.atlassian.com/cloud/trello/rest/>

| Requirement | Our compliance |
|-------------|----------------|
| Use API Key + user Token responsibly | ✅ Both stored in macOS Keychain. Passed as `?key=...&token=...` query parameters per Trello's convention, only to `api.trello.com` |
| Respect rate limits | ✅ Single `/search` query per refresh. Scheduler runs at minimum 15-minute interval |
| Read-only access only | ✅ The user-generated Token is requested with read scope; the app code paths only call `GET` |
| Honor Trello permissions model | ✅ Uses the user's own Token; only sees boards and cards the user can already access |
| Do not bulk-export | ✅ Search is scoped to `member:me` + assigned/mention contexts, capped, local 30-day cache only |
| Do not impersonate Trello | ✅ Generic SF Symbol used for the service icon |

---

## Linear — Developer Terms

**Reference:**
- Developer Terms: <https://linear.app/legal/api>
- GraphQL API Docs: <https://developers.linear.app/docs>

| Requirement | Our compliance |
|-------------|----------------|
| Use personal API keys responsibly | ✅ Key stored in macOS Keychain. Sent raw in the `Authorization` header (Linear's convention — no `Bearer` prefix) only to `api.linear.app/graphql` |
| Respect rate limits | ✅ Single GraphQL query per refresh fetching at most 50 assigned issues. Scheduler runs at minimum 15-minute interval |
| Read-only access only | ✅ App issues only two queries — `{ viewer { id name } }` for the identity check and the assigned-issues query. No mutations are ever sent |
| Honor Linear permissions model | ✅ Uses the user's own API key; only sees issues the user can already access |
| Do not bulk-export | ✅ Query is scoped to `viewer.assignedIssues` with a 50-row cap, filter for not-completed + not-canceled. Local 30-day cache only |
| Do not impersonate Linear | ✅ Generic SF Symbol used for the service icon |

---

## Other compliance notes

### macOS App Store guidelines (if/when submitting)

If the app is ever submitted to the Mac App Store, additional checks needed:

- Privacy Nutrition Labels declaration:
  - Data Linked to You: None (tokens stay on-device)
  - Data Not Linked to You: None
  - Data Used to Track You: None
- App Sandbox: ✅ enabled
- Hardened Runtime: required for notarization
- Code signing: requires Apple Developer account membership

### Data residency

All data processing happens on the user's Mac. No cloud component owned by the
app. Figma data stays in Figma's regions; Atlassian (Jira / Confluence /
Trello) data stays in Atlassian's regions; GitHub data stays in GitHub's
regions; Linear data stays in Linear's regions. Nothing is replicated to any
third party by this app.

---

## When to re-review this document

- A new third-party integration is added → add a section
- Any provider changes their developer terms materially
- App behavior changes regarding data retention, sharing, or transmission
- Before submitting to the Mac App Store
