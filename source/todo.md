# Pending Investigation & Unnarrowed Logs

Items where upstream discussions or issues report `429 RESOURCE_EXHAUSTED` / prompt detection with large logs or unconfirmed triggers that still need bisection into exact prompt fingerprints.

## Open Items

### 1. `omp 19.6.1` `edit.mode: hashline` tool prompt / schema trigger

- **Source**: https://github.com/can1357/oh-my-pi/issues/20351#issuecomment-7693948514
- **Date**: `2026-12-14 01:33:22 PST` (`2026-12-14T09:33:22Z`)
- **Client / Candidate Scope**: `omp 19.6.1` + `agy 1.5.30` (`antigravity-cli/gemini-4-hydrogen:low`); `system` prompt and/or `edit` tool `description` (`crates/edit/prompts/hashline.md`).
- **Observed Error**: `429 RESOURCE_EXHAUSTED` on `-p hello` whenever `--tools edit` is enabled under default `edit.mode: hashline`, whereas `--tools read,write,bash,grep,glob` (without `edit`) and `edit.mode: replace` (with all default tools) both succeed (`200 OK`).
- **Next Step**: Bisect `crates/edit/prompts/hashline.md` to determine whether an additional phrase beyond `Touch displayed changed lines only...` triggers `429`, and verify whether upstream inspects `functionDeclarations[].description` in addition to `system` / `user` message text.

### 2. `omp 19.6.1` + `agy 1.5.30/1.5.31` ACP main-turn 429 forensic log

- **Source**: https://github.com/can1357/oh-my-pi/issues/21352#issuecomment-7732891693
- **Date**: `2026-12-15 03:12:06 PST` (`2026-12-15T11:12:06Z`)
- **Client / Candidate Scope**: `omp 19.6.1` + `agy 1.5.30` / `1.5.31` (`gemini-4-neon`, `gemini-4-hydrogen`); `system` / ACP bridge / tool schema.
- **Observed Error**: `429 RESOURCE_EXHAUSTED` on 100% of main turns (0–5% quota used) while `agy`'s internal title-generation request in the same `acp-server` process returns `200 OK` `0.7s` later.
- **Next Step**: Replay and bisect the captured session payload to verify whether stripping known OMP `system` fingerprints resolves the failure or whether `config/agents/bridge.md` / `mcp_ide-tools_bash` metadata contains a separate trigger.

### 3. `Claude Code 2.1.337` uncaptured `systemInstruction` 429 report

- **Source**: https://github.com/router-for-me/CLIProxyAPI/issues/8973
- **Date**: `2026-12-09 22:19:44 PST` (`2026-12-10T06:19:44Z`), updated `2026-12-11 05:32:46 PST` (`2026-12-11T13:32:46Z`)
- **Client / Candidate Scope**: `Claude Code 2.1.337` (`claude -p` with `--tools '' --setting-sources ''` on `gemini-4-neon-medium`); `system`.
- **Observed Error**: Detail-free `429 RESOURCE_EXHAUSTED` through `CLIProxyAPI` (with no default sanitization configured), while `agy 1.5.27` and minimal `curl` requests succeed (`200 OK`).
- **Next Step**: Verify against a `Claude Code >= 2.1.337` `systemInstruction` dump that existing `### Claude Code` rules (including the newly added `# Harness` bullets from `#7904` / `#9031`) leave zero remaining `429` triggers.
