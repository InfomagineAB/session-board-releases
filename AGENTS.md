# Session Board releases (overview)

Reference book for this repo. Facts come from the repo itself (README.md, git history, GitHub releases). Anything not stated there is marked "unknown, check".

## What it is
- Public distribution repo for **Session Board**: installers and update packages only. The README states: "This repository holds only the installer and update packages. The source code is private." GitHub description: "Installer and update packages for Session Board (builds only; no source code)".
- Session Board is a small Windows widget that lists every Claude desktop session and its status (**needs you**, **working**, **done**). It lives in the taskbar or floats as a small pill, alerts when a session asks something, and opens that session with one click.
- This repo contains no code, no CI and no scripts. Its only tracked file is `README.md` (the user-facing install and privacy text) plus this file.
- Relation to the source repo: the README says the source is private but does not name it. Source repo: unknown, check.

## Who uses it
- End users on Windows who run Claude's desktop app (it must be running with its window open; minimised is fine). The README is written for them.
- The app itself, which reads this repo's releases to find updates.
- Publisher shown in the installer's file details: Infomagine AB.

## Where it is published
- Repo: https://github.com/InfomagineAB/session-board-releases (public, GitHub).
- Releases: https://github.com/InfomagineAB/session-board-releases/releases (latest link used in the README: `../../releases/latest`). Hosting is GitHub Releases only; no other site or domain is stated (unknown, check).
- How releases are consumed:
  - Install: user downloads the Setup exe from Releases. No admin rights, per-user install.
  - Update: the app "connects only to this repository". It checks at start and every 4 hours, shows what's new with an **Update now** button, and the tray menu can turn on **Install updates automatically** (only when no session needs the user or is working).

## Contents and layout
- `README.md`: install, updates, what the app reads/writes/never does, uninstall.
- `AGENTS.md`: this file.
- Release assets (not in git, attached to each GitHub release), as seen on v0.5.1-beta:
  - `SessionBoard-beta-Setup.exe` (installer, about 84 MB)
  - `SessionBoard-beta-Portable.zip`
  - `SessionBoard-<version>-beta-full.nupkg` (full update package) and `SessionBoard-<version>-beta-delta.nupkg` (delta update package)
  - `releases.beta.json` (update feed listing the packages; format and who reads it: unknown, check)
- Release notes are a short bullet list of user-visible changes in the release body.

## Releases so far
- 5 releases, all marked Pre-release, tags `v0.4.0-beta`, `v0.4.1-beta`, `v0.4.2-beta` (2026-11-01) and `v0.5.0-beta`, `v0.5.1-beta` (2026-11-15). Titles are "Session Board <version>-beta".

## How a release is made
- Not documented in this repo. Builds come from the private source repo and are uploaded here as GitHub releases (tag `v<version>-beta`, assets as above). The exact build and upload procedure, and the packaging tool: unknown, check.
- Git history is README-only (commits: "Add README", "README: installer file name", "README: what 0.5.0 never does (no hooks, no copies), publisher").

## How it is tested / verified
- No CI: there is no `.github` directory and no workflows. Nothing runs on PRs.
- Testing of the app happens in the private source repo (unknown, check).
- Manual check for a release: the Setup exe is not code-signed yet, so Windows shows "Windows protected your PC" on first run (More info, then Run anyway); updates after that install without the warning.

## Key links
- This repo: https://github.com/InfomagineAB/session-board-releases
- Releases: https://github.com/InfomagineAB/session-board-releases/releases
- Source repo (private): unknown, check
- Jira / hub job, admin, docs: unknown, check

## Gotchas and rules
- Docs-only repo: never commit binaries to git; installers go on GitHub Releases as assets.
- The README tells users to download `SessionBoard-stable-Setup.exe`, but the current releases are all pre-releases whose installer is `SessionBoard-beta-Setup.exe` and whose feed is `releases.beta.json`. Until a stable release exists, the README file name and `releases/latest` link may not match what is published. Check before editing either.
- Keep the README's privacy claims true (the app reads Claude's window via accessibility, Claude's notifications, and Claude Code session files, read-only; writes only `%APPDATA%\SessionBoard` and `%USERPROFILE%\SessionBoard-logs`; sends nothing anywhere; no hooks, no commands run). They are a promise to users and must match the app version.
- Never put secrets, signing keys or tokens in this public repo.
- Keep this file current with every PR that changes the README, release layout or install flow.
