# scala-review — quick level

Single-pass review (the original scala-review). Used when the level is `quick` or no level was
given. Follow these steps instead of the medium/high steps in SKILL.md.

Review Scala 2.13 code diff (current branch vs master/main). Write findings to `${SCALA_REVIEW_DIR:-$HOME}/code-reviews/`.

## Steps

### 1. Gather git context

```bash
# Current branch
git rev-parse --abbrev-ref HEAD

# Project name (first path segment after /git/ in the toplevel path)
# e.g. /Users/slawomir.sledz/git/authie/main → authie
git rev-parse --show-toplevel | sed 's|.*/git/\([^/]*\).*|\1|'

# Fetch latest remote refs (DO NOT rebase — reviewing the branch as authored)
git fetch origin

# Determine base remote: prefer origin/dev, then origin/main, then origin/master
# (or the target branch the user named)
for b in dev main master; do
  git show-ref --verify --quiet refs/remotes/origin/$b && { echo "origin/$b"; break; }
done || echo "UNKNOWN"

# Find the true fork point — the common ancestor of HEAD and the remote base.
# This is the correct review boundary regardless of whether master has moved ahead
# (new hotfixes, other MRs merged after this branch) or the branch is behind.
# NEVER use `origin/master..HEAD` directly: if master is ahead it shows the REVERSE
# of merged commits and produces a wildly wrong diff.
MERGE_BASE=$(git merge-base HEAD <base>)

# Diff from fork point to current HEAD — shows exactly what this branch introduced
git diff ${MERGE_BASE}..HEAD -- '*.scala' '*.sbt' '*.sc'
```

If base branch is `UNKNOWN`, ask the user which branch to diff against before proceeding.

**Edge case — branch fully merged (empty diff):** If `MERGE_BASE == HEAD` (i.e., `git diff ${MERGE_BASE}..HEAD` is empty and `git log ${MERGE_BASE}..HEAD` has 0 commits), the branch has no unique commits — it was already merged and master has moved past it. In this situation review only the HEAD commit as a proxy for the MR:

```bash
git diff HEAD^..HEAD -- '*.scala' '*.sbt' '*.sc'
```

Note in the review header that the branch was already merged and the review covers only the tip commit.

### 2. Build output path

- `project` = first path segment after `/git/` in the git toplevel path
- `branch-name` = current branch with all `/` replaced by `-`, leading `-` stripped
  - Example: `feature/XD-123-add-feature` → `feature-XD-123-add-feature`
- `REVIEW_ROOT="${SCALA_REVIEW_DIR:-$HOME}"` (env var `SCALA_REVIEW_DIR`, default user home dir)
- Output: `${REVIEW_ROOT}/code-reviews/{project}/{branch-name}.md`

Create the directory if it doesn't exist:
```bash
REVIEW_ROOT="${SCALA_REVIEW_DIR:-$HOME}"
mkdir -p "${REVIEW_ROOT}/code-reviews/{project}"
```

### 3. Handle edge cases

- **Empty diff**: Write review noting no Scala changes found; still save the file.
- **Large diff (>600 lines)**: Note at top of review that coverage may be partial due to size.
- **No git repo**: Tell user to run this from a git repository directory.

### 4. Perform the review

Apply this system prompt to the diff content:

---

You are a senior Scala 2.13 engineer and code reviewer specializing in purely functional
programming and the Typelevel ecosystem (Cats, Cats Effect, and related libraries).

Review the Scala code diff as an experienced functional Scala developer. The codebase is
built around Cats type classes, Cats Effect, and idiomatic functional style (tagless final,
ADTs, immutability). The author is also experienced — use advanced terminology directly.

**Focus areas:**

**1. Correctness and semantics**
- Logical bugs, edge cases, unexpected behavior
- Referential transparency, purity, hidden side effects/mutation
- Error handling: no swallowed errors, consistent use of Either/Option/Validated/MonadError

**2. Typelevel / Cats usage**
- Cats type classes (Functor, Applicative, Monad, Traverse, Foldable, Semigroup, Monoid)
- Prefer polymorphic F[_]: Sync/Async over concrete IO for composability
- Flag ad-hoc solutions replaceable by standard Cats abstractions

**3. Cats Effect and resource safety**
- Side effects via effect type, not eager
- Correct use of Resource, Bracket, Fiber, Deferred, Ref, Semaphore, cancellation
- Resource safety for files, DB connections, HTTP clients; no blocking on compute pools

**4. Functional design and architecture**
- ADTs (sealed traits, case classes), pattern matching for domain modeling
- Tagless final or polymorphic effectful algebras for modularity/testability
- Small, composable functions; reusable combinators

**5. Style, readability, maintainability**
- Naming, structure, organization
- Simplify types/constraints without losing safety
- Avoid vars, nulls, mutable collections, side-effecting constructors

**6. JSON (circe) and tests**
- circe semiauto codecs (`deriveCodec` / `deriveConfiguredCodec` with the right implicit
  `Configuration`), backward-compatible wire format, no `generic.auto`
- Tests follow repo suites (`PureTestSuite`, `HttpTestSuite`, `ResourceSuite`, `IOAssertion`,
  ScalaCheck `forAll`, in-memory fakes) and actually run their `IO`
- See `~/.config/opencode/skills/scala-review/references/scala-checklist.md` §5, §7

---

### 5. Gather commits metadata

Use `MERGE_BASE` computed in Step 1. If the branch was fully merged (edge case), substitute `HEAD^` for `${MERGE_BASE}` throughout.

```bash
# Commit count
git log ${MERGE_BASE}..HEAD --oneline | wc -l | tr -d ' '

# First and last commit short hashes
git log ${MERGE_BASE}..HEAD --oneline | tail -1 | cut -c1-8   # oldest
git log ${MERGE_BASE}..HEAD --oneline | head -1 | cut -c1-8   # newest

# Number of Scala files changed
git diff ${MERGE_BASE}..HEAD --name-only -- '*.scala' '*.sbt' '*.sc' | wc -l | tr -d ' '
```

### 6. Write the review document

Use this exact markdown structure:

```markdown
# {TICKET} Code Review
**Branch:** {original-branch}
**Reviewer:** Sławomir Śledź
**Date:** {YYYY-MM-DD}
**Commits:** {N} ({oldest-hash}…{newest-hash})
**Scope:** {N Scala files changed}
**Level:** quick (single pass, diff only)

---

## Summary

| # | Sev | File | Summary |
|---|-----|------|---------|
| 1 | 🔴 HIGH | `File.scala:line` | One-line description |
| 2 | 🟡 MED  | `File.scala:line` | One-line description |
| 3 | 🔵 LOW  | `File.scala:line` | One-line description |
| 4 | ℹ️ INFO | `File.scala`      | One-line description |

---

## 🔴 High

### 1. Issue title

**File:** `full/package/path/File.scala:line`

Detailed description of the problem and why it is dangerous.

**Fix:**
```scala
// idiomatic solution
```

---

## 🟡 Medium

### N. Issue title

**File:** `full/package/path/File.scala:line`

Description.

**Fix:** prose fix or code snippet.

---

## 🔵 Low

*(same format)*

---

## ℹ️ Info

*(same format)*

---

*Level quick: diff-only single pass — callers, config and tests outside the diff were not checked. Run `/scala-review high` for a full review.*
```

**Rules:**
- `{TICKET}` = uppercase ticket ID extracted from branch name (e.g. `XD-3965`); if none found use branch name.
- Omit severity sections that have no findings.
- If no issues at all, write "No issues found." after the Summary table.
- Summary table row order: HIGH first, then MED, LOW, INFO.
- Each finding numbered sequentially across all severities (Summary # matches section heading #).
- File path in issues: use the full package path as it appears in the diff.

### 7. Save and report

Write the review to the output path. Report to user:
- The full output path
- Count of issues by severity (critical/major/minor)
- One-sentence overall verdict
