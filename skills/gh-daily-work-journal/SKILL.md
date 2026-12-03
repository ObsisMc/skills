---
name: gh-daily-work-journal
disable-model-invocation: true
description: Generate or revise a Chinese work journal from GitHub activity or supplied diary entries. Account for every independently valuable work item, group related work by project, and lead each theme with the situation and why it mattered. Tailor the detail to bugs, features, reviews, decisions, or delivery, with reusable lessons when supported. Use for daily or multi-day GitHub summaries and revisions of existing work diaries.
---

# GitHub Daily Work Journal

Create a readable Chinese work diary from GitHub activity evidence. Preserve the distinction between facts, reasonable inference, and missing context. Keep the full set of meaningful work within the requested scope and make each account concise.

## Choose the input

- For a new journal based on GitHub activity, collect and inspect evidence as described below.
- When the user explicitly asks to revise or compare supplied diary entries, use those entries as the scope and retain the activity and delivery state for the original date. Consult their linked evidence when needed to clarify the scene, a causal claim, attribution, or verification. Skip a fresh activity sweep unless requested, and surface consequential conflicts or gaps in the source.

## Collect evidence

1. Determine the journal date. Use the user's local date when none is supplied.
2. Require both `gh` and an authenticated session:

   ```text
   gh --version
   gh auth status
   ```

   If either check fails, stop and give the exact recovery command `gh auth login`. Do not silently fall back to unauthenticated public-only data.
3. Run the bundled collector for each date:

   ```text
   python <skill-dir>/scripts/collect_github_activity.py --date YYYY-MM-DD --utc-offset +08:00 --output <temporary-json>
   ```

   Pass the user's local UTC offset. Add `--user LOGIN` only when the user explicitly requests another account. Do not apply repository or owner filters unless the user requests a limited scope: the default must cover personal repositories, organizations, forks, and external open-source repositories.
4. Use every evidence array:
   - `commits`: global author and committer searches plus commits expanded from same-day Push events, deduplicated by repository and SHA. A commit with `matched_via: push` may have been authored or committed earlier; use its `pushes`, original timestamps, and `is_delayed_push` fields to distinguish publication from implementation.
   - `activities`: authenticated recent Issue, PR, Review, comment/reply, Push, branch, release, Wiki, star, fork, and other events.
   - `created_issues` and `created_pull_requests`: global search cross-checks for work created on the requested date. They are authoritative for creation: an issue or PR that appears in `activities` but not here was acted on rather than created on that date.
   - `merged_pull_requests`: PRs authored earlier by the user and merged on the requested local date, including author, merger, merge time, and merge commit attribution.
5. Deduplicate overlapping evidence before writing. An opened PR can appear in `activities` and `created_pull_requests`, while its commits and merge can also appear separately. Treat them as one work theme. When a requested multi-day range includes both a commit's original date and its later push date, describe the implementation on the original date and mention the later push only if publishing, branch integration, or delivery was itself meaningful. Likewise, describe PR implementation and proposal on its creation/work date, then describe its later merge only as a delivery or project-state transition without repeating the implementation details.
6. Read attribution and timing carefully. A commit may be authored by a collaborator or coding agent but committed by the user. A merge or review remains user activity even when the user did not author the underlying commits. For `is_delayed_push: true`, write “今天推送/发布了此前完成的改动” rather than implying the implementation happened today. A push proves publication by the user, not authorship of every commit in the pushed range. For merged PRs, use `authored_by_user`, `merged_by_user`, and `merged_by_login`: say “我此前提交的 PR 今天被合入” when another person or automation merged it, and reserve “我合入了” for merges performed by the user. Apply the same care to issues, which carry the same ambiguity with none of the same field names. An `IssuesEvent` is not evidence that the user filed anything: read its `action` first, where `opened` is filing but `closed` and `reopened` are triage on an issue that usually predates the requested date and is often authored by someone else. Cross-check `created_issues`, which is authoritative for what the user actually created that day — an issue present in `activities` but absent there was not created on the requested date, regardless of how the event reads. Then check `issue_author_login` against the journal user before implying the user reported the problem, and reserve “我提了 issue” for `opened`; for a close, write “我关闭了……的 issue” and use `issue_state_reason` to distinguish a completed fix from one closed as not planned.
7. Inspect `event_coverage` and `warnings`. GitHub exposes only a bounded recent user-event history. For dates outside that coverage, state that comments, replies, reviews, pushes, and other non-searchable activity may be incomplete. Never claim “no activity” when coverage is incomplete.
8. When all evidence arrays are empty and coverage is complete, produce a brief no-activity entry. Explain that GitHub still does not capture meetings, research, local uncommitted work, or work performed outside GitHub.

## Inspect implementation evidence

Inspect the actual implementation before writing every substantive PR, commit, review, or merge theme. Do not summarize a theme from PR descriptions, commit messages, or discussion alone.

1. Use collected events or the supplied journal's source links to identify repositories, PR numbers, commit SHAs, changed paths, and URLs.
2. For each relevant PR, fetch metadata and inspect its diff:

   ```text
   gh pr view <number> --repo <owner/repo> --json url,title,body,state,author,mergedAt,mergedBy,mergeCommit,files,commits,reviews,comments
   gh pr diff <number> --repo <owner/repo>
   ```

3. For a relevant commit not adequately represented by a PR, inspect its changed files and patches:

   ```text
   gh api repos/<owner>/<repo>/commits/<sha>
   ```

4. Read the final form of the highest-signal changed files at the PR head or merge commit, not only isolated diff hunks. Use an available checked-out repository, the GitHub connector, or raw file content from `gh`, for example:

   ```text
   gh api --method GET -H "Accept: application/vnd.github.raw+json" "repos/<owner>/<repo>/contents/<path>?ref=<sha>"
   ```

   Read enough surrounding code to understand the entry point, state or data flow, important failure path, and how the change fits the existing design. A diff can be misleading without unchanged context.
5. For large changes, prioritize high-signal implementation files, public contracts, state transitions, error paths, tests, and documentation. Skip generated output, dependency locks, and mechanical formatting unless they are themselves the work. Stop once the evidence supports a reliable explanation of the outcome, key mechanism, main difficulty, and significance; do not read every changed file by default.
6. Read changed tests alongside implementation code to identify which behavior and edge cases are actually covered. Do not say tests passed unless checks, logs, or other evidence prove they ran successfully.
7. Treat source and test behavior as stronger evidence of what changed than prose. Use PR bodies and discussions to explain intent, tradeoffs, review findings, and unresolved context, while distinguishing them from behavior confirmed in code.
8. When the user's activity is a review or merge of code authored by someone else, inspect the reviewed code and attribute the outcome accurately. Do not imply the user authored the implementation.
9. If permissions, truncation, deleted refs, or unavailable source prevent code inspection, state that limitation in the diary instead of filling the gap from discussion alone. In particular, if `warnings` says a push range could only recover its head commit, do not claim the full delayed push was inspected.

## Account for the work

Make a brief internal inventory of the day's independently valuable work before choosing the narrative. Include work that changed behavior, made a decision, identified or verified a material risk, closed a meaningful evidence gap, or moved delivery forward. Give reviews, investigations, and issue triage credit for their own outcomes. For revisions, use the source diary itself as the inventory and keep the requested scope.

- Treat repeated events for the same outcome as one theme. Fold routine pushes, acknowledgments, mechanical fixes, and status bookkeeping into that theme when relevant.
- Related work can share a theme when it advances the same outcome. Give each independent decision, fix, validation result, or milestone enough space to be found later, even when it belongs to the same feature or PR. A new reader should be able to tell what happened and why each retained item mattered.
- Check the draft against the inventory and account for every independently valuable item within scope. Keep smaller meaningful items to a sentence or two when space is tight. Reduce repeated background, low-value mechanics, and optional lessons to control length while preserving coverage.

## Establish the situation

For each substantive theme, find the smallest amount of background that lets a reader understand why the work happened. Prefer the linked Issue, decision record, review reproduction, previous behavior, or test scenario. Read the project README or nearby docs when the workflow or actors are unclear.

- Identify who or what was doing what, the expected behavior or goal, and what got in the way. Start from an observed symptom, a documented requirement, or a concrete risk. A reader should be able to follow the opening without knowing file names, API endpoints, or internal shorthand.
- Give linked requirements and discussion weight for intent, and code and tests weight for behavior. If the motivation is missing, start from the old behavior the evidence supports and state any material uncertainty. Do not infer an incident, user request, or production impact merely from a diff.

## Write the diary

Start each date with `YYYY.MM.DD`, then use plain `## 项目名` headings. Keep each project's themes together. Reuse stable project names across dates. Use a project heading even for a single project. The no-activity entry is the exception.

Group by the product or concrete delivery goal rather than the repository name. Merge project headings when the evidence shows the work serves the same product or is part of one concrete delivery effort. Keep each area's meaningful outcomes visible under the shared heading. Keep distinct but related projects adjacent. Use `### 子项目名` only for a genuine sub-project whose own name helps the reader find the work. A broad topic, shared technology, or shared repository alone is insufficient evidence to combine otherwise independent projects.

Under each project, give linked issues, implementation, review fixes, and documentation one opening when they advance the same outcome and share the same setting. Use separate themes for independent outcomes or risks that need their own explanation.

Write the diary in Chinese. For each theme, use a short `> …` title and a compact paragraph in the user's voice. Lead with the situation and why it mattered, then describe what I did and the observed outcome or open point. Use a second paragraph when a consequential tradeoff or verification needs room. Put project value next to the behavior it explains. A delivery-only update can be one sentence that names the capability and says what changed that day. Claim release, deployment, or adoption only with evidence.

Choose the emphasis by the work actually done. The types below guide the narrative; they are not output labels. Combine the relevant prompts for mixed work.

| Work | Start with | Then cover |
| --- | --- | --- |
| Bug fix | Trigger, expected behavior, visible failure | The causal detail that explains the fix, the corrected behavior, and the verification or remaining blocker |
| Requirement or feature | Who needed what in an existing workflow, and why | The new capability, a tradeoff that changed the result, and its delivery or validation status |
| Review | The behavior or risk the change put in question | What I checked, the evidence that drove my feedback, and what changed or stayed open. Credit the author for their implementation |
| Investigation or design | The decision to make and the uncertainty blocking it | The observation or constraint that moved the decision, the resulting choice or open question, and what evidence could change it |
| Test or evidence work | The behavior at risk and the gap in existing proof | The case added or the evidence corrected, and why it would catch the wrong behavior. Say which layer or scenario remains unverified when it matters |
| Delivery or routine work | The capability or workflow involved | Today's state change or material exception, with earlier implementation summarized only as needed |

### Choose details and lessons

- Keep a technical detail when it explains a failure or tradeoff, identifies an important boundary, or makes a verification method reusable. For a complex system, retain the mechanism, ordering, or component responsibilities that make the decision intelligible. Pair essential technical terms with their observable effects. Leave routine paths, class names, review-round counts, full test totals, and status mechanics in the linked sources unless they affect the conclusion.
- Add a short `**可复用经验**` paragraph only when the evidence supports a concrete judgment, technique, or way to test that can transfer. Name the condition and the action or signal to look for. For example, “测事务回滚时，确认目标写入已执行，再让事务失败并检查是否留下记录。” If a detail only explains one local feature, keep it in the outcome or leave it with the source. Avoid generic advice, repeating the fix, or attributing undocumented learning to the user.
- Include a next step when a real decision, verification, or blocker is documented and matters to the work. It can sit at the end of the paragraph. Skip empty lesson and next-step fields.
- Before returning, check that the first sentence makes the motivation clear, each retained detail earns its space, every independently valuable item in the inventory is still identifiable after grouping, and the verbs match who acted and what was verified. Distinguish proposed, implemented, merged, and deployed when those states affect the account.

Example structure:

```markdown
YYYY.MM.DD

## 项目名

> 修复一个可见问题

我在……时遇到……。我通过……修复，并用……验证了结果。 [修复记录](https://github.com/owner/repository/pull/123)

**可复用经验**　当……时，先……，再用……确认。

> 交付进展

此前提出的……今天合入主干。 [交付记录](https://github.com/owner/repository/pull/124)
```

## Link every external reference

- Make every mentioned GitHub PR a descriptive Markdown link, including repeated mentions on different dates: `[PR #123](https://github.com/owner/repository/pull/123)`.
- Apply the same rule to every mentioned Issue, commit, review, comment, repository, release, or other external GitHub object, for example `[Issue #45](verified-url)`, `[commit abc1234](verified-url)`, or `[owner/repository](verified-url)`.
- Attach the link to natural text. Never print a raw URL in the diary body and never leave a PR number or other external object as unlinked plain text.
- Use URLs returned by the collector, `gh`, or the GitHub API as the source of truth. Do not guess an object URL from an ambiguous name or number.
- Keep the prose readable by mentioning an object once per work-theme block when possible. If the same object must be mentioned again in another block or date, link it again.
- Never link a `##` or `###` project heading. A heading carries only the project name; link the repository at its first mention inside that project's paragraphs when the repository is worth naming.
- If a referenced external object has no verifiable URL, either omit the reference when it is nonessential or explicitly state that its link could not be verified without inventing one.

## Evidence rules

- Never invent business context, decisions, incidents, Issue requirements, difficulties, or learning.
- Express evidence levels naturally with wording such as “提交信息明确提到”, “从讨论来看”, “根据改动可能是”, or “现有记录无法判断”.
- Do not mistake opening and merging the same PR for two separate accomplishments.
- Do not imply that the user performed a merge when `merged_by_user` is false. Treat the merge of a user-authored PR as the realized outcome of earlier work, not newly authored implementation.
- Do not count routine pushes as separate work when commits or PRs explain the same change.
- Describe comments and reviews by their substance, not merely “回复了一条评论”.
- Avoid exposing secrets or reproducing patches, credentials, tokens, generated files, or sensitive source text. Paraphrase bodies and comments.

## Save and clean up

Return only the diary body. When the user asks to save it, or when invoked by an automation, write UTF-8 Markdown to the requested path. If no path is specified, use `work-journal/YYYY-MM-DD.md` under the active workspace. Do not overwrite an existing journal without reading and merging it first.

Delete temporary collector JSON after use because it may contain private-repository metadata and excerpts from comments or Issue bodies.

## Deliver through a pull request

When the user asks for a pull request, commit the journal file on its own branch and open the PR from that branch.

- Never mention an external GitHub object in the pull request title, body, or commit message. A PR number, Issue number, or object URL belonging to another repository makes GitHub write a cross-reference entry into that object's own timeline, so an unrelated project ends up displaying an inbound link from a personal diary. This is the opposite of what the journal is for.
- Describe the same work in plain prose instead. Write “the chat agent picker now derives its list from backend runtime detection” rather than naming or linking the PR that did it. Repository names and other identifying details may stay when they do not form a reference.
- The diary body keeps all of its links. Committed file content does not create cross-references; only titles, bodies, comments, and commit messages do. Never strip the diary's own links to satisfy this rule.
- Treat this as a constraint on the first submission, not something to fix afterwards. GitHub writes the cross-reference the moment the body is published, and later editing the body does not remove the entry it already created.
- Keep the pull request body to a short summary of the journal's work themes plus a test-plan line stating that the change is documentation only.

## Automation behavior

When invoked as a scheduled daily task, pass the automation's local UTC offset and requested date. Generate the journal even when no activity exists, so the sequence remains continuous. Surface authentication or incomplete-coverage failures rather than emitting a misleading empty journal.
