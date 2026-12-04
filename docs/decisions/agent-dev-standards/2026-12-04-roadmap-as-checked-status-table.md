# A progress record is a status table whose states a check reads and compares with the decision records

- Status: accepted
- Date: 2026-12-04
- Deciders: Ray
- Scope: agent-dev-standards
- Relations: depends on decision-records-as-design-documents

The skill can generate an optional `docs/roadmap.md`, chosen in the interview. It is a table with one row per deliverable: a *State* from a fixed list, the date it was reached, the record and PRs behind it, and a capped note. Around the table are a *Waiting on* list of owed manual checks, stage scopes without status words, and a *Releases* log. Two gates keep it current. `verify-roadmap-format` checks that states are readable and agree with the decision records. `verify-roadmap-current` checks that the roadmap moves with feature commits and with record status changes, and that a changed state gets a new date. A DoD line covers deploys and acceptance, which no gate can see. This record does not change where design and history live (records and PRs), and it does not change the decision-record lifecycle.

## Context and problem

The skill sent progress to issues and PRs, and its slop checklist treated status annotations as something that rots. In between-pages, Ray wanted one page that says where the project stands, so on 2026-10-25 the repository added `docs/roadmap.md` as "the only progress record". With it came `verify-roadmap-current`, which failed a range with a `feat` commit that did not touch the roadmap, and checked that the README status line carried the same date.

On 2026-12-04 Ray found it stale (between-pages #144). The date said 2026-12-03, but the content was weeks behind:
- Email reminders still read 实现进行中, although they went live on 2026-11-17.
- Two features still read 未上线, although they went live on 2026-11-18.
- The digital-paper interface still read 实现进行中, although it was finished on 2026-11-03.

The causes:
- **The gate checked that the file changed, not what it said.** Every feature PR appended a clause to a summary sentence at the top, which grew to about 1,500 characters. That satisfied the gate, and nobody rewrote the earlier clauses.
- **Status lived twice.** The summary sentence and the table rows both carried it, and the rows themselves grew into changelogs.
- **Deploys and acceptance are not feature commits.** They happened on the server or in Ray's hands, so they were recorded by separate docs PRs. One of those, #111, was never merged.
- **Nothing compared the roadmap with the decision records.** The records' status lines were accurate and checked by gates; the roadmap contradicted them.

Lessons carried into this record:
- A gate that asks "was this file touched?" checks an action, not a state. An append satisfies it. Gate the values a reader relies on.
- Status written twice drifts apart. Keep one value per item, in one place, in a form a script can parse.

## Decision drivers

1. A reader can tell where every deliverable stands from one page, without reading prose.
2. A stale state fails a check, where a check can see it.
3. Status has one home; history and design stay in PRs and decision records.
4. What no check can see (deploys, acceptance) is named, with the step that records it.
5. Repos that track progress in an issue tracker are not forced to keep a second record.

## Decision

### D1: The roadmap is optional, chosen in the interview

It is on when the user wants one page of progress, typically a staged, solo or two-person project without an issue tracker in daily use. It is off when an issue tracker already is that page; in that case nothing changes from before. Why: driver 5.

### D2: A status table, not prose

`templates/roadmap.md` defines the page:
- *Current status*: one row per deliverable, with columns *Item*, *State*, *Since*, *Record*, *Note*.
- *Waiting on <owner>*: owed manual checks, each linking its checklist.
- *Stages*: scope and exit criteria only.
- *Releases*: date, version and contents, plus a line naming what is merged but not released.

There is no summary prose; the table is the summary. Why: drivers 1, 3. Both failures in between-pages were prose that grew by appending.

### D3: States come from a fixed list, and notes are capped

The interview fixes an ordered list. The default is `not started`, `designing`, `in progress`, `built` (on the main branch), `live` (released or deployed), `accepted` (the owner's acceptance done) and `parked`. A *State* cell holds exactly one value. A *Note* is at most `MAX_NOTE` characters, default 120. Why: driver 2. A script can read a value, it cannot judge a sentence, and the cap stops a cell from becoming a changelog.

### D4: `verify-roadmap-format` compares states with the decision records

Form:
- the date line;
- the table's columns;
- every state is on the list;
- every *Since* is no later than *Updated*;
- every note is within its cap.

Agreement:
- a row linking an `implemented` record is at least `built`;
- a row at `built` or later does not link a `proposed` record;
- no row links a `rejected`, `deprecated` or `superseded` record.

If the README keeps a status line, it carries the same date and only a pointer. Why: drivers 2, 3. The decision records' status is already gated, so it is the most reliable signal to compare against.

### D5: `verify-roadmap-current` checks that the roadmap moves with the work

These ranges must change the roadmap:
- a range with a `feat` commit touching module code;
- a range where a decision record's *Status* line changed.

The bypass for this part is the `roadmap-not-needed` label. A row whose state changed must also get a new *Since*, and the *Updated* date must change with it; this part has no bypass. Why: driver 2. This keeps the useful part of between-pages' gate and closes the "touched but not rewritten" hole for the rows that did change.

### D6: Deploys and acceptance are named, not gated

The DoD line covers a PR that starts, finishes, releases or accepts an item, and asks for a deploy or acceptance to be recorded by a PR the same day. The template tells the generator to make "record the release" the last step of the deploy runbook. The report states that these are judgment. Why: driver 4. They happen outside the repository, so no deterministic check exists.

## Invariants

1. A repo whose interview turned the progress record off gets no roadmap, no roadmap gates and no roadmap DoD line.
2. Every *State* in a generated roadmap is one value from the configured list.
3. A roadmap row never shows an item as less done than its linked decision record says it is.
4. A change to a row's state always comes with a new date for that row.
5. Where a deliverable stands is written only in the roadmap's table; the roadmap's other sections, the READMEs and the architecture doc do not restate it.

## Considered options

| Option | Strengths | Why rejected |
| --- | --- | --- |
| **Keep progress in issues and PRs only** (the skill before this record) | No extra file to keep current | Users without an issue tracker in daily use get no single page and add a roadmap by hand, ungated, as between-pages did (drivers 1, 5) |
| **Keep between-pages' gate ("touched in a feature range" plus a matching date)** | Simple; already running | Passed for weeks while states went stale, because appending satisfies it (driver 2) |
| **Generate the roadmap from issue or project-board state** | Never stale | Needs a tracker and its API; the repos that want a roadmap are the ones without one (driver 5) |
| **Derive state entirely from decision records** | No second source | Records do not say whether something is live or accepted, and not every item has a record (drivers 1, 4) |
| **Free-text status with a length cap only** | Flexible wording | A capped sentence can still be wrong, and a script cannot compare it with anything (driver 2) |

## Risks and costs

- Another file and two more gates for repos that opt in.
- The state list must fit the project. A wrong list invites misuse of `in progress`.
- Deploys and acceptance still depend on discipline (D6). Between-pages showed that discipline alone failed.
- Agreement with decision records only covers rows that link one.

## Rollout

1. **This PR.** Specify the progress record in the skill: the interview row, the Step 3 file row and the DoD line in `SKILL.md`; `templates/roadmap.md`; the two gate specs and their place in the `check` groups and the CI contract in `references/gates.md`; the AGENTS.md and PR template lines; the tier table, the slop checklist and the decisions README's "where other things live". Done when it is merged.
2. **First real use in between-pages.** Convert its roadmap to the table. Extend `verify-roadmap-current` there, and add `verify-roadmap-format`. Prove each part red on a planted violation. Fix what the first use teaches, here, in the same way. Done when both gates are proven and the converted roadmap passes them; then this record becomes `implemented`.

### Autonomous implementation agreement

- **Pre-approved**: nothing; no dependency or migration is needed.
- **Agent's latitude**: wording of templates and failure messages; the exact column order.
- **Stop and ask when**: the state list, the defaults in D3 or which parts have a bypass need to change; between-pages' conversion would drop information Ray wants kept.
- **PR organization**: one PR in this repository for step 1. Step 2 is separate PRs in between-pages, each following that repository's rules. Ray merges.

## Acceptance criteria

- Invariant 1: reading `SKILL.md` with the progress record off yields no roadmap artifact, gate or DoD line (review).
- Invariants 2, 3, 4: `verify-roadmap-format` and `verify-roadmap-current` in between-pages go red on a state off the list, a row behind its implemented record, and a state changed without its date (planted violations).
- Invariant 5: between-pages' converted roadmap has no summary prose and passes the slop checklist's roadmap item (review).

## More information

- Revisit when: a repo with a roadmap goes stale while both gates pass, or users opt out because the table is too rigid.
- Evidence: between-pages #144, which records why its roadmap went stale and fixes it by hand, and #111, the deploy record that was never merged; between-pages `checks/verify-roadmap-current.ts` as of 2026-12-04.
