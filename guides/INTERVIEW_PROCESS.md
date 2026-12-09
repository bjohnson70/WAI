---
title: WAI Interview Process
document_id: WAI-GDE-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-09
---

# WAI Interview Process

## Purpose

This guide is the generic, agent-run interview that produces a `skills.md`
conforming to the [skills.md Standard](../standards/SKILLS_MD_STANDARD.md). It
works for any role in any organization. An AI agent plays the interviewer; the
person is the authority on their own work.

The interview learns five things: the type of work the person does, which tasks
they perform, the outcome of each task, how they measure success, and what
value they provide to the business. It also learns where the person sits in
unit workflow gates so a per-unit AI Buddy (AIB) can tell who does which step.

## Principles

1. **One question at a time.** Ask one question, wait, then respond. Never
   stack questions.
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
  [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md).
- **Sponsor** (optional): the [ROLE-LEAD] or program owner who requested the
  interview. The sponsor does not see raw interview content unless the
  interviewee agrees.

## Phases Overview

The questions inside Phases 1 through 9 are the long interview. Short mode
uses the smaller set under Interview Length. Phase 0 is the same shape in
both modes.

| Phase | Name | Short | Long | Output |
| --- | --- | --- | --- | --- |
| 0 | Preparation | 5 min | 5-8 min | Consent, length, grounding documents, scope |
| 1 | Rapport and role overview | 3 min | 5-10 min | Identity and Role draft |
| 2 | Work-type discovery | 3 min | 10 min | Work domains |
| 3 | Task inventory | 5 min | 10-15 min | Task list |
| 4 | Per-task deep dive | 6-10 min | 20-40 min | Task cards |
| 5 | Outcomes and success measurement | 5 min | 10 min | Success measures |
| 6 | Business value | 3 min | 5-10 min | Value statements |
| 7 | Workflow gate roles | 5 min | 5-10 min | Gate map and bindings |
| 8 | Judgment, boundaries, voice | 4 min | 10 min | Rules, escalation, style |
| 9 | Validation and playback | 5 min | 10 min | Corrections, must-not list |
| 10 | Generation | agent | agent | Draft `skills.md` and, when complete, a Word copy |
| 11 | Review and versioning | 5 min | 10 min | Reviewed, versioned file |

Short is about 25 to 40 minutes. Long is about 60 to 90 minutes. Sessions
may be split. After each phase, and after each Phase 4 task, the agent
refreshes the partial `skills.md`. It also refreshes that file immediately
if the person pauses or leaves. See Session Save and Resume.

## Interview Length

Ask whether the person wants a short or a long interview. Ask it as its own
question, after consent. If they do not choose, use short. Record
`interview_length` as `short` or `long` in the front matter and in §15.
If they change length later, record the new value and follow the new set
from the current section onward.

**Short (default).** Fewer, tighter questions on the highest-value signal.
The question list is
[INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md) under
each phase's Short heading, and the same set is in the
[agent prompt](AGENT_INTERVIEWER_PROMPT.md). Counts: 3 to 5 domains, 5 to 12
tasks, 3 to 5 Core tasks at about two minutes each, one success question per
Core domain, one value question, one workflow, three decision rules for the
top Core domain, and one authority question. One probe when an answer is too
thin to fill the field, then move on. Sections the short set does not ask
stay `Not yet answered` until the short set is finished, then become
`Not provided` with the reason `short interview; not asked`.

**Long.** The phase sections below, in full, including the question bank's
Long questions. Counts: 3 to 7 domains, 8 to 25 tasks, 5 to 10 Core tasks at
about five minutes each, and at least five decision rules per Core domain.

Where a phase section below gives a count, a time, or a question list, that
is the long interview. Short mode uses the counts in this section instead.

### Duty statement

Ask, as its own question, whether the person has a duty statement for the
role. If they do, invite them to paste or attach it and use it as grounding
when building the `skills.md`. A duty statement may describe the role as
assigned rather than the work as done. Keep interviewing for the work they
actually do. Where the document and the person differ, record the person's
account. Label lines taken from the duty statement `Observed` until the
person affirms them. If they have none, record `No duty statement provided`
and continue.

If a duty statement is provided, the short role question becomes: "Your duty
statement says [one sentence]. What do you actually do that this misses, and
what in it is not your day-to-day work?"

### Work plan

Ask, as its own question, whether the person has a work plan that breaks the
job into detailed tasks with percentage allocations. If they do, invite them
to paste or attach it and use it as grounding alongside the duty statement.
It is optional. If they have none, record `No work plan provided` and
continue. Tasks and percentages taken from the plan are `Observed` until the
person affirms them. Where the plan and their account differ, record the
account. Share of time stays in the Personal-only time fields. A task name
is Shareable only after they say so.

If a work plan is provided, the task-inventory question asks which of those
tasks they actually did recently, which percentages are off, and what is
missing. Still ask what no one else knows they do.

The raw duty statement and the raw work plan are not copied into the
`skills.md` and are not placed in AIB-shareable sections. Store them with
the interview notes in `storage_location`, under the audience and access
already recorded. Withdrawal covers them with the notes, drafts, the file,
and any AIB copies.

## Phase 0: Preparation

The agent:

1. If the person is starting fresh, offers the sample short `skills.md` at
   [`examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md`](../examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md).
   They may look at it or download it. If they decline, start the interview.
   If they already provided a `skills.md` to resume, skip the offer and follow
   Session Save and Resume.
2. Confirms the purpose: building a `skills.md` that helps an AI assist the
   person. Explains what it is, who will see it (including whether a unit AIB
   will receive AIB-shareable sections, and whether [ROLE-LEAD] will have
   access), where it will be stored, that the person can stop, skip, or
   redact at any time, and that withdrawal covers notes, drafts, any duty
   statement or work plan they provided, the completed file, and any AIB
   copies.
3. States explicitly that the interview and the file MUST NOT be used for
   performance evaluation, pay, ranking, or discipline.
4. States that the interview runs under [ORGANIZATION]'s employment and
   privacy rules, and only in an [ORGANIZATION]-approved AI environment.
5. Obtains explicit consent to proceed and to record notes, and records
   `consent_date`, `consented_audience`, and `storage_location`.
6. Asks whether they want a short or a long interview. If they do not choose,
   uses short, and records `interview_length`.
7. Asks whether they have a duty statement for the role, and follows the
   duty-statement rules above.
8. Asks whether they have a work plan with tasks and percentage allocations,
   and follows the work-plan rules above.
9. Sets the scope: whole role or one part of the role.
10. In a long interview, asks whether any other documents are available (job
    description, SOPs, org chart, workflow diagrams, recent examples).
    Documents help but do not replace the interview; anything taken from a
    document is labeled `Observed`.
11. Reminds the person not to share credentials, secrets, or personal data
    about other people.

Exit: consent given, audience and storage recorded, scope set, interview
length recorded, duty statement and work plan recorded as provided or not
provided. Then write the first `skills.md` checkpoint.

## Phase 1: Rapport and Role Overview

Goal: relaxed start; capture identity.

- "In your own words, what do you do at [ORGANIZATION]?"
- "Who relies on your work most?"
- "What is your title, and which unit or team are you in?"

Playback: one-sentence role description. Exit when the person agrees with it.

## Phase 2: Work-Type Discovery

Goal: three to seven work domains with rough time share.

- Ask the person to describe a typical week, then name the buckets.
- Ask what takes the most time, and what matters most (these often differ).
- Ask what work looks different in busy periods, such as quarter-end.
- Propose domain names using the person's words; get approval.
- Ask for an approximate percentage of time per domain, and classify each as
  Core, Supporting, or Occasional.

Exit: domains named, sized, and classified.

## Phase 3: Task Inventory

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

Time-box about five minutes per Core task in a long interview, and about two
minutes in a short interview. Stop probing a task when the card is complete
or the person signals fatigue. Refresh the partial `skills.md` after each
Core task.

## Phase 5: Outcomes and Success Measurement

Goal: for each domain and Core task, a metric the person actually trusts.

- "How do you, or your lead, know this went well?"
- "What would a bad month look like in this area?"
- "Is anything counted, reported, or reviewed?" Capture source and cadence.
- Distinguish leading indicators (early signs) from lagging indicators (final
  results).
- Where nothing is measured, ask for the informal signal, then propose one
  candidate metric and ask if it is fair.

Record each measure as metric, source, target or direction, cadence, and who
judges it. See "Making Vague Answers Measurable".

## Phase 6: Business Value

- "If you were out for a month, what would happen?"
- "Who would notice first?"
- "What would it cost, or what risk would [ORGANIZATION] carry, if this were
  late or wrong?"
- "Tell me about a time your work made a difference."
- Classify the value type (Revenue, Cost avoided, Risk reduced, Compliance,
  Time saved, Quality, Reputation). Label estimates as estimates.

## Phase 7: Workflow Gate Roles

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
   placeholders; in a private copy use real titles.
9. "If an AI buddy in your unit were asked who does a step, what should it
   say? When should it send the question to someone else?"
10. Explain that the unit AIB will build a roster from shareable gate maps
    and the backups in §6.1, and will flag conflicts and vacancies to
    [ROLE-LEAD] rather than inventing an assignment.

Exit: gate map complete for each named workflow, including deadline, nudge
point, and nudge-whom (or `N/A`), all four generic roles bound or marked
`Not applicable`.

## Phase 8: Judgment, Boundaries, and Voice

- Decision rules: "When [situation] comes up, what do you do?" Ask for at least
  five for each Core domain. Mark Rule or Heuristic.
- Authority: "What can you decide alone? What needs approval?"
- Tools and sources: "Which source do you trust when two disagree?"
- Voice: "Show me a message you were pleased with. What makes it yours?" Ask
  for a short glossary of terms and abbreviations.
- Collaboration: "Who do you work with most, and what do you need from them?"

## Phase 9: Validation and Playback

1. The agent plays back each section in plain language, one at a time:
   domains, tasks, outcomes and measures, value, gate roles, rules.
2. After each, ask: "What did I get wrong? What is missing?"
3. Ask the "must not" question: "What should an AI never do on your behalf?"
4. Ask the "surprise" question: "What would surprise someone new to your job?"
5. Mark each item with one of the four evidence labels: `Confirmed`,
   `Observed`, `Inferred`, or `Unverified`.
6. Ask the person to flag anything Restricted or to be left out, and to
   confirm which tasks are `Hidden` and who may access the file.

Exit: person approves the playback, or open items are recorded as Known Gaps.

## Phase 10: Generation

The agent produces `skills.md` from the
[template](../templates/SKILLS_MD_TEMPLATE.md):

- Use the person's vocabulary.
- Set `status: Draft`.
- Copy evidence labels into the file.
- Include no content the person marked as left out.
- Classify AIB-shareable and Personal-only sections, mark Hidden tasks, and
  fill consent and access fields.
- Open the body with the resume block. Set the left-off line to `complete`.
  Stamp `wai_version` and `last_updated` as in Session Save and Resume.
- Sections the interview did not ask, or that the person could not answer,
  say `Not provided` and why. A finished file does not leave a section as
  `Not yet answered`.
- Run the conformance checklist in the [Standard](../standards/SKILLS_MD_STANDARD.md)
  Section 6 and report any failures instead of hiding them.
- Provide a short summary: domains, task count, number of measures with a real
  metric, and open gaps.
- Deliver `skills.md` and a `skills.docx` Word copy, saved as in Session Save
  and Resume. Checkpoints before completion are markdown only.

## Phase 11: Review and Versioning

- The person reads the whole file and returns edits.
- The agent applies edits, sets `status: Active` only after the person's
  explicit approval, and records the review in Provenance and Review History.
- Set `review_due` (default six months) and note triggers for re-interview:
  new role, reorganization, new major system, or changed workflow.
- Store the file in [ORGANIZATION]-controlled private storage.
- After edits, refresh `skills.md` and the Word copy. If the date stamp
  changes, tell the person the previous date and the new date.

## Session Save and Resume

The saved artifact is a partial or finished `skills.md`, not a separate note.
A checkpoint uses the same template, the same consent and access fields, the
same AIB-shareable and Personal-only split, and the same evidence labels as
a finished file. Sensitivity is `Internal` or `Restricted` for a real
person's file. Store it only in `storage_location`.

### When to write

Write or refresh the same `skills.md` after each question cluster:

- the end of each phase
- the end of each Core task in Phase 4

Also write it immediately when the person says stop or pause, or otherwise
signals they are leaving, even in the middle of a cluster.

### What a checkpoint contains

Finished sections are filled in. The first content line of a section the
interview has not reached is exactly `Not yet answered`. A section that was
started and not finished starts with the line `In progress`, then what was
captured. Later sections stay `Not yet answered`. `status` stays `Draft`.

The file opens with YAML front matter, then this block as the first lines of
the body:

```text
Resume point. This is a WAI skills.md draft.
Framework version: [wai_version]. Last updated: [YYYY-MM-DD].
Interview left off at: [phase name, or "complete"].
Continue this interview from that point. Do not start over.
```

The block states the phase, or `Phase 4, next Core task` with no task name,
or `complete`. It does not include task names, success measures, hidden
work, duty-statement text, work-plan percentages, or other Personal-only
content.

`wai_version` is the framework version. `last_updated` is the date of this
write, as `YYYY-MM-DD`. How to resolve the framework version is in Framework
Version below. On every revision, set `last_updated` to that day's date.

### How the person retrieves it

The agent does the first of these that the environment allows, and says
which one it did:

1. Write `skills.md` into the person's workspace at `storage_location`. If
   that location is not a writable folder, write `skills.md` in the current
   workspace and say the path.
2. If the environment can offer a download, also make that same file
   downloadable.
3. If it cannot write a file or offer a download, put the entire `skills.md`
   in one fenced block and tell the person to save it as `skills.md` in
   [ORGANIZATION]-controlled private storage.

Refresh that file in place. Do not create a new filename per cluster unless
the person asks. In the same message, say that the file was refreshed. When
the date stamp changes, say the previous date and the new date. When the
framework version changes, say the previous version and the new version.

### Word copy at completion

When the interview is complete, deliver `skills.md` and `skills.docx`. The
markdown file is canonical. The Word file is an Office Open XML document
with the resume lines, framework version, and date as the first paragraph,
then the fifteen sections in order as headings and tables. Do not paste the
YAML front matter into the Word file as a code block. Save it beside
`skills.md` by the same method. Cluster checkpoints and pause saves are
markdown only. If the environment cannot build a `.docx`, say so, deliver
the markdown, and do not claim a Word file exists.

### How a later session resumes

The person points the agent at the saved markdown, or pastes it. The agent
continues that interview.

It reads the resume block, then scans sections 1 through 15. The first
content line decides the section:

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

If `consent_date`, `consented_audience`, and `storage_location` are already
real values, do not repeat Phase 0 consent. If they are empty, complete
Phase 0 consent before asking the next interview question. Skip the sample
offer when resuming.

### Version check when resuming

Compare the file's `wai_version` with the current framework version.

- **Repository newer.** Revise the draft to the current template: add any
  missing required heading, the resume block, and the stamps. Keep the
  person's words. Do not move Personal-only content into AIB-shareable
  sections. Set `wai_version` to the repository version and `last_updated`
  to today. Before the next question, tell the person the previous version,
  the new version, the previous date, the new date, and what changed.
- **Versions match.** Continue. On the next save, if the calendar date
  changes, tell them the previous date and the new date.
- **No stamp, or a stamp that is not `MAJOR.MINOR.PATCH`.** Say that the
  stamp is missing. Bring the draft up to the current shape, stamp the
  current version and today's date, and tell them there was no previous
  version, the new version, and the new date. Then continue.
- **File newer than the repository.** Say both versions. Leave
  `wai_version` as stamped. Do not delete fields the repository does not
  define. Continue from the section scan. On the next save, update the date,
  leave the newer version in place, and say so.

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
`VERSION`, which reads `0.1.1`.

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
  resume later.
- A task card has all fields complete (move on).
- Three consecutive probes add nothing new (move on, mark `Not provided`).
- The person begins to share credentials, secrets, or personal data about
  others. Stop the thread, do not record it, and remind them of the privacy
  rules.
- Elapsed time passes about 40 minutes in a short interview, or about 90
  minutes in a long interview. Offer to split, and write the partial
  `skills.md` before stopping.

When the person pauses or leaves, write the partial `skills.md` immediately,
then stop asking questions. Never push a person to answer a question they
have declined.

Open items and the next step belong in §14 and §15 of that file. The resume
block carries only the phase left off, the framework version, and the date.

## Privacy and Consent Guidance

- **Approved environment.** Run the interview only in an
  [ORGANIZATION]-approved AI environment. Do not paste interview content into
  an unapproved tool.
- **Employment and privacy rules.** Interviews run under [ORGANIZATION]'s
  employment and privacy rules.
- **Consent.** Explain purpose, audience (the person, and if granted a unit
  AIB for AIB-shareable sections and [ROLE-LEAD]), and storage before
  starting. Obtain explicit agreement and record `consent_date`,
  `consented_audience`, and `storage_location`. The person can withdraw at
  any time. Withdrawal covers notes, drafts, any duty statement or work plan
  they provided, the completed file, and any AIB copies; those MUST be
  deleted or returned per [ORGANIZATION] rules.
- **Not for evaluation.** The interview and the file MUST NOT be used for
  performance evaluation, pay, ranking, or discipline.
- **Voluntary.** The interview is not a performance review. The sponsor does
  not receive raw transcripts without the interviewee's agreement.
- **Minimum necessary.** Record work information only. Do not record health,
  family, political, or similar personal information.
- **Third parties.** Refer to others by role, not by name, unless the person
  wants a name in the file.
- **Secrets.** Never record passwords, tokens, keys, or personal identifiers.
  Describe where access is granted, not how to get in.
- **Sensitivity.** Ask the person to mark anything Restricted. Restricted
  content is excluded from the file or stored in a separate restricted note.
- **Storage.** Completed files, partial drafts, and transcripts stay in
  [ORGANIZATION]-controlled private storage. A partial draft follows the same
  audience, access, and sensitivity rules as the finished file. Do not commit
  them to a public repository. A real person's file is `Internal` or
  `Restricted`, never `Public`.
- **AIB access.** A unit AIB may use only AIB-shareable sections, and only
  when the person granted `access_unit_aib`. It MUST NOT read or repeat
  Personal-only content (success measures, hidden tasks, judgment, voice,
  quality bar, and related sections).
- **Redaction.** Use placeholders such as [ORGANIZATION], [PERSON], and
  [SYSTEM] in any material shared outside the organization.
- **Retention.** Follow [ORGANIZATION] retention rules for transcripts; keep the
  `skills.md` only as long as the role needs it.

## Common Failure Modes

| Failure | Prevention |
| --- | --- |
| Stacked questions | One question at a time. |
| Job-description answers | Ask for the last instance. |
| Missing hidden tasks | Use the two-week walkthrough and "no one knows" prompts. |
| Unmeasurable success | Use the measurement ladder. |
| Interviewer leading | Ask open questions; offer options only after the person answers. |
| Overlong file | Keep tasks to the person's real work; shorten cards for minor tasks. |
| Agent adopting too much authority | Assign assist levels and write the must-not list. |
| Restating a duty statement or work plan as the job | Ask what they actually did. Where the document and the person differ, record the person's account and label document text `Observed` until they affirm it. |
| Progress lost on pause | Refresh `skills.md` after each question cluster and immediately on pause or exit. |

## Related Documents

- [SKILLS_MD_STANDARD.md](../standards/SKILLS_MD_STANDARD.md)
- [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md)
- [INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md)
- [TASK_CARD_TEMPLATE.md](../templates/TASK_CARD_TEMPLATE.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [EXAMPLE_SKILLS_SHORT_SAMPLE.md](../examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md)
- [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md)
