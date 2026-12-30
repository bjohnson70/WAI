---
title: WAI Role Context Discovery
document_id: WAI-GDE-004
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-30
---

# WAI Role Context Discovery

## Purpose

This guide explains how a WAI (Workforce AI) interview captures **role
perspective**: how the role thinks, not only which tasks it performs. The
output is the same `skills.md` defined in the
[skills.md Standard](../standards/SKILLS_MD_STANDARD.md). There is no second
profile and no parallel framework tree. The skills file is the only
deliverable.

An **AI Buddy** is the AI assistant that reads a person's `skills.md` and
uses it to give role-aligned support. The skills file is what the AI Buddy
reads. Duty statements, classification specs, org charts, and workload
documents describe assigned work. They often do not explain how priorities
are set, how decisions are made, which outcomes matter, which risks are
managed, which tradeoffs shape a recommendation, or which organizational
perspective the role represents. Without that perspective, an assistant can
be technically correct and still miss how the role actually operates.

## Model the role, not the person

WAI models a **role**. It does not model a personality.

The interview records mission, responsibilities, accountability, authority,
stakeholders, constraints, decision order, risk, and success criteria. It
does not try to copy speech habits, private preferences, or a person's
identity. The person is the authority on the work they do. The file
describes the role they hold so an AI Buddy can align to that role.

This keeps the file useful when the person is away, when a backup covers
the work, and when a later occupant of the same role needs the same
perspective. It also keeps the interview from becoming a personality
profile or a performance review.

## Relationship to COG Practitioner Discovery

COG's [PRACTITIONER-DISCOVERY.md](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/PRACTITIONER-DISCOVERY.md)
is a Draft method for capturing how work is actually performed. It is not
in the COG Document Catalog. WAI already adopts its principles of not
judging the person, using an approved AI environment, and keeping
practitioner evidence off the public repository. See
[COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md).

The two methods overlap on role, actual work, tools, decisions, handoffs,
outputs, supporting documents, conversational questions, and a durable
Markdown record the person can resume later. They differ in purpose.
COG Practitioner Discovery aims at an AS-IS process record, later
cross-practitioner analysis, and improvement. WAI Role Context Discovery
aims at one person's `skills.md` so an AI Buddy can support that role.
WAI does not copy the COG method, does not produce a second
`PRACTITIONER-RECORD.md`, and remains authoritative for the interview and
the skills file. Where the methods overlap, follow this guide and
reference the COG document rather than duplicating it.

## Role perspective layer

The standard keeps fifteen `skills.md` sections. Role perspective is a
layer inside those sections, not a sixteenth section and not a second
deliverable.

| Perspective field | Where it lives in `skills.md` | Existing section it joins |
| --- | --- | --- |
| Ranked decision order when priorities compete | §7 Decision Rules and Judgment | Decision rules and trade-offs |
| Success criteria after one year | §4 Outcomes and Success Measures | How success is measured |
| Consequences of wrong decisions | §5 Business Value | If late or wrong; who depends |
| Stakeholder map (who depends on the role) | §12 Collaboration Map, with audiences in §1 | Audience and counterparts |
| Leadership and working principles | §7 Decision Rules and Judgment | How the role decides and leads |
| Communication expectations | §11 Voice and Working Style | Tone, audience, formality |
| Authority and escalation | §8 Escalation and Authority Boundaries | What the person decides alone |

Do not copy the same fact into two sections as if they were different
findings. If a stakeholder already appears as an audience in §1, the §12
map adds what that stakeholder depends on. If §5 already records what
happens when work is late or wrong, the consequences field uses that
answer and adds what happens when a **decision** is wrong.

A short interview asks two of these fields directly: ranked decision
order, and success after one year. Other perspective fields that Short
does not ask say `Not provided` with the reason `short interview; not
asked`. A long interview covers the full eight-step method below.

## Eight-step discovery method

Use these steps in every long interview. In a short interview, Steps 1
and 2 still happen through the opening documents and the duties question;
Steps 3 and 7 are the two perspective questions merged into the seven-question
set; the other steps are deferred unless the person volunteers them.

### Step 1. Collect available artifacts

Gather what the person already has: duty statement, roles,
responsibilities, or workload document, SOPs, strategic plans, team
charters, status reports, performance objectives, priority documents, work
products, and reporting examples.

In WAI this is the opening step (duty statement, and roles,
responsibilities, or workload document, asked together) plus, in a long
interview, the later question about other documents. Artifacts are
grounding only. They describe assigned work. Where they differ from the
person's account of actual work, record the person's account. Label
document-derived lines `Observed` until the person affirms them. Do not
copy the raw documents into the `skills.md`, and do not write them
anywhere.

### Step 2. Discover actual work

Ask: what would a new employee in this position spend most of their time
doing?

Maps to Phase 2 (work domains) and Phase 3 (task inventory) in a long
interview, and to Short question 2 (core duties and workflow). Record the
work they actually do, including work a duty statement misses.

### Step 3. Discover success criteria

Ask: how would a highly successful employee in this role be evaluated
after one year?

Maps to Phase 5 in a long interview, and to Short question 3. Record the
one-year picture in §4, next to the metrics the person already trusts.
Do not replace task-level measures with the one-year statement; keep both.

### Step 4. Discover high-value judgment

Ask: what responsibilities require the highest degree of expertise,
independent judgment, or decision making?

Maps to Phase 4 (the judgment moment on a Core task) and Phase 8
(decision rules) in a long interview. A short interview does not deep-dive
each task; any judgment the person volunteers in the priorities question
is recorded in §7.

### Step 5. Discover consequences

Ask: what happens when decisions are incorrect?

Maps to Phase 6 (business value) in a long interview, and to Short
question 6 ("If this work were late or wrong, what would happen, and who
would notice?"). Record consequences in §5. A short interview may leave
a separate "wrong decision" line as `Not provided` with the reason
`short interview; not asked` when question 6 only covered late or wrong
work.

### Step 6. Discover stakeholder networks

Ask: who depends on this role?

Maps to Phase 1 ("Who relies on your work most?"), Phase 6 ("Who would
notice first?"), and Phase 8 collaboration in a long interview. Short
question 1 records who relies on the work as audiences in §1. The fuller
stakeholder map in §12 stays `Not provided` with the reason
`short interview; not asked` unless the person volunteers it.

### Step 7. Discover decision logic

Ask: when priorities compete, how are decisions made?

Maps to Phase 8 in a long interview, and to Short question 5. Record a
ranked order in §7, for example: first this consideration, then that one.
Keep situation-specific rules in the same section. Do not invent a ranking
the person did not give.

### Step 8. Discover communication expectations

Ask: what communication style is most effective for this role?

Maps to Phase 8 voice questions in a long interview, and to Short
question 4. Record tone, length, formality, and subordinates-versus-
management style in §11. Leadership and working principles, when asked,
go in §7 so an AI Buddy can apply them when it recommends a course of
action.

## How the steps map onto interview questions

| Step | Long interview | Short interview |
| --- | --- | --- |
| 1 Collect artifacts | Opening step; Phase 0 other documents | Opening step only |
| 2 Actual work | Phases 2 and 3; "typical week"; "last two weeks" | Question 2, core duties and workflow |
| 3 Success after one year | Phase 5, plus the one-year question | Question 3, merged with tools, dashboards, and metrics |
| 4 High-value judgment | Phase 4 judgment moment; Phase 8 rules | Volunteered rules only; otherwise `Not provided` |
| 5 Consequences of wrong decisions | Phase 6, including "what happens when a decision is wrong?" | Question 6, late or wrong; extra decision-consequence detail may be `Not provided` |
| 6 Stakeholder network | Phase 1, Phase 6, Phase 8 collaboration | Question 1 audiences; §12 map `Not provided` unless volunteered |
| 7 Decision logic when priorities compete | Phase 8, ranked order | Question 5, merged with authority and must-not |
| 8 Communication expectations | Phase 8 voice and glossary | Question 4, communication and style |

The interview process, question bank, and interviewer prompt hold the
exact wording. This guide is the method those questions follow.

## What the AI Buddy does with the file

An AI Buddy that reads the `skills.md`:

- Uses the person's vocabulary and the role's audiences.
- Applies the ranked decision order when it presents options.
- Judges "good" against the one-year success criteria and the recorded
  measures.
- Weighs consequences before it recommends a shortcut.
- Writes for the stakeholders who depend on the role.
- Follows the leadership and working principles, and the voice in §11.
- Stops where §8 and §13 say the person's authority stops.

The AI Buddy advises, researches, drafts, plans, and supports decisions.
It does not replace professional judgment, and it does not impersonate
the person.

## Related Documents

- [START_INTERVIEW.md](../START_INTERVIEW.md)
- [INTERVIEW_PROCESS.md](INTERVIEW_PROCESS.md)
- [AGENT_INTERVIEWER_PROMPT.md](AGENT_INTERVIEWER_PROMPT.md)
- [SKILLS_MD_STANDARD.md](../standards/SKILLS_MD_STANDARD.md)
- [INTERVIEW_QUESTION_BANK.md](../templates/INTERVIEW_QUESTION_BANK.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [COG PRACTITIONER-DISCOVERY.md](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/PRACTITIONER-DISCOVERY.md)
