---
name: auditing-tests
description: Use when checking the tests a project already has against the testing rules — tests written before the rules, a coverage number that seems high for what the suite catches — or when asked which tests prove nothing.
---

# Auditing tests

Checks every test in a project or folder against `rules/typescript/testing.md` and `rules/go/testing.md`, then applies the verdicts the user approves. `check-pr.sh` and the review skills see only a diff; this skill reads what is already there.

The rule files named here are in the project's `.claude/rules/{area}/` (`rules/go/testing.md` is `.claude/rules/go/testing.md`). When the project lacks one, read the copy that ships with this skill, in the `rules/` folder two levels above this skill's folder, and say in your report that the project does not have it; the `installing-rules` skill copies it in.

## Steps

1. **Scope.** The folder the user names, or the repository root. From it, list the test files and count them:
   ```bash
   git ls-files -- '*.test.ts' '*.test.tsx' '*.test.mts' '*.test.cts' '*.test.js' '*.test.jsx' | wc -l
   git ls-files -- '*_test.go' | wc -l
   ```
   When there are more tests than you can read in this session, audit one folder now and list the others in the report. Done when the folder and both counts are written down.

2. **Rules.** Read `typescript/testing.md` and `go/testing.md` for the stacks in scope, and the stack's own testing rule (`frontend/testing.md`, `server/testing.md`, `go-server/testing.md`, `go-daemon/testing.md`). Done when each is read, from the project or from the shipped copy.

3. **Baseline.** Run the tests and the coverage before anything changes, with the project's own commands (a `coverage` script, a Makefile target). Without one: `npx vitest run --coverage` when `package.json` has `@vitest/coverage-v8` or `@vitest/coverage-istanbul`, and in each Go module `C=$(mktemp); go test -coverprofile="$C" ./... && go tool cover -func="$C" | tail -1`. Write down the test count, the coverage per stack and each configured threshold. No coverage tool means no comparison; say so and go on. A failing test is reported first, and step 7 does not run until the suite passes. Done when every number is written down with the command that produced it.

4. **Mechanical checks.** Run these from the folder in scope. Each prints only candidates:
   ```bash
   t() { git ls-files -z -- '*.test.ts' '*.test.tsx' '*.test.mts' '*.test.cts' '*.test.js' '*.test.jsx' | xargs -0 grep -nE "$1" /dev/null; }
   t '\.(not\.toBeUndefined|toBeDefined|toBeTruthy|toBeFalsy)\('   # a matcher that checks nothing exact (typescript/testing.md)
   t '\.(toMatchSnapshot|toMatchInlineSnapshot|toMatchFileSnapshot|toThrowErrorMatchingSnapshot|toThrowErrorMatchingInlineSnapshot)\('   # a snapshot (typescript/testing.md)
   git ls-files -z -- ':(glob)**/features/**/*.test.ts' ':(glob)**/features/**/*.test.tsx' | xargs -0 grep -nE '(^|[^A-Za-z0-9_$])renderHook *[(<]' /dev/null   # a features hook rendered in a test (frontend/testing.md)
   git ls-files -- '*.snap'                                                           # snapshot files (typescript/testing.md)
   golangci-lint run --no-config --enable-only testifylint --max-issues-per-linter=0 --max-same-issues=0 ./...   # testify assertions (go/testing.md); in each Go module
   ```
   The golangci-lint flags are all needed. The project's `.golangci.yml` may leave testifylint out, or hide old code with `issues.new-from-rev`; `--no-config` skips it. Without the two `max` flags, golangci-lint prints three issues with the same text and drops the rest. When test files carry `//go:build` lines (`git ls-files -z -- '*_test.go' | xargs -0 grep -l '^//go:build' /dev/null`), add `--build-tags` with their tags. Done when every command has run and its hits are counted.

5. **Verdicts.** Read every test: each `it`, each `t.Run`, each case of a table that proves something different. Give it one verdict:

   | Verdict | When |
   |---|---|
   | keep | It drives a decision with an input and checks the exact result |
   | fix | It drives a decision, but the assertion is loose: a step 4 hit, or an expected value copied from the code |
   | delete | It drives no decision: an initial, default or constant value read with no action, a value a fake returned that the code only forwarded, a query's call asserted, a test of code that only forwards |
   | move | A features hook rendered with `renderHook`: its decisions move to exported plain functions beside it, each with its own test, and the rendering test is deleted |

   A test that is loose and drives no decision is deleted. Done when every test in scope has a row in the table of step 6, and every step 4 hit belongs to a row.

6. **Report, then stop.** Write it in the user's language, in this order:
   1. the scope, the counts, and the rules read (and which came from the shipped copy)
   2. the baseline from step 3, each number with its command
   3. the step 4 commands, each with its number of hits
   4. the verdict table, one row per test: `file:line | test | decision it drives | bug it catches | verdict | rule`; a row with no decision says "none"
   5. the commits step 7 would make
   6. "Outside this audit": what you noticed that no row covers, such as a missing test or a lint or coverage setting

   Nothing in the project changes before the user approves. The user may approve some rows; the others are listed as declined. Done when the report is shown and the user has answered.

7. **Apply.** Only approved rows change, in this order, one commit each, with messages that follow `rules/git/commit.md`:
   1. `test:` the fixes: each assertion rewritten with the exact value; no other test changes.
   2. `refactor:` per hook moved: the plain functions, the hook calling them, and their tests.
   3. `test:` the deletions, with each `.snap` file no test still uses.

   The suite passes after each commit. A fixed assertion that fails has found a bug: revert that row, keep the code as it is, and report it. Tests the report found missing, and lint or coverage settings, stay in "Outside this audit". Done when each approved row is in its commit and the suite passes at each.

8. **Coverage after.** Rerun the step 3 commands. When a threshold now fails, set it just below the new value in the deletions commit, and its body names the deleted tests as the reason (`rules/frontend/testing.md`, "Coverage"). Coverage `include` and `exclude` do not change: a narrower scope would hide what the deletions removed. Done when the report adds the commits (hash and message), the test count and coverage before and after per stack, and each threshold changed.

## Common mistakes

| Mistake | Fix |
|---|---|
| `golangci-lint run` with the project's config | `--no-config --enable-only testifylint` and both `max` flags; the config can hide every old issue |
| A move marked optional | `rules/frontend/testing.md` keeps hook decisions in plain functions; the move is the verdict |
| Fixes, deletions and a move in one commit per file | One commit per kind, in the order of step 7 |
| New tests written while fixing | A missing test goes in "Outside this audit" |
| A threshold lowered together with a coverage scope change | Scope stays; the deletions commit lowers the threshold and names the deleted tests |
