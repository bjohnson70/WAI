---
title: WAI skills.md Standard
document_id: WAI-STD-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-06
---

# WAI skills.md Standard

## 1. Purpose

A `skills.md` file is an agentic projection of a person and the work they do.
It gives an AI agent enough structured, trustworthy context to act as that
person's assistant, to answer in their vocabulary, and to know where its
authority stops. This standard defines the required sections, the metadata, and
the quality rules for a `skills.md` produced through the WAI interview
([INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md)).

The keywords MUST, SHOULD, and MAY carry their usual normative meaning.

## 2. Design Principles

- **Five questions.** Every `skills.md` MUST answer: what type of work does the
  person do (Sections 5.1-5.2), which tasks they perform and the outcome of
  each (Section 5.3), how success is measured (Section 5.4), and what value
  they provide to the business (Section 5.5).
- **Evidence over aspiration.** Content comes from what the person actually
  does, ideally traced to a recent real instance, not from a job description.
- **Measurable where possible.** Success measures state a metric, a source, a
  target or direction, and a cadence. Where none exists, the file says so.
- **Humans own decisions.** The file records where the agent assists, where it
  drafts, and where only the person decides.
- **Generic and portable.** The standard is public. Real names, systems, and
  units appear only in private copies, using placeholders such as
  [ORGANIZATION] and [ROLE] in public material.
- **Reviewed by the person.** No `skills.md` is Active until the interviewee
  has reviewed it.
- **Not for evaluation.** A `skills.md` MUST NOT be used for performance
  evaluation, pay, ranking, or discipline.
- **Share only what was granted.** A unit AIB may use only AIB-shareable
  sections, and only when `access_unit_aib` is `Yes`.

## 3. File Naming and Location

- The file is named `skills.md` (lowercase, the portable convention for agent
  skill files), optionally in a folder named for the person or role.
- Completed files live in [ORGANIZATION]-controlled private storage.
- Metadata uses YAML front matter, following the COG controlled-document
  conventions where they fit.

## 4. Front Matter

| Field | Required | Description |
| --- | --- | --- |
| `skill_id` | MUST | Stable identifier, for example `SKILL-[ORGANIZATION]-[ROLE]-001`. |
| `title` | MUST | `Skills: [ROLE] ([PERSON-REF])`. |
| `subject` | MUST | Person or role the file describes. |
| `organization` | MUST | [ORGANIZATION]. |
| `unit` | SHOULD | Team or unit the person works in. |
| `version` | MUST | Semantic `MAJOR.MINOR`. |
| `status` | MUST | `Draft`, `Active`, `Superseded`, or `Retired` (COG lifecycle). |
| `owner` | MUST | The person described, or the role accountable for the file. |
| `last_updated` | MUST | ISO date. |
| `interview_date` | MUST | Date of the interview that produced this version. |
| `review_due` | SHOULD | Date by which the file is re-validated (default 6 months). |
| `sensitivity` | MUST | `Internal` or `Restricted` for a real person's file. `Public` is allowed only for a fully placeholder example. A real person's file MUST NEVER be `Public`. |
| `consent_date` | MUST | ISO date the person gave consent. |
| `consented_audience` | MUST | Who may see the file or parts of it (the person always; the unit AIB and [ROLE-LEAD] only if granted). |
| `storage_location` | MUST | [ORGANIZATION]-controlled private storage where the file and notes are kept. |
| `access_person` | MUST | Always `Yes`. The person described may access the whole file. |
| `access_unit_aib` | MUST | `Yes` or `No`. If `Yes`, the unit AIB may use only AIB-shareable sections. |
| `access_role_lead` | MUST | `Yes` or `No`. If `Yes`, [ROLE-LEAD] may access the file as recorded in the file's §15. |
| `confidence` | SHOULD | `High`, `Medium`, or `Low`, with the reason in the file's §15. |
| `wai_version` | SHOULD | WAI release the interview followed, for example `0.1.0`. |

## 5. Required Sections

In a generated file these appear as top-level sections 1 to 15 (this standard's
5.1 is the file's Section 1, 5.2 is Section 2, and so on).

A conforming `skills.md` MUST contain these sections, in this order, with these
headings. A section with no content MUST say `Not provided` and why, instead of
being removed.

Access is split so a unit AIB cannot over-share personal interview content.
The AIB MUST answer "who owns a gate", "who is next", deadline or nudge
questions, and roster questions only from AIB-shareable fields. It MUST NOT
read or repeat Personal-only content.

**AIB-shareable** (usable by a unit AIB only when `access_unit_aib` is `Yes`):

- Role title, unit, and reports-to role from the file's §1 (not the "in my
  own words" paragraph or tenure).
- Task names in the file's §3 summary table, except tasks marked `Hidden`.
- The file's §6 in full: this person's gate roles, the gate map (including
  deadline window, nudge point, and who is nudged), role-to-title bindings,
  hand-offs, backups, and AIB behavior.

**Personal-only** (the person; [ROLE-LEAD] only if `access_role_lead` is `Yes`;
never the unit AIB):

- The "in my own words" paragraph and tenure in the file's §1.
- Share of time in the file's §2. Domain names may be treated as
  AIB-shareable when they already appear in the gate map or in a shareable
  task name.
- Full task-card detail in the file's §3, and any task marked `Hidden`
  (including its name).
- The file's §4 (outcomes and success measures), §5 (business value), and
  §§7–11 (judgment, escalation, tools, quality bar, and voice).
- The file's §12, §13 (a personal assistant the person has authorized may use
  §13; a unit AIB follows the file's §6.5 instead), §14, and interview notes
  in §15. The access record in the front matter and in §15 is visible to
  anyone granted the file.

### 5.1 Identity and Role

Role title, unit, reporting line (by role), tenure in role if offered, one
paragraph "in my own words" description, and the audiences the person serves.

### 5.2 Work Domains

The type or types of work the person does, as three to seven domains (for
example "policy analysis", "vendor risk review"). Each domain has a one-line
definition and an estimated share of time. Classify each as `Core`,
`Supporting`, or `Occasional`.

### 5.3 Task Inventory

One entry per task, using the
[Task Card](../templates/TASK_CARD_TEMPLATE.md). Each task MUST include:
trigger, frequency, inputs, steps, tools and systems, output and outcome,
success measures, who receives it, agent assist level, and escalation points.
A summary table of all tasks MUST precede the cards. Typical files contain 8 to
25 tasks. Each task MUST have a visibility of `Shareable` (the task name may be
used by a unit AIB) or `Hidden` (Personal-only: the name and the card stay out
of any AIB extract). Tasks the person describes as work that "no one else
knows" default to `Hidden` unless the person says otherwise.

Agent assist level uses a fixed scale:

| Level | Meaning |
| --- | --- |
| A0 | Person only. Agent does not assist. |
| A1 | Agent informs: explains, finds, summarizes. |
| A2 | Agent drafts; the person edits and owns the result. |
| A3 | Agent executes with the person's review before release. |
| A4 | Agent executes and reports afterward. Use only for low-risk tasks. |

### 5.4 Outcomes and Success Measures

For each work domain (and each Core task where it differs): the outcome the
work is meant to produce, the metric or evidence used to judge it, the data
source, target or direction, cadence, and who judges it. Include leading
indicators (early signs) and lagging indicators (final results) where known.
Where no measure exists, record `No formal measure` plus the informal signal the
person uses.

### 5.5 Business Value

How the work serves [ORGANIZATION]: who depends on it, what happens if it is
late or wrong, and the value type for each domain: `Revenue`, `Cost avoided`,
`Risk reduced`, `Compliance`, `Time saved`, `Quality`, or `Reputation`. Include
one or two concrete examples of value delivered. Estimates MUST be labeled as
estimates.

### 5.6 Workflow Gate Roles

Maps the person to the unit's workflow gates so a per-unit AI Buddy (AIB) can
tell who does which step. The generic roles are:

| Generic role | Typical example | Meaning |
| --- | --- | --- |
| [ROLE-STAFF] | Analyst or drafter | Produces the first version of the work. |
| [ROLE-LEAD] | Team lead or program manager | Edits, sequences, and owns delivery. |
| [ROLE-REVIEWERS] | Affected stakeholders | Comment on the work; do not own it. |
| [ROLE-APPROVER] | Executive or signing authority | Gives final approval or signature. |

The section MUST contain:

1. **This person's gate role(s):** which generic roles the person holds, per
   workflow, and any delegation or backup arrangement. Backups in this list
   are the source the AIB uses when the owner is away.
2. **Gate map:** for each unit workflow the person touches, the gate steps and
   which generic role performs each, in the form below. "This person?" is
   `Yes`, `No`, or `Partial`.

   | Workflow | Gate / step | Generic role | This person? | Hands off to | Entry criteria | Exit criteria | Window / deadline | Nudge point | Nudge whom |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

   - **Window / deadline:** the open and close dates, or the duration, of the
     step when it has a time box; otherwise `N/A`.
   - **Nudge point:** default 75% of the window elapsed, unless the unit
     records a different point; `N/A` when there is no window.
   - **Nudge whom:** the generic role (and, in private copies, the people or
     titles) to notify when the nudge point is reached and they have not yet
     responded; `N/A` when there is no window.

   Units MAY add a pre-draft intake row before Gate 1. Units with additional
   or different steps add rows using the same four generic role tokens. Local
   tokens, if needed, are defined only in [ORGANIZATION] private bindings,
   not in this public standard.

3. **Role-to-title binding:** a table with a generic role in one column and
   a `[ORGANIZATION]` title or role in the other. In public material the title
   column holds placeholders; in private copies it holds real titles.
4. **Hand-off rules:** what the person expects to receive from the previous
   gate, what they pass to the next, and what returns the work to an earlier
   gate.
5. **AIB behavior:** what a unit AI Buddy should do when asked "who does this
   step?", "who is next?", or "is this ready for the next gate?" for each
   workflow, including when to route a question to another role instead of
   answering. Required AIB rules:

   - Answer "who owns a gate" and "who does this step" only from AIB-shareable
     fields (the gate map, bindings, hand-offs, backups, and shareable task
     names). Do not use Personal-only sections.
   - When asked about a deadline or whether a nudge is due: compute elapsed
     time in the recorded window, compare it with the nudge point (default
     75% elapsed), and list who among "Nudge whom" has not yet responded.
   - Build a unit roster from the shareable gate maps and the §6.1 backups of
     the people in the unit.
   - Flag conflicts (two people recorded as the exclusive owner of the same
     gate, or bindings that disagree) and vacancies (a gate with no person,
     or no backup when the owner is away) and route them to [ROLE-LEAD]. Do
     not resolve them by inventing an assignment.

The AIB MUST NOT treat the agent as a reviewer, approver, or signer at any gate.

### 5.7 Decision Rules and Judgment

How the person decides in recurring situations: rules of thumb, thresholds,
priorities when work competes, and trade-offs they accept. Written as
`When [situation], I [action] because [reason]`. At least five rules for a
Core domain. Mark each as `Rule` (firm) or `Heuristic` (usual, with
exceptions).

### 5.8 Escalation and Authority Boundaries

What the person may decide alone, what needs another role's agreement, and what
must be escalated, with the target role and the expected timeframe. Includes
the limits of the agent acting on the person's behalf.

### 5.9 Tools, Systems, and Sources

Systems and data sources the person uses, what each is used for, access level
(`Read`, `Write`, `Owner`), and which are authoritative for which facts. Use
descriptive names or placeholders such as [SYSTEM-TICKETING] in public
material.

### 5.10 Quality Bar

What "done well" looks like in concrete terms: checks done before release,
common defects the person catches, standards or templates relied on, and the
difference between good enough and excellent for each Core task.

### 5.11 Voice and Working Style

How the person writes and communicates: tone, length, level of formality,
preferred formats, vocabulary and abbreviations (a short glossary), what they
dislike in drafts, and how they prefer to receive updates.

### 5.12 Collaboration Map

Key counterparts by role, what each gives and receives, communication channel,
and typical response times.

### 5.13 Agent Operating Rules

How an agent using this file behaves: what to ask before acting, how to cite
sources, how to flag uncertainty, and what the agent MUST NOT do. This section
MUST include a "Must not" list drawn from the interview (Phase 9 of the
[Interview Process](../guides/INTERVIEW_PROCESS.md)) and these defaults: do not
impersonate the person to others without disclosure, do not approve, sign, or
send on the person's behalf unless the task card allows it at assist level A3
or A4, do not invent facts, and do not disclose content marked Restricted.

A unit AIB follows the AIB behavior in the file's §6.5 and MUST NOT use this
section, or any other Personal-only section, when answering roster or gate
questions. A personal assistant that the person has authorized may use this
section. Do not share Personal-only content with a unit AIB or with anyone
not listed in the access fields.

### 5.14 Known Gaps and Open Questions

Anything the interview could not resolve, with an owner and a date.

### 5.15 Provenance and Review History

How the file was made: interview dates, sessions, interviewer (agent
identity), whether the person validated each section, confidence per section,
and a version log. Record `consent_date`, `consented_audience`,
`storage_location`, and who may access the file (the person, the unit AIB for
AIB-shareable sections only, and [ROLE-LEAD] if granted), with the date of
each grant. If consent is withdrawn, notes, drafts, the completed file, and
any AIB copies MUST be deleted or returned per [ORGANIZATION] rules, and the
withdrawal recorded if a stub is retained.

## 6. Quality Rules

A `skills.md` conforms when:

1. All front matter fields marked MUST are present and valid.
2. All fifteen required sections are present in order.
3. The task inventory has at least one task for each Core work domain, and
   every task card is complete or marks fields as `Not provided`.
4. Every Core task has at least one success measure in the form metric,
   source, target or direction, and cadence, or an explicit `No formal measure`.
5. Every Core domain has a value statement with a value type.
6. The file's §6 maps every unit workflow the person mentioned, and every
   gate role is bound in the binding table. The gate map includes Window /
   deadline, Nudge point, and Nudge whom columns (use `N/A` when a step has
   no window).
7. Statements the person did not confirm are marked `Unverified`.
8. The interviewee has reviewed the file and the review is recorded in the
   file's §15.
9. No credentials, secrets, or personal data about third parties are included.
10. `sensitivity` is `Internal` or `Restricted`, unless the file is a fully
    placeholder example.
11. Consent fields (`consent_date`, `consented_audience`, `storage_location`)
    and access fields are present, and the file's §15 records who may access
    the file.
12. AIB-shareable and Personal-only content is classified per this standard,
    and Hidden tasks are marked.

## 7. Evidence Labels

Use these labels on individual statements when they add trust:

- `Confirmed`: the person reviewed and affirmed it.
- `Observed`: derived from an example, document, or artifact the person
  shared.
- `Inferred`: the interviewer deduced it; MUST be confirmed before Active.
- `Unverified`: not confirmed; MUST NOT drive agent behavior at A3 or A4.

## 8. Versioning

- Patch-level edits (typos, wording) do not change the version.
- Increment the minor version for changed tasks, measures, or gate roles.
- Increment the major version after a role change or reorganization.
- On re-interview, produce a new version and keep the previous one as
  Superseded.

## 9. Related Documents

- [INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md)
- [AGENT_INTERVIEWER_PROMPT.md](../guides/AGENT_INTERVIEWER_PROMPT.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [TASK_CARD_TEMPLATE.md](../templates/TASK_CARD_TEMPLATE.md)
- [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md)
