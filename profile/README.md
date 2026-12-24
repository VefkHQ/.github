<img src="https://raw.githubusercontent.com/VefkHQ/.github/main/profile/head.gif" alt="VEFK HQ · The software arm of VEFK · Open source, small on purpose" width="100%">

<samp><b>VEFK HQ</b>&nbsp;&nbsp;|&nbsp;&nbsp;The software arm of <a href="https://www.vefkmedia.com">VEFK</a></samp>

We build the tools that run VEFK's studio and media work, and we open-source the ones that can help other people: small, documented, and safe to run on your own machine.

<samp>studio&nbsp;&nbsp;&nbsp;<a href="https://www.vefkmedia.com/studio">VEFK Studio</a>, brand identity, websites and marketing</samp><br>
<samp>media&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.vefkmedia.com">VEFK Media</a>, narrative podcasts and YouTube</samp><br>
<samp>hq&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Software, open source and pro bono code. You are here.</samp>

<a href="https://www.npmjs.com/org/vefkhq"><img src="https://raw.githubusercontent.com/VefkHQ/.github/main/profile/b-npm.png" alt="npm" height="28"></a>&nbsp;
<a href="https://www.linkedin.com/company/vefkhq"><img src="https://raw.githubusercontent.com/VefkHQ/.github/main/profile/b-linkedin.png" alt="LinkedIn" height="28"></a>&nbsp;
<a href="https://www.vefkmedia.com"><img src="https://raw.githubusercontent.com/VefkHQ/.github/main/profile/b-vefk.png" alt="vefkmedia.com" height="28"></a>

## vefkit

**[vefkit](https://github.com/VefkHQ/vefkit)** archives your AI sessions into git and blocks any secret before a single file is copied. Session logs are exactly where API keys get pasted; vefkit is the copy-and-commit step with a seatbelt.

```bash
npm install -g @vefkhq/vefkit
npx @vefkhq/vefkit scan ~/.claude/projects   # or try it without installing
```

| Command | What it does |
|---|---|
| `vefkit archive` | Copies sessions and notes into a git repo, with a secret scan first. Turns Claude Code, Codex, Antigravity, OpenCode and Muse Code sessions into Markdown pages |
| `vefkit scan` | Checks any folder for API keys and tokens. No config, no git repo needed. Text, JSON or SARIF |
| `vefkit lint` | Checks `CLAUDE.md`, `AGENTS.md`, skills and `.mcp.json` for broken references, hard-coded keys and hidden instructions |
| `vefkit doctor` | Checks your setup and shows where your agents keep sessions |

Zero runtime dependencies, Node 20+, MIT. Sources are read-only, findings are redacted, and vefkit itself makes no network calls. The scan matches known patterns and can miss a secret, so keep your archive private.

**On `main`, not released yet:** a GitHub Action that runs `scan` or `lint` on pull requests, and `vefkit scan -` for standard input.

[![npm](https://img.shields.io/npm/v/%40vefkhq%2Fvefkit?label=npm)](https://www.npmjs.com/package/@vefkhq/vefkit) [![CI](https://github.com/VefkHQ/vefkit/actions/workflows/ci.yml/badge.svg)](https://github.com/VefkHQ/vefkit/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](https://github.com/VefkHQ/vefkit/blob/main/LICENSE)

[v0.2.0 release](https://github.com/VefkHQ/vefkit/releases/tag/v0.2.0) · [README](https://github.com/VefkHQ/vefkit#readme) · [Changelog](https://github.com/VefkHQ/vefkit/blob/main/CHANGELOG.md) · [Roadmap](https://github.com/orgs/VefkHQ/projects/2)

## resilkit

**[resilkit](https://github.com/VefkHQ/resilkit)** tells small companies whether the EU Cyber Resilience Act applies to their product, and what they have to do by when. Answer a few questions, in English or Turkish, and leave with:

- a first answer, with the reason and the article of the law
- a to-do list, sorted by the date each duty applies from
- drafts you can use: a disclosure policy, a `security.txt` file, reports to the authorities and a message to your users

Everything runs in the browser tab: no account, no cookies, no server, zero dependencies, MIT. Download the repository and open `index.html`. It is a guide, not legal advice.

[README](https://github.com/VefkHQ/resilkit#readme) · [Contribute](https://github.com/VefkHQ/resilkit/blob/main/CONTRIBUTING.md) · [Report a wrong legal text](https://github.com/VefkHQ/resilkit/issues/new?template=legal-text.yml)

## Also here

- **[visual-prompter](https://github.com/VefkHQ/visual-prompter)**: prompt templates and a generator for Nano Banana, Higgsfield, Grok Imagine and GPT Image 2.5.
- **Pro bono.** We build software with non-profits and community projects that have no engineering budget. Running one and need a hand? Write to [collaboration@vefkmedia.com](mailto:collaboration@vefkmedia.com).

## Contribute

vefkit is built in the open, and first-time contributors are welcome.

1. Pick a [`good first issue`](https://github.com/VefkHQ/vefkit/labels/good%20first%20issue). Each one names the files to touch. Want something bigger? See [`help wanted`](https://github.com/VefkHQ/vefkit/labels/help%20wanted).
2. Comment on the issue and mention the maintainer (@bycorekci). It gets assigned to you, so two people never do the same work.
3. Open a pull request. The [contributor guide](https://github.com/VefkHQ/vefkit/blob/main/CONTRIBUTING.md) covers the setup and the rest.

Merged work is credited in the changelog and the release notes. Found a security problem? Please use [private reporting](https://github.com/VefkHQ/vefkit/security/policy), not a public issue.

## Recent activity

<!-- recent-activity:start -->
- **Dec 24** · [resilkit](https://github.com/VefkHQ/resilkit) is public: a one-page EU Cyber Resilience Act check for small companies, in English and Turkish. Built by @mehmetalikaner and @ozgurdayanir.
- **Dec 24** · `vefkit scan -` reads standard input ([#214](https://github.com/VefkHQ/vefkit/pull/214), thanks @viftode4), and agent login files are never archived ([#215](https://github.com/VefkHQ/vefkit/pull/215), thanks @ozgurdayanir).
- **Dec 23** · [vefkit v0.2.0](https://github.com/VefkHQ/vefkit/releases/tag/v0.2.0) is out: `scan`, `lint`, `doctor` and Markdown session pages. Thank you @AmmarJamil23, @mehmetalikaner, @mydd7, @okanerturan, @OussamaBouali88, @ozgurdayanir and @viftode4.
- **Dec 23** · Codex sessions ([#209](https://github.com/VefkHQ/vefkit/pull/209)), a baseline so old repos fail only on new findings ([#210](https://github.com/VefkHQ/vefkit/pull/210)) and a look inside base64 values ([#211](https://github.com/VefkHQ/vefkit/pull/211)). Thanks @mehmetalikaner!
- **Dec 22** · A pre-commit hook blocks secrets in staged files ([#202](https://github.com/VefkHQ/vefkit/pull/202)). Thanks @viftode4!
- **Dec 22** · Antigravity, OpenCode and Muse Code sessions become Markdown ([#176](https://github.com/VefkHQ/vefkit/pull/176)), with one index page for the whole archive ([#175](https://github.com/VefkHQ/vefkit/pull/175)). Thanks @okanerturan!
- **Dec 21** · Symlinks are never followed, on the source or the archive side ([#173](https://github.com/VefkHQ/vefkit/pull/173)). Thanks @OussamaBouali88!
- **Dec 19** · [vefkit v0.1.0](https://github.com/VefkHQ/vefkit/releases/tag/v0.1.0): first public release, with 11 pull requests from 6 outside contributors on day one.
<!-- recent-activity:end -->

<img src="https://raw.githubusercontent.com/VefkHQ/.github/main/profile/foot.gif" alt="" width="100%">
