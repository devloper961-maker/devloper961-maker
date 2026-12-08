# Nikhi

Solo founder building mobile-first products for India; upstream OSS fixes in agent tooling, security audits, and CLI reliability.

Live product: [lucknowrent.space](https://lucknowrent.space) - owner-direct rental listings in Lucknow, no broker.

## What I'm building

- **lucknow.rent** - static HTML/JS + Firebase + MapLibre, AEO-ready listing pages, owner-direct only. Live.
- **[antigravity-mcp-doctor](https://github.com/devloper961-maker/antigravity-mcp-doctor)** - zero-dependency CLI to find, validate, live-probe and convert MCP configs for Google Antigravity. Listed in [awesome-antigravity-tools](https://github.com/wllzhang/awesome-antigravity-tools/pull/7).
- **[MCP Consent Ledger](https://github.com/devloper961-maker/MCP-Consent-Ledger)** - Hermes plugin for per-tool MCP permissions (allow / ask / deny) with a hash-chained audit log.
- **Open source** - merged fixes in laya, omi, and plunger.

## Merged contributions

Nine merged code PRs, checked against the GitHub API on 8 Dec 2026.

| PR | Project | Fix |
|---|---|---|
| [#788](https://github.com/NandhaKishorM/laya/pull/788) | NandhaKishorM/laya | Name advisories in warning and pin image boundary |
| [#694](https://github.com/NandhaKishorM/laya/pull/694) | NandhaKishorM/laya | Split CVE audit into shipped blocking and extras advisory |
| [#517](https://github.com/NandhaKishorM/laya/pull/517) | NandhaKishorM/laya | Metamorphic label-renaming invariance for choice eval |
| [#183](https://github.com/NandhaKishorM/laya/pull/183) | NandhaKishorM/laya | Name question when its definition cannot be answered |
| [#180](https://github.com/NandhaKishorM/laya/pull/180) | NandhaKishorM/laya | Keep two router checkpoints by default |
| [#179](https://github.com/NandhaKishorM/laya/pull/179) | NandhaKishorM/laya | Treat dotted token as identifier, not prose word |
| [#178](https://github.com/NandhaKishorM/laya/pull/178) | NandhaKishorM/laya | Route plain-ASCII Romance languages to multilingual checkpoint |
| [#13095](https://github.com/BasedHardware/omi/pull/13095) | BasedHardware/omi | Allow qualitative goals without metric options |
| [#53](https://github.com/metamug/plunger/pull/53) | metamug/plunger | Mask overridden secret instead of stored secret |

## Open for review

- [Hermes Agent #165518](https://github.com/NousResearch/hermes-agent/pull/165518) - add MCP Consent Ledger to the plugin catalog
- [hermes-webui #9598](https://github.com/nesquena/hermes-webui/pull/9598) - save the composer draft before New Chat replaces it
- [Hermes Agent #160423](https://github.com/NousResearch/hermes-agent/pull/160423) - Windows inline relaunch wrapper identity
- [Hermes Agent #136576](https://github.com/NousResearch/hermes-agent/pull/136576) - strip malformed glued reasoning openers
- [Hermes Agent #120132](https://github.com/NousResearch/hermes-agent/pull/120132) - reject path-traversal ids in the pending store
- [ag-ui #2812](https://github.com/ag-ui-protocol/ag-ui/pull/2812) - forwarded config in Python LangGraph adapter
- [claude-code-action #2127](https://github.com/anthropics/claude-code-action/pull/2127) - hidden alt text and nested titles
- [claude-code-action #2126](https://github.com/anthropics/claude-code-action/pull/2126) - commas inside tool rules
- [openfuse #16](https://github.com/CopilotKit/openfuse/pull/16) - price_above monitor condition
- [superfile #1650](https://github.com/yorukot/superfile/pull/1650) - clear Kitty graphics before overlays

## How I work

- Read the issue thread and the current code before editing.
- Add a regression test that fails on the old code, then fix the bug class, not just the example.
- Run the repository's own test suite and report honestly when a run does not finish.
- Rebase, confirm `mergeable`, then open the PR.

## Stack

Python, TypeScript / Next.js, Firebase, MapLibre, FastAPI, React Native / Expo.

## Contact

[devloper961@gmail.com](mailto:devloper961@gmail.com) - [github.com/devloper961-maker](https://github.com/devloper961-maker)
