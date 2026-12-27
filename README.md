# Design Standup Bot

Your daily design standup, in the macOS menu bar.

A native macOS menu bar app that aggregates **Figma mentions**, **Jira issues**,
**GitHub PRs and your pushed commits**, **Trello cards**, and **Confluence mentions
+ inline tasks** into one glanceable popover. Built for UX leads who don't
want to start the day with seven browser tabs.

→ **[Landing page & download](https://carlociccarelli.github.io/design-standup-bot/)**
→ **[Privacy Policy](PRIVACY.md)** · **[Third-party compliance](THIRD-PARTY-COMPLIANCE.md)**

![App icon](docs/app-icon.png)

---

## What it does

- **Figma** — open comments that mention you, including the ones you write
  yourself. Watches a team, or the files whose links you paste.
- **Jira** — open issues assigned to you, plus the ones you watch.
- **GitHub** — open issues and pull requests that involve you or wait for your
  review, and the commits you pushed in the last 7 days, on any branch. GitHub
  can take a few hours to report a push.
- **Trello** — cards assigned to you and mentions.
- **Confluence** — mentions and unfinished action items.

**Mark all as read** keeps the items in the list. **Clear all** empties the tab
you are looking at: from then on only newer activity is listed. The app checks
every 15, 30 or 60 minutes, so refresh before clearing if you don't want to skip
something not fetched yet.

Your own commits and mentions arrive already read, with no notification.

---

## This repo

This repository is the **public face** of Design Standup Bot:

- 📥 **Hosts the landing page** at <https://carlociccarelli.github.io/design-standup-bot/>
  via GitHub Pages (served from `docs/`)
- 🐛 **Receives bug reports** and 💡 **feature requests** through
  [Issues](https://github.com/carlociccarelli/design-standup-bot/issues)
- 📄 **Carries the privacy + third-party compliance docs** that the app links to

**The source code is private** (this is a single-developer project). If you'd
like a feature, see something broken, or have a security concern — open an
issue. I read every one.

---

## Download

Always download from the landing page:

→ **<https://carlociccarelli.github.io/design-standup-bot/>**

The DMG is **ad-hoc signed** (no Apple Developer Program), so macOS will
warn you the first time you open it. The bypass takes ~10 seconds and
only needs to happen once:

1. Click **Done** on the warning (not *Move to Trash*)
2. Open **System Settings → Privacy & Security**
3. Scroll down to *"DesignStandupBot was blocked…"*
4. Click **Open Anyway** and confirm

After that, macOS opens the app normally.

> **Note:** there is no `Releases` tab on this repo. The DMG is distributed
> only via the landing so download attribution stays on a single channel.

---

## Privacy

**Everything stays on your Mac.**

- Zero analytics, zero telemetry, zero crash reports, zero third-party SDKs
  in the app itself
- Tokens live in the macOS Keychain; preferences in UserDefaults
- Network requests **only** to the services you connect (Figma, Jira, GitHub,
  Trello, Confluence). Nothing else.

Full details: [PRIVACY.md](PRIVACY.md).

---

## Feedback

In the app: **Settings → Send feedback** (mailto) or **Request feature**
(opens a GitHub issue). Direct:

- Email: `info@carlociccarelli.com`
- Issues: <https://github.com/carlociccarelli/design-standup-bot/issues>

---

## License

The app binary is distributed under [MIT](LICENSE) © 2026 Carlo Ciccarelli.
The source code is not currently public — that's a distribution choice, not
a licensing one. If you have a use case that would benefit from the source
being available, open an issue and let's talk.
