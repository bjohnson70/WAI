---
title: WAI Interview Process
document_id: WAI-GDE-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-06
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

| Phase | Name | Typical time | Output |
| --- | --- | --- | --- |
| 0 | Preparation | 5 min | Consent, scope, context notes |
| 1 | Rapport and role overview | 5-10 min | Identity and Role draft |
| 2 | Work-type discovery | 10 min | Work domains |
| 3 | Task inventory | 10-15 min | Task list |
| 4 | Per-task deep dive | 20-40 min | Task cards |
| 5 | Outcomes and success measurement | 10 min | Success measures |
| 6 | Business value | 5-10 min | Value statements |
| 7 | Workflow gate roles | 5-10 min | Gate map and bindings |
| 8 | Judgment, boundaries, voice | 10 min | Rules, escalation, style |
| 9 | Validation and playback | 10 min | Corrections, must-not list |
| 10 | Generation | agent | Draft `skills.md` |
| 11 | Review and versioning | 10 min | Reviewed, versioned file |

Total: roughly 60 to 90 minutes. Sessions may be split at any phase boundary;
the agent records progress using the checkpoint format below.

## Phase 0: Preparation

The agent:

1. Confirms the purpose: building a `skills.md` that helps an AI assist the
   person. Explains what it is, who will see it (including whether a unit AIB
   will receive AIB-shareable sections, and whether [ROLE-LEAD] will have
   access), where it will be stored, that the person can stop, skip, or
   redact at any time, and that withdrawal covers notes, drafts, the
   completed file, and any AIB copies.
2. States explicitly that the interview and the file MUST NOT be used for
   performance evaluation, pay, ranking, or discipline.
3. States that the interview runs under [ORGANIZATION]'s employment and
   privacy rules, and only in an [ORGANIZATION]-approved AI environment.
4. Obtains explicit consent to proceed and to record notes, and records
   `consent_date`, `consented_audience`, and `storage_location`.
5. Sets the scope: whole role or one part of the role.
6. Asks whether any documents are available (job description, SOPs, org chart,
   workflow diagrams, recent examples). Documents help but do not replace the
   interview; anything taken from a document is labeled `Observed`.
7. Reminds the person not to share credentials, secrets, or personal data about
   other people.

Exit: consent given, audience and storage recorded, scope set.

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

Time-box about five minutes per Core task. Stop probing a task when the card
is complete or the person signals fatigue.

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
- Run the conformance checklist in the [Standard](../standards/SKILLS_MD_STANDARD.md)
  Section 6 and report any failures instead of hiding them.
- Provide a short summary: domains, task count, number of measures with a real
  metric, and open gaps.

## Phase 11: Review and Versioning

- The person reads the whole file and returns edits.
- The agent applies edits, sets `status: Active` only after the person's
  explicit approval, and records the review in Provenance and Review History.
- Set `review_due` (default six months) and note triggers for re-interview:
  new role, reorganization, new major system, or changed workflow.
- Store the file in [ORGANIZATION]-controlled private storage.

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
- Elapsed time passes 90 minutes. Offer to split into a second session.

Never push a person to answer a question they have declined.

## Checkpoint Format

At the end of each session, the agent writes a short checkpoint so any agent can
resume:

```text
WAI CHECKPOINT
Subject: [ROLE]
Session: [n] of [n or unknown]
Phases complete: [list]
Domains: [list]
Tasks listed: [n]; deep-dived: [n]
Open items: [list]
Next step: [phase and question]
```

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
  any time. Withdrawal covers notes, drafts, the completed file, and any AIB
  copies; those MUST be deleted or returned per [ORGANIZATION] rules.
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
- **Storage.** Completed files and transcripts stay in
  [ORGANIZATION]-controlled private storage. Do not commit them to a public
  repository. A real person's file is `Internal` or `Restricted`, never
  `Public`.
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

## Related Documents

- [SKILLS_MD_STANDARD.md](../standards/SKILLS_MD_STANDARD.md)
- [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md)
- [INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md)
- [TASK_CARD_TEMPLATE.md](../templates/TASK_CARD_TEMPLATE.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md)
