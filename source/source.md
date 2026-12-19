# Upstream Intelligence Sources

All sync cutoffs and progress watermarks use the `America/Los_Angeles` timezone and are tracked in `source/progress.md` (initial baseline: `2026-12-05`, `America/Los_Angeles`).

## Sources

### 1. `router-for-me/CLIProxyAPI`

- **Repository**: https://github.com/router-for-me/CLIProxyAPI
- **Surfaces to inspect**:
  - Issues (open and closed, updated since last sync)
  - Discussions (updated since last sync)
- **Focus**: Reports of reasonless `429 RESOURCE_EXHAUSTED`, prompt-triggered rejections, or newly discovered blocked system/user prompt phrases on Google / Antigravity / Gemini endpoints.

### 2. `Mag1cFall/Antigravity2API`

- **Repository**: https://github.com/Mag1cFall/Antigravity2API
- **Surfaces to inspect**:
  - `rules/rejected.txt` (file contents and commit diffs since last sync)
  - Issues (open and closed, updated since last sync)
  - Discussions (updated since last sync)
- **Focus**: Newly added rejected sentences/regexes in `rules/rejected.txt` and community reports of blocked prompt fingerprints.

### 3. `can1357/oh-my-pi` (OMP)

- **Repository**: https://github.com/can1357/oh-my-pi
- **Surfaces to inspect**:
  - Issues (open and closed, updated since last sync)
  - Discussions (updated since last sync)
- **Focus**: Reports of Google / Antigravity `429` prompt detection triggered by OMP system prompts, tool device URLs (`xd://`), or harness instructions, plus prompt changes working around upstream detection.

### 4. `Stravia-AI/StraviaPlatform`

- **Repository**: https://github.com/Stravia-AI/StraviaPlatform
- **Surfaces to inspect**:
  - Commit history across **all branches** since last sync
  - Issues (open and closed, updated since last sync)
  - Discussions (if enabled, updated since last sync)
- **Focus**: Sanitization logic, prompt-rewriting/stripping commits, and reported upstream detection triggers across any branch.
