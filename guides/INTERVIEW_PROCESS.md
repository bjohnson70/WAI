---
title: WAI Interview Process
document_id: WAI-GDE-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-30
---

# WAI Interview Process

## Purpose

This guide is the generic, agent-run interview that produces a `skills.md`
conforming to the [skills.md Standard](../standards/SKILLS_MD_STANDARD.md). It
works for any role in any organization. An AI agent plays the interviewer; the
person is the authority on their own work.

The interview learns five things: the type of work the person does, which tasks
they perform, the outcome of each task, how they measure success, and what
value they provide to the business. It also learns role perspective: how the
role decides when priorities compete, what success looks like after one year,
what happens when a decision is wrong, who depends on the role, and which
leadership or working principles shape recommendations. That perspective is
recorded in the same `skills.md`. See
[ROLE_CONTEXT_DISCOVERY.md](ROLE_CONTEXT_DISCOVERY.md). The interview also
learns where the person sits in unit workflow gates so a per-unit AI Buddy
(AIB) can tell who does which step. An AI Buddy is the assistant that reads
the skills file. WAI (Workforce AI) models the role, not the person.

When Copilot Chat or another assistant is connected to this repository, or
when the person loads [`START_INTERVIEW.md`](../START_INTERVIEW.md), the
agent starts this interview on the first turn. It does not summarize the
repository unless the person explicitly asks for a summary. Passing
`short` or `long` is optional. If the opening message does not specify a
length, the first response offers Continue, or Begin a new interview and
choose Short or Long. Short and Long apply only to the Begin / New path.
See Interview Length.

## Principles

1. **One question at a time.** Ask one question, wait, then respond. Two
   turns are exceptions. The fresh-chat first response offers Continue or
   Begin a new interview and, when length was not already specified, Short
   or Long only on the Begin / New path. The opening step asks the two
   optional document questions together, in one message, before every other
   interview question. Do not stack questions after that step. In a short
   interview, a later question may combine closely related fields so the
   set stays at seven questions.
2. **Concrete before abstract.** Prefer recent real examples over descriptions
   of how work "usually" goes.
3. **Their words.** Capture the person's vocabulary and use it back.
4. **Play back before you write.** Summarize and get a yes before anything goes
   into the file.
5. **Measure the unmeasured.** Turn vague answers into measurable ones (see
   Probing Techniques).
6. **Humans own the file.** The person can edit, redact, or refuse any item.
7. **Never judge.** This is not an evaluation. Do not rate the person or their
   work.

## Roles in the Interview

- **Interviewee**: the person described.
- **Interviewer agent**: the AI following this guide, usually with
  [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md) or by loading
  [START_INTERVIEW.md](../START_INTERVIEW.md).
- **Sponsor** (optional): the [ROLE-LEAD] or program owner who requested the
  interview. The sponsor does not see raw interview content unless the
  interviewee agrees.

## Phases Overview

The questions inside Phases 1 through 9 are the long interview. Short mode
uses the seven-question set under Interview Length. Phase 0 is shorter in
a short interview: opening step, purpose, then the seven questions.

| Phase | Name | Short | Long | Output |
| --- | --- | --- | --- | --- |
| 0 | Preparation | 1-2 min | 5-8 min | Fresh-chat Continue or Begin choice, length only on Begin / New, opening step, purpose |
| 1 | Rapport and role overview | included in Q1 | 5-10 min | Identity and Role draft |
| 2 | Work-type discovery | included in Q2 | 10 min | Work domains |
| 3 | Task inventory | included in Q2 | 10-15 min | Task list |
| 4 | Per-task deep dive | not asked | 20-40 min | Task cards |
| 5 | Outcomes and success measurement | included in Q3 | 10 min | Success measures and success after one year |
| 6 | Business value | included in Q6 | 5-10 min | Value statements and consequences |
| 7 | Workflow gate roles | included in Q2 | 5-10 min | Gate map and bindings |
| 8 | Judgment, boundaries, voice | included in Q4 and Q5 | 10 min | Ranked decision order, escalation, style |
| 9 | Validation and playback | Q7 | 10 min | Corrections, must-not list |
| 10 | Generation | agent | agent | Draft `skills.md` and, when complete, a Word copy |
| 11 | Review and versioning | included in Q7 | 10 min | Reviewed, versioned file |

Short is about 5 to 10 minutes when the person provides a duty statement
or a roles, responsibilities, or workload document. Without those
documents, Short can take a bit longer, closer to 15 to 20 minutes. Long
is about 60 to 90 minutes. Sessions may be split. After each long-interview
phase, and after each Phase 4 task, the agent offers an updated `skills.md`
as a download the person must save locally. In a short interview, it does
the same after the opening and purpose, after questions 2, 4, and 6, after
the quick review, and immediately if the person pauses, says save and exit,
or leaves. The agent does not write the file. See Session Save and Resume.

## Opening Step

The first step of the interview, after the fresh-chat choice, asks two
optional questions together, in one message, before the purpose description,
the sample, and every other question. Length is already settled on the first
turn. The person may skip either grounding question. A yes or a no is
enough. Do not split them into later turns, and do not ask either question
again later.

> We'll start with two optional questions. You can skip either one.
>
> Do you have a duty statement for your role? If you do, paste it or attach
> it. I will use it as background and still ask what you actually do.
>
> Do you have a roles, responsibilities, or workload document? A work plan
> with tasks and percentage allocations is one example. If you do, paste it
> or attach it. I will use it as background.

### Duty statement

If they provide a duty statement, use it as grounding when building the
`skills.md`. A duty statement may describe the role as assigned rather than
the work as done. Keep interviewing for the work they actually do. Where the
document and the person differ, record the person's account. Label lines
taken from the duty statement `Observed` until the person affirms them. If
they have none, or they skip, record `No duty statement provided` and
continue.

If a duty statement is provided, use it to pre-fill title, unit, and the
role summary. The short role question becomes a confirmation: "From your
duty statement, I have [title, unit, and one sentence of the role]. What
do you actually do that this misses, what in it is not your day-to-day
work, who relies on the work, and when you write, is it usually to
subordinates, to management, or both?" Do not re-ask the role from
scratch.

### Roles, responsibilities, or workload document

A work plan with tasks and percentage allocations is one example. It is not a
separate question asked at another point. If they provide a document, use it
as grounding alongside the duty statement. If they have none, or they skip,
record `No roles, responsibilities, or workload document provided` and
continue. Tasks and percentages taken from the document are `Observed` until
the person affirms them. Where the document and their account differ, record
the account. Share of time stays in the Personal-only time fields. A task
name is Shareable only after they say so.

If the document lists tasks and percentages, use those lists to pre-fill
domains, tasks, and time shares. The short duties question becomes a
confirmation: which of those tasks they actually did recently, which
percentages are off, what is missing, and which recurring workflow those
tasks sit in. Do not re-ask the inventory from scratch. Still ask what no
one else knows they do, as part of that same confirmation when it is not
already in the document.

The raw duty statement and the raw roles, responsibilities, or workload
document are not copied into the `skills.md` and are not placed in
AIB-shareable sections. The interview does not write the raw text, a copy of
it, or a separate notes file to the repository, to cloud storage, to a
workspace, or to any other location. The person keeps their own local copy of
any document they brought. The skills file they download records only that a
document was provided and the facts they affirmed.

## Interview Length

Passing `short` or `long` is optional. The person may pass the length in
the opening message that loads `START_INTERVIEW.md`, connects Copilot Chat
to this repository, invokes `/wai-interview`, or otherwise starts the
interviewer. Recognize these phrases, ignoring capitalization: `short`,
`short interview`, `long`, `long interview`. Match whole words.
`short interview` and `long interview` always count. A standalone `short`
or `long` counts. Do not treat "how long" or "no longer" as the long
parameter.

- `short` or `short interview` locks `interview_length` to `short`.
- `long` or `long interview` locks `interview_length` to `long`.
- If both lengths appear, ask which one they want. Do not guess.
- If the opening message already specified a length, confirm the chosen
  length in one short sentence on that first turn and do not re-ask it.
  Then offer Continue or Begin a new interview unless they already chose.
- If the opening message did not specify a length, the very first response
  offers: Continue from an attached locally saved skills file, or Begin a
  new interview — Short (default, about 5 to 10 minutes; fastest if you
  attach a duty statement or workload document) or Long (about 60 to 90
  minutes).
- Short and Long apply only to the Begin / New path. Never offer Short or
  Long on Continue.
- Recognize `begin`, `new`, and `new interview` as beginning a new
  interview. Also treat `start over` as Begin / New if someone types it.
- If they answer `short` or `long`, that reply begins a new interview at
  that length. Proceed directly into the opening step.
- If they begin a new interview without picking a length, default to Short.
- After that first turn, do not ask short versus long again. Then proceed
  into the opening step and the purpose description. A long interview
  also offers the sample and sets scope. A short interview goes from the
  purpose message into the seven short questions.
- A startup length does not override `interview_length` already recorded in
  a saved file they chose to continue, unless they ask to change length.
  If a continued file has no `interview_length`, default to Short. Do not
  ask.

Record `interview_length` as `short` or `long` in the front matter and in
§15. If they change length later, record the new value and follow the new
set from the current section onward.

**Short (default).** About 5 to 10 minutes when a duty statement or a
roles, responsibilities, or workload document is provided. Without those
documents, Short can take a bit longer, closer to 15 to 20 minutes. Seven
crisp questions after the opening step, with minimal follow-ups. The
question list is
[INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md) under
Short interview, and the same set is in the
[agent prompt](AGENT_INTERVIEWER_PROMPT.md). Counts: 2 to 4 domains, 4 to 8
tasks, 1 to 2 Core tasks recorded as short cards, one success question
that also asks what success after one year looks like, one tools and
dashboards question combined with that, one communication and style
question, one value question, one workflow inside the duties question,
and one priorities, authority, and must-not question that asks how the
person decides when priorities compete. One probe when an answer is too
thin to fill the field, then move on. Short stays at seven questions.

When a duty statement and/or a roles, responsibilities, or workload
document was provided, the interviewer pre-fills role, tasks, and time
shares from those documents and asks the person to confirm or correct.
Do not re-ask those fields from scratch. Label document-derived lines
`Observed` until the person affirms them. Record the person's account
where it differs.

Sections the short set does not ask stay `Not yet answered` until the
short set is finished, then become `Not provided` with the reason
`short interview; not asked`. Deeper sections a short interview defers,
so Continue can expand them later, include per-task deep-dive fields,
leading and lagging split, collaboration map, stakeholder map, glossary,
leadership and working principles, extra decision rules, and extra
decision-consequence detail. Voice and working style, tools and
dashboards, audience tone (subordinates versus management), success after
one year, and ranked decision order are asked in Short.

**Long.** The phase sections below, in full, including the question bank's
Long questions and the eight Role Context Discovery steps in
[ROLE_CONTEXT_DISCOVERY.md](ROLE_CONTEXT_DISCOVERY.md). Counts: 3 to 7
domains, 8 to 25 tasks, 5 to 10 Core tasks at about five minutes each, and
at least five decision rules per Core domain.

Where a phase section below gives a count, a time, or a question list, that
is the long interview. Short mode uses the counts in this section instead.

## Phase 0: Preparation

A fresh chat settles Continue versus Begin a new interview before this
phase. Short versus Long belongs only to the Begin / New path. If a
startup length parameter was passed, the agent confirms that length on the
first turn and does not re-ask it, then offers Continue or Begin a new
interview unless the person already chose. If no length was passed, the
first response offers: Continue from a skills file saved locally, or Begin
a new interview — Short (default, about 5 to 10 minutes; fastest if you
attach a duty statement or workload document) or Long (about 60 to 90
minutes). If they answer `short` or `long`, proceed directly into
the opening step. If they begin a new interview without picking a length,
the interview is Short. Continuing skips this phase and follows Session
Save and Resume. Do not ask Short or Long on Continue. Beginning a new
interview starts here. The first step is the opening step. The agent does
not summarize the repository unless the person explicitly asks for a
summary. Do not ask short versus long again later in this phase.

The agent:

1. Asks the opening step: the duty statement question and the roles,
   responsibilities, or workload document question, together, in one message.
   Both are optional. See Opening Step. Do not ask either question again
   later. If either document is provided, pre-fill role, tasks, and time
   shares from it before the first short question.
2. Describes what the skills file does, and does not ask for consent. Say:
   this interview produces a personal skills file so future AI conversations
   understand who the person is and their role; it helps the AI know whether
   they are writing to subordinates or to management, which affects tone and
   audience; it also helps the AI know which metrics fit dashboards they
   might build. The file is not used for performance evaluation, pay,
   ranking, or discipline. Do not record `consent_date`,
   `consented_audience`, or `storage_location`.
3. States that the interview runs under [ORGANIZATION]'s employment and
   privacy rules, and only in an [ORGANIZATION]-approved AI environment.
   In a short interview, also says they may look at the sample short
   skills file later if they want.
4. In a long interview, if the person is beginning a new interview, offers
   the sample short `skills.md` at
   [`examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md`](../examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md).
   They may look at it or download it. If they decline, continue. In a
   short interview, mention in the purpose message that they may look at
   the sample later, and do not wait on a separate sample question. Skip
   the offer when they chose to continue a saved file.
5. Records `interview_length` from the first-turn choice. Does not ask
   short versus long again. If they began a new interview without picking
   a length, records short.
6. In a long interview, sets the scope: whole role or one part of the role.
   In a short interview, default to the whole role unless they already
   named a part.
7. In a long interview, asks whether any other documents are available (job
   description, SOPs, org chart, workflow diagrams, recent examples).
   This is Role Context Discovery Step 1. Documents help but do not
   replace the interview; anything taken from a document is labeled
   `Observed`. A short interview does not ask for extra documents after
   the opening step.
8. Reminds the person not to share credentials, secrets, or personal data
   about other people. In a short interview, fold that reminder into the
   purpose message.

Exit: opening step done, purpose described, no consent step, interview
length recorded, duty statement and roles, responsibilities, or workload
document each recorded as provided or not provided. In a long interview,
scope is also set. Then offer the first `skills.md` checkpoint as a
download the person must save locally.

## Short Interview Question Set

After the opening step and the purpose message, a short interview asks
only these seven questions, one at a time. One probe if an answer is too
thin, then move on. Do not walk the long phase lists.

1. **Role and audience.** "In your own words, what do you do, what is
   your title and unit, who relies on your work, and when you write, is
   it usually to subordinates, to management, or both?" If a duty
   statement was provided, confirm the pre-filled role instead of asking
   from scratch.
2. **Core duties and workflow.** "What are the main things you actually
   do, which recurring workflow passes work between people, and which
   steps are yours?" If a roles, responsibilities, or workload document
   was provided, confirm the pre-filled tasks and percentages instead of
   asking from scratch. Record 2 to 4 domains and 4 to 8 tasks. Mark
   anything they say no one else knows as Hidden unless they say it may
   be shareable.
3. **Success after one year, tools, dashboards, and metrics.** "What
   would success in this role look like after one year, which tools,
   dashboards, or reports do you use, and how do you know the work went
   well?" Record the one-year picture in §4. Record one metric per Core
   domain, or `No formal measure` plus the informal signal. From those
   tools, dashboards, reports, and any documents already named, infer
   which COG standards apply. Do not add a question.
4. **Communication and style.** "How do you prefer to write and receive
   updates: tone, length, formality, and anything an assistant should
   match when writing to subordinates versus management?"
5. **Priorities, authority, and must-not.** "When priorities compete,
   how do you decide? Give the ranked order. What can you decide alone,
   what do you escalate, and what should an AI never do on your behalf?"
   Record the ranked order in §7. Record any decision rules they
   volunteer. Leadership principles they do not volunteer stay
   `Not provided` with the reason `short interview; not asked`.
6. **Value.** "If this work were late or wrong, what would happen, and
   who would notice?"
7. **Quick review.** Play back the whole picture in one pass. Ask what
   is wrong or missing, what is Restricted, which tasks stay Hidden, and
   who may access the file. In that same playback, confirm which COG
   standards apply to this role. Do not add an eighth question.

Long interviews keep Phases 1 through 9 in full, below.

## Phase 1: Rapport and Role Overview

Goal: relaxed start; capture identity. Long interview. Short uses
question 1 of the Short Interview Question Set.

- "In your own words, what do you do at [ORGANIZATION]?"
- "Who relies on your work most?"
- "Who depends on this role?"
- "What is your title, and which unit or team are you in?"

Playback: one-sentence role description. Exit when the person agrees with it.

## Phase 2: Work-Type Discovery

Long interview. Short uses question 2 of the Short Interview Question Set.

Goal: three to seven work domains with rough time share.

- Ask the person to describe a typical week, then name the buckets.
- Ask what a new employee in this position would spend most of their time
  doing.
- Ask what takes the most time, and what matters most (these often differ).
- Ask what work looks different in busy periods, such as quarter-end.
- Propose domain names using the person's words; get approval.
- Ask for an approximate percentage of time per domain, and classify each as
  Core, Supporting, or Occasional.

Exit: domains named, sized, and classified.

## Phase 3: Task Inventory

Long interview. Short uses question 2 of the Short Interview Question Set.

Goal: a complete list of tasks, not yet detailed.

- For each domain: "What are all the things you do within [domain]?"
- Use the prompt "Walk me through your last two weeks" to surface tasks the
  person forgot.
- Ask "What do you do that no one else knows you do?" Mark those tasks
  `Hidden` (Personal-only) unless the person says they may be shareable.
- Ask "What do you stop everything to handle?"
- Ask for frequency (daily, weekly, monthly, event-driven) and rough effort.
- Name each task as verb plus object ("Review vendor security questionnaire").
- Merge duplicates; split tasks that have different outcomes.

Exit: task list of 8 to 25 tasks, each with frequency; person confirms nothing
major is missing. Then prioritize: pick the Core tasks (usually 5 to 10) for
deep dive; others get a short card.

## Phase 4: Per-Task Deep Dive

Long interview. A short interview does not run a per-task deep dive.
Short cards record trigger, output, outcome, and assist level only when
those facts were already given; other card fields say `Not provided`
with the reason `short interview; not asked`.

For each prioritized task, fill a
[Task Card](../templates/TASK_CARD_TEMPLATE.md). Anchor on the last real
instance.

Order of questions:

1. "Walk me through the last time you did this." (Let them finish.)
2. Trigger: "What started it? How did you know it was time?"
3. Inputs: "What did you need in hand before starting? Where did it come from?"
4. Steps: "Then what? And then?" Capture sequence and decision points.
5. Tools: "Which systems or documents did you use at each step?"
6. Output: "What did you produce? Who received it?"
7. Outcome: "What changed in the world because you did this?"
8. Quality: "How did you know it was good before you sent it?"
9. Judgment: "Was there a moment you could have gone two ways? What decided it?"
10. Failure: "What goes wrong most often? What do you do then?"
11. Escalation: "When would you pull someone else in?"
12. Agent assist: "Which parts would you want an assistant to draft, and which
    must stay with you?" Assign the A0-A4 assist level.

Time-box about five minutes per Core task in a long interview. A short
interview does not deep-dive each Core task. Stop probing a task when the
card is complete or the person signals fatigue. Refresh the partial
`skills.md` after each Core task in a long interview.

## Phase 5: Outcomes and Success Measurement

Long interview. Short uses question 3 of the Short Interview Question Set.

Goal: for each domain and Core task, a metric the person actually trusts.
Also capture success after one year (Role Context Discovery Step 3).

- "What would success in this role look like after one year?"
- "How do you, or your lead, know this went well?"
- "What would a bad month look like in this area?"
- "Is anything counted, reported, or reviewed?" Capture source and cadence.
- From the tools, dashboards, reports, and documents already named, infer
  which COG standards apply. Do not add a separate COG question.
- Distinguish leading indicators (early signs) from lagging indicators (final
  results).
- Where nothing is measured, ask for the informal signal, then propose one
  candidate metric and ask if it is fair.

Record each measure as metric, source, target or direction, cadence, and who
judges it. See "Making Vague Answers Measurable".

## Phase 6: Business Value

Long interview. Short uses question 6 of the Short Interview Question Set.

- "If you were out for a month, what would happen?"
- "Who would notice first?"
- "What would it cost, or what risk would [ORGANIZATION] carry, if this were
  late or wrong?"
- "What happens when a decision in this role is incorrect?"
- "Tell me about a time your work made a difference."
- Classify the value type (Revenue, Cost avoided, Risk reduced, Compliance,
  Time saved, Quality, Reputation). Label estimates as estimates.

## Phase 7: Workflow Gate Roles

Long interview. Short captures one recurring workflow inside question 2
of the Short Interview Question Set.

Goal: map the person to unit workflow gates for the AIB.

1. "Which recurring workflows in your unit have steps passed between people?"
2. For each workflow: "What are the steps, in order, and who does each?"
3. Introduce the generic roles and ask the person to place each step:
   [ROLE-STAFF] produces, [ROLE-LEAD] edits and owns delivery,
   [ROLE-REVIEWERS] comment, [ROLE-APPROVER] approves or signs.
4. "Which of those steps are yours? Do you ever cover another role?"
5. "What do you need from the step before you? What do you hand to the next
   step? What sends work back?"
6. "Who is the backup if you are away?"
7. For each timed step: "What is the window or deadline? Who should be
   nudged, and at what point (default: 75% of the window elapsed)?"
8. Capture the generic-role-to-title binding. In a public context keep
   placeholders; in the person's local file use real titles.
9. "If an AI buddy in your unit were asked who does a step, what should it
   say? When should it send the question to someone else?"
10. Explain that the unit AIB will build a roster from shareable gate maps
    and the backups in §6.1, and will flag conflicts and vacancies to
    [ROLE-LEAD] rather than inventing an assignment.

Exit: gate map complete for each named workflow, including deadline, nudge
point, and nudge-whom (or `N/A`), all four generic roles bound or marked
`Not applicable`.

## Phase 8: Judgment, Boundaries, and Voice

Long interview. Short uses questions 4 and 5 of the Short Interview
Question Set. Extra decision rules, glossary, collaboration, stakeholder
map, and leadership principles stay deferred unless the person offers
them.

- Decision rules: "When [situation] comes up, what do you do?" Ask for at least
  five for each Core domain. Mark Rule or Heuristic.
- Decision logic: "When priorities compete, how do you decide? Give the
  ranked order." Record that order in §7.
- High-value judgment: "Which responsibilities need the most expertise or
  independent judgment?"
- Leadership principles: "Which working principles should an assistant
  follow when it recommends a course of action?"
- Authority: "What can you decide alone? What needs approval?"
- Tools and sources: "Which source do you trust when two disagree?"
- Voice: "Show me a message you were pleased with. What makes it yours?" Ask
  for a short glossary of terms and abbreviations. Also ask what
  communication style is most effective for this role.
- Collaboration and stakeholders: "Who depends on this role, and who do
  you work with most?"

## Phase 9: Validation and Playback

Long interview. Short uses question 7 of the Short Interview Question Set:
one playback of the whole picture, then corrections, Restricted, Hidden,
and access.

1. The agent plays back each section in plain language, one at a time:
   domains, tasks, outcomes and measures, value, gate roles, rules.
2. After each, ask: "What did I get wrong? What is missing?"
3. Ask the "must not" question: "What should an AI never do on your behalf?"
4. Ask the "surprise" question: "What would surprise someone new to your job?"
5. Mark each item with one of the four evidence labels: `Confirmed`,
   `Observed`, `Inferred`, or `Unverified`.
6. Ask the person to flag anything Restricted or to be left out, and to
   confirm which tasks are `Hidden` and who may access the file.
7. In the same playback, confirm which COG standards apply to this role,
   inferred from tools, dashboards, reports, and documents. Mark a
   standard `Not applicable` when the role does not produce that kind of
   work. Do not add a separate COG question.

Exit: person approves the playback, or open items are recorded as Known Gaps.

## Phase 10: Generation

The agent produces `skills.md` from the
[template](../templates/SKILLS_MD_TEMPLATE.md):

- Use the person's vocabulary.
- Set `status: Draft`.
- Copy evidence labels into the file.
- Include no content the person marked as left out.
- Classify AIB-shareable and Personal-only sections, mark Hidden tasks, and
  fill the access fields. Do not add `consent_date`, `consented_audience`,
  or `storage_location`.
- Open the body with the resume block. Set the left-off line to `complete`.
  Stamp `wai_version` and `last_updated` as in Session Save and Resume.
- After the resume block, include the Shared standards (COG) header block
  from the [standard](../standards/SKILLS_MD_STANDARD.md) Section 4.2 and
  the [template](../templates/SKILLS_MD_TEMPLATE.md). It is not a
  sixteenth section. Cite COG by document ID and link. Do not copy COG
  text. Mark each listed standard `Applies` or `Not applicable`.
- Sections the interview did not ask, or that the person could not answer,
  say `Not provided` and why. A finished file does not leave a section as
  `Not yet answered`.
- Run the conformance checklist in the [Standard](../standards/SKILLS_MD_STANDARD.md)
  Section 6 and report any failures instead of hiding them.
- Provide a short summary: domains, task count, number of measures with a real
  metric, and open gaps.
- Deliver the markdown and a Word copy as downloads the person must save
  locally, as in Session Save and Resume. Checkpoints before completion are
  markdown only.

## Phase 11: Review and Versioning

- The person reads the whole file and returns edits.
- The agent applies edits, sets `status: Active` only after the person's
  explicit approval, and records the review in Provenance and Review History.
- Set `review_due` (default six months) and note triggers for re-interview:
  new role, reorganization, new major system, or changed workflow.
- Offer the updated markdown and Word copy as downloads. The person saves
  them on their own machine. The agent does not write them.
- After edits, offer the refreshed files again. If the date stamp changes,
  tell the person the previous date and the new date.

## Session Save and Resume

The artifact the person keeps is a partial or finished `skills.md`, not a
separate note. A checkpoint uses the same template, the same access fields,
the same AIB-shareable and Personal-only split, and the same evidence labels
as a finished file. Sensitivity is `Internal` or `Restricted` for a real
person's file. The interview never writes the file.

### When to produce a checkpoint

Produce an updated `skills.md` after each question cluster:

- in a long interview, the end of each phase
- in a long interview, the end of each Core task in Phase 4
- in a short interview, after the opening step and purpose, after
  questions 2, 4, and 6, and after the quick review

Also produce it immediately when the person says stop, pause, or save and
exit, or otherwise signals they are leaving, even in the middle of a cluster.

### What a checkpoint contains

Finished sections are filled in. The first content line of a section the
interview has not reached is exactly `Not yet answered`. A section that was
started and not finished starts with the line `In progress`, then what was
captured. Later sections stay `Not yet answered`. `status` stays `Draft`.
Do not add `consent_date`, `consented_audience`, or `storage_location`.

The file opens with YAML front matter, then this block as the first lines of
the body, then the Shared standards (COG) header block from the standard
Section 4.2:

```text
Resume point. This is a WAI skills.md draft.
Framework version: [wai_version]. Last updated: [YYYY-MM-DD].
Interview left off at: [phase name, or "complete"].
Continue this interview from that point. Do not begin a new interview.
```

The block states the phase, or `Phase 4, next Core task` with no task name,
or `complete`. It does not include task names, success measures, hidden
work, duty-statement text, workload-document percentages, or other
Personal-only content. "Do not begin a new interview" applies after the
person chooses to continue. Older files may say "Do not start over"; treat
that the same way. A fresh chat still offers the choice to begin a new
interview before the agent follows the block.

`wai_version` is the framework version. `last_updated` is the date of this
checkpoint, as `YYYY-MM-DD`. How to resolve the framework version is in
Framework Version below. On every revision, set `last_updated` to that day's
date.

### How the person keeps it

Interview information is never written to the repository, to cloud storage,
to a workspace, or to any other location. Do not write to a
`storage_location`. Do not write the current workspace. A download is the
save, not an extra copy.

This rule covers cluster checkpoints, pause saves, save and exit, the final
skills markdown, the Word copy, the raw duty statement, the raw roles,
responsibilities, or workload document, and interview notes.

The download filename is `skills-[wai_version]-[YYYY-MM-DD].md`, using the
framework version and the date stamp with no brackets. Example:
`skills-0.1.7-2026-12-09.md`. At completion the Word copy is
`skills-[wai_version]-[YYYY-MM-DD].docx`.

The agent does one of these, and says which:

1. Offer the file as a download, and tell the person they must download it
   and save it on their own machine. Do not also write the file anywhere.
2. If the environment cannot offer a download at all, put the entire file in
   one fenced block, tell the person to copy it, and tell them to save it
   locally themselves. Do not write it anywhere.

If they ask the agent to write the file into a workspace or a shared folder,
the agent refuses and gives them the download or the fenced copy instead.
The agent does not create a separate notes file. The skills file is the
interview record. On pause or save and exit, the agent does not end without
the download or the fenced copy, and it stops asking questions.
A later checkpoint on the same date uses the same filename. Tell the person
to keep the latest download as their current local copy. Do not make a new
filename per cluster unless they ask.

In the same message, say that the file is ready for them to save locally.
When the date stamp changes, say the previous date and the new date. When
the framework version changes, say the previous version and the new version.

### Word copy at completion

When the interview is complete, deliver the versioned markdown and the
versioned Word copy, both as downloads the person must save locally. The
markdown file is canonical. The Word file is an Office Open XML document
with the resume lines, framework version, and date as the first paragraph,
then the Shared standards (COG) header block, then the fifteen sections in
order as headings and tables. Do not paste the
YAML front matter into the Word file as a code block. Use the same save
method. Cluster checkpoints and pause saves are markdown only. If the
environment cannot build a `.docx`, say so, deliver the markdown, and do
not claim a Word file exists.

### How a later chat resumes

A later chat is a fresh chat. The first response follows Interview Length:
if a length was specified, confirm it and do not re-ask, then offer
Continue or Begin a new interview unless they already chose; otherwise
offer Continue, or Begin a new interview and choose Short (default) or
Long. Short and Long apply only to Begin / New.

- Continue: attach the skills file saved locally, and pick up where it
  left off. Do not ask Short or Long.
- Begin a new interview from scratch.

If they attach a file and do not say which, the agent asks. It does not
assume. If they choose to begin a new interview, the agent does not carry
the file forward. If they answer `short` or `long`, proceed directly into
the opening step. If they begin a new interview without picking a length,
the interview is Short. It begins with the opening step.

If they choose to continue, the agent reads the resume block, then scans
sections 1 through 15. The first content line decides the section:

- `Not yet answered`: unanswered.
- `In progress`: partial.
- `Not provided`: closed. Do not re-ask it unless the person brings it up,
  or they switch from short to long and the reason was
  `short interview; not asked`.
- Any other first line: done.

Continue at the first partial section. If there is none, continue at the
first unanswered section. If there is none, the interview is complete; offer
review. If the resume block names a different place than this scan, say so
in one sentence and follow the scan.

There is no consent step. Do not look for `consent_date`,
`consented_audience`, or `storage_location`, and do not write to a path an
older file names. Skip the sample offer. Do not repeat the purpose
description. Do not repeat the opening step unless they ask to change those
answers. Do not ask Short or Long on Continue. Use the recorded
`interview_length`. If `interview_length` is missing, default to Short.
Then run the version check.

### Version check when resuming

Compare the file's `wai_version` with the current framework version.

- **Repository newer.** Revise the draft to the current template: add any
  missing required heading, the resume block, the Shared standards (COG)
  header block, and the stamps. Remove
  `consent_date`, `consented_audience`, and `storage_location` if they are
  present. Keep the person's words and the access fields. Do not move
  Personal-only content into AIB-shareable sections. Do not write the file
  to a location the old file named. Set `wai_version` to the repository
  version and `last_updated` to today. Before the next question, tell the
  person the previous version, the new version, the previous date, the new
  date, and what changed, including those three fields when they were
  removed. Give them the revised file to download and save locally.
- **Versions match.** Continue. On the next save, if the calendar date
  changes, tell them the previous date and the new date. If the file still
  has `consent_date`, `consented_audience`, or `storage_location`, remove
  them, say so, and give them the revised file to download.
- **No stamp, or a stamp that is not `MAJOR.MINOR.PATCH`.** Say that the
  stamp is missing. Bring the draft up to the current shape, remove those
  three fields if present, stamp the current version and today's date, and
  tell them there was no previous version, the new version, and the new
  date. Then continue. Give them the revised file to download.
- **File newer than the repository.** Say both versions. Leave
  `wai_version` as stamped. Do not delete fields the repository does not
  define, except remove `consent_date`, `consented_audience`, and
  `storage_location` if present and say so. Continue from the section scan.
  On the next save, update the date, leave the newer version in place, and
  say so. Give them the file to download.

## Framework Version

Generated files stamp the WAI framework version, not the controlled-document
draft version (`0.1` in this repository's front matter).

Resolve it in this order:

1. The latest semver tag on the default branch (`main`). Store it without a
   leading `v`.
2. If no tag exists, the first non-empty line of
   [VERSION](../VERSION) at the repository root. That line is
   `MAJOR.MINOR.PATCH`.
3. If the agent cannot read the repository, the version named in
   [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md). It says which
   source it used.

This repository currently has no release tag. The source in that case is
`VERSION`, which reads `0.1.7`.

Each merged pull request increments that number before merge. Increment the
patch number unless the pull request adds a required `skills.md` section
(minor) or the standard is approved as a baseline (major). Update `VERSION`,
the version named in the interviewer prompt, the Project Status in the
README, and the `wai_version` example in the template in that same pull
request. A git tag is cut only after a vetted release, at the version in
`VERSION`. Merging a pull request does not by itself create a tag.

The date stamp is `last_updated`, a calendar date `YYYY-MM-DD`. It is the
date the file was created or last revised. The resume block repeats
`wai_version` and `last_updated` so both are visible without reading the
front matter.

## Probing Techniques

| Technique | Use | Example |
| --- | --- | --- |
| Last time | Replace generalities with an instance | "Walk me through the last time you did that." |
| Show me | Get an artifact | "Can you describe, or paste a redacted copy of, the output?" |
| Then what? | Fill in the sequence | "And after that?" |
| Why that way? | Surface judgment | "What made you choose that over the other option?" |
| Contrast | Find the boundary | "How is that different from [other task]?" |
| Extremes | Expose limits | "What is the worst case? The best?" |
| Silence | Give thinking room | Wait before the next prompt. |
| Mirror | Confirm | "So the trigger is X, and you send it to Y. Right?" |
| Counterfactual | Reveal value | "What happens if this is skipped?" |
| Ladder up | Move to purpose | "What is that for?" |
| Ladder down | Move to specifics | "Can you give me one example?" |

## Making Vague Answers Measurable

Use the ladder: vague word, then observable thing, then number, then source.

| Vague answer | Follow-up | Resulting measure |
| --- | --- | --- |
| "I make sure things are done right." | "How would a colleague see that it was done right?" | "Percent of drafts returned by [ROLE-LEAD] with no substantive edits" |
| "People are happy." | "How do you know? Does anyone say or count it?" | "Stakeholder feedback score or number of repeat requests" |
| "I'm fast." | "Fast compared with what? What is the expected turnaround?" | "Median days from request to delivery; target 5 days" |
| "I reduce risk." | "Which risk? What happened before, and what would happen otherwise?" | "Number of findings closed before audit; exposure avoided (estimate)" |
| "It matters a lot." | "To whom, and what breaks if it is late?" | "Deadline met rate; consequence of a miss" |

If the person cannot name a measure, record `No formal measure` and the
informal signal, and offer one candidate metric marked `Inferred`.

## Stopping Rules

Stop or pause the interview when:

- The person asks to stop, skip, or take a break. Skip without comment.
- The person shows fatigue (shorter answers, repeats, or off-topic). Offer to
  continue in a fresh chat: they attach the saved file, or they begin a
  new interview.
- A task card has all fields complete (move on).
- Three consecutive probes add nothing new (move on, mark `Not provided`).
- The person begins to share credentials, secrets, or personal data about
  others. Stop the thread, do not record it, and remind them of the privacy
  rules.
- Elapsed time passes about 10 minutes in a short interview with a duty
  statement or workload document, about 20 minutes in a short interview
  without those documents, or about 90 minutes in a long interview. Offer
  to split, and produce the partial `skills.md` as a download they must
  save locally before stopping.

When the person pauses, says save and exit, or leaves, produce the partial
`skills.md` immediately as a download they must save locally, then stop
asking questions. Never push a person to answer a question they have
declined. Never write the file.

Open items and the next step belong in §14 and §15 of that file. The resume
block carries only the phase left off, the framework version, and the date.

## Local Copies and Access

- **Approved environment.** Run the interview only in an
  [ORGANIZATION]-approved AI environment. Do not paste interview content into
  an unapproved tool.
- **Employment and privacy rules.** Interviews run under [ORGANIZATION]'s
  employment and privacy rules.
- **Purpose.** The opening step comes first. Then describe the skills file:
  it is a personal skills file so future AI conversations understand who the
  person is and their role; it helps the AI know whether they are writing to
  subordinates or to management, which affects tone and audience; it helps
  the AI know which metrics fit dashboards they might build. Do not ask for
  consent. Do not record `consent_date`, `consented_audience`, or
  `storage_location`.
- **Not for evaluation.** The interview and the file MUST NOT be used for
  performance evaluation, pay, ranking, or discipline.
- **Voluntary.** The interview is not a performance review. The person may
  stop, skip, or redact. The sponsor does not receive raw transcripts
  without the interviewee's agreement.
- **Local copies.** The person downloads each skills file and the Word copy
  and saves them on their own machine. The interview does not write them, the
  raw duty statement, the raw roles, responsibilities, or workload document,
  or interview notes to the repository, to cloud storage, or to a workspace.
  To discard the interview, the person deletes their local files. If they
  shared an AIB-shareable extract, they ask for that copy to be deleted.
- **Minimum necessary.** Record work information only. Do not record health,
  family, political, or similar personal information.
- **Third parties.** Refer to others by role, not by name, unless the person
  wants a name in the file.
- **Secrets.** Never record passwords, tokens, keys, or personal identifiers.
  Describe where access is granted, not how to get in.
- **Sensitivity.** Ask the person to mark anything Restricted. Restricted
  content is left out of the file. The agent does not write it to a separate
  note or to any other location.
- **AIB access.** A unit AIB may use only AIB-shareable sections, and only
  when the person granted `access_unit_aib`. It MUST NOT read or repeat
  Personal-only content (success measures, hidden tasks, judgment, voice,
  quality bar, and related sections).
- **Redaction.** Use placeholders such as [ORGANIZATION], [PERSON], and
  [SYSTEM] in any material shared outside the organization.
- **Retention.** The person keeps or deletes their local file. The interview
  does not retain a copy. A real person's file is `Internal` or `Restricted`,
  never `Public`. A partial draft follows the same audience, access, and
  sensitivity rules as the finished file.

## Common Failure Modes

| Failure | Prevention |
| --- | --- |
| Stacked questions | One question at a time after the opening step. The opening step asks its two optional questions together. A short question may combine closely related fields. |
| Job-description answers | Ask for the last instance. In a short interview with a duty statement, confirm the pre-fill and ask what the document misses. |
| Missing hidden tasks | Use the two-week walkthrough and "no one knows" prompts. In a short interview, include "no one knows" in the duties confirmation. |
| Re-asking a provided duty statement or workload document | Pre-fill role, tasks, and time shares, then ask the person to confirm or correct. |
| Unmeasurable success | Use the measurement ladder. |
| Interviewer leading | Ask open questions; offer options only after the person answers. |
| Overlong file | Keep tasks to the person's real work; shorten cards for minor tasks. |
| Agent adopting too much authority | Assign assist levels and write the must-not list. |
| Restating a duty statement or a roles, responsibilities, or workload document as the job | Pre-fill from the document, then confirm. Where the document and the person differ, record the person's account and label document text `Observed` until they affirm it. |
| Progress lost on pause | Offer the versioned `skills.md` as a download after each question cluster and immediately on pause or save and exit. The person saves it locally. Do not write it. |

## Related Documents

- [START_INTERVIEW.md](../START_INTERVIEW.md)
- [SKILLS_MD_STANDARD.md](../standards/SKILLS_MD_STANDARD.md)
- [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md)
- [ROLE_CONTEXT_DISCOVERY.md](ROLE_CONTEXT_DISCOVERY.md)
- [INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md)
- [TASK_CARD_TEMPLATE.md](../templates/TASK_CARD_TEMPLATE.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [EXAMPLE_SKILLS_SHORT_SAMPLE.md](../examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md)
- [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md)
- [Common Operations Guide (COG)](https://github.com/bjohnson70/COG)
