# Migration guide

Eighteen migrations live here (docs are bilingual elsewhere; this file and the
English README are the authority when translations drift):

- **[-9. claude-starter v3-final → v4.0](#-9-claude-starter-v3-final--v40)** — the evidence release: v4.0 replaces `/task` v3 — a one-page task card replaces spec/plan/brief/lessons and the planning crew; only `scripts/evidence.sh` can mark a slice done, from trusted lanes that ran on the current content; the Stop gate runs no lane; one checker per slice; Codex at the card, high-stakes slices and the close; nine files retired by sync. (v4.0.1) A lane of 30 minutes or more runs in slice 1 and at close, while later slices prove a `narrow:` step; syncs from a linked worktree keep the v3 runtime ignores the main checkout still needs, and they find its pre-commit hook.
- **[-8. claude-starter v3.14.5 → v3-final](#-8-claude-starter-v3145--v3-final)** — the last v3 release (`v3-final` = `776624a`): in-flight deferral from the Stop payload, research template + /setup Verify, pair ledger rulings, sharper checker prompts, checker audits, `/number-check`, pair-codex transport, completion and profile fixes.
- **[-7. claude-starter v3.14 → v3.14.5](#-7-claude-starter-v314--v3145)** — the
  single-rm-tier patch: the `Bash(rm -rf:*)` ask rule leaves
  `settings.json` — declarative ask rules prompt in every mode (bypass
  included) and no hook exemption reaches them, so v3.14.1's scratchpad
  exemption never showed; `bash-guard.sh` is now the only `rm` tier,
  and (v3.14.3) `~/`, `$HOME/` and `..` path starts join its ask tier,
  mirrored as three declarative ask rules so bypass sessions still prompt;
  (v3.14.4) the ask tier ignores heredoc bodies and the project's own tree;
  (v3.14.5) `/tmp/<name>` passes, `/tmp` and `/tmp/*` still ask.
- **[-6. claude-starter v3.13 → v3.14](#-6-claude-starter-v313--v314)** — the
  liveness release: stdout marker on every stop-gate block (defeats the
  CLI's missing-hook heuristic that silently dropped red blocks),
  in-flight executor deferral (`WAITING`), the green-boundary
  continuation prompt + explicit `PAUSED` state, and mechanical human
  checkpoints (`- checkpoint: human` + ack files).
- **[-5. claude-starter v3.12 → v3.13](#-5-claude-starter-v312--v313)** — the
  judgment-split release: `mixed-judge` profile (judgment agents on the
  strong tier, execution on the cheap one), selected per task via
  `/task --profile=...` and applied by `scripts/task-profile.sh`; the
  completion check splits into its own `final-verifier` agent.
- **[-4. claude-starter v3.11 → v3.12](#-4-claude-starter-v311--v312)** — the
  legibility release: demo promises, the STATUS.md live view, the
  decision ledger.
- **[-3. claude-starter v3.10 → v3.11](#-3-claude-starter-v310--v311)** — the
  token-diet release: single-sourced always-injected surfaces, on-demand
  wrap reference split, spawn-prompt-authoritative executors, finished-task
  close-out nudge, raw-plan size floor.
- **[-2. claude-starter v3.9 → v3.10](#-2-claude-starter-v39--v310)** — the
  trust release: shared spelling-tolerant destructive-op matchers,
  `--local` spawn hygiene (tracked content only), log-always gate audit
  trail, fail-visible micro-guards, true sync/spawn attribution.
- **[-1. claude-starter v3.8 → v3.9](#-1-claude-starter-v38--v39)** — the
  handoff release: a red gate reaches the human (counted blocks → `STUCK` +
  `systemMessage`), spawn evidence (`spawnlog` + no-spawn diagnosis),
  filtered plan injection.
- **[0. claude-starter v3.7 → v3.8](#0-claude-starter-v37--v38)** — the
  runtime-only secrets release: the `.secrets/` folder convention
  (Read-denied, bash-guard ask, gitignored except placeholder) + pem/id_rsa
  gitignore asymmetry closed.
- **[1. claude-starter v3.6 → v3.7](#1-claude-starter-v36--v37)** — the
  guardrail release: `bash-guard.sh` PreToolUse tripwire, append-only +
  S2-bulk pre-commit guards, gatelog write-deny, wrong-branch gate
  integrity, `harness-report.sh` integrity cross-checks.
- **[2. claude-starter v3.5 → v3.6](#2-claude-starter-v35--v36)** — the
  audit-honesty release: zero-stop sweep (final `[done]` milestone verified
  at wrap, earlier rowless gates recorded `UNARMED`), `stop-gate.sh --sweep`
  for `/wrap`.
- **[3. claude-starter v3.4 → v3.5](#3-claude-starter-v34--v35)** — the
  scoring-loop release: version-attributed scoreboard rows, structured
  friction capture, deterministic `harness-report.sh`.
- **[4. claude-starter v3.3 → v3.4](#4-claude-starter-v33--v34)** — the
  gate-integrity release: no silent gate-off states, content-hashed
  PASS-cache, gatelog command provenance, decision-grade scoreboard.
- **[A. claude-starter v3.x → v3.3](#a-claude-starter-v3x--v33)** — the
  token-economy release: scout/brief, S/M/L sizing, risk-scaled
  verification, PASS-cache, setup sentinel.
- **[B. claude-starter v2 → v3](#b-claude-starter-v2--v3)** — add the
  long-horizon execution harness (`/task`, stop gate, agent crew) to
  projects spawned from v2.
- **[C. claude-starter v1 → v2](#c-claude-starter-v1--v2)** — projects
  spawned from this template before the mechanisms layer existed.
- **[D. multi-agent-dev-team → claude-starter](#d-from-multi-agent-dev-team-to-claude-starter)**
  — the original migration from the PM/BE/FE/QA + ECC + Discord layout.

---

## -9. claude-starter v3-final → v4.0

The evidence release: v4.0 replaces `/task` v3. Fleet data from v3 (58
plans, 971 milestones): the bugs were caught by independent checks —
verifiers, the Codex judge, the plan critic, the final panel — mostly
while the Stop gate showed green; the gate itself left a PASS for only 60%
of done milestones and never checked 243; the planning ceremony grew plans
by ~30% with no measurable catch rate. v4.0 keeps the checks and the
memory layers, and replaces the ceremony and the verify-running gate with
a one-page card, run evidence only `scripts/evidence.sh` can write, and a
checker per slice. The last v3 release is tagged `v3-final` (§-8); it is
the rollback point, and v4.0 rolls back in one revert commit (§Rollback).

**Breaking:** a task started under v3 cannot continue under v4. Finish or
abandon it before syncing — `sync-project.sh --update-stock` exits 1,
before writing anything, while `tasks/CURRENT` names a task directory with
no `card.md` and any of `spec.md`, `plan.md`, `brief.md`, `gatelog` that is
still active: no `plan.md` yet (mid-intake), a `[pending]` or
`[in_progress]` milestone in `plan.md` (whatever its age), or a commit or
uncommitted change in the directory within the last 7 days.

### What changed, and why

| v3-final | v4.0 | Reason |
|---|---|---|
| `spec.md` + `plan.md` + `brief.md` + `lessons.md`; scout, 1–3 planners, plan critic | one `card.md` (≤4 KB, injected, approved by you) + `notes.md` (never injected); lessons that pass a counterfactual test go to `knowledge/lessons/`, one per file | synthesis grew plans ~30%; L plans median 43.7 KB; 45 of 57 briefs and 36 of 57 lessons files over their caps |
| Stop gate re-ran the milestone verify at turn end (PASS cache, sweep/UNARMED, integrity and branch checks, forbidden-verify denylist) | the gate runs no lane: each `[x]` must cite passing records with a matching `DONE` row, a `Closed:` line must be fresh; otherwise one status line. It reads evidence only through `evidence.sh status --porcelain`, and its own errors never block (`GATE-ERROR`) | 40% of done milestones never met the gate; three releases fixed gate-caused stalls |
| one `- verify:` command per milestone, written by the planner | ≤3 lanes per project in `.claude/done-lanes`, trusted once by you: static checks refused, the canary must fail; the lane's line, the repo files its command and canary name, the `@` lines and `.claude/gitleaks.toml` are hashed into `.claude/done-lanes.trust`, and any change needs a new trust — except a change, inside the started slice that cites the lane, to files only its command names: `run` re-trusts that itself while the canary still fails (trust row with an 8th field `auto:<slug>:<S>`, donelog row `TRUST <S> <lane> - - auto canary <result> cmd <sha> files <f1,f2>`), and `close` lists those lanes | ~520 vacuous-verification incidents in 17 projects; extending the verify script must not stall a slice |
| the model flipped `[done]` | only `evidence.sh done S<n>` writes `[x]`: passing records for the slice's lanes made after `start` on the current content, every changed file inside those lanes' paths, a passing checker record (the slice's own result `VERIFIED` by running it), a `codex-slice` pass or your waiver when required, a current approval | "done" becomes a record, not a claim |
| risk tiers; verifier at med/high; final-verifier three-lens panel | a fresh `checker` per slice (sees the card, the diff and the raw records, never the executor's summary; re-runs lanes ≤10 min); at close a final Codex check (pair on) or the checker's final pass (pair off) | 96% of milestones were tagged med/high; 40% of the low ones had vacuous gates |
| escalation ladder (rungs 1–4, divergent worktrees, reframer) | `/debug`: two failed fixes → test their shared premise; three → stop; `evidence.sh run` asks before a fourth run of the same lane on the same slice (`ESCALATE`) | rung 3 rarely ran as designed |
| green-boundary prompt + `PAUSED`; `- checkpoint: human` + ack files | the run continues by default; `[o]` marks a slice waiting on the owner — shown, never blocking a stop | 361 `PAUSED` rows over 25 tasks; one more state file to forge |
| profiles (`opus-tier`, `fable-tier`, `mixed`, `mixed-judge`, `pair-codex`) via `task-profile.sh` | no profiles; Codex pairing is `@pair codex` in `.claude/done-lanes` (project default), raised per card with `pair:` | no model routing in the harness; the profile only mattered for pairing |
| pair-codex at spec, brief, plan loop (≤10 rounds), verify, drift, 3 lenses × 2 seats | Codex at the card, at `codex: yes` slices, and at close; six-line result; pass = completed ∧ `verdict: pass` ∧ blocker 0 ∧ major 0 ∧ the judge's own `apply_patch` write of the result in its Codex transcript (`prov=ok`); a unit Codex cannot answer is waived by you (`approve --waive`), never skipped silently; judge pane `judge-<repo id>-<slug>`, its scratch in `/tmp/pair-<repo hash>-<slug>/`, its run state in `.claude/evidence/pair/<slug>/` | accepted findings by stage: spec 40, verify 29, plan 17, brief 7, drift 2; 721 MB of judge scratch had piled up in one `pair/` |
| `gatelog`, `spawnlog`, `STATUS.md`, `.gate-cache`, `.last-verify` | `tasks/<slug>/donelog` (append-only, hook/script-written) + `.claude/evidence/` (records and logs, per machine, gitignored); existing `gatelog`/`spawnlog` files stay Edit-denied and append-only as history | one event stream; scores computed from it |
| scoreboard (11 columns) filled by the model at `/wrap`; `--csv` 13 columns | a new `scoreboard-v4.csv` (`date,slug,slices,blocks,stuck,codex_runs,interventions,duration_min,outcome,harness`) computed from the card and the donelog by `harness-report.sh --row`, `interventions` left `-`; the v3 `scoreboard.csv` stays as read-only history; `--csv` v2 (first column `csv_version`); `defects.csv` (`date,slug,slice,finder,phase,severity,n,summary,fixed_in,ref`) | interventions were recalled; defects had no writer |
| session-start injected the filtered plan, brief, lessons and spec (104–154 KB with a task) | INDEX + state + the card (cut at 4096 B) + one status line; nothing for a task idle > 7 days or a v3 task | 7 of 8 open tasks were idle and still injected |
| bash-guard knew nothing about tasks | during a task: `git add -A`/`.`, `git checkout [ref] [--] <path>`, `git checkout .`/`-f`, `git switch --discard-changes`/`-f`, `git restore`, `git stash` ask (`git commit -a` does not); any time: touching the ledger or the trust file, a Bash write to a donelog, a `pair/` mailbox, Codex's session logs or the evidence-chain scripts and settings, and `evidence.sh trust`/`approve`/`check`/`codex` ask — `trust`/`approve`/`check` and the Edit asks on the chain files also as declarative `settings.json` rules, the only asks that survive `bypassPermissions` | ~67 broken-rule incidents; `git checkout` erased uncommitted work twice |
| — | new skills `/prove`, `/debug`, `/backtest-check`, `/defect` (you invoke it); a `verify` skill template; `/number-check` adds range and outside-source cross-checks | each maps to a fleet failure class |
| sync only added or replaced | `--update-stock` also deletes stock copies of retired files and advances `tests/run.sh`/`tests/fake-herdr.sh` only where they are stock copies (bringing `tests/fixtures/` along); `chmod +x` only on the scripts it ships; the v4 `/task` core moves as one unit (`MIGRATION INCOMPLETE`, exit 2, while part of it is customized); it ships the template's last commit, never writes through a symlink, and an active v3 task stops it | nine files retired; the blanket chmod flipped project scripts; half a core is a v4 `/task` that does not hold |
| — | `NOTICE`: MIT notices for Superpowers, Compound Engineering, pstack; adapted files end with a `Source:` line | `/prove`, `/debug` and the verify template adapt their text |
| — | `.claude/gitleaks.toml`: lane and canary logs are scanned with gitleaks defaults + internal-IPv4 (QEMU `10.0.2.0/24` allowed), tailnet-hostname and two URL-credential rules (`grep -E` on the IP rule without gitleaks); the pre-commit scan is unchanged | lane logs feed records and Codex packets; the four added rules cover leak kinds the default rules let past |

### Files

- **Added (9):** `scripts/evidence.sh`, `.claude/agents/checker.md`,
  `.claude/skills/prove/SKILL.md`, `.claude/skills/debug/SKILL.md`,
  `.claude/skills/backtest-check/SKILL.md`, `.claude/skills/defect/SKILL.md`,
  `.claude/skills/setup/verify-template.md`, `.claude/gitleaks.toml`, `NOTICE`
  (plus the template-only `tests/fixtures/`).
- **Retired (9):** `.claude/agents/{scout,planner,plan-critic,verifier,reframer,final-verifier}.md`,
  `scripts/{task-profile,task-status,task-statusline}.sh`.
- **Rewritten or changed, same path:** `stop-gate.sh`, `session-start.sh`,
  `spawn-log.sh`, `bash-guard.sh`, `guard-patterns.sh`, `settings.json`,
  the task skill (`SKILL.md`, `reference.md`, `pair.md`),
  `scripts/task-pair.sh`, `agents/executor.md`, the wrap and setup skills,
  `/number-check`, `harness-report.sh` (now mode 100755, so it runs as
  `scripts/harness-report.sh` too), `check-append-only.sh` (lines added at
  the end only; committed journal entries immutable),
  `check-context-bulk.sh` (task donelogs exempt at `tasks/<slug>/` while
  every row is a log row, like v3's gatelogs/spawnlogs),
  `precommit-gitleaks.sh` (`--scan-file`), `.pre-commit-config.yaml` (the
  append-only regex adds `scoreboard-v4.csv`, `defects.csv`,
  `tasks/*/donelog` and `.claude/done-lanes.trust`; the hook is
  `always_run`), seed `INDEX.md` (schema v4), the three
  CLAUDE.md templates, the template `.gitignore`; `tests/run.sh`,
  `tests/fake-herdr.sh`.

### Migrating

1. **Finish or abandon running v3 tasks.** If `tasks/CURRENT` points at a
   v3 task directory (`spec.md`, `plan.md`, `brief.md` or `gatelog`, no
   `card.md`), finish it with a `v3-final` checkout of the template, or
   delete `CURRENT` (the directory stays as history).
   `sync-project.sh --update-stock` refuses (exit 1, nothing written)
   while such a task is active — mid-intake (no `plan.md` yet), a
   `[pending]` or `[in_progress]` milestone, or a change within 7 days; a
   plain sync only warns. An idle one does not stop the sync: it is
   reported with the `git -C <project> checkout <ref> -- <files>` that
   restores the v3 files the sync replaced or deleted, should you finish
   it on `v3-final` after all.
2. **Sync:** `./sync-project.sh --update-stock <project>` from a v4.0
   checkout (a full clone — replacement and retirement compare against the
   template's git history; without it they fall back to suggestions). It
   adds the new files; replaces stock copies; deletes the nine retired
   files where they are byte-identical to a template version (the
   deletions show in `git status` for you to commit; customized copies are
   kept and listed); `chmod +x`es only the scripts it ships; appends the
   `.claude/evidence/` block to `.gitignore` and removes the v3
   task-runtime ignore blocks (`.gate-cache`, `STATUS.md`, `.last-verify`,
   `pair/.fp-*`) where they are the template's own text and none of those
   files exists; replaces `tests/run.sh` and `tests/fake-herdr.sh` only
   where they are stock copies, never adds them, and copies the missing
   `tests/fixtures/` next to a stock `tests/run.sh`; appends the
   template's test and build caches block to `.gitignore` (only the
   patterns it lacks). It prints a suggestion for each item below that
   still needs you.

   What ships is the template's last commit (`git show HEAD:<file>`; a
   dirty template checkout is reported, its edits never ride), and a
   version on any branch of its history counts as stock. Sync never
   writes, deletes or `chmod`s through a symlink: a link it would have
   followed is left alone and listed. The **v4 `/task` core** —
   `settings.json`, `stop-gate.sh`, `session-start.sh`, `spawn-log.sh`,
   `bash-guard.sh`, `guard-patterns.sh`, `scripts/evidence.sh`,
   `scripts/task-pair.sh`, the task skill (`SKILL.md`, `reference.md`,
   `pair.md`), `agents/executor.md`, `agents/checker.md` — moves as one
   unit: while any of it is customized (or linked), `--update-stock`
   adds, replaces and retires none of it, removes no ignore block, prints
   `MIGRATION INCOMPLETE — v4 /task is not safe until: <files> are merged
   by hand (diff against the template, then re-run)` and exits 2. Merge
   each named file with the template's, then re-run; a file that keeps
   every template line in order (indentation and a trailing comma aside)
   plus your own lines counts as merged. A plain sync adds no core file
   while any present one predates the template or is customized. Files
   outside the core still sync in both cases.

   The stamp in `.claude/.starter-version`: `synced-to:
   claude-starter@<ref> on <date>` only when every core file is the
   template's after the sync (or a finished merge); otherwise
   `partial-sync: <ref> on <date> (<n> core files kept back)`, which
   names no harness — `harness-report.sh` takes the harness from the last
   `spawned-by:` or `synced-to:` line. Exit codes: 0 done; 1 usage, not a
   project, or an active v3 task (under `--update-stock`); 2 `MIGRATION
   INCOMPLETE`, or `--update-stock` from a template without git history
   (a zip or a `git archive` cannot prove a file stock — run from a
   clone). A sync stopped by an error prints what it had done by then,
   and whether the stamp was written yet.
3. **Customized `settings.json`:** replace the `SubagentStart` block with
   the template's `SubagentStart` + `SubagentStop` blocks (matchers
   `executor`, `checker` → `spawn-log.sh`); add the deny entries
   `Edit(./.claude/evidence/**)`, `Edit(./.claude/done-lanes.trust)`,
   `Edit(./.ai_context/tasks/**/donelog)`, `Edit(./.claude/gitleaks.toml)`,
   `Edit(./.ai_context/tasks/**/pair/**)`, `Edit(~/.codex/sessions/**)`;
   keep the `gatelog` and `spawnlog` denies (they protect v3 evidence);
   delete the `ack-*` deny and the `verifier` and `scout|planner|…`
   matchers; add the `permissions.ask` rules
   `Bash(bash scripts/evidence.sh trust:*)`, `…approve:*`, `…check:*` and
   the `Edit(...)` asks on the evidence-chain files (`scripts/evidence.sh`,
   `precommit-gitleaks.sh`, `harness-report.sh`, the five v4 hooks,
   `.claude/agents/checker.md`, `settings.json`, `settings.local.json`);
   add the `permissions.allow` rules for `evidence.sh` `run`, `status`,
   `show`, `start`, `done`, `close`, `lint` and `task-pair.sh` `check`,
   `wait`; set the Stop hook timeout to 30.
4. **Customized `INDEX.md`:** replace the Active-task row and the
   `tasks/<slug>/` rows with the template's card / notes / donelog rows,
   keep `pair/*`, add the `knowledge/lessons/`, scoreboard-v4/defects and
   `.claude/evidence/` rows, set `<!-- schema: v4 -->`; stay ≤4 KB.
5. **Customized `.pre-commit-config.yaml`:** add `tasks/.+/donelog`,
   `scoreboard-v4.csv`, `defects.csv` and `.claude/done-lanes.trust` to
   the append-only hook's `files` regex (keep `gatelog|spawnlog`) and set
   `always_run: true` on it — pre-commit never hands a hook a deleted
   file, so without it a `git rm` or `git mv` of a protected file passes;
   re-run `pre-commit install`.
6. **CLAUDE.md:** replace the `## Long-horizon tasks` body with your
   kind's template text and delete any `Task profile:` lines (sync never
   edits CLAUDE.md; it prints the reminder).
7. **Declare and trust lanes** (only if the project uses `/task`): open
   Claude and run `/setup` — on a configured project (no `claude-starter:
   UNCONFIGURED` sentinel in CLAUDE.md) it skips §1–§3 and does only
   §4–§5, the lanes, without re-interviewing you. It writes `.claude/skills/verify/SKILL.md`
   from the template, declares `.claude/done-lanes` (≤3 lanes; `smoke` on
   paths `.`), runs `bash scripts/evidence.sh trust <lane>` for each (you
   confirm; the canary must fail), then runs each lane once.
8. **Ignore what your lanes write.** A run that leaves an untracked,
   unignored file inside its lane's paths is voided ("lane files changed
   during the run", paths named), and a canary that does so is refused.
   The template `.gitignore` now lists common caches (`__pycache__/`,
   `.pytest_cache/`, `node_modules/`, `.coverage`, …), and sync appends
   that block to an existing project's `.gitignore` (the patterns it
   lacks); add your stack's own.
9. **Pair mode users:** add `@pair codex` to `.claude/done-lanes` (then
   re-trust a lane — `@` lines are part of the trust); delete `AGENTS.md`
   and `AGENTS.override.md` or make them identical to `CLAUDE.md` (the
   judge refuses to start otherwise). v3 pair state in
   `tasks/*/pair/judge` and `pair/.fp-*` is no longer read — delete it
   once no v3 run is in flight; a herdr pane named `judge-<slug>` is not
   reused (v4 opens `judge-<repo id>-<slug>`), so close it.
10. **Restart** running Claude sessions — hooks and settings load at start.
11. **Smoke:**
    `printf '{"tool_input":{"command":"git push --force"}}' | bash .claude/hooks/bash-guard.sh; echo "rc=$? (want 2)"`,
    `printf '{}' | bash .claude/hooks/stop-gate.sh; echo "rc=$? (want 0 with no task active)"`,
    `bash scripts/evidence.sh status`, `bash scripts/harness-report.sh .`.

Old task directories (`plan.md`, `gatelog`, `spawnlog`, …) stay as
history; nothing in v4 reads or deletes them. v3 scoreboard rows stay in
`.ai_context/scoreboard.csv`, now read-only; v4 rows go to
`.ai_context/scoreboard-v4.csv`, whose header the first `--row` writes;
`harness-report.sh` reads both. A project-owned `.ai_context/defects.csv`
with another header is reported and skipped, and `--defect` refuses to
append to it until you migrate its rows. `--defect` also refuses a slug
without `tasks/<slug>/card.md` (`-` records a finding outside any task), a
slice that is not on that card, and a `ref` already recorded with that
severity; a wrong row is withdrawn by appending a retraction —
`bash scripts/harness-report.sh --defect-retract <date> <slug> <slice>
<ref> --reason "…"` writes a row with the same date, slug, slice and ref,
severity `retracted`, n 0 and the reason in `summary`; neither it nor the
earlier rows it names count anywhere (the report shows how many there
are). Optional: to scan commits with
the lane-log rules too, add a repo-root `.gitleaks.toml` containing
`[extend]` / `path = ".claude/gitleaks.toml"`.

### Upgrade caveats

- **Re-trust is part of the job.** Changing a lane's line, a repo file its
  command or canary names (a wrapper script), an `@` line or
  `.claude/gitleaks.toml` makes `run` refuse the lane until you run
  `evidence.sh trust` again; a later sync that replaces
  `.claude/gitleaks.toml` does the same. One trust after an `@`-line or
  gitleaks change re-validates every lane.
- **Auto re-trust inside a slice.** The exception: when the only change
  since the trust is to files the lane's command names (not the canary),
  made inside the `[~]` slice — started at a commit, citing the lane, on
  the card you approved — `evidence.sh run` re-trusts the lane itself.
  It takes the run lock first, runs the unchanged canary under trust's own
  checks (not trivial, content restored, log clean, still red), then
  appends a trust row with an 8th field `auto:<slug>:<S>` (your rows keep
  7; a new trust file's header names both writers) and the donelog row
  `TRUST <S> <lane> - - auto canary <result> cmd <sha> files <f1,f2>`, and
  runs the lane. A second edit in the same slice re-trusts again. Anything
  else still stops with `RUN REFUSED — … the human runs: bash
  scripts/evidence.sh trust <lane>`: a file only the canary names changed
  (`the canary's own file <f> changed`), a `skip:` canary, a change from
  before the slice's start, or a canary that now passes or leaves the
  lane changed (`auto re-trust after <S> changed <files> failed`). The
  checker reviews each such diff, and `close` prints `lanes re-trusted
  automatically during this task — review before merging: …` for you.
- **Lanes are timed to the millisecond; `min_secs` may be a decimal.**
  `run` times a lane with `EPOCHREALTIME` (bash 5), else `date +%s%3N`,
  else perl's `Time::HiRes`, else whole seconds as before. `min_secs` takes
  up to three decimals, at least 0.1; anything else is a format error
  (`min_secs must be a number >= 0.1 (got '<x>')`). Integer lines are
  unchanged and stay trusted. A run under its `min_secs` fails with why
  `too-fast:<seconds.ms><<min_secs>` and `too fast — 0.412s is under
  min_secs 1; the work was skipped`; the run line shows `secs=` to the ms,
  while the record's `secs` stays whole seconds. Whole-second timing
  counted wall-clock boundaries crossed, so a lane under about 2 s could
  pass and then fail `too-fast:0<1` on the same content. If a lane now fails
  too-fast, time its command once and set `min_secs` to about half the wall
  time (a lane-line change: re-trust it).
- **Pre-release v4 state.** Lanes trusted with a v4 pre-release checkout
  need one re-trust (the command hash now folds in the files it names),
  and run records written by a pre-release are stale (records bind
  content ids, no longer git tree ids) — re-run the lanes. Also fixed
  since the pre-releases: the gate reads the card as bytes (`LC_ALL=C`),
  so a line in another encoding no longer hides the lines after it, and a
  run hashes its tree from a copy of the real index instead of rebuilding
  one every time.
- **assume-unchanged / skip-worktree.** Files with these marks are now
  hashed from the worktree, by `status` and `run` alike; in a repo that
  uses them, records made before go stale once.
- **Coverage is strict.** `done` refuses a slice that changed a file
  outside its lanes' paths, and `close` anything changed since the card's
  base outside the cited lanes' paths — give `smoke` the paths `.`.
- **Nothing is checked after `/wrap`.** Between `close` and `/wrap` any
  change outside `.ai_context/` makes the `Closed:` line stale and the gate
  blocks; once `/wrap` clears `CURRENT`, the gate checks nothing.
- **`bypassPermissions` drops hook asks.** There only the `settings.json`
  rules stop for you (step 3); bash-guard's task-time git asks, ledger and
  donelog write asks, `run --escalated` and `--over-estimate` do not fire.
- **`partial-sync:` and v3 readers.** A v3-final `/wrap` takes the ref
  after `claude-starter@` on the very last line of
  `.claude/.starter-version`; after a `partial-sync:` line there is none.
  Finish the core merge and re-sync before you finish a v3 task there.
- **Codex and herdr.** The dialog handling was recorded on Codex 0.165.0
  and herdr 0.9.0; a dialog it does not know stops the run for you
  (exit 4).

### v4.0.1: slow lanes run once, at close

A prompt change only: `evidence.sh` and the card format are unchanged.
A lane that takes 30 minutes or more is now cited by slice 1 only. Each
later slice cites the fast lanes and names a `narrow:` step on its slice
line: its own new step, run on real output, with every field the step
judges shown red on its own. The executor runs it and writes the runs to
notes §Measured (`executor.md`); the checker re-runs it (`checker.md`
rule 2). At close, the new steps join the slow lane's expect in one edit
(one `trust`), and `close` needs that lane fresh, as before
(`SKILL.md` §2.2, `reference.md` §Lanes 5).

- **Why:** a pilot task with a ~62-minute and a ~40-minute lane over six
  slices. Slices 2–6 spent 1.7 h in lanes instead of an estimated 8.5 h
  or more. None of the close-time reds traced to a slice's product change.
  The narrow runs and their checkers caught the check-code bugs in
  minute-long runs.
- **Trade-off:** a break that one slice causes in another slice's lane
  shows up only at close.
- **Migrating:** nothing to do. A card in flight keeps its lanes; to
  switch, edit the card (that needs re-approval).
- **Not built:** recording narrow runs in `evidence.sh`, or gating `done`
  on them. The checker is their gate.

### v4.0.1: syncs from a linked worktree

A fleet sync runs `sync-project.sh` in a fresh linked worktree of each
project, where `.git` is a file and the main checkout's gitignored files
are absent. Two v4.0 checks read only the worktree:

- **The v3 task-runtime `.gitignore` block** (R32) was dropped whenever
  the worktree itself held no `tasks/*/STATUS.md`, `.last-verify`,
  `.gate-cache` or `pair/.fp-*` — always, in a fresh worktree — so the
  main checkout's leftovers showed up in `git status` after the merge. It
  now looks in every checkout of the repo, and the suggestion names the
  one that still holds them.
- **"pre-commit config present but not installed"** fired in every linked
  worktree, since it looked for `$TARGET/.git/hooks/pre-commit`. It now
  asks git where the hook lives (`rev-parse --git-path`, which also
  honours `core.hooksPath`).

Both apply only when the target is its repo's top level.
**Migrating:** a project synced to v4.0 from a worktree may have lost
the block while its main checkout still has v3 runtime files: delete
those files (they are views, never memory), or restore the block from
the sync commit's parent.

### Rollback

- **Template:** `git revert --no-commit v3-final..v4.0 && git commit -m "revert: v4.0 → v3-final"`
  — one new commit, no force-push (`--no-edit` instead would make one
  revert commit per v4 commit); tag it (e.g. `v4.0-rollback`).
- **A project synced to v4:** revert its sync commit or merge
  (`git revert -m 1 <merge>` for a merged sync PR). Or re-run
  `sync-project.sh --update-stock` from the rolled-back template: stock
  v4 files match the template history and are replaced by their v3
  versions, and the retired v3 files come back through
  `copy_if_missing`; v4-only files (`evidence.sh`, `checker.md`, the new
  skills, `.claude/gitleaks.toml`, `NOTICE`) stay inert — remove them by hand.
- Cards, donelogs and `.claude/evidence/` stay as history; v3 reads none
  of them.

---

## -8. claude-starter v3.14.5 → v3-final

The last v3 release, tagged `v3-final` at `776624a` (2026-10-28). Eight
changes landed after v3.14.5 without a version number; they are grouped
here, text unchanged. v3 maintenance after v4.0 happens on branches cut
from `v3-final`.

| Change | Main files |
|---|---|
| In-flight deferral reads the Stop payload | `stop-gate.sh`, task `reference.md` |
| Templates, /setup, TUTORIAL | `templates/CLAUDE.md.research`, `/setup`, TUTORIAL §7 |
| Pair ledger rulings | `pair.md` |
| Sharper checker prompts | agents, task skill |
| Checker audits | `harness-report.sh`, `settings.json`, `global/CLAUDE.md` |
| /number-check | new skill |
| pair-codex: transport, judge wiring, plan loop, intake critique | `task-pair.sh`, `pair.md`, `task-profile.sh`, `tests/fake-herdr.sh` |
| Completion and profile fixes | `stop-gate.sh`, `task-profile.sh` |

To reach v3-final: `git -C <claude-starter> checkout v3-final`, then
`./sync-project.sh --update-stock <project>`; each part below says what a
customized copy must merge by hand. To go straight to v4.0, see -9 — the
v4 sync upgrades any v3.x project directly.

### In-flight deferral reads the Stop payload

`stop-gate.sh` used to defer a milestone's verify once per executor
spawnlog row younger than 45 minutes. That proxy broke. An executor
waiting on its own background work is re-woken by each event, and every
re-wake fires `SubagentStart`, so one executor left ten rows. After it
had reported and its verifier had passed, the orchestrator ended its
turn so the gate would verify. The gate saw a fresh row, deferred, and
nothing was left to wake the session. Two such dark stops hit one task;
one lasted 2 h 51 min.

The gate now reads `background_tasks` from the Stop hook input. Claude
Code lists its running and pending background tasks there, each subagent
with its `agent_type`; the field is present since at least CC 2.1.292.

- **An `executor` listed** → the verify is deferred at every stop while
  it runs (no per-spawn cap). `WAITING` rows read
  `executor in flight (background_tasks)`.
- **Nothing listed** (the executor reported, or only a verifier or a
  shell runs) → the verify runs.
- **No field** (an older CC, or a changed format) → the verify runs: a
  visible red block, never a dark stop. On such a CC, expect one red
  right after each executor spawn.
- `spawnlog` itself is unchanged and still feeds the no-spawn diagnosis
  and the `harness-report.sh` depth audit. Its `executor` rows now count
  spawns plus re-wakes.

#### Migrating

`sync-project.sh --update-stock <project>` updates `stop-gate.sh` and the
task skill's `reference.md`. A customized gate needs its in-flight block
replaced by the payload check by hand. No data migration: old
`WAITING … since <ts>` rows stay valid history.

### Templates, /setup, TUTORIAL

- **`templates/CLAUDE.md.research`** (new spawns only — sync never edits
  CLAUDE.md): a hypothesis built into the question is one candidate, not
  the conclusion; confidence words sit next to their citation or the
  claim is `[TENTATIVE]`; an empty search is recorded with its sources and
  terms; the DoD requires a closing **What we don't know** section.
  Existing research projects can paste the four lines by hand.
- **`/setup`** (stock skill): the drafted Verify must prove use, not
  liveness — a real request succeeds, side effects are checked, and a
  dry-run flag counts only once its skips were observed.
- **TUTORIAL §7** (EN + zh-TW): one row per harness message — what it
  means, what to do. The broken-verify bullet now says to leave a
  `lessons.md` reason (see checker audits). Two template-only tests keep
  the quoted prefixes in step with the strings the hooks print and the
  two tables the same length.

#### Migrating

`sync-project.sh --update-stock <project>` for `/setup`. Nothing else
reaches existing projects automatically.

### Pair ledger rulings

`pair.md` text and one packet line; no script logic changes.

- **Countable cross-model catches.** The ledger header is now
  `| stage | ref | source | seats | severity | claim | resolution |`.
  `source` is `codex | claude | both | orchestrator`; `seats` is `2` where
  both seats judged the same base (plan round 1, `risk: high` verify,
  final panel) and `1` elsewhere. Fleet ledgers already used `both` and
  `orchestrator` informally; without `seats`, a Codex-only finding at
  `risk: med` (where Claude never looked) was indistinguishable from one
  Claude missed.
- **`noted` ruling (plan stage).** A minor finding can be acknowledged
  without a plan change: `noted: <why the plan stays>`. Before, `accepted`
  required a plan edit and `rejected` required counter-evidence, so true
  but unimportant minors were accepted (fleet plan stage: 104 of 108
  accepted) and plans grew round after round. Noted findings follow the
  re-raise rule like rejected ones; the critic packet says so.
- **High-stakes findings are the human's.** Security, data loss and real
  money / live orders: the orchestrator never rules them `rejected` or
  `noted` at any stage — fixed, or `open` with the refuting evidence
  attached; open blocker/major rows hold completion.

#### Migrating

`sync-project.sh --update-stock <project>`. A ledger begun before this
keeps its six-column header; new ledgers use seven.

### Sharper checker prompts

Stock agent and task-skill text only — no hook, setting or schema changes.
Each item replaces a judgment the checker used to make by reasoning with
a concrete question or an observation (sources: workshop review of
cursor/plugins pstack, 2026-10-18).

- **plan-critic** — runs each `risk: low` verify that clears its
  gate-safety check on the current tree and lists `M<n>: <command> → exit
  <code>`: exit 0 is a vacuous gate (blocker), 126/127 a broken command
  (blocker). A behavior-preserving milestone may be green today only as a
  pin (behavior tests — type check and lint are not pins) plus a
  structural predicate that fails today. Gate safety adds three
  idempotence questions (run twice? after a run that died? does what it
  leaves read as stale?). The framing allows "no blocker" as a verdict
  and aims findings at the execution, not the spec's intent. The Codex
  plan-critic packet carries the same observed-red clause.
- **verifier** (diff review, light mode included) — new or changed tests
  get two hypothetical changes (behavior broken → must go red; internals
  changed → must stay green) and four usual causes of vacuous tests;
  guards, retries, swallowed errors, clamps and dropped state are checked
  as possible symptom masking.
- **final-verifier** — the regression lens names the one fact that makes
  the diff safe and proves it by running code, looks where grep can't see
  (formats, schemas, other readers of the same bytes, persisted state), and
  treats a second way of doing something or a new hand-synced list as a
  finding; the test-integrity lens applies the two-change test to new
  tests.
- **executor** — reports a missing cheap signal when the key fact took
  digging.
- **task skill** — planner lenses are defined (`reference.md` §Planner
  lenses; a new test keeps them in step with `planner.md`); rung 2 of the
  escalation ladder carries rung 1's premise in one line and must test it
  or not rest on it, and every failed rung logs its premise in
  `lessons.md` (an experiment — watch `highest_rung`); synthesis
  drops hypotheticals with no real call site and "I would do it
  differently"; the completion report gives each `[ASSUMED]` as call /
  why / risk if wrong / what changes if vetoed.

#### Migrating

`sync-project.sh --update-stock <project>`. Customized agent files: diff
against the template and merge by hand — nothing else depends on them.

### Checker audits

Two things the harness recorded but nobody read, now surfaced by
`harness-report.sh` under `== integrity` (report layer — nothing blocks):

- **Verify changed after a FAIL.** A milestone whose PASS ran a command
  none of its FAILs ran had its gate moved mid-run (fleet: 15 of 517
  milestones, e.g. a full-range calendar check narrowed to one year after
  it failed). The row prints both commands. Repairing a broken command
  is legitimate; the task skill now asks for a `lessons.md` line saying
  why, and the final panel's test-integrity lens audits the gatelog the
  way it already audits `spec.md` history — a narrowed scope or dropped
  check with no reason is a FAIL.
- **Verification depth gap.** For M/L tasks, `[done]` milestones with
  `risk: med/high` that had no verifier spawn while in progress
  (`pair-*`: no Codex verifier `start` row in `pair/runlog` for med, both
  seats for high). Fleet: 138 milestones across 32 task dirs. To make the check precise, `settings.json` routes
  `verifier` spawns to their own spawnlog class (plain-name matcher —
  exact, so it never catches `final-verifier`); spawnlogs written before
  this count `other` rows instead, so old task dirs are judged by the
  looser rule, not flagged wholesale.
- **Global layer (`global/CLAUDE.md`, schema still v2).** Two sentences:
  approaches that share a premise count as one (write the premise down
  and test it) — the missing definition of "genuinely different" in the
  three-strikes rule; and a failing check or odd result suspects the
  measurement before the system. Installed only by
  `bootstrap-machine.sh` (it shows the diff and asks; `--force-global`
  skips the question).
- **Box-tree parity (template repo only).** A new L1-18b test fails when
  an agent, skill file or hook is missing from either README's "What's in
  the box" tree. The trees were missing `final-verifier`, `task/pair.md`
  and `wrap/reference.md`; fixed.

#### Migrating

`sync-project.sh --update-stock <project>` updates `harness-report.sh`,
`spawn-log.sh`, `final-verifier.md`, the task skill and — if untouched —
`settings.json`. A customized `settings.json` gets a suggestion: add a
`"verifier"` SubagentStart matcher calling `spawn-log.sh verifier`, and
drop `verifier` from the crew matcher (`final-verifier` stays there).

### /number-check

A new stock skill, `.claude/skills/number-check/SKILL.md`: seven questions
a measured number must answer from runs before it is reported or acted on
— did the work happen (trade / row counts), did anything fail quietly
(errors, NaN), is it past a ceiling, does it reproduce (spread), is the
comparison fair (tuned vs default), what limits it, does it matter end to
end — and a verdict of better / worse / no measurable difference /
inconclusive. Model-invocable; `/number-check` or 「檢查數字」 runs it
directly.

- **New spawns:** `templates/CLAUDE.md.analysis` gains one Definition of
  done line that makes the skill a rule. The code and research templates
  are unchanged.
- **Existing projects:** sync adds the skill (`copy_if_missing` +
  `stock_update`). CLAUDE.md is never edited by sync, so the DoD line is
  printed as a suggestion — once, on the sync that installs the skill, and
  only when CLAUDE.md does not already mention it.

#### Migrating

`sync-project.sh <project>` installs the skill. If the project reports
measured numbers, paste the suggested line into its Definition of done;
otherwise ignore it. Nothing else changes: no hook, setting, or schema is
touched.

### pair-codex: transport, judge wiring, plan loop, intake critique

`/task --profile=pair-codex` (workshop ADR-028): a Codex judge in a sibling
herdr pane takes the checker seats at every stage; Claude keeps executing.
Four phases: the transport, the judge's wiring into verification, drift
and the final panel, the plan convergence loop, and the intake critique.

- **Plan loop shape + fresh thread per packet (ADR-029 / ADR-030).**
  Round 1 of the plan loop runs the Claude `plan-critic` and the Codex
  critic on the same frozen digest; from round 2 the Codex critic is the
  only seat (the Claude critic shares weights with the planner and the
  synthesizer — one fresh look at v1 is the baseline's critic pass, a
  vote every round only slows convergence). `send` now sends `/new` to
  the judge and waits for idle before every packet: the judge's memory of
  earlier stages is anchoring, not evidence, and packets already carry
  paths to everything it needs. The runlog gets a `reset` row (same seq)
  before every `start` row; `status` flags a `start` row that no `reset`
  row precedes. `reset` stays for a hand `/new`.
- **Forensics (phase 4b).** Every runlog row now also records the
  judge's cumulative token counters and the path of its own Codex
  transcript (rollout), so a result's self-reported evidence can be
  checked against what the judge actually ran and a run's cost is a
  delta between two rows (runlog is 11 columns:
  `ts seq event role milestone base digest model tokens rollout detail`).
  Runs that do not settle `completed`, refused dialogs and not-ready
  startups save the judge's screen next to the packet
  (`*.screen.txt`).
- **Intake critique (phase 4).** Two Codex-only seats whose contracts are
  inlined by the script (no `.claude/agents` counterpart exists — the
  orchestrator holds the human conversation): `packet spec-critic -`
  attacks the frozen spec (AC executability, plan-changing ambiguity, the
  "what would make you reject this even with every AC green?" question
  with concrete Constraint/Out-of-scope candidates, vetoable
  assumptions) before round 0; `packet brief-audit -` checks the ≤5
  load-bearing claims of the scout's brief against the repo with read-only
  commands before planners read it. `pair.md` §1 / §0.5 rule the findings
  into the ledger (`stage: spec` / `brief`), the attended path puts the
  direction-question candidates to the human, brief contradictions become
  dated `## Corrections` lines. Validated live on luna/low: a vibes AC,
  a silent scope and a vetoable assumption were all caught; two planted
  false brief claims were contradicted with commands.

- **Plan loop (phase 3).** `packet planner - --lens L [--budget TEXT]`
  asks the judge for a plan candidate bound to `spec:<sha256>`, in the
  gate-parseable plan.md format; `packet plan-critic - --candidate FILE
  --round N` binds a critique to `plan:<sha256>` of a frozen copy
  (`task-pair.sh digest FILE`), inlines the candidate and the plan-stage
  ledger rows, and states the anti-ping-pong rules (checkable claims,
  no re-raising rejected findings without new evidence, pass = no
  blocker/major). Round 11 is refused (exit 6): the ten-round cap is
  mechanical, the open ledger goes to the human. `pair.md` §2 is the
  protocol: Codex planner in round 0, both critics on the same frozen
  digest in round 1, Codex alone from round 2, per-finding rulings
  (`accepted: <plan change>` /
  `rejected: <evidence>` / `open`), any plan edit invalidates both
  passes, reframer patches re-enter the loop. Validated live on
  luna/low: a planner candidate and a critic round.

- **Judge wiring (phase 2).** `task-pair.sh packet <role> <M<n>|->`
  generates every packet — header, task paths, the inlined milestone
  section or the spec's acceptance criteria, mode/lens framing, result
  contract — so the judge's inputs are a script's output, not a memory.
  Roles wired: `verifier` (`--mode light|full|drift`) and
  `final-verifier` (`--lens correctness|regression|test-integrity
  --since <task base>`, optional `--rebuttal FILE`). `task-pair.sh reset`
  sends `/new` between final-panel lenses. `pair.md` §Stage wiring is the
  orchestrator protocol: the judge REPLACES the Claude verifier at
  `risk: med`, JOINS it at `risk: high` (both must pass; disagreement is
  settled by running the reproduction, never by opinion), takes the drift
  check, and runs all three final lenses alongside Claude's three —
  union, one rebuttal round, per-finding rulings in `pair/ledger.md`,
  open blocker/major findings hold completion like an un-acked
  checkpoint. A no-verdict run (exit 4/6, `inconclusive`) is retried once
  with a new packet, then falls back to the Claude seat with a lessons
  line. SKILL.md gains three per-stage pointers. Validated live: a
  generated light packet, a `reset`, and two final lenses on luna/low.

- **New profile `pair-codex`** in `scripts/task-profile.sh`: all seven
  agents `inherit`; the plan.md header is the whole mode state, so resume,
  the mid-task switch warning and the scoreboard `profile` column work
  unchanged. `status` now also prints the active plan.md profile.
- **New `scripts/task-pair.sh`** (`ensure` / `send` / `wait` / `status`):
  refuses under a non-`pair-*` profile, outside herdr, in a repo Codex has
  not trusted, or when `.codex/hooks.json` exists and the judge on record
  was not started with hooks off. Starts the judge with `-s
  workspace-write -c features.hooks=false -c
  'project_doc_fallback_filenames=["CLAUDE.md"]'` and no model/effort
  args. Packets and results live in `tasks/<slug>/pair/`; `runlog` there
  is script-written (tab-separated, observed model per row). The tree
  fingerprint before/after every run voids results from a judge that
  changed anything; Codex modal dialogs (rate-limit model switch,
  directory trust) are scanned for because herdr reports them as `idle`.
- **New `.claude/skills/task/pair.md`** — loaded only under `pair-*`;
  SKILL.md gains the enum value and a one-line pointer. The task SKILL.md
  size assertion (L1-6) is dropped by user decision; the pointer checks
  stay.
- **Tests:** L1-20 covers the new profile; L1-23 drives `task-pair.sh`
  over `tests/fake-herdr.sh` — sixty assertions that no run without a
  checkable result ever exits 0 and that the script never prints a
  verdict. `harness-report.sh` accepts the enum value.
- `.gitignore`: `.ai_context/tasks/*/pair/.fp-*` (in-flight fingerprints);
  `sync-project.sh` appends the line to synced projects.

#### Migrating

Sync stock `scripts/task-profile.sh`, the task skill files and tests with
`sync-project.sh --update-stock <project>`; `scripts/task-pair.sh` and
`.claude/skills/task/pair.md` are added by a plain sync. Nothing changes
for projects that never select `pair-codex`. Prerequisites for the
profile: herdr ≥ 0.9 with the session running inside a herdr pane, Codex
CLI ≥ 0.154 logged in, and the repo trusted in Codex once. If the project
carries a `.codex/hooks.json` imported from `.claude/`, leave it — the
judge is started with hooks off; only a judge the script did not start is
refused.

### Completion and profile fixes

Three fixes to the v3.14.5 task contracts:

- **Final verification is current.** An old PASS for the final milestone
  no longer skips completion checks. `stop-gate.sh --sweep` always runs
  its current verify command, even after a previous PASS. Routine
  all-`[done]` Stop calls may cache only the same milestone, command and
  tree fingerprint; non-git trees do not cache. Earlier milestones retain
  point-in-time semantics: their verifies are not re-run and rowless ones
  receive `UNARMED`. A missing or forbidden final verify blocks completion.
- **Checkpoints include the last milestone.** A final in-progress human
  checkpoint holds even with no pending milestones. Done checkpoints are
  checked before all-done and explicit-sweep exits. Stop may yield with a
  repeating sign-off message so the human can respond; `--sweep` blocks
  every missing ack and integrity failure on every call. A yielded Stop
  is not authorization to wrap.
- **Profile aliases warn consistently.** Direct `mixed`, `mixed-judge`
  and `inherit` calls now perform the same active-plan mismatch and
  environment-override checks as `apply`. The selected pins still apply;
  the script does not rewrite the plan. Follow the existing profile-switch
  protocol to re-cut remaining milestones, update the header and record
  the switch in lessons.

#### Migrating

Sync stock `stop-gate.sh`, `scripts/task-profile.sh`, task/wrap reference
files and tests with `sync-project.sh --update-stock <project>`.
Customized copies need these changes merged manually. Existing caches
need no manual cleanup: completion uses a separate cache key. Keep
`tasks/CURRENT` semantics and existing ack files; no data schema
migration is needed. Expect one real final verify at every explicit wrap
sweep, including tasks that already contain a PASS row.

---

## -7. claude-starter v3.14 → v3.14.5

Five patch releases on one finding. v3.14.1 exempted the session
scratchpad (`/tmp/claude-<uid>/<project>/<session>/scratchpad`) from
bash-guard's absolute-`rm -rf` confirmation. It changed nothing the
user could see: the confirmation was coming from `settings.json`'s
`permissions.ask` rule `Bash(rm -rf:*)`, which the CLI honors in every
permission mode — `bypassPermissions` included — matched per subcommand
(`cd $S && rm -rf x`, `rm -rf $S/x`) and regardless of what a PreToolUse
hook returns. No hook-side exemption can reach a declarative ask rule.

### What changed, and why

| v3.14.1 | v3.14.2 | Reason |
|---|---|---|
| `settings.json` `permissions.ask` carried `Bash(rm -rf:*)` beside the hook's absolute-path `rm -rf` confirmation | the ask rule is gone; `bash-guard.sh` is the single `rm` tier (absolute paths only, any flag spelling, scratchpad exempt, root deletes denied) | a declarative ask rule prompts in every mode and cannot be scoped or exempted; the hook matches more spellings (`-fr`, `-r -f`, `--recursive --force`) and is the layer the exemption lives in. The CLI's own critical-path breaker (root, top-level dirs, home, cwd and its parents, `"$DIR"/*`) still asks in every mode |
| the hook's confirmation covered only path starts of `/`; under `bypassPermissions` the CLI drops hook asks altogether | `~/`, `$HOME/` and `..` path starts join the hook's ask tier (any flag spelling; the stop-gate denylist widens with it) AND `settings.json` gains three declarative ask rules — `Bash(rm -rf ~/*)`, `Bash(rm -rf $HOME/*)`, `Bash(rm -rf ../*)` — which prompt in every mode, bypass included; `$VAR/…` stays the documented boundary; `./build` and `build` stay silent | with the coarse rule gone these spellings had no layer left in a bypass session (the CLI breaker covers home itself, not `~/projects/x`); the three rules can never match a `/tmp` scratchpad path, so the v3.14.1 storm cannot return through them; matching `$VAR/` in general would (`rm -rf $S/abl`). Absolute non-scratchpad paths in bypass stay silent — no declarative rule can say "absolute except scratchpad" |
| the ask tier matched the raw command text: a plan or state.md written through a heredoc that *mentioned* `.env` or `rm -rf /…` asked; an absolute path inside the project (`rm -rf /code/proj/build`) asked while `rm -rf build` did not | the ask tier reads a probe — heredoc bodies removed, the session scratchpad and the project's own tree (`$CLAUDE_PROJECT_DIR/…`) scrubbed before the rm test; the deny tier still reads the full text; `..` anywhere, an unterminated heredoc, or a python failure keep the full command | subagent transcripts across the fleet since 2026-08-01: 85 commands parked on a hook confirmation, `.env` prose and in-tree absolute paths the bulk, median waits of 10 and 1.5 minutes, several runs overnight. Bypass mode does NOT drop hook asks (2026-09-07 probe: 299 s) — an earlier note claimed it did. Boundary: a heredoc that is itself executed (`python3 - <<PY` calling `os.system`) is now outside the ask tier, the same class as `bash -c`; the deny tier still reads it |
| `rm -rf /tmp/<name>` asked — ADR-022 had rejected exempting `/tmp` | `/tmp/<name>…` is scrubbed like the scratchpad and the project tree (v3.14.5); `/tmp`, `/tmp/`, `/tmp/*` still ask; the stop-gate verify denylist does not share it | two of ADR-022's three reasons no longer hold (the CLI's critical-path breaker asks for the top-level `/tmp` in every mode; other sessions' scratchpads were already unprotected by the shape exemption) and the third is a principle, not a harm; nine fleet stalls since 2026-08-01, all the model's own temp dirs. Known edge: `/tmp/claude-<uid>` as a whole passes |

Trade: a relative `rm -rf build` inside the project no longer prompts
where an allow rule, auto mode, or bypass would approve it. The other
ask rules (`git push`, `git reset --hard`, `git clean`, `sudo`) are
unchanged — they prompt under bypass by design.

### Migrating

- Stock `settings.json`, `guard-patterns.sh`, `bash-guard.sh`:
  `sync-project.sh --update-stock <project>` replaces them. Customized
  `settings.json` copies: delete the `"Bash(rm -rf:*)"` entry from
  `permissions.ask` by hand and add `"Bash(rm -rf ~/*)"`,
  `"Bash(rm -rf $HOME/*)"`, `"Bash(rm -rf ../*)"`.
- Restart running sessions — `settings.json` is read at session start.

---

## -6. claude-starter v3.13 → v3.14

The liveness release, from the 2026-08-15 backtest_system double-stall:
one run stalled twice in one night through two DIFFERENT holes — a red
block silently dropped by the host CLI, and a green PASS that parked the
session with work remaining. The gate's contract grows from "cannot stop
red" to: cannot stop red, **defer to an in-flight executor**, and **make
every green boundary an explicit decision** — while still never being
able to force continuation (the second stop always passes).

### What changed, and why

| v3.13 | v3.14 | Reason |
|---|---|---|
| blocks were exit 2 + stderr only; Claude Code's missing-hook heuristic (exit 2 + empty stdout + stderr matching `/no such file\|can't open/i`) reclassified them as "hook script missing" and let red turns end dark | every block path prints one fixed stdout marker line (`claude-starter-gate: BLOCK`) before exit 2; L1-21 exercises all seven paths, including a verify whose output is the heuristic's exact bait | a just-armed milestone's verify says `can't open file ... No such file or directory` — the gate's strongest moment was its most droppable; non-empty stdout breaks the heuristic's conjunction (JSON `decision:block` protocol deferred to the next major: escaping arbitrary verify output into JSON in bash is a bigger risk than the marker) |
| turn-end with a background executor running re-ran the armed milestone's verify — guaranteed red at milestone start: wasted runtime, a red-counter strike, wait-loop babysitting, and the heuristic's trigger surface | fresh executor spawn row (< 45 min) for the armed milestone → verify deferred, one `WAITING` gatelog row per spawn row, quiet stop + systemMessage; the second stop re-arms the gate | a red block's only value is stopping a turn nothing would re-wake; an in-flight executor's completion notification IS the wake guarantee — and one-deferral-per-spawn-row means a hung or died-silent executor can never keep the gate off |
| a PASS with `[pending]` milestones left allowed a silent park (53-minute stall: model stopped expecting a green echo that never came; "waiting on human" and "stalled" were indistinguishable) | one continuation prompt per (session, milestone): continue (flip statuses, spawn executor) or pause explicitly — restating any unanswered human question; the next stop passes and records a `PAUSED` row + repeating systemMessage | the gate can only persuade, never force (exit-2 text; second stop always passes) — but the boundary decision becomes explicit and the parked state legible; integrity interrupts also went per-class markers, so an intake pause no longer consumes the one shot a later gate-OFF state needs |
| "wait for my sign-off here" relied on the model's judgment surviving wake-ups | `- checkpoint: human` on a milestone: PASS holds the run until `tasks/<slug>/ack-<id>` exists (human's own shell, or approving the bash-guard confirmation = the sign-off); advancing past an un-acked checkpoint is an integrity block; ack files are Edit-denied | plan approval is standing authorization for milestone-to-milestone advance, so the places that DO need a human become declared, mechanical tripwires instead of hoping the model asks |

Existing tests updated to the new contract (green stops prompt once;
integrity is per-class; a fresh executor row defers). No file renames; a
plain `sync-project.sh --update-stock` picks everything up.

---

## -5. claude-starter v3.12 → v3.13

The judgment-split release: the profile system gains `mixed-judge` — a
fully pinned model split (judgment agents on the strongest available
tier, execution agents on the cheaper one) selectable per task at /task
time — and the completion check becomes its own agent so it can sit on
a different tier than milestone verification. The harness still never
picks a model: pins live only in agent frontmatter, written by a
deterministic, user-invoked script.

### What changed, and why

| v3.12 | v3.13 | Reason |
|---|---|---|
| `verifier` multiplexed three roles (milestone acceptance, drift check, final review panel) behind one frontmatter model | completion-time checking is a new `final-verifier` agent (whole-spec check on S/M, panel lens on M-high/L); `verifier` keeps milestone acceptance + drift; the size table and §Completion spawn `final-verifier` | frontmatter pins are per agent type — splitting the roles lets the final gate run on a stronger tier than routine milestone checks without the skill ever carrying a spawn-time model parameter |
| profiles were manual frontmatter edits (`mixed`: hand-pin the executor); reverting meant remembering what was touched | `scripts/task-profile.sh` (`mixed-judge` / `mixed` / `inherit` / `status` / `apply [profile]`) writes every pin deterministically; `inherit` restores frontmatter byte-identical to stock so `--update-stock` keeps working; warns when `CLAUDE_CODE_SUBAGENT_MODEL` would override pins | a five-edit manual setup gets skipped or half-applied; a script is CI-testable (round-trip asserted) and keeps "models live only in frontmatter" enforceable |
| profile selection was per project and implicit (CLAUDE.md override or tier detection) | per task: `/task --profile=mixed-judge ...` applies at intake; a flagless /task applies inherit; on resume the active task's plan.md header wins (`apply` resolves flag > header > inherit, and warns on a conflicting flag — a mid-task switch, never silent) | the profile is a property of the task — recorded in its plan header and scoreboard row; intake-time normalization makes leftover pins from an interrupted run self-heal instead of leaking into the next task |

New files: `.claude/agents/final-verifier.md`, `scripts/task-profile.sh`;
`mixed-judge` accepted by the scoreboard parser (`harness-report.sh`) and
added to the spawn-log matcher. Sync via `sync-project.sh --update-stock`
picks all of it up; pinned (customized) agent files are listed for
hand-merge instead — run `task-profile.sh inherit` first to take the
fast path.

---

## -4. claude-starter v3.11 → v3.12

The legibility release: the harness's founding principle — model promises
get mechanical backstops — applied to the HUMAN channel for the first
time. During a /task run the human used to see only harness verdicts
("M2 PASS"); what was being built, which judgment calls were made, and
where the run stood lived in subagent contexts and died there. Narration
duties that rest on model diligence erode under token pressure, so v3.12
splits the human channel into a machine-generated skeleton and a minimal,
nagged model remainder.

### What changed, and why

| v3.11 | v3.12 | Reason |
|---|---|---|
| milestone reports were gate verdicts — one bit; the human could neither follow what was being built nor veto a wrong turn before later milestones compounded it | plan format gains a `- demo:` line per milestone (the verify translated to "run X, you will see Y"); executors return the demo as REAL output plus their `[ASSUMED: ...]` interpretation calls (≤3); PASS reports are demo-first, never a bare verdict; a kickoff brief before M1 states what will exist, every demo promise, and the veto contract (one milestone = one commit = cheap rollback until merge) | showing beats describing — real output cannot be narrated over; the promise→demo chain turns plan approval into approving observable claims, and named rollback points convert "I must catch it live" anxiety into cheap after-the-fact review |
| nothing answered "where are we and what is happening" mid-run; transcript narration scrolls away | `tasks/<slug>/STATUS.md`: machine region (position, mermaid map, demo promises, change footprint, last verify tail, `[ASSUMED]` ledger) regenerated by `scripts/task-status.sh` on every real verify run (stop-gate) and resume (session-start); the model owns only §Architecture, with a once-per-session PASS-time `systemMessage` nag while it is still a stub; gitignored like `.gate-cache`; opt-in statusline `scripts/task-statusline.sh` | a live view must not depend on model diligence: everything derivable from plan/spec/gatelog is derived mechanically and self-heals; only what genuinely requires the model (the architecture prose) is left to it — and that residue is nagged, not trusted |
| `[ASSUMED]` existed only at intake; drift checks fired only after `risk: high` and on the L cadence — an all-low/med M task got zero end-to-end; ACs lock function, never direction | spec §Assumptions is the run-long decision ledger (the one section append-only after the freeze; executors report calls, the orchestrator appends); drift check also fires at the M midpoint; the verifier's drift mode judges intent (Goal, Constraints, Out of scope) and audits the ledger for human-vetoable calls; intake always asks the direction question ("what would make you reject this even with every AC green?") | direction drifts in judgment calls, not diffs: only a recorded call can be vetoed, only recorded intent can anchor a drift verdict, and the milestone-boundary veto moments are the value instrument — zero vetoes over many tasks means the mechanism is dead weight (measure before trusting, ADR-017's lesson) |
| task SKILL.md size guard at 11 KB, 166 B headroom | guard at 12 KB (L1-6); the file lands at ~12.1 KB after compensating trims | the new duties are orchestrator-side and must ride the hot path; gutting incident-honed protocol text to fit a round number would trade correctness for cosmetics |

New files: `scripts/task-status.sh`, `scripts/task-statusline.sh`; new
gitignore lines for `tasks/*/STATUS.md` + `tasks/*/.last-verify`; CI
section `L1-19`. Sync via `sync-project.sh --update-stock` picks all of
it up; projects without the new scripts degrade silently (the gate guards
every call).

---

## -3. claude-starter v3.10 → v3.11

The token-diet release. The v3.9 audit priced the harness's steady-state
context costs; v3.11 pays them down architecturally — deletion,
single-sourcing, on-demand loading, warn caps — never by weakening a
mechanism (and never by model routing, ADR-002).

### What changed, and why

| v3.10 | v3.11 | Reason |
|---|---|---|
| every spawned code project paid ~13.1 KB of always-injected surface per session, with the same facts stated in two or three places (injection mechanics ×3, S7 cap ×3, /task protocol re-taught in every template) and 916 B of writer-preamble riding the seed injection forever | single-sourced: injection mechanics live in `INDEX.md` only, the S7 number in its writing-protocol row, the /task protocol in the skill; template task-sections cut to trigger + branch-fact + profile pin; seed preambles compressed to pointer lines. Floor: 13079 → 11422 B (−12.7%); seed `INDEX.md` regains ~820 B of headroom under its 4 KB warn cap | each restated fact was paid two-to-three times every session and could drift independently; the seed INDEX was born at 94% of its own cap — four knowledge-file rows from training projects to ignore the warning channel |
| routine `/wrap` loaded 5045 B of which 56% was task-close-out machinery dormant on the majority (no-task) wrap; `task` SKILL carried ~550 B of subagent rules the agent bodies already enforce | wrap body 2495 B + `wrap/reference.md` read only when `tasks/CURRENT` exists or a friction row is being written (loud do-not-improvise pointer in the body); task SKILL sheds the duplicated downstream rules — the agent bodies are the single source | the majority case paid for the minority path at every load; rules that execute only inside agent contexts belong in the agent bodies that carry them anyway |
| every executor spawn re-read the full raw `plan.md` (uncapped path: ~200 KB est. re-paid across an M task at the recorded 40 KB incident scale); a finished task with `CURRENT` still present kept paying the full task attachment silently; no guard watched the raw plan size | executors receive the armed milestone's FULL plan section in the spawn prompt (authoritative — forward-constraint comments included) and never re-read `plan.md`; session-start nudges all-`[done]`-with-`CURRENT` toward `/wrap`; raw `plan.md` warns past 16 KB | the filtered injection view (v3.9) guarded SessionStart only — the per-spawn full read was the one uncapped token path left, and the artifact that actually hit 40 KB had no eye on it |
| `settings.json` carried `Write(...)` deny rules for gatelog/spawnlog alongside the `Edit(...)` ones — Claude Code matches only `Edit(path)` for file edits and printed a two-line warning about the dead pair in **every** session | the dead `Write(...)` rules are removed; `Edit(...)` covers every file-editing tool (Write included), so protection is unchanged and the per-session warning noise is gone | found by the v3.11 e2e batch: the platform's own warning text names the fix; a dead rule that generates noise trains readers to ignore the warning channel |

---

## -2. claude-starter v3.9 → v3.10

The trust release. A source-verified audit of v3.9 (24 findings) showed the
template advertising protection it did not fully deliver — matcher spellings
that slipped the forbidden-verify gate, a `--local` spawn path that shipped
gitignored credentials, audit rows that went silently missing. v3.10 makes
the guardrails true to their own headers.

### What changed, and why

| v3.9 | v3.10 | Reason |
|---|---|---|
| stop-gate's forbidden-verify matcher was a literal-substring list: the `-fr`, split-flag (`-r -f`) and multi-space spellings of a recursive force delete executed at turn end; bash-guard missed the `+refspec` force-push and the `no-preserve-root` root wipe (deny degraded to a settings.json ask) | one shared pattern source, `.claude/hooks/guard-patterns.sh`, sourced by both hooks: anchored, spelling-tolerant regexes; every denylist entry fixture-tested with a not-executed probe; conservative built-in fallbacks when the helper is absent (partial sync) | two hand-mirrored matcher copies had drifted apart in strength, and the weaker one guarded the more dangerous path — unattended turn-end execution |
| `--local` spawn copied the working tree: gitignored state (`.secrets/` credentials — their designed runtime home since v3.8 — plus local settings overrides) rode into new projects, where inherited ignore rules keep it invisible to `git status` | `--local` copies tracked content only (`git archive HEAD`); non-git template sources fall back to `cp -R` plus a purge of the known leak homes. **Semantic change: uncommitted template edits no longer ride into spawns — commit them first** | the one cross-project credential-leak vector in the audit; committed-content-only is the safe default for a spawn operation |
| after the first integrity interruption of a session, later distinct dark-gate states ended the turn silently with no gatelog row; a stuck milestone appended a fresh `STUCK` row on every stop past the third | log-always / interrupt-once: every integrity detection appends its `INTEGRITY` row (the session marker gates only the stderr interrupt); one `STUCK` row per (session, milestone) — a `PASS` re-arms it, the `systemMessage` keeps repeating | ADR-007's "quiet gatelog provably means clean run" and the v3.9 counted-yield tallies the human reads were both false under the old logging |
| five silent failure modes: no `timeout` binary = verify bound silently void; present-but-non-executable `lint.sh` = lint loop silently dark; `spawnlog` rewritable at commit time while `gatelog` is guarded; `check-state-size` died (errexit) before its own worktree fallback and mislabeled the fallback as staged; the setup-sentinel pattern lived as two hand-synced copies with no equality test | each becomes visible or correct: one-line warnings for missing `timeout` and non-exec `lint.sh` (warning layer, never blocking); `spawnlog` joins the append-only pre-commit guard; `check-state-size` measures staged via `git cat-file -s`, falls back to a labeled worktree measurement; the sentinel lives once in `guard-patterns.sh` with per-token both-layer fixtures | a guard that can go dark without a signal is the exact failure class the stop-gate's integrity layer exists to prevent — the auxiliary guards now meet their own bar |
| only `--update-stock` appended the `synced-to:` stamp, so a default sync that ADDED new-version mechanism files kept the old vintage; GitHub-mode spawns stamped the LOCAL spawner checkout's rev while the clone content came from the server-side template head | any sync whose added+updated count is non-zero stamps (no-op syncs never stamp); GitHub-mode spawns resolve the template head via `gh api` — unresolvable falls back to the local rev explicitly labeled as the spawner-checkout ref | the per-version fleet cells the release gate reads (ADR-007/009) were mixing vintages; a stamp that misstates the mechanism vintage sends stale-spawner debugging to the wrong ref |

Docs got a freshness floor in the same release (the audit's F24): an L1
smoke requires the newest MIGRATION version token to appear in
`README.zh-TW.md`, and both TUTORIALs carry a dated version banner — doc
lag is now visible instead of compounding silently, one release per release.

---

## -1. claude-starter v3.8 → v3.9

v3.9 exists because of one incident shape: a `/task` orchestrator marked a
milestone `[in_progress]`, never spawned its executor, and the gate — which
correctly caught the red verify — blocked once, then let the next stop pass
through silently. The harness *detected* and did not *hand off*; a human
found the stall by hand half a day later. Every v3.9 mechanism is one link
of that chain closed.

### What changed, and why

| v3.8 | v3.9 | Reason |
|---|---|---|
| Stop gate blocks a red verify once, then `stop_hook_active` passes the next stop through silently | counted yields: two red blocks per (session, milestone); the **third** consecutive red stop exits 0 with a `STUCK` gatelog row and a `{"systemMessage"}` the human sees in the UI. `PASS` resets the streak; `/wrap --sweep` stays strict (wrap never wraps red); model-fixable blocks (status corruption, forbidden verify) still block every attempt | "a red gate cannot be narrated over" was prose, not mechanism — the pass-through made it false on the second stop. Three failed attempts = the three-strikes rule: stop resampling, hand off *visibly* |
| `[in_progress]` conflates "armed, executor not yet spawned" with "executor ran, verifying" — indistinguishable after compaction | `spawn-log.sh` (`SubagentStart`, matcher-routed, reads nothing from the payload) appends `ts/milestone/class` rows to `tasks/<slug>/spawnlog` (Edit/Write-denied like gatelog); on red, size-M/L, non-empty spawnlog and no executor row for the armed milestone, the gate redirects to **rung 1** ("spawn the executor") instead of the escalation ladder | the resume path read `[in_progress]` as "step 2 already happened" and skipped the spawn; without spawn evidence the gate's "escalate" advice was actively wrong for never-started milestones |
| full plan.md re-injected every session start / compaction (40 KB on a real L task; the armed milestone was 3.7% of it) | filtered view: header + every heading + verify/risk lines + the full `[in_progress]` section only (same task: 9.4 KB, armed share 16%); self-declares as filtered; warns past 8 KB | the file meant to survive compaction was feeding compaction; the re-anchor needs the current milestone, not 20 milestones of design commentary |
| forward constraints discovered mid-task accumulate in lessons.md (injected every session) | SKILL rule: a discovery constraining a FUTURE milestone is appended, dated, into THAT milestone's plan.md comment block — it resurfaces exactly when the milestone arms | lessons.md is a resident cost paid every session; plan comments are lazy-loaded at the right moment |

Old-Claude-Code safety: on CC versions without the `SubagentStart` event the
spawnlog never materializes, and a gate that sees no spawnlog (or an empty
one) says nothing about spawning — the diagnosis only arms once intake rows
(scout/planner) prove the event fires in this environment.

### Upgrade steps for a v3.8 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

That advances stock `stop-gate.sh` / `session-start.sh` / `spawn-log.sh` /
`settings.json` and the `/task` skill. Customized settings.json: hand-merge
the `SubagentStart` hooks block and the two `spawnlog` deny entries.
Mid-flight `/task`s: the counter starts on the next red stop; spawnlog
starts recording on the next spawn — earlier milestones simply have no rows,
which the diagnosis treats as silence, never as an accusation.

---

## 0. claude-starter v3.7 → v3.8

v3.8 adds the missing "bucket" for credentials. The template protected
secrets by filename pattern (`.env*`, `*.pem`, `id_rsa*`) — enumeration
leaks (`service-account.json`, `kubeconfig`, token files…). `.secrets/` is
the opt-in folder where anything dropped in gets all three protections at
once, with one mental model: **sensitive but Claude-readable →
`.ai_context/private/`; runtime-only, not even Claude → `.secrets/`;
git sees neither.**

### What changed, and why

| v3.7 | v3.8 | Reason |
|---|---|---|
| secrets protected by filename enumeration only | `.secrets/` folder: `settings.json` denies `Read(./.secrets/**)` (root + nested), `bash-guard.sh` downgrades bash access to a confirmation, `.gitignore` ignores contents (contents-form: `.secrets/*` + `!.secrets/.gitkeep` — ignoring the dir itself would make the negation unreachable) | one folder beats a pattern list: opt-in placement is explicit intent, so the deny has ~zero false positives (ADR-011 bar) |
| runtime use undocumented | seed ships `.secrets/.gitkeep`; H1 guidance names it; usage: `GOOGLE_APPLICATION_CREDENTIALS=.secrets/sa.json python app.py` | execution-time reads are the point — the folder is runtime-only, not Claude-readable storage |
| `*.pem` / `id_rsa*` Read-denied but NOT gitignored | both gitignored | closes a v2-era asymmetry |

Honest boundary (unchanged philosophy): the Read-tool deny is hard; the
bash path is an ask-tier tripwire; and code that reads a secret at runtime
can always print it — so the convention includes "don't echo secrets to
stdout". True isolation is the runtime's job (secret managers, sandbox),
not a repo folder's.

### Upgrade steps for a v3.7 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

That installs `.secrets/.gitkeep`, appends the `.secrets/` block to your
`.gitignore` (append-only, project lines untouched), and advances stock
`settings.json` / `bash-guard.sh`. Customized settings.json: merge the two
`Read(...secrets...)` deny entries by hand (sync prints a suggestion when
gatelog/bash-guard wiring is missing; the deny entries ride the same merge).

---

## 1. claude-starter v3.6 → v3.7

v3.7 comes from auditing every prose rule against its mechanism and closing
the gaps that passed the bar (blocking mechanisms require near-zero false
positives against the real workflow and must protect something irreversible
or load-bearing; everything else lands in a warning or the report). Nothing
about the daily loop changes — what changes is what *cannot silently
happen*.

### What changed, and why

| v3.6 | v3.7 | Reason |
|---|---|---|
| force-push / sudo / `rm -rf` in interactive bash guarded by prose only | `bash-guard.sh` (PreToolUse) denies force-push, `sudo`, `rm -rf /` — absolutely, logged to `.ai_context/private/bash-guard.log`; absolute-path `rm -rf` and `.env` access become a confirmation; `settings.json` gains a declarative `ask` tier plus force-push/gatelog `deny` entries | the global git rules had no mechanism exactly where they matter most — permissive/unattended modes; contains-matching beats prefix rules, but it stays a tripwire, not a sandbox |
| append-only files (decisions.md, journal/, scoreboard.csv, friction.csv, gatelog) trusted to discipline | `check-append-only.sh` pre-commit rejects staged edits/deletions of existing lines; `settings.json` denies Edit/Write on `tasks/*/gatelog` | the scoring loop's honesty rests on these files (a fake PASS row could even skip the wrap sweep); corrections are appended, never rewritten. `lessons.md`/`brief.md` stay rewritable — `/wrap` distills them by design |
| a `/task` on a non-task branch ran its verify against the wrong tree, logging junk FAIL rows | any branch other than `task/*` (or main/master, as before) is a blocked INTEGRITY state with a clear reason | better diagnosis than a baffling red gate, and `gate_failures` stats stop being polluted |
| scoreboard rows trusted as /wrap wrote them | `harness-report.sh` `== integrity`: scoreboard↔gatelog mismatches, orphan task dirs, missing PASS/UNARMED evidence, enum violations (human mode only — the 13-column `--csv` contract is untouched) | "computed, never recalled" now includes cross-checking the model-written rows against ground truth |
| INDEX.md size guarded only by template CI; nothing capped bulk pastes | session-start warns when a project's INDEX.md exceeds 4 KB; `check-context-bulk.sh` blocks any staged `.ai_context` file over 100 KB (S2) | the injected-every-session files stay small in *projects*, and dumps get referenced instead of pasted |
| `tests/run.sh` assumed the template repo (spawner/sync present) | template-only sections SKIP gracefully in projects that carry `tests/` (spawns inherit it; sync deliberately never ships it — `tests/` may be *your* test dir) | the suite doubles as the post-sync smoke test where present; synced projects smoke the hooks directly (see upgrade steps) |

### Upgrade steps for a v3.6 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

That installs `bash-guard.sh` and the two new pre-commit scripts, and
advances the stock hooks/report/config. Two things sync will not do to a
*customized* file (it prints suggestions instead):

- **settings.json** — merge by hand: the `PreToolUse` hook block, the
  `ask` tier, and the new `deny` entries (force-push, `tasks/*/gatelog`).
- **.pre-commit-config.yaml** — add the `ai-context-append-only` and
  `ai-context-bulk` hooks, then re-run `pre-commit install`.

Post-sync smoke: if the project carries `tests/run.sh` (spawned from the
template — sync deliberately never ships it, since `tests/` may be your
own test directory), run `bash tests/run.sh`; template-only sections skip.
Otherwise exercise the synced hooks directly:

```bash
printf '{"tool_input":{"command":"git push --force"}}' \
  | bash .claude/hooks/bash-guard.sh; echo "rc=$? (want 2)"
bash .claude/hooks/stop-gate.sh --sweep; echo "rc=$? (want 0)"
bash scripts/harness-report.sh .    # exits 0; prints report or no-data line
```

---

## 2. claude-starter v3.5 → v3.6

v3.6 closes the audit blind spot the first real `/task` run exposed: a task
completed inside ONE turn never armed the Stop gate, so its gatelog was
empty and `gate_failures=0` was vacuous — indistinguishable from an
evidential clean run.

### What changed, and why

| v3.5 | v3.6 | Reason |
|---|---|---|
| all-`[done]` at turn end was an unconditional no-op | zero-stop sweep: the FINAL `[done]` milestone's verify runs if it has no PASS row (its point-in-time is exactly now; red blocks every time, forbidden ops refused as before); earlier rowless `[done]` milestones get an `UNARMED` gatelog row | earlier milestones' verifies are point-in-time gates, not permanent invariants — later work may legitimately supersede them, so honest vacuity is recorded instead of fake evidence or false blocks |
| `/wrap` could delete `CURRENT` in the same turn, bypassing even the wrap-up stop | new `stop-gate.sh --sweep` mode; `/wrap` runs it BEFORE deleting `CURRENT` (finished and abandoned tasks both) | the sweep must be reachable from inside the turn that wraps; abandoned tasks get `UNARMED` evidence for whatever was claimed done |
| `harness-report.sh` gates section: FAIL + INTEGRITY | + `UNARMED rows: N` (human output only — the 13-column `--csv` contract is frozen) | vacuous gates become visible in per-project and fleet reporting without breaking cross-version fleet aggregation |

### Upgrade steps for a v3.5 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

That advances `stop-gate.sh`, `/wrap`, and `scripts/harness-report.sh`.
Nothing else to do: completed task dirs (no `CURRENT`) are never swept, and
the first wrap-up stop of the next task does the right thing on its own.
Historical scoreboard rows written before v3.6 keep their ambiguity — a
`gate_failures=0` from a pre-v3.6 zero-stop run cannot be retro-classified;
read them with that caveat.

---

## 3. claude-starter v3.4 → v3.5

v3.5 adds the scoring side of the loop the scoreboard only collected for:
every row now names the harness version that produced it, harness friction
becomes structured data, and a deterministic report computes the rates —
"does the harness earn its keep" becomes answerable version-over-version
instead of by recall.

### What changed, and why

| v3.4 | v3.5 | Reason |
|---|---|---|
| scoreboard rows didn't say WHICH harness produced them | new `harness` column — `/wrap` fills it from the last `claude-starter@<ref>` line of `.claude/.starter-version`; releases are git-tagged (`v3.3`+) so ref→version mapping is mechanical | an A/B dataset without its treatment variable can't A/B: "did v3.5 lower the gate-failure rate for M tasks?" was unanswerable |
| harness pain lived in journal prose, if anywhere | `.ai_context/friction.csv` (`date,harness,area,severity,summary,ref`; enums `setup\|task\|wrap\|hooks\|sync\|skills\|other` × `blocker\|friction\|papercut`), written by a new `/wrap` step only when something actually misbehaved | prose doesn't aggregate across projects; enum rows do — and non-`/task` friction (setup, hooks, sync) had no channel at all |
| scoreboard.csv had no reader | `scripts/harness-report.sh`: per-(harness, profile, size) outcome cells, gate-failure and escalation rates, duration/intervention medians, INTEGRITY counts, friction matrix; `--csv` emits one aggregate row per version (the fleet-aggregation interface); `/wrap` runs it after appending a row | computed-once, CI-tested numbers beat rates recalled by a model; percentages are suppressed below N=5 and no composite score exists — both on purpose |

### Upgrade steps for a v3.4 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

That advances `/wrap`, ships `scripts/harness-report.sh`, and appends the
`synced-to:` stamp. Then:

1. **Existing `scoreboard.csv`** (if any): append `,harness` to the header
   line. Old rows may stay short — readers treat the missing value as
   `unknown`; backfill only where the vintage is actually known.
2. `friction.csv` needs nothing — `/wrap` creates it on its first real
   entry (no empty stubs).
3. A scoreboard whose header still lacks `duration_min` is pre-v3.4:
   finish section 2's migration first.

---

## 4. claude-starter v3.3 → v3.4

v3.4 closes the milestone gate's remaining silent-failure paths and makes
the scoreboard able to answer its own question ("does the harness earn its
keep?"). Well-formed tasks see no behavior change; malformed task state now
gets caught instead of silently disarming the gate.

### What changed, and why

| v3.3 | v3.4 | Reason |
|---|---|---|
| A status typo (`[done]`+`[pending]`, no `[in_progress]`) only warned at the NEXT session start | The Stop gate blocks it once per session and logs an `INTEGRITY` gatelog row | The typo happens at milestone transitions — mid-session — and left the gate dark until the next session |
| Empty/corrupt `CURRENT`, missing plan.md, heading-less plan.md, verify-less `[in_progress]` milestone: all silent `exit 0` | Each blocks once per session (shared marker) + `INTEGRITY` row; all-`[pending]` (intake pause) and all-`[done]` (wrap-up) stay legitimate no-ops | Every silent disarm made `gate_failures=0` unreadable — clean run or dark gate? Now a quiet gatelog is proof of a clean run |
| "Never run a task on main" was prose | CURRENT + branch main/master blocks once per session | Task-on-main breaks the rollback model and rung-3 worktrees; violation was silent, detection is one git call |
| PASS-cache fingerprinted untracked files by size only | Content hash for untracked files ≤1 MB; larger fall back to size+mtime | A same-size edit could ride a stale PASS — the one violation of ADR "conservative misses OK, stale passes never" |
| gatelog rows: timestamp + milestone + verdict | + the exact verify command enforced (tabs sanitized) | A mid-run weakening of the verify left no trace; now it's on the audit record |
| Verify commands ran whatever plan.md said | Denylist: `sudo` / `git push` / `rm -rf <absolute>` never execute — blocked every time, logged | Verifies run unattended at every turn end, and `--auto` S-tasks have no plan-critic reviewing them |
| SessionStart injected brief + plan + lessons | + spec.md (ACs, constraints, out-of-scope) | S tasks execute in the main context — after compaction the intent lived only in luck; executors re-read spec, the orchestrator didn't |
| scoreboard: `...,interventions,outcome`, outcome wording ad hoc, completed tasks only | + `duration_min` (first→last commit on `task/<slug>`); `outcome` pinned to `success\|failed\|abandoned`; abandoned tasks must write their row too | Without a cost axis and failure rows the A/B dataset was survivor-biased and couldn't answer "earns its keep" |
| Freshness warning keyed on the first date found in state.md | Anchored to the `Last updated:` line (S3's label) | A body date ("ship by 2026-08-01") could shadow the real freshness claim |
| `--update-stock` advanced files but not the provenance stamp | Appends `synced-to: claude-starter@<ref>` to `.claude/.starter-version` | The stamp exists for stale-spawner debugging; it was lying after every sync |

The final review panel's test-integrity lens now also audits
`git log -p -- .ai_context/tasks/<slug>/spec.md` — spec weakening was
invisible to a panel that only reads the current spec (git already stores
the history; the fix is pointing the judge at it).

### Upgrade steps for a v3.3 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

Provably-stock hooks/skills/agents advance automatically. Then:

1. **Existing `scoreboard.csv`** (if any): add the `duration_min` column to
   the header, second-from-last (`...,interventions,duration_min,outcome`),
   and backfill old rows with `?`.
2. Mid-flight tasks need nothing — the integrity checks only fire on
   malformed state, and a well-formed task passes untouched.
3. Note the freshness-warning change: a `state.md` without a labeled
   `Last updated:` line now warns even if a date appears elsewhere (that
   is S3 as written).

---

## A. claude-starter v3.x → v3.3

v3.3 keeps every reliability mechanism and removes structural token waste:
discovery is externalized once per task instead of re-derived per subagent,
ceremony scales with task size, and model-verification depth follows
milestone risk. No model switching is involved anywhere — the harness runs
whatever model the session runs.

### What changed, and why

| v3.0–v3.2 | v3.3 | Reason |
|---|---|---|
| Every subagent re-surveyed the repo | `scout` writes `tasks/<slug>/brief.md` once (M/L tasks); everyone else navigates by it and appends dated corrections | Fresh context exists for judgment independence; facts carry no bias — re-deriving them N× was pure waste |
| Full ceremony regardless of task size | Size recorded in the plan header: **S** plans + executes inline (no spawns), **M** = 1 planner + critic (escalates to 3-lens on repeated structural blockers), **L** = full fan-out | A 2-milestone task paid ~11 spawns of overhead for nothing |
| Model verifier after every milestone + 3-lens panel always | Depth follows `risk:` — low = mechanical gate only, med = light diff review, high = full adversarial; panel reserved for L / any-high. The critic now blocks weak verify commands on `risk: low` | The Stop gate re-runs verify commands for free; buy model judgment only where judgment risk exists |
| Verify re-ran on every turn-end | PASS-cache: unchanged tree (HEAD + diff + untracked sizes) = cached PASS, silent skip | Minute-long test suites were re-running on conversational turns |
| Setup gate keyed on placeholder heuristics | Templates carry a `claude-starter: UNCONFIGURED` sentinel; both hooks key on it (legacy patterns still honored) | Heuristics mis-fire both ways: the research template had a one-line margin, and a literal `<command>` in user content would arm the gate forever |
| `plan.md` header records profile only | `profile … ; size: S \| M \| L`; `scoreboard.csv` gains a `size` column | Size is the second A/B axis the scoreboard needs |
| INDEX.md ~7 KB injected every session | ≤4 KB (mechanism map moved to README §Prose → mechanism); `brief.md`/`lessons.md` capped at 4 KB with warnings | The injection tax is paid every session in every project |

New files: `.claude/agents/scout.md`, `.claude/skills/task/reference.md`
(rung-3 worktree protocol + profile knobs + non-code verify patterns,
loaded on demand instead of resident). Also fixed: status-typo warning
(`[pending]` milestones with no `[in_progress]` = the gate is silently
OFF — session-start now says so), bounded post-edit lint output (tail
-40), nested `.env` read-deny + gitignore, staged-content S7 check.

### Upgrade steps for a v3.0–v3.2 project

```bash
cd <claude-starter>
./sync-project.sh --update-stock <path-to-project>
```

Provably-unmodified stock hooks/skills/agents advance automatically;
customized ones are flagged for hand-merge. Then:

1. `.gitignore` — append the new lines: `**/.env` variants and
   `.ai_context/tasks/*/.gate-cache`.
2. Already-configured projects need nothing else: the sentinel only
   matters for newborn projects, and legacy placeholder detection still
   covers unconfigured pre-v3.3 spawns.
3. An in-flight `/task` keeps running — old plan headers (no `size:`)
   are treated as size L (they were planned under full ceremony);
   `brief.md` appears naturally on the next task.

---

## B. claude-starter v2 → v3

v3 adds the execution harness: long-horizon tasks run as gated milestone
pipelines instead of one heroic context.

### What changed in v3, and why

| v2 | v3 | Reason |
|---|---|---|
| "Verify before claiming done" was a CLAUDE.md contract | **Stop gate** (`stop-gate.sh`): on `/task` runs, the active milestone's verify command must pass before a turn may end | The DoD was the one v2 rule with prose but no mechanism |
| Long tasks ran in one context until it drifted | `/task`: milestone plan → fresh executor context per milestone → adversarial verifier → commit per gate; plan re-injected after compaction | Error compounding is exponential; gate overhead is linear |
| Plans came from a single attempt | Plan fusion: 3 planner lenses + red-team critic + synthesis | Decorrelated candidates + selection beat one-shot planning |
| Stuck = retry harder, or hand back to the human | Escalation ladder: different approach → 3 divergent worktree attempts → reframer (change the problem, not the attempt) → stop | Mechanizes the global three-strikes rule |
| No agents shipped | Functional `/task` crew in `.claude/agents/` (planner, plan-critic, executor, verifier, reframer) | Functional pipeline stages, not role personas; inert unless `/task` runs |
| — | Tier profiles: `opus-tier` / `fable-tier` / `mixed`, detected at intake and frozen per task | One protocol serves both model tiers — reliability core always on, capability-substitution knobs scale |

### Upgrade steps for an existing v2 project

1. **Add the harness files** (add-only, never overwrites):

   ```bash
   cd <claude-starter>
   ./sync-project.sh <path-to-project>
   ```

2. **Apply its suggestions** — for v2 projects that's typically two manual
   merges, because both files already exist and sync never overwrites:
   - merge the `"Stop"` hook block from the template's
     `.claude/settings.json` into yours;
   - diff `.claude/hooks/session-start.sh` against the template's and add
     the active-task plan injection block.

3. **Add the protocol to the project brief** — copy the "Long-horizon
   tasks" section from `templates/CLAUDE.md.code` into your `CLAUDE.md`.

4. Commit: `chore(context): upgrade to claude-starter v3 harness`

---

## C. claude-starter v1 → v2

### What changed in v2, and why

| v1 | v2 | Reason |
|---|---|---|
| Reading protocol was prose in 4 places | `SessionStart` hook injects INDEX+state (incl. after compaction); protocol text lives in `INDEX.md` only | Prose rules decay in long sessions; hooks don't |
| Write-back "as work progresses" | `/wrap` skill + `Next steps` section in `state.md` | Sessions end abruptly; write-back needs a trigger |
| H1 (no secrets) / S7 (5 KB cap) unenforced | pre-commit (gitleaks + size check) + `settings.json` read-deny on `.env*` | Rules that matter get mechanisms |
| `.claudeignore` | removed | Claude Code never read it — decorative |
| One `CLAUDE.md.template` | `templates/CLAUDE.md.{code,research,analysis}` with **Verify** + **Definition of done** | The DoD contract is the single biggest agentic-quality lever; kinds fit non-code work |
| Template infra copied into every spawned project | `start_project.sh` removes infra + generates a real project README | GitHub templates have no `.templateignore`; cleanup is the spawner's job |
| `global-claude/` had to sit next to this repo | vendored at `global/CLAUDE.md`; bootstrap shows diff + backs up before updating | Fresh-machine bootstrap used to fail; Layer 1 had no upgrade path |
| Global rules: pause every ~10 tool calls, etc. | risk-based autonomy rules (see `global/CLAUDE.md` v2) | Old guardrails were written for weaker models and now cost capability |
| Soft rules L2–L4 | renumbered S5–S7 | One contiguous S-series; L-series stays project-side (L1) |

### Upgrade steps for an existing v1 project

1. **Add the mechanisms** (add-only, never overwrites):

   ```bash
   cd <claude-starter>
   ./sync-project.sh <path-to-project>
   ```

2. **Apply its suggestions**, typically:

   ```bash
   cd <path-to-project>
   git rm -f start_project.sh bootstrap-machine.sh MIGRATION.md \
             README.zh-TW.md .claudeignore CLAUDE.md.template
   pre-commit install   # if you use pre-commit
   ```

   (v1's spawner left `CLAUDE.md.template` tracked in every repo — this is
   the moment to drop it.)

3. **Give `CLAUDE.md` a Verify command and a Definition of done** — copy the
   sections from `templates/CLAUDE.md.<kind>` and fill them in. This is the
   highest-value single edit in the whole migration.

4. **Optionally merge `INDEX.md` v2** (schema comment, Mechanisms section,
   journal first-line-summary rule):

   ```bash
   diff <path-to-project>/.ai_context/INDEX.md <claude-starter>/.ai_context/INDEX.md
   ```

   Merge by hand — your registry rows are yours.

5. **If your README is still the claude-starter README**, replace it with a
   real project README (see `templates/README.project.md`).

6. **Update the machine's global layer** (shows a diff, keeps a backup):

   ```bash
   cd <claude-starter> && ./bootstrap-machine.sh --force-global
   ```

7. Commit: `chore(context): upgrade to claude-starter v2 mechanisms`

---

## D. From multi-agent-dev-team to claude-starter

If you have projects using the previous PM/BE/FE/QA + ECC + Discord layout,
this guide walks through migrating them to this architecture.

### What changed, and why

| Old | New | Reason |
|---|---|---|
| `skills/{pm,backend,frontend,qa}/` per project | _(removed)_ | Roles overspecified — only useful for software dev, blocked other use cases. (Task-scoped agents can live in `.claude/agents/` per project when needed.) |
| `!plan / !backend / !frontend / !review / !debate / !summary / !automate` | _(removed)_ | Command router belongs in the skill system, not in CLAUDE.md |
| Discord prefixes, 1500-char limit, emoji conventions | _(removed)_ | Plug-in concern, not architecture |
| `.ai_context/{progress,architecture,api_spec,conventions,discussion_log}.md` (5 fixed files) | `.ai_context/{state.md, decisions.md, knowledge/, journal/, INDEX.md, private/}` | Structure by lifecycle (state vs permanent vs event), not by software role |
| `dev.sh` orchestration script | _(removed)_ | Claude Code's subagent / Task system handles this |
| ECC hard-wired in CLAUDE.md and skills | _(decoupled)_ | If installed, it works; architecture doesn't depend on it |
| PUA inlined as `## High Agency Mode` in CLAUDE.md | optional plugin, offered by bootstrap | Maximum-effort mode shouldn't be the default; v2's DoD + hooks mechanize its useful core |
| One CLAUDE.md mixes philosophy + project + Discord | Layers: global / project / `.ai_context/` / `.claude/` | Separation of concerns |
| `.ai_context/` not in git | `.ai_context/` in git (except `private/`) | Cross-machine continuity, decision history is a feature |

### Migration steps for an existing project

#### 1. Make a backup

```bash
cd <your-old-project>
cp -r .ai_context .ai_context.backup
```

#### 2. Move old files to the new layout

| Old file | New location |
|---|---|
| `progress.md` | Split: current status → `state.md`; resolved tasks → archive into `journal/YYYY-MM-DD-sprint-archive.md` |
| `architecture.md` | Convert each entry into an ADR in `decisions.md` |
| `api_spec.md` | Move to `knowledge/api-spec.md` (no change to content) |
| `conventions.md` | Move to `knowledge/conventions.md` |
| `discussion_log.md` | Split per debate → individual `journal/YYYY-MM-DD-<topic>.md` files |

```bash
mkdir -p .ai_context/knowledge .ai_context/journal .ai_context/private
mv .ai_context/api_spec.md    .ai_context/knowledge/api-spec.md
mv .ai_context/conventions.md .ai_context/knowledge/conventions.md
# state.md, decisions.md, journal/* require manual translation — see below
```

#### 3. Translate `architecture.md` → `decisions.md`

For each design decision in the old `architecture.md`, write an ADR using
the template at the top of `decisions.md`. Number them in the order they
were originally decided.

#### 4. Translate `progress.md` → `state.md` + journal

- **Current sprint / in-progress / TODOs** → `state.md` (`Now` and
  `Next steps` sections)
- **Constraints + Human Feedback sections** → keep as sections in `state.md`
- **Completed work, old sprints** → archive into a single
  `journal/YYYY-MM-DD-pre-migration-archive.md`

#### 5. Add the new files

Copy from claude-starter:
- `.ai_context/INDEX.md`, `state.md` (template), `decisions.md` (template)
- `.claude/` (settings, hooks, wrap skill), `scripts/`,
  `.pre-commit-config.yaml` — or just run `./sync-project.sh <project>`
- `.gitignore` AI additions (append to existing `.gitignore`)

#### 6. Replace the project `CLAUDE.md`

```bash
cp <claude-starter>/templates/CLAUDE.md.code ./CLAUDE.md
# edit: replace {{PROJECT_NAME}}, fill stack/commands/Verify/DoD
```

#### 7. Remove obsolete pieces

```bash
rm -rf skills/                      # role skills (PM/BE/FE/QA)
rm -f  dev.sh                       # orchestration script
rm -rf .ai_context/pua_skill/       # PUA installs as a plugin now, if at all
```

#### 8. Set up the global layer (one-time per machine)

```bash
cd <claude-starter>
./bootstrap-machine.sh
```

#### 9. Verify and commit

```bash
git add -A
git commit -m "chore: migrate to claude-starter layout"
git push
```

Open a new Claude session and confirm:
- the SessionStart hook injects `INDEX.md` + `state.md`
- `state.md` reflects current work
- ADRs in `decisions.md` are findable
- no references to old commands or Discord remain

### Common mistakes to avoid

- **Don't migrate everything blindly.** Old `progress.md` often contains
  noise — fluff updates, resolved bikesheds, stale TODOs. Filter as you go
  (S4: no fluff).
- **Don't keep the role skills "just in case".** If you need agents, write
  task-scoped ones in `.claude/agents/`, not org-chart personas.
- **Don't put `.ai_context/` in `.gitignore` because the old project did.**
  The design intentionally tracks it; audit H1/L1 instead.
- **Don't carry over speculation as fact.** Tag uncertain claims
  `[TENTATIVE]` while translating.
