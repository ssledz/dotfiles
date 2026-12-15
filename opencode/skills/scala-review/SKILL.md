---
name: scala-review
description: >
  Scala 2.13 code review for merge requests, at three levels: quick (default — single pass
  over the Scala diff), medium (context bundle + 3 parallel bug finders + verification) and
  high (context bundle + 6 finders + independent Oracle review pass + verification). Reviews
  what the current branch changed against dev/main/master and writes a structured markdown
  review to ${SCALA_REVIEW_DIR:-$HOME}/code-reviews/{project}/{branch}.md
  (SCALA_REVIEW_DIR env var, defaults to user home dir).
  Trigger when user says "review merge request", "review MR", "review my branch",
  "scala code review", "/scala-review medium|high", or wants to review Scala changes before
  merging.
---

# Scala 2.13 MR Review Skill

Review what the current branch introduced (vs master/main), find real defects, and write the
findings to `${SCALA_REVIEW_DIR:-$HOME}/code-reviews/`.

Why this shape: one pass over the diff alone misses most bugs. Real defects sit where the
changed code meets unchanged code (callers, config, migrations, serialized formats), and
independent passes with different angles find different bugs. So: gather wide context once,
fan out narrow finders, verify, merge.

## Level

Pick the level from the user's words / arguments. **No level given → `quick`.**

| Level | Words | What runs |
|-------|-------|-----------|
| `quick` (default) | none, "quick", "fast" | Single pass over the Scala diff. Follow [references/quick.md](references/quick.md) **instead of** the steps below, then stop. |
| `medium` | "medium" | Steps 1–4 and 6–9 below, but only finders 1, 2 and 3 (logic, effects, contracts). Step 5 (Oracle pass) skipped. HIGH/MED findings verified. |
| `high` | "high", "full", "thorough" | Everything below: 6 finders, step 5 (Oracle pass), verification. |

Modifier for `high`: "no oracle" / "no code-review" → skip step 5 only.

OpenCode tool mapping used below: subagents = `task` tool (`run_in_background=true`, `load_skills=[]`,
launched in **one message** so they run in parallel; collect with `background_output` after the
completion notification, never poll). Skill dir = `~/.config/opencode/skills/scala-review`.

The rest of this file describes `medium` and `high`.

## 1. Gather git context

```bash
git rev-parse --abbrev-ref HEAD
# project = first path segment after /git/
git rev-parse --show-toplevel | sed 's|.*/git/\([^/]*\).*|\1|'

# Fetch latest remote refs (DO NOT rebase — review the branch as authored)
git fetch origin

# Base: prefer origin/dev (MR target in dsstream repos), then origin/main, then origin/master.
# If the user names a target branch, use that instead.
for b in dev main master; do
  git show-ref --verify --quiet refs/remotes/origin/$b && { echo "origin/$b"; break; }
done || echo "UNKNOWN"

# True fork point. NEVER use origin/master..HEAD directly: if master moved ahead it shows the
# reverse of merged commits.
MERGE_BASE=$(git merge-base HEAD <base>)
```

If base is `UNKNOWN`, ask the user which branch to diff against.

**Fully merged branch:** if `git log ${MERGE_BASE}..HEAD` has 0 commits, review only the tip
commit — substitute `HEAD^` for `${MERGE_BASE}` everywhere below and say so in the review header.

**No git repo:** tell the user to run this from a git repository.

### Write the context bundle

Put everything the finders need in one temp directory so each agent reads files instead of
receiving huge prompts:

```bash
CTX=$(mktemp -d -t scala-review)
# ALL changed files, not only Scala: conf, migrations (cql/sql), json fixtures, proto, yaml, sbt
git diff --stat ${MERGE_BASE}..HEAD                         > $CTX/stat.txt
git diff --name-status ${MERGE_BASE}..HEAD                  > $CTX/files.txt
# -W = whole enclosing function as context, so hunks are readable on their own
git diff -W ${MERGE_BASE}..HEAD -- . ':(exclude)*.lock' ':(exclude)*package-lock.json' > $CTX/diff.patch
git log --format='%h %s%n%b' ${MERGE_BASE}..HEAD            > $CTX/commits.txt
wc -l < $CTX/diff.patch
```

Finders read the **full current version** of each changed file from the worktree themselves;
the diff tells them where to look, not everything there is.

## 2. Gather intent and conventions

Bugs are often a gap between what the ticket asks for and what the code does. Collect, if
available (skip silently on tool error, note "intent: unavailable" in the bundle):

- **MR/PR**: merge/pull request whose source branch is the current branch — GitLab/GitHub MCP tool
  if one is connected, else `gh pr view --json title,body,comments` / `glab mr view` if the CLI
  works (title, description, existing discussion). Save to `$CTX/mr.md`.
- **Ticket**: Jira key from branch name / MR title / commits (e.g. `XD-3965`) — fetch via
  jira-mcp (`skill_mcp` / Jira MCP issue tool, same as the `start-work-on` skill). Save summary,
  description and acceptance criteria to `$CTX/ticket.md`.
- **Conventions**: `AGENTS.md` / `CLAUDE.md` in repo root and in directories of changed files, plus
  per-repo memory `~/git/.memory/<repo-name>` if present; note their paths in `$CTX/conventions.txt`.

## 3. Map changed contracts and their callers

Do this in the main thread (it is cheap and every finder needs it). From the diff, list every
changed or removed:

- public/protected `def`, `class`/`case class` field, trait method, ADT case, `implicit` instance;
- config key (`.conf`, `ConfigSource`, `pureconfig` field names), Kafka topic/key, DB table/column,
  HTTP route, JSON field name, metric name.

For each, grep its use sites outside the diff:

```bash
git grep -n -w '<symbol>' -- '*.scala' '*.conf' '*.sql' '*.cql' '*.json' '*.yaml' '*.yml'
```

Write `$CTX/contracts.md`: one section per changed contract — old vs new shape (one line),
then caller `file:line` list. Mark callers the diff did **not** touch. This file backs the
"Cross-file contract audit" footer of the review; never write that footer without it.

## 4. Run parallel finders

Launch the finders in **one message** with the `task` tool
(`subagent_type="general"`, `run_in_background=true`, `load_skills=[]`), so they run concurrently.
Wait for the completion notification, then collect each with `background_output`.
If a subagent fails to start (e.g. model not found), retry it once with `category="deep"`
instead of `subagent_type`. Each finder gets the same brief header plus its own angle.

**Large diff (> 800 lines of `diff.patch`)**: do not accept partial coverage. Split changed
files into groups of roughly ≤ 600 diff lines (keep a file with its test), and run finders 1
and 4 once per group; the other finders stay whole-diff (their angle is cross-cutting).

### Brief header (same for every finder)

```
You are a senior Scala 2.13 / Typelevel (Cats, Cats Effect, fs2, http4s, circe, doobie, Kafka) engineer
finding DEFECTS in a merge request. Context bundle in <CTX>:
  diff.patch (git diff -W), files.txt, commits.txt, contracts.md (changed contracts + callers),
  mr.md / ticket.md (author intent, may be missing), conventions.txt (AGENTS.md/CLAUDE.md paths).
Repo root: <toplevel>. Read the FULL current version of the files you inspect, and any
unchanged file you need (callers, config, tests). Do not edit anything.
Scala bug checklist: ~/.config/opencode/skills/scala-review/references/scala-checklist.md — read the sections named in
your angle.

Report only issues introduced or made worse by this diff. For each finding output:
  - title: one line
  - file:line  (current version)
  - severity guess: HIGH (wrong result, data loss, crash, outage, security) /
    MED (wrong under realistic conditions, resource/perf degradation, broken contract for some
    callers) / LOW (edge case, maintainability risk) / INFO
  - failure scenario: concrete input/state → what happens → why it is wrong. REQUIRED for
    HIGH/MED/LOW. If you cannot write one, it is not a finding (INFO at most).
  - evidence: the lines (quote) and any caller/config you checked
  - fix: short prose or snippet
Do not report: pure formatting, things scalafmt/scalafix/compiler warnings catch,
pre-existing issues the diff does not touch. Return "NO FINDINGS" if none. Max 10 findings,
most severe first.
```

### Angles

1. **Logic and edge cases** — read every changed hunk line by line against the full file.
   Empty / `None` / single-element / duplicate inputs, boundaries (`<` vs `<=`, inclusive
   time ranges), wrong default, inverted condition, wrong variable, ordering assumptions,
   behaviour vs ticket acceptance criteria. Checklist §4, §6.
2. **Effects, concurrency, resources** — Cats Effect semantics of every changed effectful
   expression: eager vs suspended, effects built but not sequenced, `Ref` races, fibers,
   `Resource` lifetimes, cancellation, blocking, unbounded parallelism, streams. Checklist §1, §3.
3. **Cross-file contracts** — start from `contracts.md`. For each changed contract, open the
   callers the diff did not touch and decide whether they still behave correctly (semantics,
   not just compilation). Check config ↔ `reference.conf`/`application.conf`/helm, JSON format
   backward compatibility with payloads already in Kafka/DB/clients, migrations ↔ code,
   circe codec derivation/`Configuration` changes, implicit resolution changes, metrics/log
   names. Checklist §5.
4. **Failure paths** — for every effect in the diff ask "what if this fails / times out /
   is retried / runs twice / the process dies here?". Swallowed errors, error turned into
   default, retries of non-idempotent ops, partial state, Kafka offset commit vs processing
   order, logging (missing on final failure, ERROR spam per retry). Checklist §2, §5 (Kafka).
5. **Tests** — do tests exercise the changed behaviour and would they fail if the change were
   reverted or broken? Vacuous assertions, effects never run, over-permissive stubs, golden
   files rewritten with the code, missing test for a new branch. Report only gaps that hide a
   plausible bug in *this* diff. Judge against the repo's test conventions (checklist §7
   intro; authie-style suites). Checklist §7.
6. **Idiom and design** (cap severity at LOW; INFO by default) — Cats type class usage
   (hand-rolled `traverse`/`foldMap`/`Semigroup`), `F[_]: Sync` vs concrete `IO`, tagless final
   algebras, ADT modelling, `var`/`null`/mutable collections, side-effecting constructors,
   naming and structure, simpler types/constraints. Only things a senior Typelevel engineer
   would actually raise in review.

## 5. Independent Oracle review pass

Level `high` only (unless "no oracle"): in the **same message** as the finders, launch
`task(subagent_type="oracle", run_in_background=true, load_skills=[])` with the brief header
above plus: "No fixed angle — review the whole diff as a senior Typelevel reviewer would and
report the most severe defects." Keep its findings (file, line, summary, failure scenario) as an
extra finder with source `oracle`. Collect it before writing the review — never cancel it.

If it fails or is unavailable, continue without it and note "oracle: not run" in the review header.

## 6. Dedupe and verify

1. **Dedupe** across all finders and the Oracle pass: same root cause at the same location =
   one finding; keep the best failure scenario, union the sources (e.g. `logic, oracle`).
   Two findings at different call sites of the same root cause = one finding listing both.
2. **Verify every HIGH and MED finding** with independent `task` calls
   (`subagent_type="general"`, `run_in_background=true`, `load_skills=[]`), in one message, grouping findings by file (≤ 4 findings per verifier, ≤ 8 verifiers; above that,
   verify HIGH first and mark leftover MED as `UNVERIFIED`). Verifier brief:

   ```
   Adversarially verify these code-review findings for <repo> (context bundle <CTX>).
   For each: read the code at file:line, the full function, its callers and any config/test
   referenced. Try to REFUTE the failure scenario: is the input/state reachable? Is it
   handled elsewhere (caller, middleware, validation, type)? Is it pre-existing (not
   introduced by diff.patch)? Do not trust the finder's quotes — re-read the code.
   Return per finding: CONFIRMED | PLAUSIBLE | FALSE, corrected severity, one-line reason,
   and corrected file:line if it was off.
   ```

3. Drop `FALSE`. Keep `CONFIRMED` as is. Keep `PLAUSIBLE` but label it in the review. Apply the
   verifier's severity. LOW/INFO findings are not verified; drop any that is obviously wrong
   after a quick look at the line.

## 7. Gather commits metadata

```bash
git log ${MERGE_BASE}..HEAD --oneline | wc -l | tr -d ' '            # commit count
git log ${MERGE_BASE}..HEAD --oneline | tail -1 | cut -c1-8          # oldest
git log ${MERGE_BASE}..HEAD --oneline | head -1 | cut -c1-8          # newest
git diff ${MERGE_BASE}..HEAD --name-only -- '*.scala' '*.sbt' '*.sc' | wc -l | tr -d ' '   # Scala files
git diff ${MERGE_BASE}..HEAD --name-only | wc -l | tr -d ' '         # all files
```

## 8. Write the review document

Output path:
- `project` = first path segment after `/git/` in the git toplevel path
- `branch-name` = current branch with `/` replaced by `-`, leading `-` stripped
  (`feature/XD-123-add-feature` → `feature-XD-123-add-feature`)
- `REVIEW_ROOT="${SCALA_REVIEW_DIR:-$HOME}"` — base dir from env var `SCALA_REVIEW_DIR`,
  defaulting to the user home dir (resolve via `echo "${SCALA_REVIEW_DIR:-$HOME}"`)
- `${REVIEW_ROOT}/code-reviews/{project}/{branch-name}.md`
  (`mkdir -p` the directory). If the file exists, this is a new round: read it first, do not
  repeat findings that were fixed, and say "Round N" in the header note.

Use this exact structure:

```markdown
# {TICKET} Code Review
**Branch:** {original-branch}
**Reviewer:** Sławomir Śledź
**Date:** {YYYY-MM-DD}
**Commits:** {N} ({oldest-hash}…{newest-hash})
**Scope:** {N Scala files changed} ({M files total})
**Level:** {medium | high}
**Passes:** finders {list run}{, split into K groups}; oracle {run | not run}; {V} findings verified

> {Optional notes: intent source (MR/ticket or "unavailable"), fully-merged branch, review round,
> anything not covered and why.}

---

## Summary

| # | Sev | File | Summary | Verdict |
|---|-----|------|---------|---------|
| 1 | 🔴 HIGH | `File.scala:line` | One-line description | ✅ confirmed |
| 2 | 🟡 MED  | `File.scala:line` | One-line description | ❔ plausible |
| 3 | 🔵 LOW  | `File.scala:line` | One-line description | — |
| 4 | ℹ️ INFO | `File.scala`      | One-line description | — |

---

## 🔴 High

### 1. Issue title

**File:** `full/package/path/File.scala:line`
**Found by:** {logic | effects | contracts | failure-paths | tests | idiom | oracle}, …
**Verdict:** ✅ Confirmed — {verifier's one-line reason}

**Failure scenario:** concrete input/state → what happens → why it is wrong.

Detailed description of the problem and why it is dangerous.

**Fix:**
```scala
// idiomatic solution
```

---

## 🟡 Medium

*(same format)*

---

## 🔵 Low

*(same format; Verdict line omitted)*

---

## ℹ️ Info

*(same format; Failure scenario optional)*

---

## Cross-file contract audit

| Contract | Change | Callers outside diff | Status |
|----------|--------|----------------------|--------|
| `Foo.bar` | added param `limit: Int = 100` | `Baz.scala:42`, `Qux.scala:17` | ✅ OK / ⚠️ see #2 |
| `auth.jwt.ttl` | renamed from `auth.jwt-ttl` | `reference.conf:12` | ⚠️ see #1 |

*(Built from step 3. If no public contract changed, write "No public contracts changed.")*
```

**Rules:**
- `{TICKET}` = uppercase ticket ID from branch name, else MR title, else branch name.
- Omit severity sections with no findings. If no findings at all, write "No issues found."
  after the Summary table (keep the contract audit section).
- Summary rows ordered HIGH → MED → LOW → INFO; numbering sequential across severities and
  matching section headings.
- File paths: full path as in the diff, with the line in the current version.
- Never claim something was checked unless a step actually checked it.

## 9. Clean up and report

`rm -rf "$CTX"`. Report to the user:
- the full output path;
- count by severity, and how many confirmed / plausible;
- how many findings came only from the Oracle pass vs only from the finders (helps tune the skill);
- one-sentence overall verdict.
