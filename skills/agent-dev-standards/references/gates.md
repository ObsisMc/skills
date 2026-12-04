# Gates: what the checks, the entry point, the CI, and the hooks must do

This file is a specification, not an implementation. Write the scripts in the language and convention the target repo already uses for scripting (see `stack-research.md`); if it has none, pick the lowest-dependency option available on the developer machines and the CI runners, and record the choice in the report. The names below are contracts — `AGENTS.md`, `CONTRIBUTING.md`, the PR template, and the postmortem convention refer to them.

## Conventions every verify script follows

- One invariant per script, named `verify-<the-thing-checked>`; **file name = command name = gate name**.
- Exit non-zero on violation. Failure output names the offending path **and the fix command**.
- Configuration at the top of the file or in a sibling data file, never buried in the body. A script that still holds a placeholder refuses to run and says which one.
- Deterministic and fast; anything slow or network-bound is a CI job, not a verify script.
- Range-based scripts accept the range as an argument and default to `<base-ref>...HEAD`.
- Each script has a way to be proven: a dry-run mode or a range argument you can point at a scratch commit that plants the violation.

## The verify scripts

Implement each of these. Add more only when the survey shows a repo-specific invariant worth a gate.

### `verify-module-readmes`

**Invariant**: every module directory in the module registry has a `README.md` containing every required heading.
**Config**: the module registry (one directory per line, the list confirmed in the interview); the required-heading list (must match the *(required)* headings in `templates/module-README.md`, exact English wording, because translated pairs translate the body, not the anchor).
**Failure output**: `path/README.md: missing heading "## X"` or `path/: no README.md`, plus the template path to copy from.
**Prove it**: remove one required heading on a scratch branch; expect red.

### `verify-md-links`

**Invariant**: every relative link and image reference in tracked Markdown files resolves to an existing file (anchors optional; report them only if you also parse headings).
**Config**: none, or an ignore list for generated docs.
**Failure output**: `file.md:line: broken link → target`.
**Prove it**: point one link at a missing file.

### `verify-doc-pairs <range>`

**Invariant**, two parts:
1. *Docs move with code (strict mode)*: for each module in the registry, if a code file under it changed in the range, its `README.md` changed in the same range. Bypass only through an explicit signal (an environment variable set by CI from a PR label whose name the interview fixed, default `docs-not-needed`), and print that the bypass was used.
2. *Translated pairs*: for each configured language, if `X.md` changed then `X.<lang>.md` changed, and vice versa.
**Config**: pair languages; strict on/off; bypass variable name; a code-file exclude pattern (tests, fixtures, generated files).
**Failure output**: `module/: code changed (n files) but README.md did not — update it or set <bypass> with a reason`; `docs/x.md changed but docs/x.<lang>.md did not`.
**Prove it**: change one source file without its README; change one doc without its pair.

### `verify-agents-md-budget`

**Invariant**: the root `AGENTS.md` is within its line and word ceilings (defaults 120 lines / 1,200 words; the interview may change them).
**Config**: `MAX_LINES`, `MAX_WORDS`.
**Failure output**: current figures, the ceilings, and the order of remedies: relocate → condense → raise the ceiling with a reason in the PR.
**Prove it**: pad the file past the ceiling.

### `verify-decision-format`

**Invariant**: every record in the decisions directory follows `templates/decisions-README.md`:
1. *Name*: `YYYY-MM-DD-<slug>.md` with a slug unique across all records, and the date equal to the header's *Date*; legacy numbered names are accepted only for the frozen set the README lists.
2. *Header*: the five fields (*Status*, *Date*, *Deciders*, *Scope*, *Relations*) are present; *Status* and *Scope* take only configured values; *Relations* parses.
3. *Body*, for dated records: every heading the *Required sections* paragraph requires for the record's status is present and every heading it forbids for that status is absent; *Decision* contains at least `### D1`; *Invariants* is numbered 1, 2, 3 …; *Considered options* is a table with a *Strengths* column; *Revisit when* is non-empty; in an `implemented` record, every line under *Verification → Pending* is a manual line linking an existing file or a waiting line naming an existing record. Frozen legacy records only need their original context and alternatives sections.
4. *Relations agree*: every `supersedes X` has the matching `superseded by` on X (and the same part, for partial supersession), and vice versa; *Status* is `superseded` exactly when the record is wholly superseded; every referenced record exists.
5. *Current decisions is current*: the *Current decisions* section of `docs/architecture.md` links no record whose status is `superseded` or `deprecated`.
**Config**: decisions directory; scopes; the frozen legacy list; and, copied word for word from `templates/decisions-README.md` as written into the repo: the status values from its *Status and lifecycle* table, the required and forbidden headings per status from its *Required sections* paragraph, the header field names and the relation keywords. When the README is translated, this configuration is translated with it.
**Failure output**: `docs/decisions/<file>: <what is missing, forbidden for this status, or which relation disagrees>`.
**Prove it**: an `accepted` record without *Rollout*; an `implemented` record that still has *Acceptance criteria*, or lacks *Verification*; a *Pending* manual line whose checklist link is missing or broken, and a waiting line naming an unknown record; no `### D1`; misnumbered invariants; an options list instead of a table, or a table without *Strengths*; an unknown status; a new numbered file; `supersedes X` without touching X; a record linked from *Current decisions* marked superseded.

### `verify-decision-index`

**Invariant**: the index between the markers in `docs/decisions/README.md` equals what the generator produces from the records and the invariant tags — status, scope and implementation progress cannot be hand-edited or go stale.
**Config**: the README path and its markers; the generator command (`<<task-runner>> decision:index`), which lives beside the verify scripts and shares their parser.
**Failure output**: `docs/decisions/README.md: index is out of date` plus the generator command.
**Prove it**: add a record without regenerating; add an invariant tag to a test without regenerating.

### `verify-decision-tags`

**Invariant**: every `[decision:<slug>#<n>]` tag in a test file or verify script names an existing dated record and one of its numbered invariants. Prototype and spike directories are not scanned, and tags there do not count toward implementation.
**Config**: the tag pattern; the scanned file globs; the excluded directories.
**Failure output**: `<file>:<line>: [decision:<slug>#<n>] — <record> has no invariant <n>` (or names no record).
**Prove it**: tag a test with an invariant number the record does not have, and with an unknown slug.

### `verify-decision-immutable <range>`

**Invariant**: for each record that existed at the base of the range:
- status `proposed` at the base: anything may change;
- status `accepted` or `implemented` at the base: the frozen sections (*Decision drivers*, *Invariants*, *Considered options*) are unchanged; the header and every other section may change;
- status `rejected`, `deprecated` or `superseded` at the base, and every frozen legacy record: the body is unchanged; only the *Status* and *Relations* lines may change;
- a record that left `proposed` is not deleted.
Bypass only through an environment variable set by CI from a PR label (default `decision-amend`), and print that the bypass was used. Compare against the working tree so a local run sees uncommitted edits.
**Config**: decisions directory; the frozen section headings and the fully frozen statuses (from the README's *Status and lifecycle* table); bypass variable name.
**Failure output**: `<file>: <section> changed after acceptance — supersede it with a new record, or use <label> with a reason`.
**Prove it**: on a scratch branch commit an accepted record, then edit an invariant (red), edit a considered option (red), edit *Decision* and the status line (green); commit a rejected record and edit its body (red); delete an accepted record (red).

### `verify-roadmap-format` (only with a progress record)

**Invariant**: `docs/roadmap.md` (`templates/roadmap.md`) says where things stand in values a script can read, and those values agree with the decision records:
1. *Form*: an `Updated: YYYY-MM-DD` line; a *Current status* table with the template's columns; every *State* cell is exactly one configured state; every *Since* cell is a date no later than *Updated*; every *Note* is at most `MAX_NOTE` characters.
2. *Agrees with decisions*: a row whose *Record* links a decision record that is `implemented` is not in a state before `built`; a row in `built` or later does not link a `proposed` record; no row links a `rejected`, `deprecated` or `superseded` record (link its successor).
3. *Same date*: if the repo's root README carries a status line, it carries the roadmap's *Updated* date and nothing more than a pointer to the roadmap.
**Config**: the roadmap path; the ordered state list and which state means `built`; `MAX_NOTE` (default 120); the decisions directory and its status values (shared with the `verify-decision-*` parser); the README status marker, if any.
**Failure output**: `docs/roadmap.md:<line>: <item>: <what is wrong>` (e.g. `state "in progress" but implemented-record <slug> is implemented`), plus the fix: update the row, or the record's status.
**Prove it**: a state outside the list; a 300-character note; a row `in progress` linking an `implemented` record; a README status date one day off.

### `verify-roadmap-current <range>` (only with a progress record)

**Invariant**: the roadmap moves with the work that changes it:
1. A range with a feature commit (`feat` type) touching module code, or with a decision record whose *Status* line changed, changes `docs/roadmap.md`.
2. A row whose *State* changed in the range has a new *Since* date, and *Updated* changed with it.
Bypass part 1 only through an explicit signal (an environment variable CI sets from a PR label, default `roadmap-not-needed`), and print that it was used. Part 2 has no bypass.
**Config**: the roadmap path; the feature commit types; the module registry (shared with `verify-doc-pairs`); bypass variable name.
**Failure output**: `docs/roadmap.md: unchanged although this range adds <commit subjects | status changes of <records>>` — update the row, or set <bypass> with a reason; `docs/roadmap.md: <item>: state changed but Since did not`.
**Prove it**: a `feat` commit in a module without a roadmap change; a record moved to `implemented` without a roadmap change; a state edited without its date. On a branch that is behind the base, compare against a trial merge, because a symmetric range also contains the base's own commits.

What no script can see: a deploy, a release and a person's acceptance happen outside the repository. The DoD line and the deploy runbook's last step (`templates/roadmap.md`, notes) cover them; say so in the report.

### `verify-commit-convention <range> | --title <text> | --file <path>`

**Invariant**: every commit message in the range (and a PR title, and a commit message file for the hook) conforms to the [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/#summary): subject `type(scope)!?: description` with `type` from the allowed set, a non-empty description, at most the configured subject length; a `!` or a `BREAKING CHANGE:` footer marks a breaking change (either is valid per the spec; when the footer is present the description must be non-empty too); footers follow the `token: value` / `token #value` form. House rules on top of the spec (imperative mood, lowercase description, no trailing period) are configurable and reported separately from spec violations. Read the spec when implementing; do not reconstruct it from memory.
**Config**: the allowed type list in a sibling data file (the single home; `CONTRIBUTING.md` links to it), `MAX_SUBJECT`, the house-rule toggles.
**Failure output**: the offending subject, which rule it broke, and one conforming example.
**Prove it**: run it against the last 20 commits in dry-run mode during Step 4 and report how many would fail; plant one bad subject on a scratch branch.

## The `check` entry point

One command, on the repo's task runner, that local developers and CI call — never the individual scripts, so the two cannot drift.

```
check <any group>       always runs verify-hooks-installed first; refuses if hooks are missing
check docs              module READMEs, links, decision format / index / tags, AGENTS.md budget, roadmap format
check pairs [range]     docs moved with code + translated pairs + frozen decision sections unchanged + roadmap moved with work
check commits [range]   commit subjects
check stack             format check, lint, typecheck, test with coverage — the same commands as CI
check all [range]       everything above
```

- Runs every gate in a group and reports all failures, not just the first.
- The stack commands are configuration at the top of the entry point, copied from `AGENTS.md#commands`; it refuses to run `stack` while any is still a placeholder.
- Adding a gate later means dropping a new `verify-*` script beside it and registering it in one group. The postmortem convention relies on this landing spot.
- The directory name is recorded in `AGENTS.md` and never changes afterwards.

## The CI contract

Implement on whatever CI platform the repo uses (see `stack-research.md` §5). Keep these job names; `CONTRIBUTING.md` and `AGENTS.md` refer to them.

| Job | Runs | Needs |
| --- | --- | --- |
| `format` | the format-check command | setup steps |
| `lint` | the lint command | setup steps |
| `typecheck` | the typecheck command — omit the job when the compiler owns it | setup steps |
| `test` | the test-with-coverage command; fails below the threshold | setup steps; a platform matrix only if the project targets several platforms today |
| `commit-convention` | `verify-commit-convention` over the PR's commits and its title; over the pushed range on push | full history; the base ref; the PR title |
| `docs-gates` | a whitespace / conflict-marker diff check; `verify-hooks-installed` (static part); `check docs`; `check pairs` (`verify-doc-pairs`, `verify-decision-immutable`, `verify-roadmap-current` if there is a roadmap) over the PR range with each bypass label mapped to its bypass variable | full history; the base ref; read access to PR labels |

Principles:

- Triggers: every pull request, and pushes to the main branch. Cancel superseded runs of the same ref.
- Every job calls the same commands a developer runs locally. No CI-only incantations except the matrix.
- Docs-only PRs still run `docs-gates` and `commit-convention`; skipping them is what lets docs rot.
- Gates with a label bypass (`check pairs`) run on pull-request events only. A push to the main branch carries no PR labels, so re-running them there fails every PR that was merged with a bypass; the PR run is the gate, and branch protection makes it required.
- Minimal permissions: read contents, read pull requests (for the label).

## The hook contract

Hooks are the gate that fires *before* a bad commit exists. They are only a gate if every clone has them, so the contract covers installation as much as behavior.

**Behavior**

- **pre-commit**: format check and lint on the *staged* files only; exit non-zero with the fix command. Nothing repo-wide. If a staged file is left unformatted, the commit does not happen — the hook never auto-fixes and continues silently.
- **commit-msg**: `verify-commit-convention --file <message file>`; a non-conforming message aborts the commit with the rule broken and one conforming example.
- Both are tracked in the repository, so they change with the rules they enforce.

**Installation is automatic, never a separate step**

- Wire hook installation into the command a developer already has to run on a fresh clone — the dependency-install lifecycle hook, the bootstrap script, or the task runner's setup target, whichever the research (`stack-research.md`) found the repo uses. Read that mechanism's current docs for how it runs post-install commands. `AGENTS.md#commands` lists that one install command; there is no "then install the hooks" line for anyone to skip.
- The mechanism is the one the repo already has; otherwise the zero-dependency option the VCS itself supports (a tracked hooks directory the VCS is pointed at); a hook framework only if the user prefers one and it can be installed by the same automatic step.

**`verify-hooks-installed`** — one more verify script:

- **Invariant**: the VCS is configured to run the tracked hooks (hooks path or framework installation points at them), the tracked hook files exist and are executable, and the automatic install wiring is still present in the install command.
- **Where it runs**: first thing in the `check` entry point, before any group — `check` refuses to run and prints the install command if hooks are missing locally. In CI it runs the static part (tracked files exist, are executable, wiring present) under `docs-gates`, so nobody can delete the wiring quietly.
- **Prove it**: unset the hooks path on a scratch clone; expect `check` to refuse.

**Bypass**

- The VCS's no-verify flag cannot be disabled client-side; `AGENTS.md#boundaries` forbids it (🚫), and the `commit-convention` and `docs-gates` CI jobs re-run the same checks server-side so a bypassed hook still fails the PR. Say this chain plainly in `CONTRIBUTING.md`: hooks stop the mistake, CI catches the bypass, branch protection blocks the merge.

## Making the gates mandatory

A gate that can be bypassed is a suggestion. Three layers, each covering the previous one's hole:

1. **Hooks** catch the mistake before it becomes a commit, on every clone because installation rides on the install command (see *The hook contract*). They can be skipped with the VCS's no-verify flag, so `AGENTS.md#boundaries` forbids that flag — but that is a rule, not a gate.
2. **CI jobs** re-run every check on the PR and the pushed range, independent of the developer's machine. They cannot be skipped, but a red job does not stop a merge by itself.
3. **Branch protection** on the main branch: every job in the CI contract is a *required status check*, and merging with a failing required check is disabled. Set this up through the hosting platform if you have the permission; otherwise put the exact setting (platform, branch, the six job names) in the report as a `TODO(owner)` and say plainly that until it is done the gates are advisory.

Also require the PR title to pass `verify-commit-convention --title` if the repo squash-merges — the title becomes the commit subject on the main branch.

## Proving the gates (Step 4)

A check nobody has seen fail is decoration. On a scratch branch in the target repo, plant one violation per script, run `check all`, confirm red, revert, delete the branch. Record in the report which gates you proved and which you could not (and why).
