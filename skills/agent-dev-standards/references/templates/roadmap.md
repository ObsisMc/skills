# Template: docs/roadmap.md

Only when the interview turned the progress record on. It is the one page that says where the project stands; nothing else in the repo carries status. It stays current because every state is a value a script can read, and `verify-roadmap-current` compares those values with the decision records and with the work in each PR.

What makes a roadmap rot, and what this shape prevents:

| Failure | Prevented by |
| --- | --- |
| A summary sentence at the top that every PR extends and nobody rewrites | No summary prose: the *Current status* table is the summary |
| A status cell that grows into a changelog ("built 11-03; then …; then …") | One state value per cell, and a *Note* capped in length; history goes in PRs and decision records |
| A gate that only asks "was the file touched?", satisfied by appending | The gate reads states: they must agree with the decision records, and a changed state needs a new date |
| Deploys and acceptance that happen outside any feature PR | *Releases* and *Waiting on* sections, and a DoD line covering them; the deploy runbook ends by recording the deploy |

---

```markdown
# Roadmap

Updated: <<YYYY-MM-DD>>

The only record of progress. Design and history live in [decision records](decisions/README.md) and PRs; this page says where each item stands. A PR that changes an item's state changes its row here, with the date.

## Current status

| Item | State | Since | Record | Note |
| --- | --- | --- | --- | --- |
| <<one deliverable, as users would name it>> | <<state>> | <<YYYY-MM-DD>> | [<<slug>>](decisions/<<file>>.md), #<<PR>> | <<at most one short sentence: what is left>> |

States: <<the configured values, e.g. `not started` · `designing` · `in progress` · `built` (on the main branch) · `live` (released or deployed) · `accepted` (the owner's acceptance done) · `parked`>>.

## Waiting on <<owner>>

Checks only a person can do, each linking its checklist. An item leaves this list when its row reaches `accepted`.

- <<item>>: <<what to check>> — [checklist](<<path>>)

## Stages

### <<Stage name>>

<<Goal and exit criteria in two or three sentences. The items it contains are rows above; their state is not repeated here.>>

## Releases

| Date | Version | Contents |
| --- | --- | --- |
| <<YYYY-MM-DD>> | <<tag or commit>> | <<rows that became `live`, by PR>> |

Merged but not released: <<PRs, or "none">>.
```

---

## Notes for the generator

- **Rows** are deliverables a user would recognize, not tasks. Split an item only when its parts reach `live` on different dates.
- **States** come from the interview; translate them together with the gate's configuration if the docs are not in English. Drop `live` for a project that is never deployed or released, and `designing` if the repo has no decision records.
- **Record** links the decision record that designs the item, if there is one, and the PRs that built it. The gate reads the record's status from this link.
- **Note** is capped (the gate's `MAX_NOTE`, default 120 characters). A longer explanation belongs in the record or the PR.
- **Releases** exists only if the project deploys or releases. Make recording the release the last step of the deploy runbook (or release script), so it does not depend on a feature PR.
- **Waiting on** gathers the *Manual* lines under *Verification → Pending* of `implemented` decision records, plus owed checks of items that have no record. A line leaves both places when the check is done.
- **Stages** hold scope and exit criteria, never status words; a stage is done when all its rows are.
- Seed the table from the survey: decision records, open and recently merged PRs, the latest release. Write `TODO(owner)` where a state cannot be told from the repo.
