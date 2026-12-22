# Changelog

All notable changes to this project are documented here. The format is based
on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This repo has no
`version` field on purpose — every commit to `main` is the current version.

## [Unreleased]

### Added
- The agentic workflow, modeled on Kun Chen's (ex-Meta L8, ~40 PRs/day) and
  rebuilt on native Claude Code so it runs on Windows:
  - `/core:ship`: the pipeline from "done" to a verified PR. It states the
    intent, rebases, then runs a fresh-context review where auto-fix findings
    are applied (3 rounds max) and ask-user findings are asked at once. It
    collects test and end-to-end evidence in `tmp/ship/`, updates docs and
    changelog, pushes and watches CI (3 repair attempts), then reports a risk
    level that says how much to read. It opens a PR unless `AGENTS.md` has a
    line that is exactly `Ship: main` (this repo does; the project template
    explains the opt-in without containing it), never merges, and runs only
    when asked.
  - `code-reviewer` rewritten as an adversarial reviewer:
    - judges the change against its intent;
    - traces concrete inputs through new logic;
    - rejects tests with no independent oracle;
    - groups each defect class once;
    - flags code the intent does not need;
    - returns `auto-fix`/`ask-user` findings and a low/medium/high risk.
  - `/core:firstmate`: splits directions into tasks and runs up to 3
    background crewmates (`claude --bg -w <slug> --permission-mode auto`,
    worktrees in `.claude/worktrees/`), each shipping its own PR; watches them
    through `claude agents --json --all` (giving up after 4 hours) and reports
    task → PR → risk.
  - `/core:overnight`: capped gnhf loops (`--max-iterations`, `--max-tokens`,
    `--stop-when`, `--worktree`, `GNHF_TELEMETRY=0`) in their own terminal tab,
    with `--permission-mode auto` configured for `claude` instead of gnhf's
    default of skipping permissions; `review` triages the run's commits.
  - `/core:learn`: turns corrections into AGENTS.md rules (5 per run, each
    with evidence) and moves conditional sections into project skills.
  - `/core:plan` shows the plan as a private interactive page (decision
    cards, comments read back with ArtifactComments). `PLAN.md` stays the
    source of truth, with a local HTML fallback.
  - Always-on engineering defaults in `00-precedence.md`:
    - judge designs on quality, not imagined human effort (scope still minimal);
    - reproduce bugs end to end first;
    - prefer a CLI over an MCP server;
    - offer `/core:ship` instead of a diff review.

    Existing machines report drift until re-synced.
  - The AGENTS.md template gains the end-to-end bug rule, a `/core:ship` line
    and a "Maintaining this file" section. `.claude/worktrees/` is
    gitignored here and in the template.
  - The machine sync installs gnhf and reports user-level skills from outside
    the kit as `INFO`, never removing them.
  - `tests/test_skills.py`:
    - frontmatter structure;
    - a 5200-char budget for all skill and agent descriptions;
    - the safety contracts of ship, firstmate, overnight, learn and plan.

    Plus 3 new mutants.
- `/core:grill-me` (+ `tests/test_grill_me.py`): the interview skill, now in
  the kit, with an optional English + Uzbek mode. Each question and
  recommended answer is translated by Gemini (`gemini-3.5-flash`, overridable
  with `GEMINI_MODEL`) through the stdlib-only `scripts/translate.py`. Code
  spans, fenced blocks and URLs are cut out before the request and restored
  afterwards (they never reach the model; a response that drops or invents
  one is retried, then rejected), and `scripts/prompt-uz.md` keeps technical
  terms, names and acronyms in English, forces Latin-script Uzbek with `oʻ`/`gʻ`,
  and treats the text as data, not instructions. 429/5xx/network errors are
  retried with backoff; any failure falls back to English. Google already
  routes `gemini-3.5-flash` to `gemini-3.6-flash`.
- `/core:init-dev-kit` asks once whether to enable it (`translate.py --setup
  yes|no`) and records the answer in `.env` inside the Claude config dir
  (`GRILL_ME_UZ`, plus an empty `GEMINI_API_KEY=`). It never overwrites an
  existing key, and the user pastes the key into the file instead of typing
  it into the chat. Overlaps a standalone `~/.claude/skills/grill-me`; delete
  that copy to avoid two skills answering "grill me".
- `plugins/core/scripts/sync-machine.sh` (+ `tests/test_sync_machine.sh`):
  one idempotent sync that brings a machine up to the kit — adds missing
  marketplaces; installs, enables and updates `core`, Ponytail and
  `pyright-lsp` at user scope; installs/updates pyright and UI/UX Pro Max;
  refreshes ECC rules (dropping stale ones); pins model routing; repairs the
  status line. `--check` prints a drift report (`OK`/`DRIFT`/`REMOVE`/`INFO`)
  and changes nothing. The retired `ecc@ecc` plugin and project-scope copies
  of kit plugins are reported with the exact uninstall command, never removed.
  `install.sh` is now a thin wrapper around it.
- `/core:init-dev-kit` syncs the machine first: fetches the kit, runs the
  sync from the fresh marketplace clone (not the possibly older loaded skill
  dir), shows the drift report, applies after confirmation, and asks about
  each `REMOVE` line. If the fetched `init-dev-kit` is newer than the loaded
  one, it follows the fetched instructions. **One-time bootstrap** for
  machines on an older kit: `claude plugin marketplace update dev-kit`, then
  `sh ~/.claude/plugins/marketplaces/dev-kit/plugins/core/scripts/sync-machine.sh`
  (or run init, restart, run init again).
- `install.sh` installs `pyright` and the official `pyright-lsp` plugin:
  live type errors after each edit and symbol-accurate go-to-definition /
  find-references for Python, with no skill/agent listing cost.
- Status line shows the effort level right after the model, bare and
  colored per level (`🧠 Model: Opus 5.5 • xhigh`; `low` cyan, `medium`
  green, `high` yellow, `xhigh` magenta, `max` red), from the `effort.level`
  Claude Code passes on stdin — the live session value, so a mid-session
  `/effort` change shows up; omitted when the model has no effort parameter. Lives in the kit's `statusline.py` (a hand edit to
  `~/.claude/statusline.py` is overwritten by the next session's re-sync).
- Model routing: Opus 5.5 for everything except coding, which runs on
  Sonnet 5.5. New `plugins/core/scripts/model-routing.sh` (+
  `tests/test_model_routing.sh`), run by `install.sh`, merges `model:
  opusplan`, `advisorModel`, the `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU}_MODEL`
  pins and `CLAUDE_CODE_SUBAGENT_MODEL` into `~/.claude/settings.json`,
  keeping every other key. The generated `00-precedence.md` now states the
  model policy, so re-running `ecc-rules.sh` no longer erases it.
- ECC companion (`ecc@ecc`, github.com/affaan-m/ECC): `install.sh` adds the
  marketplace and installs the plugin at user scope with
  `hook_profile=standard` (68 agents, 286 skills, `/ecc:*` commands, lifecycle
  hooks). New `plugins/core/scripts/ecc-rules.sh` (+ `tests/test_ecc_rules.sh`)
  copies ECC's always-loaded rule packs (`common`, `python`, `dart`; skips
  `hooks.md`/`agents.md`, which describe ECC's manual install and contradict
  bypass mode and the kit's no-unrequested-subagents rule) to
  `~/.claude/rules/ecc/` and generates `00-precedence.md` so Ponytail's ladder
  wins over ECC coding-style on breadth. Measured cost: ~16k extra
  system-prompt tokens per session. Never enable `ecc@ecc` at project scope.
- Status line `🔮 WLF` segment: weekly Fable-model usage % with reset countdown.
  Claude Code does not pass the per-model window on stdin, so the script
  fetches `/api/oauth/usage` with the local OAuth token (2-minute cache in
  `~/.claude/statusline-cache/fable.json`, stale cache on network failure,
  `—` without a token). Tests sandbox it via `CLAUDE_CONFIG_DIR`.
- `/core:docs-sync` skill + "docs are code" convention (kit `AGENTS.md`,
  shipped `AGENTS.md` template, `senior-engineer` skill, and a new docs
  freshness sweep step in `/core:init-dev-kit`): stale docs are bugs — update
  or delete them in the same commit as the behavior change; finished plans get
  archived out of `docs/plans/`. `tests/test_docs.py` mechanically fails the
  suite when a root doc references a repo path that no longer exists.
- Test hardening round two: shellcheck runs in the suite when installed
  (always in CI), CI matrix now covers Ubuntu **and** macOS, `claude plugin
  validate` runs headlessly in CI, a golden contract test renders the
  documented example statusline payload into an exact expected line, and the
  mutation audit is automated as `tests/mutants.sh` (mutant catalog, all
  killed; CI re-runs it weekly).
- Status line polish: `refreshInterval: 60` keeps reset countdowns live while
  idle; `setup.sh` now upgrades a statusLine it recognizes as its own (kit
  updates reach wired machines) while still never touching a custom one.
- Status line: `plugins/core/statusline/statusline.py` (model + context % +
  5-hour/weekly rate-limit usage with reset countdowns) and `setup.sh`, which
  installs it at user scope (`~/.claude`). Wired into `install.sh` and the
  SessionStart scaffold hook, so both install and any session fully set up the
  status bar; existing `statusLine` settings are never overwritten, and the
  script re-syncs automatically after kit updates.
- Tests-as-spec convention (kit `AGENTS.md`, the shipped `AGENTS.md` template,
  and the `senior-engineer` skill): assertions pin desired behavior, the code
  adapts to the tests — never the reverse; intentional behavior changes update
  the test first; bugs are fixed with a failing test for the correct behavior,
  never by weakening or skipping a test.
- Test suite (`tests/`, run with `sh tests/run.sh`) + GitHub Actions CI: the
  scaffold hook is exercised in throwaway git repos (create-if-missing,
  never-overwrite, stack gating, plugin-repo skip — automating the old manual
  check), statusline setup in a sandboxed `$HOME` (idempotency, respects an
  existing statusLine, never clobbers unparseable settings), unit/E2E tests
  for the statusline renderer and `extract_links.py`, plus JSON-validity,
  shell-syntax, and personalization guards. No dependencies beyond
  git/sh/python3 (jq recommended). Assertions pin exact user-visible
  contracts (template content, ANSI palette,
  stack-gating absence, domain-count semantics) — hardened via a mutation
  audit in which every surviving mutant became a stronger assertion.
- `/core:init-dev-kit` skill — onboards an existing repo: pulls the latest kit,
  scaffolds every missing standard file, runs a full **root triage** that
  classifies every loose file (docs, scratch/reports, secrets, tooling
  artifacts) and proposes the right action per category, then formats
  (web via prettier, Python via ruff/black). Safe by design: one consolidated
  plan, confirm before any move/delete/untrack/reformat, never touches source or
  tool-mandated config, and untracks committed secrets with `git rm --cached`
  rather than deleting them.
- gitignore template now ignores local tooling artifacts (`ruvector.db`,
  `agentdb.*`, `*.rvf`, `*.rvf.lock`) and `*.bak`.
- `announcement`, `report-verify`, `nlp`, and `evals` skills (`report-verify`
  bundles `scripts/extract_links.py`).
- `AGENTS.md` template and scaffold entry — shared tool-agnostic context, with
  `CLAUDE.md` reduced to a thin layer that imports it (`@AGENTS.md`). The kit's
  own repo was migrated to this pattern too.
- `/core:plan` now persists the plan and checklist to `docs/plans/PLAN.md` and
  `docs/plans/TASKS.md` so planning survives `/clear` and new sessions.
- "Project structure" convention in the `AGENTS.md` template (and the kit's own
  `AGENTS.md`): only `README`/`AGENTS`/`CLAUDE`/`CHANGELOG` + configs stay at the
  root; docs → `docs/`, plans → `docs/plans/`, screenshots → `screenshots/`,
  datasets → `datasets/`, scripts → `scripts/`, scratch → `tmp/` (gitignored).
- `SessionStart` hook (`plugins/core/hooks/scaffold.sh`) that force-creates the
  standard project files in any git repo — create-if-missing, idempotent, and
  gated to a git work tree.
- Scaffold/`new-project` templates: `README.md`, `.editorconfig`,
  `.gitattributes`, `.env.example`, plus stack-gated `.nvmrc` (Node) and
  `.python-version` (Python).
- Root `.gitattributes` pinning `*.sh` to LF so hook scripts stay runnable on
  Windows/autocrlf checkouts.

### Changed
- Model routing: Opus 5.6 for everything, coding included; before, Opus 5.5 with
  Sonnet 5.5 for coding. The `sonnet` alias now means Opus 5.6, so projects
  that still say `opusplan` follow without an edit.
- Lean by default: the kit no longer installs the `ecc@ecc` plugin. Its 387
  skills and 68 agent descriptions cost ~45k tokens in every session, and the
  overflow past the 1% skill-listing budget hid the descriptions of the kit's
  own background skills (`fastapi`, `flutter`, `senior-engineer`, …); a
  4-month transcript scan found zero ECC skill/command uses. ECC's rules stay.
  **Migration:** `claude plugin uninstall ecc@ecc --scope user`, then
  `sh plugins/core/scripts/ecc-rules.sh`. Measured always-on plugin cost on
  the author's machine: ~63k → ~4.6k tokens (also disabling the unused ruflo
  family there, which the kit never installed).
- `ecc-rules.sh` keeps only `security.md` + `git-workflow.md` from ECC's
  `common/` (loaded every session; 78 always-loaded lines with the
  precedence rule, down from ~490). Dropped: `coding-style`, `testing`,
  `code-review`, `development-workflow`, `patterns`, `performance` — they
  restated model defaults or contradicted the kit (Haiku workers, mandatory
  subagent review/planning, 80% coverage + E2E everywhere, many small files).
  The path-scoped `python`/`dart` packs are still copied whole. Each pack dir
  is now replaced on every run, so rules from an older run stop loading.
- `00-precedence.md` maps the ECC agents/skills the kept rules mention
  (`security-reviewer`, `python-reviewer`, "See skill: …") to
  `core:code-reviewer`, `/core:plan` and the core standards.
- Effort pinned to `high` by `model-routing.sh` (top-level `effortLevel` and
  any per-model `modelSettings` value, which would otherwise win) — was
  Claude Code's `xhigh` default.
- `/core:plan` and the `researcher` agent run on `model: opus` (was the `best`
  alias); `code-reviewer` is pinned to `opus` (was `inherit`, which dropped it
  to Sonnet while coding). README model routing rewritten for the 5.5 models.
- Status line shows plain colored percentages (`CTX: 14% (200k)` — percentage plus window size) instead of
  10-cell gauges — shorter line, same traffic-light colors and countdowns.
- Personalized marketplace/plugin metadata and install references
  (`risqaliyevds` / `Murod`).
- Marketplace description and README command table now list the new skills.

### Removed
- ECC's hooks went with its plugin, including the "Fact-Forcing Gate" that
  cost a round-trip on the first Bash call and first edit of every file.

### Fixed
- `ecc-rules.sh` no longer aborts on a rule pack with no `.md` files.
- `/core:init-dev-kit` never actually installed the latest kit: it only ran
  `claude plugin marketplace update`, which refreshes the catalog but leaves
  the old plugin version installed. It now also runs `claude plugin update
  core@dev-kit`, and re-applies `model-routing.sh` so onboarding brings the
  machine's model/effort settings up to the kit too.
- Status line kept disappearing because the shipped project `settings.json`
  template enabled `core@dev-kit` per project: with the user-scope install
  present, each project got its own copy pinned at whatever version was
  current when first opened, and that stale copy's SessionStart hook
  overwrote `~/.claude/statusline.py` with the old broken renderer. The
  template now only declares the marketplace; the plugin is installed once at
  user scope by `install.sh`. One plugin, one scope.
- Dogfooding: the kit's own `.gitignore` now ignores `agentdb.*`/`*.rvf`
  tooling artifacts like the template it ships (they had appeared in the root).
- Status line missing on some machines (Windows) — two root causes, both
  self-healing now. (1) `python3`/`python` on Windows resolve to the Microsoft
  Store stub (no stdout, exit 49), so the wired command silently rendered
  nothing; `setup.sh` now probes `python3`, `python`, `py -3`, then `uv python
  find` by actually running them, wires the first that works as an absolute
  forward-slash path, and verifies the final command renders before writing
  it. The script path is absolute too: `~` is only expanded by Git Bash, and
  Claude Code may run the status line through PowerShell/cmd.exe on Windows,
  where python then fails to open `~/.claude/statusline.py`. (2) The renderer crashed with `UnicodeEncodeError` whenever stdout was a
  pipe under a non-UTF-8 code page (cp1251/cp1252) — it now forces UTF-8
  stdout. Any statusLine whose command runs `statusline.py` (legacy
  `python3 ~/...`, hand-edited absolute paths) is recognized as ours and
  repaired each session; when no interpreter works, nothing is wired (a
  broken statusLine also hides the footer hints) and one diagnostic line is
  printed into the session. `setup.sh --check` is a read-only health report
  (exit 1 when broken). `tests/run.sh` uses the same interpreter probe so the
  suite runs on Windows too.
- Doc-vs-code audit fallout (all four caught by the new docs-are-code sweep):
  `setup.sh` treated a present-but-command-less custom statusLine (static or
  string-shaped) as absent and overwrote it every session — now any present
  statusLine that is not ours is untouched, pinned by tests; `docs-sync` was
  documented "manual only" but missed `disable-model-invocation: true`; the
  kit `AGENTS.md` skills inventory listed 13 of 15 shipped skills (now
  inventory-checked by `tests/test_docs.py`); CI claimed shellcheck on both
  runners while macOS images don't ship it — the macOS leg now installs it
  via brew so shellcheck truly always runs in CI.
- README scaffold list was stale: it omitted `AGENTS.md`, which the hook has
  scaffolded since the AGENTS.md standard landed (caught by the new docs
  conventions; the component table also gained the missing scaffold-hook and
  docs-sync rows).
- `scaffold.sh` now skips plugin/marketplace repos (those with
  `.claude-plugin/marketplace.json` or `.claude-plugin/plugin.json`), so the
  kit no longer scaffolds app-project files into itself.
- Dogfooding: the kit's own repo now has the `.editorconfig` it ships as a
  required file (previously missing).
