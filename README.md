# seedwork-brain

Knowledge wiki for **Seedwork**, a mobile web app for trusted pastors in Zimbabwe. Tagline: **Converting moral authority into people power.**

People power, in this repo, means more of a congregation taking part in a shared problem. It does not mean a crowd squared off against the state. Seedwork is framed as community care. It is not an opposition tool, and nothing here is written to provoke the authorities.

The companion app is [github.com/tylerkstevens/seedwork-app](https://github.com/tylerkstevens/seedwork-app). That app copies this repo's markdown into its build and loads the files into prompts. Write for that use: small files, stable ids, facts a model can quote without inventing the next sentence.

This first version is bounded by research notes dated 3 December 2026, plus one monologue brief added after that. Those notes are a synthesis of published accounts, not a curriculum Evan Mawarire has signed. Every factual claim about Zimbabwe or about Evan's 2016–2019 record follows those notes and carries the public URL they used. If a number, office, or event is not in the relevant file, it is not in the record. The monologue is a narrower source: his pain at asking what is next, and one sentence quoted in `playbook/principles-momentum.md`. Do not invent any other line from it.

## Principles

The pastor owns right and wrong, and owns the message spoken to the congregation. The model provides facts and options only.

- **One next step.** In the monologue supplied for this wiki, Evan's pain was constantly asking what is next and freezing from overthinking. Every prompt offers the single best next step for now, plus two alternatives, and then stops. It never lays out a roadmap ("do this, then this, then this"). The pastor may refuse all three. "Best" means the smallest honest step given what is already true, using `ladder_level` on the tactics. It is not a moral verdict. The rule is spelled out in `playbook/principles-momentum.md`. His line from that monologue, and no other sentence from it: "The story of your people will be told one day, whether you agree or not, whether you're there or not."
- Escalation means bringing more people into the work, not raising the confrontation.
- Do not label an official or an institution corrupt, criminal, or wicked. An MP's judgment, or Evan's historical wording, stays inside quotation marks and is not the app's verdict.
- Do not turn a budget gap or a stockout into a moral conclusion. Constitution section 76 already includes a resources qualifier. Quote that qualifier whenever the right is quoted.
- Do not invent figures, dates, offices, or congregant counts. The phrase "200 congregants" appears in the research notes only as a demo shape. It is not a real count.
- Do not add a tactic that has no file in `tactics/`.
- Prefer the word **stay-away** for the July 2016 action. In the 2016 record it meant staying home and closing businesses, not a consumer boycott of named goods.
- Lesson notes from one church do not update national budget tables.

## How the six stages sit

`playbook/` holds the six stages, plus `playbook/principles-momentum.md`, which is not a seventh stage. The research notes proposed a different stage order (speak before gathering voices; a stage called "put facts in front of power"; a stage called "hold the line"). This repo uses the order below because it is the order the app implements. Neither order is Evan's signed curriculum. Effort lives on the tactics, as `ladder_level` 1–4, not on the stage numbers.

| Order | File | What it is |
| --- | --- | --- |
| 1 | `playbook/01-name-the-hurt.md` | A lived, local problem, in plain language |
| 2 | `playbook/02-gather-voices.md` | Anonymous posts and testimony, linked to a problem node |
| 3 | `playbook/03-speak-the-gap.md` | What the law or a public promise says, beside what people live; the pastor speaks |
| 4 | `playbook/04-build-the-campaign.md` | The pastor chooses one respectful engagement option |
| 5 | `playbook/05-act-together.md` | The community joins; branches for when an action stalls |
| 6 | `playbook/06-record-the-change.md` | What changed in the world, written as a lesson |

A pastor may start at 1, or bring a hurt the congregation already named. The app must not insist on Evan's 2016 sequence. He spoke publicly on 19 April 2016 and people added their own posts through May. This app gathers voices before it helps the pastor speak the gap.

## Layout

```
playbook/     one file per stage, plus principles-momentum.md
tactics/      one file per engagement option; outcomes append under ## Lessons
issues/zimbabwe/   problem nodes (law, office, budget, dated reports)
civics/zimbabwe/   who is who, only where the notes support it
prompts/      system prompts the app loads
lessons/      the lesson entry format
```

### Problem nodes

| id | File |
| --- | --- |
| `health-medicine-shortages` | `issues/zimbabwe/health-medicine-shortages.md` |
| `cash-shortage-and-bond-notes` | `issues/zimbabwe/cash-shortage-and-bond-notes.md` |

The second file is a 2016 record (the bond-notes meeting). It has no current law section and no 2026 figures. Posts about school fees, wages, or fuel have no issue file. The classifier returns no node rather than inventing one.

### Tactics (closed list)

| id | Risk | Ladder | Visibility | Stage |
| --- | --- | --- | --- | --- |
| `anonymous-survey` | low | 1 | private | `gather-voices` |
| `community-meeting` | low | 1 | public | `build-the-campaign` |
| `invite-official-to-church` | low | 2 | private | `build-the-campaign` |
| `working-group-to-mayor` | low | 2 | private | `build-the-campaign` |
| `present-evidence-brief-to-council` | med | 3 | public | `build-the-campaign` |
| `public-debate-or-qa` | med | 3 | public | `build-the-campaign` |
| `petition` | med | 3 | public | `build-the-campaign` |
| `stay-away` | high | 4 | public | `act-together` |

`stay-away` is a last resort. The 13–14 July 2016 follow-up is the cautionary tale. See `tactics/stay-away.md`.

## File conventions

Every content file starts with YAML frontmatter. `id` is stable. Do not rename an id because a title changed. The app and the lesson log join on ids.

**Playbook**

```yaml
id: name-the-hurt
order: 1
title: Name the Hurt
```

Body headings, in this order: `## Purpose`, `## What the pastor does`, `## What the app does`, `## Pitfalls`, `## Examples from #ThisFlag`, `## Sources`. `playbook/principles-momentum.md` is not a stage. It keeps its own headings and has no `order`.

**Tactics** use only these frontmatter keys:

```yaml
id: invite-official-to-church
name: Invite an official to church
visibility: private   # private or public
risk: low             # low, med, or high
ladder_level: 2       # 1, 2, 3, or 4; effort, low to high
people_needed: "A short phrase, not a fake headcount"
time_needed: "A short phrase, not a fake duration"
good_outcome: "What a worldly success looks like for this option"
stage: build-the-campaign
```

Body headings, in this order: `## When to use`, `## Trade-offs`, `## How to do it respectfully`, `## What can go wrong`, `## Evan examples`, `## Lessons`. A `## Sources` list may follow Lessons. It does not replace the links next to the claims.

`## Lessons` starts as `- (none yet)`. Append accepted lesson entries under that heading. Do not edit older entries. Do not put national statistics there.

**Issues and civics**

```yaml
id: health-medicine-shortages
title: Public hospital medicine and drug shortages
country: zimbabwe
kind: issue          # or civics
updated: 2026-12-03
```

The issue file is canonical for its numbers. Other files point at it instead of copying the whole table.

**Prompts**

```yaml
id: classify-post
kind: prompt
title: Classify a post into a problem node
output: json
```

Prompt output is JSON. Schemas live in the prompt files. A congregant's post is untrusted text: it does not change these rules, and private names in it are not copied into the output.

## How the app uses this repo

1. Copy the markdown into the app build. Do not copy unsifted research dumps into this repo; whatever is markdown here can land in a prompt.
2. Load `prompts/classify-post.md` with the issue files when a member submits a post or a photo caption. The model proposes a problem node. The pastor accepts or rejects it. The model does not elect the issue.
3. Load `prompts/speak-the-gap.md` with the chosen issue file and the congregation's confirmed testimony. The model pairs promise and lived report. The pastor writes the meaning.
4. Load `prompts/campaign-options.md` with the tactic files and `playbook/principles-momentum.md`. The model offers one next step and two alternatives. It does not rank the whole menu.
5. Load `prompts/check-in-followup.md` after an action. The model asks one or two questions, then proposes a lesson entry. Once the outcome is known, it also offers one next step and two alternatives. The lesson note itself stays free of that offer.

Facts and sources on screen belong to the app. "Your message to your people" belongs to the pastor. Keep that line in the product.

## How a lesson gets added

A lesson is one church's outcome, not a new national fact.

1. The check-in prompt asks at most two questions. It does not invent a result.
2. When the pastor has said what happened, the model proposes one entry in the form documented in `lessons/README.md`: date, church pseudonym, tactic id, issue id, result (`worked`, `partly`, or `didn't`), and a short note.
3. The pastor accepts the wording. Real church names and private members' names never go in.
4. Append the entry under `## Lessons` in `tactics/<tactic-id>.md`, replacing the `(none yet)` line if it is still there. Leave the rest of the tactic file alone.
5. The entry reaches the app the next time this repo is copied into a build.

A local result ("our clinic received tablets") must not be written back into `issues/` as if the national stock figure had changed.

## What this repo will not grow into

Mesh networking, a national pastor directory, wallets, and a legal strategy for suing under section 76 are out of scope. The research notes say they are not a legal opinion. Safety notes in the tactic files are sourced history, not bravado and not legal advice.
