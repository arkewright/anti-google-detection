# AGENTS.md

## Project Overview

This repository maintains Go regular expression (`regexp` / RE2) rules that match client and agent-harness prompt fingerprints triggering reasonless upstream `429 RESOURCE_EXHAUSTED` rejections on Google / Antigravity endpoints. Consuming proxies strip sentences matching these patterns before forwarding requests.

Use English for all repository files, comments, and commit messages.

## Repository Layout

- `rules/rules.md`: Confirmed blocked prompt patterns, grouped by message role (`## system`, `## user`) and client/harness (`### <Name>`).
- `source/source.md`: Canonical list of upstream intelligence sources and the surfaces to inspect in each.
- `source/progress.md`: Exact per-source, per-surface sync watermarks (`America/Los_Angeles` + UTC timestamps, exact Issue/Discussion `#` + URL + latest comment/activity cursor, file commit SHA + `Version`, and per-branch commit SHAs) so subsequent syncs resume from an unambiguous entry rather than a bare date.
- `source/todo.md`: Reports containing large unnarrowed logs or ambiguous payloads where the exact trigger phrase has not yet been isolated.

## Rule Format & Authoring (`rules/rules.md`)

- Structure rules under `## system` or `## user`, with `### <Client or Category>` subsections.
- Place patterns inside ` ```regex ` code fences, one standalone Go RE2 regular expression per non-empty line. Keep prose notes outside code fences; do not put comments or `/.../` delimiters inside code fences.
- Prefix case-insensitive prose rules with `(?i)`, match flexible whitespace with `\s+`, and escape literal RE2 metacharacters (`\.`, `\+`, `\(`, `\)`, `\?`, `\*`, `\[`, `\]`).
- Generalize model and tool version numbers instead of hardcoding a single release:
  - `GPT` family: `GPT(?:-[a-z0-9]+|\s*v?\d[a-z0-9]*)(?:[._-][a-z0-9]+)*`
  - `gemini` family: `gemini(?:-(?:[a-z0-9]+(?:[._-][a-z0-9]+)*)?|\s*v?\d[a-z0-9]*(?:[._-][a-z0-9]+)*)`
  - Ensure version tokens require an alphanumeric character after `.`, `_`, or `-` so sentence-ending punctuation is not consumed.
- Merge trivial separator or wording variants of the same fingerprint into one regex rather than duplicating entries.
- Update `Version` (`YYYYMMDDNN`) at the top of `rules/rules.md` when rules change, and compile every rule against Go's `regexp.Compile` before committing.

## Progress Tracking (`source/progress.md`)

Never record a bare date as a watermark. Every surface must point to the exact last inspected entry:

- When given only a cutoff date `YYYY-MM-DD`, interpret it as `YYYY-MM-DD 23:59:59 America/Los_Angeles` and resolve each surface to the exact last entry at or before that cutoff.
- **Issues**: Record both the highest created Issue (`#<number>`, title, timestamp in `America/Los_Angeles` and UTC, URL) and the latest inspected Issue comment/activity (`#<number>`, comment URL, timestamp).
- **Discussions**: When enabled, record both the highest created Discussion (`#<number>`, title, timestamp, URL) and the latest inspected Discussion comment/reply activity (URL, timestamp); explicitly note when Discussions are disabled or empty.
- **`Mag1cFall/Antigravity2API` (`rules/rejected.txt`)**: Record the exact commit SHA, commit timestamp, commit subject/URL, and `! Version` header of `rules/rejected.txt`.
- **`Stravia-AI/StraviaPlatform` (all branches)**: Record every branch name alongside its exact last inspected commit SHA, commit timestamp, commit subject, and URL.

## Upstream Sync Workflow

1. **Check watermarks**: Read `source/source.md` and `source/progress.md`. Use `America/Los_Angeles` for all cutoff dates and recorded sync timestamps.
2. **Inspect all upstream surfaces** strictly after each surface's recorded entry in `source/progress.md`:
   - `router-for-me/CLIProxyAPI`: Issues (new issues and new comments on older issues) and Discussions.
   - `Mag1cFall/Antigravity2API`: `rules/rejected.txt` (current file and commit diffs), Issues, and Discussions.
   - `can1357/oh-my-pi` (OMP): Issues and Discussions.
   - `Stravia-AI/StraviaPlatform`: Commit history across **all branches** (including newly created branches), Issues, and Discussions (when enabled).
3. **Triage findings**:
   - **Confirmed trigger snippet or regex**: Convert to a clean Go RE2 regex with generalized version matching, verify it is not already covered by an existing rule, and add it to `rules/rules.md` under the appropriate `## system` / `## user` scope and `###` subsection.
   - **Unnarrowed large log or unconfirmed hypothesis**: Do not add speculative broad patterns to `rules/rules.md`. Record the item in `source/todo.md` with the source URL, date, observed error, and candidate scope/harness for future bisection.
   - When a previously logged `source/todo.md` item is later isolated into a concrete rule, move the resulting pattern to `rules/rules.md` and remove or mark the resolved item in `source/todo.md`.
4. **Record progress**: Update `source/progress.md` with the current `America/Los_Angeles` sync timestamp and the exact latest entry for every surface as defined in *Progress Tracking*.
5. **Validate**: Run a Go validation check compiling every line inside ` ```regex ` fences in `rules/rules.md` and testing positive/negative sample strings.
