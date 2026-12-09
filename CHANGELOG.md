# Changelog

What changed for projects that use these rules and skills, newest first. Every commit on `main` is a release (README, "Install"); this file lists the ones that change what a rule or skill asks of a project.

## 2026-12-09

### Added

- Rules `typescript/testing.md` and `go/testing.md`: what a test proves. A test drives a decision with an input and checks the result that depends on it. Not tested: an initial, default or constant value read with no action, a value planted in a fake and read back, an expected value copied from the code. A call is asserted only when it is a command or an adapter's request. TypeScript tests use exact matchers, never `toBeDefined`, `toBeTruthy`, `toBeFalsy`, `not.toBeUndefined` or snapshots. `frontend/testing.md`, `server/testing.md`, `go-server/testing.md` and `go-daemon/testing.md` cite them.
- Skill `auditing-tests`: checks the tests a project already has against these rules. It reports a verdict per test (keep, fix, delete, or move a features hook's decisions) and changes nothing before approval. It applies fixes, moves and deletions in separate commits, and lowers a coverage threshold only in the deletions commit, naming the deleted tests.

### Changed

- `check-pr.sh` (`setting-up-pr-checks`) blocks those matchers, the five snapshot matchers, and `renderHook` in test files under `features/`, on the lines a PR adds to TypeScript test files. A project that runs the check copies the new script, and `typescript/testing.md` (with `frontend/testing.md` in a React app) if it lacks them.
- `frontend/testing.md`: a features hook is never rendered in a test with `renderHook`; its decisions are tested as the plain functions beside it.
- `go/conventions.md` enables testifylint in `.golangci.yml`. Its default checkers reject useless and loose testify assertions, and `assert.NoError` where the test cannot go on (`require-error`). A project adds the line; its tests may need `require` instead of `assert` for errors.
- `reviewing-frontend-changes`, `reviewing-server-changes`, `reviewing-go-changes` and `reviewing-go-daemon-changes` check the same in review.

## 2026-12-04

### Changed

- arthron 2.2 or later, up from 2.1, in `frontend/entity-data-access.md`, `server/adapters.md`, `scaffolding-entity-slices`, `reviewing-frontend-changes`, `reviewing-server-changes` and the README. `scaffolding-entity-slices` stops on a project still on 2.1. On 2.2, a path built from a type parameter (`` `/${R}/{id}` ``) no longer compiles; pass it `as string`.
- `frontend/entity-data-access.md`: a missing, misspelt or extra `pathParams` key on a literal path is a type error, and a path value that is not an id (`undefined`, `null`, an object, `NaN`, `Infinity`) is a `TypeError` before sending. The rule used to say arthron does not type `pathParams`. `URLS` stays `as const` so the paths are literals the check can read. The adapter test still checks each URL, because a call with no `pathParams` compiles and sends the braces. The frontend example builds against arthron 2.2.0.

## 2026-12-03

### Changed

- `frontend/entities.md`: the form schema file is `schema/{d}.schema.ts`; it was `schema/{d}.form.schema.ts`. The `schema/` folder already says what the file is, and an entity has one form schema. `frontend/forms-rhf-zod.md` and `frontend/i18n.md` load on `**/entities/*/schema/*.schema.ts` instead of `**/*.form.schema.ts`, and `scaffolding-entity-slices` writes `schema/user.schema.ts`. A project renames its `*.form.schema.ts` files and the imports that name them.

## 2026-11-18

### Added

- Skill `setting-up-pr-checks` with `check-pr.sh`: a GitHub Actions job runs the script on every pull request. It checks the PR body against the template, the size, and the comments that added lines carry in Go, TypeScript/JavaScript and SQL files. Missing, empty or out-of-order sections, a Verified or Not verified list that is missing or outside Verification, a section over its limit, a backtick reference that does not exist, a comment block over 3 lines and comments over half of the added code lines block the merge (exit 1). A PR over 1,000 changed lines and a sentence over 25 words, in the body or in a comment, only warn (exit 0). A base with no merge base, as in a shallow clone, exits 2. Generated files are left out: lockfiles, Go files with the `// Code generated … DO NOT EDIT.` header, and files marked `linguist-generated` in `.gitattributes`. Tool comments are not counted as comments and do not end a comment block: Go directives, `//nolint`, staticcheck's `//lint:ignore`, `-- +goose`, sqlc's `-- name:`, drizzle's `--> statement-breakpoint`, swaggo's `// @Summary`, linter and coverage switches, test environment and JSX pragmas. A line inside a Go raw string or a template literal is code. `.github/pr-checks.env` changes the numbers. A project adopts the check by running `setting-up-pr-checks`, then marks the `pr-checks` job as required in branch protection.
- Skill `refactoring-go-daemons`: carries out an `auditing-go-daemons` plan one step at a time. Each component gets a characterization test on the old code first, each commit is a move or a change but never both, a commit is `refactor` only when no assertion changed, and each step ends with `reviewing-go-daemon-changes` on its branch.

### Changed

- `git/commit.md`: the first line, type included, is at most 72 characters; it used to be a 50-character summary, which did not say whether the type counted.
- `git/pull-request.md`, section limits: Why is at most 3 paragraphs and 1,500 characters, Changes 3,000, Out of scope & follow-ups and Notes 1,000 each. A section with nothing to say contains `None`; an empty section used to be allowed and now fails the check.
- `git/pull-request.md`, references: a path that contains a `/`, a file name without one (looked up anywhere in the repository), or a plain name, in backticks exists in the repository, at the PR head or its base, and a line number after a path or a file name is within the file. A `.js` name or a dotfile without a `/`, such as `decimal.js` or `.gitattributes`, is not checked, nor are commands, globs, placeholders, dotted names such as `os.Getenv`, names with no lowercase letter such as `NODE_ENV`, host-like paths and ignored paths.
- `git/pull-request.md`, size and sentences: a PR changes at most 1,000 lines, and a larger one says in Notes why it could not be split; a sentence has at most 25 words, from the plain language principles of ISO 24495-1. The check only warns on both and exits 0.
- `go/conventions.md`, `typescript/conventions.md`, `database/conventions.md`: a comment block is at most 3 lines, a comment sits at the line it explains, and a sentence has at most 25 words. Comments are at most half of the code lines a PR adds in Go, TypeScript/JavaScript and SQL files, once comment and code lines together reach 20; blank lines, delimiter-only lines, tool comments and generated files are not counted. Each rule names its language's tool comments, and a tool comment does not end a block. `typescript/conventions.md` now loads for `.mts`, `.cts` and JavaScript files too, and `database/conventions.md` for every `.sql` file, the files the check reads. Longer reasoning goes in the PR body or the commit message. Code that carried longer comments gets them cut or moved. The check warns on long sentences and blocks on the rest.
- `writing-pull-requests`: a new Check step fetches the base and runs `check-pr.sh` on the body file against `origin/<base>` before the PR is created. A section with nothing to say gets `None` where the skill used to accept "deliberately left empty".
- `reviewing-frontend-changes`, `reviewing-go-changes`, `reviewing-go-daemon-changes` and `reviewing-server-changes` fetch the base and run `scripts/check-pr.sh --base "$BASE"` when the project has it, and record its output. Without it they skip the script, and the checklist's comment items follow the project's own `conventions.md`, which may predate the limits.
- `installing-rules`: a project that enforces the PR check in CI gets `git/pull-request.md` from `setting-up-pr-checks`, not from the `git` area, which stays personal.

## 2026-10-28

### Changed

- `frontend/forms-rhf-zod.md`: the submit button is off until the form is valid (`!formState.isValid`) and while the request is pending; it used to stay enabled and show every error when pressed. The reason it is off must be on screen: an empty required field, or an error on a field, with cross-field checks given a zod `path`. `isDirty` still does not disable it. `reviewing-frontend-changes` flags only `isDirty` now.
- The frontend rules are split like `go/` under `go-server/` and `go-daemon/`. `frontend/` keeps what any React app follows, under the same file names; what needs a browser moved, with its wording, to `frontend-web/`: the SPA and Next.js layouts and URL-based routes (`frontend/app.md` → `frontend-web/app.md`), URL state and `useSearchParamState` (`frontend/pages.md`, `frontend/shared.md` → `frontend-web/routing.md`), server components, server prefetching and dehydration (`frontend/react.md`, `frontend/pages.md`, `frontend/shared.md` → `frontend-web/nextjs.md`), Tailwind's `cn()` (`frontend-web/styling.md`), semantic elements and `<button type>` (`frontend-web/accessibility.md`), and jsdom, Testing Library and `userEvent` (`frontend-web/testing.md`). A React or Next.js project copies `frontend-web` beside `frontend`; updating `frontend` alone drops those rules. `installing-rules` copies `typescript` `frontend` `frontend-web` for a React or Next.js app.
- `frontend/entity-data-access.md`: an entity that also keeps data on the device has a local adapter in `infrastructure/db/` and exports both instances. The `entity-infrastructure-internals` rule in `setting-up-architecture-checks` keeps `infrastructure/db/*.table.ts` inside `infrastructure/`.

### Fixed

- `go-daemon/outbound.md` and the `scaffolding-go-daemons` example: a server that kept the stream open and stopped answering held the daemon until TCP gave up. The silence check returned from the writer, but the stream had been opened under the session's context, so the reader stayed in `Recv` and the session never ended. The first goroutine to fail now cancels the stream, and silence is checked in its own goroutine so a blocked `Send` does not stop it. The last backoff wait is cut at `ORPHAN_AFTER`, which could otherwise run about 30 seconds late.

### Added

- `go-daemon` rules for long-running Go programs with no inbound port: `architecture.md`, `runtime.md`, `lifecycle.md`, `outbound.md`, `subprocess.md`, `testing.md`, `contract.md` and `release.md`. They sit on `go/` beside `go-server/`; `installing-rules` copies `go` `go-daemon` for a Go daemon.
- Skills `scaffolding-go-daemons` (with an example daemon that builds, lints and passes its tests), `reviewing-go-daemon-changes`, `auditing-go-daemons` and `upgrading-go-daemons`.
- `frontend-native` rules for React Native and Expo apps: `app.md` (routes in a root `app/`, the app layer in `src/app/`), `platform.md`, `runtime.md`, `styling.md`, `accessibility.md`, `env.md`, `build.md` and `testing.md`. `installing-rules` copies `typescript` `frontend` `frontend-native` for an Expo app, and `reviewing-frontend-changes` checks them.
- `frontend/local-data.md`: data kept on the device through local adapters, the database handle, transactions, React Query over local data, migrations and seeds.
- `database/drizzle.md`: Drizzle with postgres-js for a NestJS server, and its migrations bundled into an Expo app. `installing-rules` copies it beside `database/postgres` for a Drizzle server, and `reviewing-server-changes` checks unnamed columns, moments without a time zone, Drizzle's own constraint names and ids the database makes.

## 2026-10-26

### Changed

- `git/commit.md`: a commit carries a DCO `Signed-off-by` line when the repository requires one, as a DCO check on its pull requests or its contributing guide does. The rule used to leave it out everywhere, which failed those checks.
- arthron 2.1 or later is required by `frontend/entity-data-access.md`, `server/adapters.md`, `scaffolding-entity-slices` and both review checklists. Under 2.0 a response whose status text is not Latin-1 (`500 실패`, under Node) or whose status is past 599 rejected with a `TypeError` or a `RangeError` instead of an `ArthronError`, so `apiErrors` let it through. The rules also point to `node_modules/arthron/llms.txt`.
- `setting-up-architecture-checks`: the dependency-cruiser check is verified to cruise more than 0 modules. With TypeScript 7 and no `@swc/core`, dependency-cruiser 18.7 reads nothing and still passes. The Go architecture test runs with `-count=1`: a cached run passed after a violating file was added.
- `frontend/entities.md`: with zod 4 the email value object is `z.email().brand<'Email'>()`; `z.string().email()` is deprecated there.

### Fixed

- `scaffolding-server-modules` example: two test names held an apostrophe inside a single-quoted string, so `nickname.vo.test.ts` and `user.mapper.test.ts` did not parse.
- `frontend/entity-data-access.md`: when `API_BASE_URL` is a path, `bearerAuth`'s `tokenOrigins` lists `location.origin`; the base URL itself threw a `TypeError`. A refresh request through `httpClient` passes `meta: { bearerAuth: false }`; one sent after an `await` in `refreshFn` hung on a 401.
