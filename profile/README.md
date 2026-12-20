# VEFK HQ

**The software arm of [VEFK](https://www.vefkmedia.com).** We build the tools that run VEFK's media, label and podcast work, and we open-source the ones that can help other people: small, documented, and safe to run on your own machine.

## The VEFK family

| | |
|---|---|
| **VEFK Studio** | Design, marketing and product work for brands. [vefkmedia.com/studio](https://www.vefkmedia.com/studio) |
| **VEFK Media** | Narrative podcasts and YouTube, made in Istanbul. [vefkmedia.com](https://www.vefkmedia.com) |
| **VEFK Records** | Music production and a label. Coming soon. |
| **VEFK HQ** | Software: automations, open-source tools and pro bono code. You are here. |

Follow along on [LinkedIn](https://www.linkedin.com/company/vefkhq) · packages on [npm](https://www.npmjs.com/org/vefkhq) · mirror on [GitLab](https://gitlab.com/vefkhq)

## vefkit

**[vefkit](https://github.com/VefkHQ/vefkit)** is our first open-source project: one CLI for the chores around AI-assisted work.

Its first command, `vefkit archive`, copies your AI session exports, agent outputs and project notes into a git repo, and **scans them for secrets before a single file is copied**. Session logs are exactly where API keys get pasted; vefkit is the copy-and-commit step with a seatbelt.

- Zero runtime dependencies, Node 20+, MIT
- Sources are read-only: nothing in your folders is modified or deleted
- A finding blocks the whole run and tells you the file, the line and the kind of secret, with the value redacted
- New on `main` for v0.2.0: `vefkit scan` checks any folder for secrets, `vefkit doctor` checks your setup, and `.gz` files are scanned inside
- Next: `vefkit lint` for `CLAUDE.md`, `AGENTS.md`, skills and `.mcp.json`

```bash
npm install -g @vefkhq/vefkit
vefkit init && vefkit archive --dry-run
```

[![npm](https://img.shields.io/npm/v/%40vefkhq%2Fvefkit?label=npm)](https://www.npmjs.com/package/@vefkhq/vefkit) [![CI](https://github.com/VefkHQ/vefkit/actions/workflows/ci.yml/badge.svg)](https://github.com/VefkHQ/vefkit/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](https://github.com/VefkHQ/vefkit/blob/main/LICENSE)

[v0.1.0 release](https://github.com/VefkHQ/vefkit/releases/tag/v0.1.0) · [npm](https://www.npmjs.com/package/@vefkhq/vefkit) · [Read the README](https://github.com/VefkHQ/vefkit#readme) · [Public roadmap](https://github.com/orgs/VefkHQ/projects/2) · [Changelog](https://github.com/VefkHQ/vefkit/blob/main/CHANGELOG.md)

## Contribute

vefkit is built in the open, and first-time contributors are welcome.

1. Pick a [`good first issue`](https://github.com/VefkHQ/vefkit/labels/good%20first%20issue). Each one is sized for an evening and names the files to touch and the test to copy. Want something bigger? See [`help wanted`](https://github.com/VefkHQ/vefkit/labels/help%20wanted).
2. Comment on the issue and mention the maintainer. It gets assigned to you, so two people never do the same work.
3. Open a pull request. Setup is three commands (`npm install`, `npm test`, `npm run build`), and the [contributor guide](https://github.com/VefkHQ/vefkit/blob/main/CONTRIBUTING.md) covers the rest.

Every merged contributor is credited in the README and the release notes. Found a security problem? Please use [private reporting](https://github.com/VefkHQ/vefkit/security/policy), not a public issue.

## How we work

- **Small on purpose.** No runtime dependencies unless there is no other way; every dependency is something you would have to audit.
- **Safe by default.** Read-only sources, secrets blocked before they are written, GitHub Actions pinned to commit SHAs, secret scanning with push protection, and CodeQL on vefkit.
- **In the open.** The [roadmap board](https://github.com/orgs/VefkHQ/projects/2) is the real plan, with priorities, sizes and dates.

## Also here

- **[visual-prompter](https://github.com/VefkHQ/visual-prompter)**: prompt templates and a generator for image and video models.
- **Pro bono.** We build software with non-profits and community projects that have no engineering budget. Running one and need a hand? Write to collaboration@vefkmedia.com.

## Recent activity

<!-- recent-activity:start -->
- **Dec 20** · Night shift on [vefkit](https://github.com/VefkHQ/vefkit): `vefkit scan` ([#125](https://github.com/VefkHQ/vefkit/pull/125)), `vefkit doctor` ([#153](https://github.com/VefkHQ/vefkit/pull/153)), a config JSON Schema ([#150](https://github.com/VefkHQ/vefkit/pull/150)) and a demo GIF in the README ([#138](https://github.com/VefkHQ/vefkit/pull/138)).
- **Dec 20** · Security: protected files can no longer be archived by any config ([#113](https://github.com/VefkHQ/vefkit/pull/113), [#147](https://github.com/VefkHQ/vefkit/pull/147), [#149](https://github.com/VefkHQ/vefkit/pull/149)), gzip files are scanned inside ([#137](https://github.com/VefkHQ/vefkit/pull/137)), and secret rules stay fast on huge lines ([#135](https://github.com/VefkHQ/vefkit/pull/135)). Thanks @OussamaBouali88 and @viftode4!
- **Dec 20** · Releases will be published from GitHub Actions with npm provenance ([#148](https://github.com/VefkHQ/vefkit/pull/148)).
- **Dec 19** · [vefkit v0.1.0](https://github.com/VefkHQ/vefkit/releases/tag/v0.1.0) is out and on npm as [`@vefkhq/vefkit`](https://www.npmjs.com/package/@vefkhq/vefkit): `npm install -g @vefkhq/vefkit`. Six contributors are credited in the release notes.
- **Dec 19** · Day one in public: 11 pull requests from 6 outside contributors merged into [vefkit](https://github.com/VefkHQ/vefkit). Thank you @mydd7, @sapeya-dev, @Divyanshgupta2580, @2k5shubham, @Moaz-Khur and @OussamaBouali88.
- **Dec 19** · Security hardening: [#96](https://github.com/VefkHQ/vefkit/pull/96) pins every GitHub Action to a commit SHA and [#94](https://github.com/VefkHQ/vefkit/pull/94) adds private reporting and supported versions to SECURITY.md. Thanks @Moaz-Khur, first contributions!
- **Dec 19** · [vefkit #90](https://github.com/VefkHQ/vefkit/pull/90) merged: archived files are written as `0644`, never executable. Thanks @OussamaBouali88, first contribution!
- **Dec 19** · [vefkit #76](https://github.com/VefkHQ/vefkit/pull/76) merged: UTF-16 and BOM-prefixed files are decoded before the secret scan. Thanks @mydd7!
- **Dec 19** · [vefkit #75](https://github.com/VefkHQ/vefkit/pull/75) and [#63](https://github.com/VefkHQ/vefkit/pull/63) merged: Telegram bot tokens and Twilio API key SIDs are detected. Thanks @sapeya-dev!
- **Dec 19** · [vefkit #66](https://github.com/VefkHQ/vefkit/pull/66) merged: skipped files are summarised by reason. Thanks @mydd7, first contribution!
- **Dec 19** · [vefkit #46](https://github.com/VefkHQ/vefkit/pull/46) merged: `vefkit-allow-next-line` marker for the secret scan. Thanks @Divyanshgupta2580, first contribution!
- **Dec 19** · [vefkit #45](https://github.com/VefkHQ/vefkit/pull/45) merged: link to the public roadmap. Thanks @2k5shubham, first contribution!
- **Dec 19** · [vefkit](https://github.com/VefkHQ/vefkit) is public: a zero-dependency CLI that archives AI-session folders into git, with a secret scan before every commit.
<!-- recent-activity:end -->

Want to help? Pick a `good first issue` on the [roadmap board](https://github.com/orgs/VefkHQ/projects/2).

---

Part of the VEFK family: [Studio](https://www.vefkmedia.com/studio) · [Media](https://www.vefkmedia.com) · Records (soon) · HQ

