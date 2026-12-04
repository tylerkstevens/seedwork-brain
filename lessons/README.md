---
id: lesson-format
kind: lessons
title: Lesson entry format
updated: 2026-12-03
---

# Lesson entries

A lesson records what a congregation actually did and what changed in the world. It is not a sermon, not a national statistic, and not a verdict on an official.

The model may propose an entry from `prompts/check-in-followup.md`. The pastor accepts the wording before it is appended. Append it under `## Lessons` in the matching file in `tactics/`. Do not edit older entries. Do not change the tactic's frontmatter or guidance to match one church's result.

## Fields

| Field | Required | Rule |
| --- | --- | --- |
| `date` | yes | ISO date (`YYYY-MM-DD`) the pastor gives. If they give only a month, ask. Do not guess today. |
| `church_pseudonym` | yes | A label the pastor chooses, such as `Chapel North`. Never the congregation's real name. Never a person's name. |
| `tactic_id` | yes | An `id` from `tactics/`. If they did something with no tactic file, do not invent an id. Leave the lesson unwritten and say which closed-list id is missing. |
| `issue_id` | yes | An `id` from `issues/`, or `none` if the effort was not about a filed problem node. |
| `result` | yes | Exactly one of `worked`, `partly`, `didn't`. |
| `note` | yes | One to three sentences. What happened. No moral judgment. No private names. |

`worked` means the `good_outcome` on that tactic happened. `partly` means some of it happened (a meeting with no reply, a survey too small to group). `didn't` means it did not happen, people were harmed, or it was abandoned. A large crowd or a large view count is not, by itself, `worked`.

## Shape to append

```yaml
date: 2026-12-03
church_pseudonym: Chapel North
tactic_id: community-meeting
issue_id: health-medicine-shortages
result: partly
note: "Twelve members agreed their clinic had been without pain tablets for about a month. No office was asked for a reply."
```

In the tactic file this is a list item whose body is that block, so diffs stay line-based:

```markdown
- ```yaml
  date: 2026-12-03
  church_pseudonym: Chapel North
  tactic_id: community-meeting
  issue_id: health-medicine-shortages
  result: partly
  note: "Twelve members agreed their clinic had been without pain tablets for about a month. No office was asked for a reply."
  ```
```

Until the first real entry, each tactic file contains only `- (none yet)`.

The example above is a format sample. It is not a real congregation and must not be copied into a tactic file as if it had happened.

## What does not belong in a note

- A real church name, a member's name, or a phone number.
- Words the app is not allowed to conclude on its own: corrupt, sabotage, evil, enemy.
- A new national percentage ("so availability is now 50%"). National figures stay in `issues/`, with their dates and URLs.
- A roadmap inside the note ("therefore petition, then stay away"). The check-in prompt may offer one next step and two alternatives beside the lesson. That offer is not copied into the note.

## Invalid entry

```yaml
date: last Sunday
church_pseudonym: His Generation Church
tactic_id: march-on-the-ministry
issue_id: health-medicine-shortages
result: failed-but-brave
note: "The council is wicked and the next step is a shutdown."
```

`His Generation Church` is a published fact about Evan Mawarire's church. It is not a pseudonym for a living user's congregation, and it does not go in a lesson entry.
