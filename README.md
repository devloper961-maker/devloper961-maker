# Nikhi

Solo founder building mobile-first products for India. I fix upstream bugs in agent tooling, credential handling, and CLI reliability — usually the failure that only shows up in the retry path, the second session, or on the platform nobody tested.

Live product: [lucknowrent.space](https://lucknowrent.space) — owner-direct rental listings in Lucknow, no broker.

## What I'm building

- **lucknow.rent** — static HTML/JS + Firebase + MapLibre, AEO-ready listing pages, owner-direct only. Live, 29 pages, no broker inventory.
- **[antigravity-mcp-doctor](https://github.com/devloper961-maker/antigravity-mcp-doctor)** — zero-dependency CLI to find, validate, live-probe and convert MCP configs for Google Antigravity. On npm; listed in [awesome-antigravity-tools](https://github.com/wllzhang/awesome-antigravity-tools/pull/7).
- **[MCP Consent Ledger](https://github.com/devloper961-maker/MCP-Consent-Ledger)** — Hermes plugin for per-tool MCP permissions (allow / ask / deny) with a hash-chained audit log. The model can tighten consent, never grant it.

## Shipped upstream

Ten merged pull requests — seven in [laya](https://github.com/NandhaKishorM/laya), one in [omi](https://github.com/BasedHardware/omi), one in [plunger](https://github.com/metamug/plunger), one catalog entry. Verified against upstream git history on 16 Dec 2026.

| PR | Project | Fix |
|---|---|---|
| [#788](https://github.com/NandhaKishorM/laya/pull/788) | laya | Name advisories in warning and pin image boundary |
| [#694](https://github.com/NandhaKishorM/laya/pull/694) | laya | Split CVE audit into shipped blocking and extras advisory |
| [#517](https://github.com/NandhaKishorM/laya/pull/517) | laya | Metamorphic label-renaming invariance for choice eval |
| [#183](https://github.com/NandhaKishorM/laya/pull/183) | laya | Name question when its definition cannot be answered |
| [#180](https://github.com/NandhaKishorM/laya/pull/180) | laya | Keep two router checkpoints by default |
| [#179](https://github.com/NandhaKishorM/laya/pull/179) | laya | Treat dotted token as identifier, not prose word |
| [#178](https://github.com/NandhaKishorM/laya/pull/178) | laya | Route plain-ASCII Romance languages to multilingual checkpoint |
| [#13095](https://github.com/BasedHardware/omi/pull/13095) | omi | Allow qualitative goals without metric options |
| [#53](https://github.com/metamug/plunger/pull/53) | plunger | Mask overridden secret instead of stored secret |
| [#7](https://github.com/wllzhang/awesome-antigravity-tools/pull/7) | awesome-antigravity-tools | Catalog entry for antigravity-mcp-doctor |

Also in [freefall](https://github.com/walidboulanouar/freefall): the credential scrubber no longer leaks a token after a non-Bearer auth scheme — `Authorization: ApiKey <token>` had the scheme word redacted and the token left in plain text. Accepted as [`8921e06d`](https://github.com/walidboulanouar/freefall/commit/8921e06d6e568c18507f24c5beaf840bd7038c04) with co-author credit.

## In review

- **[graphify #6191](https://github.com/Graphify-Labs/graphify/pull/6191)** (162k★) — on Windows the rebuild memory cap (`GRAPHIFY_REBUILD_MEMORY_LIMIT_MB`) and lowered priority silently did nothing, because `resource.setrlimit` and `os.nice` don't exist there. The rebuild process now gets a Win32 Job Object (ctypes only): process-memory cap, below-normal priority, kill-on-close for pool workers. Verified with subprocess-isolated regression tests on Windows.
- **[Agent-Reach #1122](https://github.com/Panniantong/Agent-Reach/pull/1122)** (122k★) — `agent-reach update` sent anonymous GitHub API requests, so shared egress IPs hit the 60/hour rate limit even with a token configured or `gh` logged in. Release checks now reuse the env/stored GitHub token (unredirected header) and fall back to the logged-in `gh` CLI on 401/403/429.
- **[hermes-agent #170379](https://github.com/NousResearch/hermes-agent/pull/170379)** — two Skills Hub endpoints ran their worker on a bare `asyncio.to_thread`, so a named profile read the boot profile's cache: stale data, inline re-download, 45–60s dashboard timeout. `config_scoped_to_thread` keeps the scope. Verified by a project reviewer at `fc28b9b`.
- **[hermes-webui #9598](https://github.com/nesquena/hermes-webui/pull/9598)** — New Chat replaced the session without saving the outgoing composer, and the new chat's first keystroke cancelled the shared debounce, losing the draft. Includes the follow-on review rounds: a restored steer draft must be durable *and* still at the revision it owns before the departing save may skip it.
- **[anthropic-sdk-python #2134](https://github.com/anthropics/anthropic-sdk-python/pull/2134)** — `_parse_timezone()` took the last two characters of a UTC offset as minutes without range-checking them, so `+05:75` was accepted and silently became `+06:15`: a malformed timestamp turned into a valid-looking one with a different offset.
- **[ag-ui #2812](https://github.com/ag-ui-protocol/ag-ui/pull/2812)** — the Python LangGraph adapter dropped `forwardedProps.config`, so per-run configuration never reached the graph.

Longer tail, idle but still open: hermes-agent [#171537](https://github.com/NousResearch/hermes-agent/pull/171537), [#170874](https://github.com/NousResearch/hermes-agent/pull/170874), [#160423](https://github.com/NousResearch/hermes-agent/pull/160423), [#136576](https://github.com/NousResearch/hermes-agent/pull/136576); claude-agent-sdk-python [#1607](https://github.com/anthropics/claude-agent-sdk-python/pull/1607); openfuse [#16](https://github.com/CopilotKit/openfuse/pull/16); claude-code-action [#2126](https://github.com/anthropics/claude-code-action/pull/2126), [#2127](https://github.com/anthropics/claude-code-action/pull/2127); superfile [#1650](https://github.com/yorukot/superfile/pull/1650).

## How I work

- Read the issue thread and the current code before editing. If the report names a symptom, find the class of bug behind it.
- Write the regression test first and watch it fail on the old code. A test that passes before the fix proves nothing.
- Run the repository's own suite, and report the runs that don't finish instead of quoting only the green ones.
- Never claim a fix works because it compiles. Exercise it, then describe what the run actually returned.

## Stack

Python, TypeScript / Next.js, Firebase, MapLibre, FastAPI, React Native / Expo. Windows + git-bash, no CUDA, free-tier everything.

## Contact

[devloper961@gmail.com](mailto:devloper961@gmail.com) — [github.com/devloper961-maker](https://github.com/devloper961-maker)
