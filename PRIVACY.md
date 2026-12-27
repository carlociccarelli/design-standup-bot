# Privacy Policy — Design Standup

**Last updated:** 27 December 2026
**Author:** Carlo Ciccarelli

This document describes what data Design Standup handles, where it lives,
and what we never do with it. It applies to all distributions of the macOS app.

The canonical, always-up-to-date version of this policy is at:
**https://designstandup.app/privacy**

---

## Plain-English summary

- Everything stays on your Mac. No analytics, no telemetry, no crash reports.
- We only talk to the APIs you explicitly connect: Figma, Jira, GitHub, Trello, and Confluence.
- Your tokens live in the macOS Keychain. Your IDs live in your local UserDefaults.
- Cached items live in your app's sandboxed Application Support folder, pruned after 6 months.
- Your data is never sent to us. Version 1.1 never contacts us at all.

---

## What data is collected

The app handles only data you provide it directly:

| Data | Why | Stored where | Retention |
|------|-----|--------------|-----------|
| Figma Personal Access Token | Auth header on Figma API requests | macOS Keychain | Until you Disconnect the service |
| Figma Team ID | URL path for Figma API | UserDefaults | Same |
| Figma File Keys (optional) | URL path for Figma API | UserDefaults | Same |
| Jira API Token | Basic Auth header on Jira API requests | macOS Keychain | Same |
| Jira Base URL | Host for Jira API requests | UserDefaults | Same |
| Jira User Email | Basic Auth Identity | UserDefaults | Same |
| GitHub Personal Access Token | Bearer auth header on GitHub API requests | macOS Keychain | Same |
| GitHub Enterprise URL (optional) | Host for GitHub API requests (when not using github.com) | UserDefaults | Same |
| GitHub Repo Allow-list (optional) | Filter for the GitHub Search API query | UserDefaults | Same |
| Trello API Key | Query string `?key=…` on Trello API requests | macOS Keychain | Same |
| Trello User Token | Query string `?token=…` on Trello API requests | macOS Keychain | Same |
| Confluence API Token | Basic Auth header on Confluence API requests | macOS Keychain | Same |
| Confluence Base URL | Host for Confluence API requests | UserDefaults | Same |
| Confluence User Email | Basic Auth identity for Confluence | UserDefaults | Same |
| Cached digest items | Offline display + new-item detection | App sandbox: `~/Library/Containers/com.designstandupbot/Data/Library/Application Support/com.designstandupbot/items.json` | Items older than 6 months are pruned on every save |
| Notification preferences | Per-source enable flags | UserDefaults | Same |
| Snooze + read state | Local UX state | Cached items JSON | Snooze resets at midnight; read state preserved |

No background collection occurs. The app does not request location, contacts,
calendar, microphone, camera, or any other system data.

---

## What data is sent off-device

Network requests are made **only** to:

- `api.figma.com` — only when you have Figma credentials configured and a refresh occurs
- `your-tenant.atlassian.net` — the host you configured, only when Jira and/or Confluence credentials are configured (Confluence uses the same host under `/wiki/rest/api`)
- `api.github.com` (or your GitHub Enterprise host) — only when GitHub credentials are configured
- `api.trello.com` — only when you have Trello credentials configured and a refresh occurs
- `designstandup.app` — only in version 1.0 of the direct download, when it checks for updates: an anonymous GET to `/appcast.json`, with no credentials, user identifier or body

With GitHub connected, the app also reads your recent activity and the commits in your pushes, to list what you pushed. When you press “Clear all”, the date and time (and the identifiers of undated items) are saved in UserDefaults on your Mac.

These requests carry your credentials in standard auth artifacts: `X-Figma-Token`,
`Authorization: Basic ...` (Jira and Confluence), `Authorization: Bearer ...` (GitHub),
and `?key=…&token=…` query parameters (Trello, per their API convention).
Figma, Atlassian (Jira / Confluence / Trello), and GitHub's privacy
policies govern how they handle those requests on their end.

Version 1.1, from the Mac App Store or as a direct download, makes no update
check. In version 1.0 of the direct download the check reaches `designstandup.app`, the author's site,
hosted on Vercel; as with any web request, the host sees your IP address, and you
can turn the check off in Settings. Version 1.0 could also
connect to Linear (`api.linear.app`) with an API key kept in the Keychain. No
requests are made to any other host.

---

## What we do not do

- No analytics (no Mixpanel, Segment, Amplitude, Firebase, anything)
- No crash reporting (no Sentry, Crashlytics, anything)
- No advertising SDKs
- No third-party SDKs of any kind
- No identifier or usage data in version 1.0's update check
- No data resale or sharing
- No background data export beyond user-configured Figma / Jira / GitHub / Trello / Confluence fetches

---

## Apple

If you chose in macOS to share diagnostics with app developers, Apple may give us
crash reports from the Mac App Store version. Apple collects them under its own
privacy policy; the app sends nothing itself.

---

## Third-party services

When you connect Figma, Jira, GitHub, Trello, or Confluence, you are
interacting with their services subject to their own terms:

- **Figma**: <https://www.figma.com/legal/privacy/>
- **Atlassian (Jira / Confluence / Trello)**: <https://www.atlassian.com/legal/privacy-policy>
- **GitHub**: <https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement>

Design Standup does not have its own user account, server, or backend.
There is no third-party processor.

---

## macOS Permissions

The app requests permission for:

- **Notifications** (`UNUserNotificationCenter`) — only to surface new mentions
  on your menu bar. You can revoke this in System Settings → Notifications at any time.
- **Network client** (sandbox entitlement) — required for any API calls.

The app does **not** request:

- Full Disk Access
- Accessibility
- Screen Recording
- Camera, Microphone, Contacts, Calendar, Photos, Location

---

## Your rights and control

- **Disconnect a service** — Settings → tap "Disconnect" on the service card.
  This deletes the token from Keychain and the IDs/URLs from UserDefaults.
- **Stop notifications** — Settings → toggle "Enable notifications" off, or
  revoke at the system level.
- **Delete all local data** — first Disconnect each service, which removes its
  token from the Keychain. Then quit the app, move it to the Trash, and delete the
  folder `~/Library/Containers/com.designstandupbot/`. Moving the app to the Trash
  alone does not remove either of these.

---

## Children

Design Standup is a professional tool. It is not directed at children under 13
and does not knowingly collect data from them.

---

## Changes to this policy

This file is versioned with the app source. The "Last updated" date at the top
reflects the most recent change. If a future release materially changes data
handling, the bundled policy will be updated and the change noted in release notes.

---

## Contact

Carlo Ciccarelli — `info@carlociccarelli.com`
