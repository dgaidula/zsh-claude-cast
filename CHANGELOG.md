# Changelog

## Unreleased

- **Loading is about 14× faster** (304 ms → 22 ms for the shipped table on an
  M-series MacBook Pro under memory pressure). Building each launcher’s
  display line ran one `$(…)` subshell per token, and its body one more, so
  a shell start forked a few hundred times; that was most of a 450 ms
  interactive zsh start. The quoting helpers now return in the globals
  `__cc_quoted` and `__cc_display`, and the body is built with `print -v`. The
  generated functions and `which`/`list` lines are byte-identical to 0.8.0
  (all 32 compared). Tests unchanged: 198 and 28 pty, all passing.

## 0.8.0 — 2026-10-18

- **Launchers hold a `caffeinate -i` assertion on macOS.** Long runs were
  dying to idle sleep. Every generated launcher — `cl<role>`, `clp<role>`, `cl`
  and `clr` — now ends in one helper, `_claude_cast_exec`, which starts
  `caffeinate -i -w $$` in the background, runs claude in the foreground and
  kills caffeinate after it (passing claude’s exit status through) when
  `$OSTYPE` is darwin and an external `caffeinate` is on `PATH`, and plain
  `command claude …` everywhere else (Linux, a Mac
  without it). The check happens at launch, not at load. `CLAUDE_CAST_CAFFEINATE=0`
  turns it off. caffeinate is deliberately not a wrapper: its
  command line carries no claude arguments, so `pgrep -f` on prompt text
  cannot match it. The launch guard still runs first, `which`/`list`/`argv`
  output is unchanged, and the claude command line is byte-for-byte what it
  was. `-i` stops idle sleep only; lid-close and battery sleep are not covered.
- **Tests:** 22 new cases (196 in all) with a stub `caffeinate` beside the stub
  `claude`; Darwin versus Linux is chosen by setting `OSTYPE` in the snippet.

## 0.7.2 — 2026-10-13

- **`doctor` and the launch guard under a non-default preset:** the shipped
  agent files are generated from `max20` only, so under `pro` or `max5` a
  file matching `max20`’s row for a role that preset casts differently is now
  reported as projected and skipped, not as drift. `doctor` names the preset
  it compared against (`preset=<p> projected=<n>` in `--brief`). A file
  matching neither table is still drift.

## 0.7.1 — 2026-10-13

- **`fix` row at `medium`** in every preset (from `high`): the maintainer’s
  fix-pass battery found Opus 5.5 `medium` as clean as `high` on a fix list at
  11–30 % less cost. On probation; override with `CLAUDE_CAST[fix]=…|high`.

## 0.7.0 — 2026-10-13

- **The `fable` row is now `rigor`** (launcher `clfable` → `clrigor`), in every
  preset. The row never ran the Fable model — it runs Opus with the Fable-mode
  skill appended — so its name said a model it does not run. A user override
  `CLAUDE_CAST[fable]=…` now defines a custom row called `fable`; rename it to
  `CLAUDE_CAST[rigor]` to keep overriding the shipped row.
- **Two specialist build roles: `uibuild` and `dgbuild`**, right after
  `build` in every preset, with default agent mappings `uibuilder`→`uibuild`
  and `dgbuilder`→`dgbuild`. Their `extra` launches as the matching custom
  agent (`--agent <name>`) plus one appended skill file — see README
  “Specialist build rows” for why it is one file.
- **Opus 5.5 recast** projected into all three presets (2026-09-23).
- **Tests are recast-proof.** `test/run.zsh` and `test/pty.zsh` derive every
  expected model, effort, extra, role list and count from the shipped tables
  instead of hardcoding them; a row change or a new role needs no test edit.
  One doctor assertion is now anchored to its `agents:` prefix, so an agent
  named `uibuilder` no longer matches a check for `builder.md`.
- **Every shipped launcher is exercised end to end**: a loop runs each
  max20 `cl<role>` and checks its argv against the row, so a row with a
  multi-word `extra` (the new `--agent` rows) is covered without a test edit.
- **Adding an agent-mapped role makes `doctor` report DRIFT** (the agent file
  is `missing`) until that definition is installed on the machine — install
  the agent files before, or in the same pass as, the plugin update.

## 0.6.0 - 2026-09-21

- **Two new roles: `gate` and `fanout`.** `gate` — a build-side adversarial
  phase gate (Opus 4.8 at `xhigh` on `max20`/`max5`, `high` on `pro`), added
  right after `build`/`fix`. `fanout` — mechanical volume work over
  independent items (Haiku, no effort), added right after `chore`. Both
  generate `cl<role>`/`clp<role>` like any other role.
- **Seven default agent mappings.** `CLAUDE_CAST_AGENTS` now ships
  `builder`→`build`, `fixer`→`fix`, `gate`→`gate`, `chore`→`chore`,
  `fanout`→`fanout`, `verifier`→`verify`, and `analyst`→`review`.
- **A default agent mapping whose role isn’t in the active preset is skipped
  silently** — e.g. `analyst`→`review` under `pro`, which has no `review`
  row: it is neither `unknown-role` nor drift, so `doctor` stays clean and the
  launch guard stays quiet. A mapping *you* set to a role the active preset
  doesn’t have is still reported as `unknown-role`.
- **Presets rebalanced for fix-pass reliability.** In the author’s use,
  Sonnet 5 — even at `high` — introduced regressions when fixing verified
  findings and looped on larger builds, while staying reliable for chores and
  documented pipelines. So `fix` is Opus 4.8 on every preset, and `max5` now
  builds on Opus 4.8 (at `high`); on `pro`, where Opus quota is scarce,
  `build` stays on Sonnet 5 — keep those builds small and fully specified, and
  never hand it the fix pass.
- **Interactive launch-guard coverage (`test/pty.zsh`).** The `ask` guard’s
  `launch anyway? [y/N]` prompt only appears when stdin and stderr are both
  terminals — a branch the piped suite can’t reach — so a new file drives it
  under a real pseudo-terminal (zsh’s built-in `zsh/zpty`, no `expect`):
  `y`/`Y`/`yes` launch and return the stub’s own exit status; `n`/empty/`x`
  return 1 and never launch; EOF (Ctrl-D) never launches; Ctrl-C never
  launches and the calling shell survives; stdin-a-terminal-but-stderr-a-file
  refuses with 3 without prompting; and the no-mismatch and `warn` paths never
  prompt. `run.zsh` runs it last and folds its tally into the totals; it
  prints a visible `SKIP` (counting zero) where `zsh/zpty` can’t load.

## 0.5.0 - 2026-09-21

- **New `fix` role.** A well-scoped fix pass over already-verified findings
  (agent `fixer`), added to all three shipped presets right after `build`;
  generates `clfix`/`clpfix` like any other role.
- **`claude-cast argv <role>`.** Prints a role’s resolved launch arguments,
  one token per line, with no `claude` word — `--model <id>`, then `--effort
  <level>` when non-empty, then each `extra` token with a leading `~`
  expanded. Shares the launchers’ own resolution path, so the two can’t
  disagree. Unknown role → stderr message, return 1.
- **Agent-definition awareness.** A new `CLAUDE_CAST_AGENTS` associative
  array (agent-definition name → role, default filled from the shipped map,
  overridable like `CLAUDE_CAST`) and `CLAUDE_CAST_AGENTS_DIR` (default
  `$HOME/.claude/agents`). The plugin can check each agent file’s
  `model:`/`effort:` frontmatter against its role’s table entry — pure zsh
  file reads, no subprocess, forgiving of real YAML (CRLF, a leading BOM,
  fence/trailing whitespace, quoted values, a `# comment`). An empty map set
  before sourcing disables the check entirely; an agent mapped to the empty
  string (`CLAUDE_CAST_AGENTS[builder]=''`) opts that one agent out. A plain
  array or scalar set before sourcing is re-typeset to an association rather
  than aborting the load. `claude-cast export` now carries a top-level
  `"agents"` map.
- **`claude-cast doctor [--fetch] [--brief]`.** Runs `lint`, the
  agent-definition check, and (when `chezmoi` is on `PATH`) a source-behind
  count; exit 0 clean, 1 on drift. A condition it can’t evaluate — lag with no
  upstream tracking branch, an unreadable agent file — is a `WARN` that still
  exits 0. `--brief` is one line. The bounded `--fetch` reaps its whole
  process tree (no orphaned `git-remote-https`) and no longer leaks
  job-control chatter.
- **Launch-time agent check.** Every launcher runs the agent check (existing
  files only, mismatch only) before `command claude`, governed by
  `CLAUDE_CAST_LAUNCH_CHECK` (case-insensitive; an unknown value warns): `warn`
  (default — print, continue, so an upgrade never blocks a launch), `ask`
  (prompt on a TTY, refuse with code 3 when there’s no TTY to confirm), or
  `off`. No mismatch means zero output and no behaviour change.

## 0.4.0 - 2026-09-03

- **`extra` flags are now a first-class part of the casting source.** A
  `casting.json` row can carry an `extra` field (a flags string); the
  generator renders it as the third `|`-separated field of a row (e.g.
  `claude-opus-4-8[1m]|high|--append-system-prompt-file
  ~/.claude/skills/fable-mode/SKILL.md`), in a fourth README column, and
  appended to the CLAUDE.md casting list. A leading `~` in any extra-flag
  word now expands to `$HOME` at launch time, in
  `_claude_cast_define_launcher` — the row string is data, so `~` doesn’t
  expand on its own; `claude-cast which` prints the expanded form.
- **Two new roles: `fable` and `taste`.** `fable` — Fable-mode rigor on a
  non-Fable model, via the fable-mode skill appended at launch. `taste` —
  design, writing, and aesthetic direction, the one role the 2026-09-01/02
  battery found no Opus-plus-skill crossover for.
- **`max20` rebalanced.** `driver` and `build` now run Opus 4.8 (Fable
  draws from a 50% weekly bucket on Max 20x, not unlimited quota); `fable`
  and `orchestrate` run Opus 4.8 with the fable-mode skill appended rather
  than the Fable model itself; `verify` and `taste` still run Fable 5.1,
  where the battery found it wins outright. `max5` and `pro` keep their
  prior shape, plus the two new rows.
- Role order in the generated tables (and this repo’s docs) is now
  `driver`, `fable`, `build`, `chore`, `verify`, `taste`, `orchestrate`,
  `review`, `sonnet` — `claude-cast list`/`export` still sort roles
  alphabetically (unchanged; not worth the added complexity of tracking a
  fixed order alongside arbitrary user-added roles).

## 0.3.0 - 2026-09-02

- **Defaults are now generated from the author’s casting source, not hand-copied.** The `max20`/`max5`/`pro` tables in this file’s plugin source and in the README now live between `casting:begin`/`casting:end` markers, rendered from `claude-ops/casting.json` by `claude-ops/routines/project-casting.mjs --write` and stamped with the source commit and date; `--check` re-renders every block and fails on drift, and runs in the author’s release routine before a version is tagged. Behaviour unchanged — same three tables, same launchers.

## 0.2.0 - 2026-09-02

- **Plan presets.** `CLAUDE_CAST_PRESET` (set before sourcing, default
  `max20`) picks one of three shipped default tables: `max20` (today’s
  table, Claude Max 20x), `max5` (Claude Max 5x — Fable rationed, Opus
  fronts `driver`/`orchestrate`), `pro` (Claude Pro — Sonnet-led, no `review`
  row). A user row set before sourcing (or via `CLAUDE_CAST_FILE`) still
  overrides a matching preset row, same merge rule as before. An unknown
  preset falls back to `max20` with a stderr message.
- `claude-cast list` now opens with a header line naming the active preset
  and any roles the table overrode from it, e.g.
  `preset: pro (overridden: chore)`.
- New `claude-cast presets` subcommand: prints all three shipped preset
  tables, one after another.
- `claude-cast export`’s JSON now carries a top-level `"preset"` field.
- **Empty-effort semantics.** A spec with an empty effort field
  (`model|` or `model||extra`) now means: pass no `--effort` flag at all —
  required for Haiku, which errors on `--effort`. `claude-cast which` and
  `list` reflect this; `lint` no longer misflags an empty effort as
  “unknown effort” and still warns only when a Haiku row carries a
  non-empty one. `claude-cast set <role> <model> <effort> [flags...]` now
  accepts `-` (or `""`) for `<effort>` to mean empty.

## 0.1.0 - 2026-09-02

Initial release.

- `CLAUDE_CAST` associative array (role -> `model|effort|extra flags`),
  merged against a shipped default table (`driver`, `build`, `chore`,
  `verify`, `orchestrate`, `review`, `sonnet`) — a row set before sourcing,
  or via `CLAUDE_CAST_FILE`, always wins over the matching default.
- Generated launchers per role: `cl<role>` and a headless `clp<role>`
  (adds `-p --output-format json --setting-sources ""`, overridable via the
  `CLAUDE_CAST_HEADLESS_FLAGS` array), plus fixed `cl` (bare `claude`) and
  `clr` (`claude --continue`). Configurable prefix via `CLAUDE_CAST_PREFIX`.
- Collision-safe generation: skips any name already resolving to a command,
  alias, function, or builtin, with one summary line at load; override with
  `CLAUDE_CAST_FORCE=1`.
- `claude-cast` command: `list` (default), `which`, `set`, `unset`,
  `export` (JSON, stable key order), `lint` (alias-model / Haiku+effort /
  unknown-effort warnings, exit 1 on any), `reload`, `help`, `version`.
- Lazy `compdef _claude <launcher>` wiring, retried on first `claude-cast`
  call so load order relative to `compinit` doesn’t matter.
- Four install paths documented: oh-my-zsh, plain `source`, zinit, antidote.
- `test/run.zsh`: dependency-free black-box suite (stub `claude` on `PATH`,
  hermetic `zsh -f` subprocesses per assertion); `export`‘s JSON validated
  with `node -e`. CI on ubuntu-latest and macos-latest via GitHub Actions.
