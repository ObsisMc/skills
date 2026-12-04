# A record becomes implemented when its code is merged and its automated checks pass; owed manual checks are listed under Pending

- Status: accepted
- Date: 2026-12-04
- Deciders: Ray
- Scope: agent-dev-standards
- Relations: depends on decision-records-as-design-documents

`implemented` no longer waits for checks only a person can do, or for parts another record will deliver. A record moves to `implemented` in the PR that merges its code with the automated checks passing. Whatever is still owed goes in a *Pending* subsection under *Verification*, in one of two line forms:
- a manual check, linking its checklist;
- a part that waits for another record, naming that record.

`verify-decision-format` checks those links. This record does not change the frozen sections, the other statuses, or how invariant coverage is counted.

## Context and problem

The template defined `implemented` as "built and verified". Entering it meant deleting *Acceptance criteria*. If one criterion was a manual check that had not been done ("check the mail in real Gmail"), or a part that depended on a parked feature, the record could not move.

In between-pages on 2026-12-04, five records sat at `accepted` although their features had been live for days or weeks (ObsisMc/between-pages#144):

| Record | Waiting for |
| --- | --- |
| email reminders | a Gmail check |
| email preview | a Gmail check |
| digital-paper interface | a desktop and narrow-window pass, and the owner's acceptance |
| two clocks | a manual checklist, and a line that waits for the parked meeting plans |
| anniversaries | a manual checklist, and a calendar entry that waits for the parked meeting plans |

A sixth record with the same owed checklist had been moved to `implemented` anyway, so the convention was applied both ways.

Costs:
- The index showed shipped features as unfinished.
- An `accepted` record is not kept current with the code, so these five could drift while in use.
- The owed checks were scattered across records' acceptance criteria, with no list of what is owed.

Lessons carried into this record:
- A status that waits for a person, in a project where people defer manual checks to a release, stops tracking the code.
- What is owed needs a fixed place and a form a script can check; otherwise it lives in prose and is forgotten.

## Decision drivers

1. A record's status says whether its code is on the main branch, regardless of when a person gets to the manual checks.
2. An `implemented` record is kept current with the code from the day it ships.
3. Owed checks and deferred parts are listed in one fixed place per record, in a form a script can check.
4. "Implemented" still means something a gate can see: merged, automated checks passing.
5. Language- and toolchain-agnostic, like the rest of the skill.

## Decision

### D1: `implemented` means merged with automated checks passing

The *Status and lifecycle* table defines `implemented` as "Built: merged, and its automated checks pass". The DoD line moves a record to `implemented` in the PR that merges its implementation. Why: drivers 1, 2, 4.

### D2: What is still owed goes under *Verification → Pending*

An optional `### Pending` subsection holds lines of exactly two forms:
- `Manual: <what a person checks> — [checklist](<path>)`
- `Waits for <record slug>: <which part>`

A line is deleted when its item is done, and the result is recorded where its link points. Why: driver 3. Two fixed forms let a script check them; free prose would bring back the scattered state.

### D3: `verify-decision-format` checks the *Pending* lines

In an `implemented` record, every *Pending* line has one of the two forms. Each manual line links an existing file, and each waiting line names an existing record. The required-sections paragraph of the decisions README states this, so the gate's configuration stays word for word with it. Why: drivers 3, 4, 5. Paths and slugs are checked; no language or framework is assumed.

### D4: The template says not to hold a record at `accepted` for owed checks

The note under the *Verification* template gives the reason: an `accepted` record is not kept current, so holding it lets it drift while the feature is in use. Why: driver 2.

## Invariants

1. A record whose implementation is merged with its automated checks passing is not held at `accepted` for manual checks or for parts another record delivers.
2. Every check or part an `implemented` record still owes appears as a line under *Verification → Pending*.
3. Every manual *Pending* line links an existing checklist, and every waiting *Pending* line names an existing record.
4. The frozen sections and the other statuses are unaffected.

## Considered options

| Option | Strengths | Why rejected |
| --- | --- | --- |
| **Keep "built and verified"; manual checks block `implemented`** (before this record) | `implemented` means fully verified | Records sit at `accepted` for weeks while live and are not kept current; owed checks scattered (drivers 1, 2, 3) |
| **Keep "built and verified", but require *Rollout*'s last step to list the manual checks** | The strictest meaning; owed checks in one known section | Same drift while the record waits (drivers 1, 2) |
| **A new status between `accepted` and `implemented`** (e.g. `shipped`) | Says exactly what is true | One more status for every gate, template and index to handle, for a state *Pending* already expresses (driver 4) |
| **Free-text note of what is owed** | No new form | A script cannot check it; it would drift like the acceptance criteria did (driver 3) |

## Risks and costs

- `implemented` no longer guarantees every manual check was done; a reader must look at *Pending*.
- Owed checks can still be left undone forever. The roadmap's *Waiting on* list (roadmap-as-checked-status-table) is where they become visible to the owner.
- A *Pending* line can be deleted without doing the check; review is the only guard.

## Rollout

1. **This PR.** Change the lifecycle table, the *Verification* template and its note, and the required-sections paragraph in `templates/decisions-README.md`. Update the `verify-decision-format` spec and its proof in `references/gates.md`. Update the DoD lines in `SKILL.md` and `templates/AGENTS.md`. Done when merged.
2. **First real use in between-pages.** Extend its `verify-decision-format` to check *Pending* lines, and prove it red on a broken checklist link and an unknown slug. Move the five records above to `implemented`, each with its *Pending* lines. Then this record becomes `implemented`.

### Autonomous implementation agreement

- **Pre-approved**: nothing; no dependency or migration is needed.
- **Agent's latitude**: wording of the template note and failure messages.
- **Stop and ask when**: a between-pages record's owed items do not fit the two line forms; moving a record would require editing a frozen section.
- **PR organization**: one PR here for step 1. Step 2 goes in separate between-pages PRs; its `checks/` change needs Ray's OK under that repository's rules. Ray merges.

## Acceptance criteria

- Invariants 1, 2: between-pages' five records are `implemented`, each listing what it owes under *Pending* (review).
- Invariant 3: between-pages' `verify-decision-format` goes red on a manual line with a broken link and on a waiting line with an unknown slug (planted violations).
- Invariant 4: the frozen sections of the five records are unchanged (`verify-adr-immutable` passes).

## More information

- Revisit when: *Pending* lists grow long and are never cleared, or readers take `implemented` to mean fully verified and are misled.
- Evidence: ObsisMc/between-pages#144, and the ADR status audit made for it on 2026-12-04.
