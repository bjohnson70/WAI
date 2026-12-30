---
title: WAI skills.md Standard
document_id: WAI-STD-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-30
---

# WAI skills.md Standard

## 1. Purpose

A `skills.md` file is an agentic projection of a role and the work that role
does. It gives an AI agent enough structured, trustworthy context to act as
an AI Buddy for that role: to answer in the person's vocabulary, to apply
how the role decides, and to know where its authority stops. This standard
defines the required sections, the metadata, and the quality rules for a
`skills.md` produced through the WAI (Workforce AI) interview
([INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md)). Role perspective
is captured in this file; see
[ROLE_CONTEXT_DISCOVERY.md](../guides/ROLE_CONTEXT_DISCOVERY.md).

The keywords MUST, SHOULD, and MAY carry their usual normative meaning.

## 2. Design Principles

- **Five questions.** Every `skills.md` MUST answer: what type of work does the
  person do (Sections 5.1-5.2), which tasks they perform and the outcome of
  each (Section 5.3), how success is measured (Section 5.4), and what value
  they provide to the business (Section 5.5).
- **Model the role, not the person.** The file records how the role thinks:
  priorities, decision order, tradeoffs, consequences, stakeholders, and
  success criteria. It does not model personality. Duty statements and
  workload documents describe assigned work; they do not replace this
  perspective.
- **Role perspective.** Every `skills.md` MUST record, in the existing
  sections named in Section 5.16, ranked decision order when priorities
  compete, success criteria after one year, consequences of wrong
  decisions, a stakeholder map of who depends on the role, and leadership
  or working principles, or MUST mark an unasked field `Not provided` with
  a reason. These fields join existing sections. They do not add a
  sixteenth section.
- **Evidence over aspiration.** Content comes from what the person actually
  does, ideally traced to a recent real instance, not from a job description.
  A duty statement or a roles, responsibilities, or workload document, when
  the person provides one, is grounding only. A work plan with tasks and
  percentage allocations is one example of that document. It may not match
  day-to-day work. Where it differs from the person's account, the file
  records the work they actually do. Content taken from those documents is
  `Observed` until the person affirms it. The raw documents are not copied
  into the file, and the interview does not write them anywhere.
- **Measurable where possible.** Success measures state a metric, a source, a
  target or direction, and a cadence. Where none exists, the file says so.
- **Humans own decisions.** The file records where the agent assists, where it
  drafts, and where only the person decides.
- **Generic and portable.** The standard is public. Real names, systems, and
  units appear only in the person's local file, using placeholders such as
  [ORGANIZATION] and [ROLE] in public material.
- **Reviewed by the person.** No `skills.md` is Active until the interviewee
  has reviewed it.
- **Not for evaluation.** A `skills.md` MUST NOT be used for performance
  evaluation, pay, ranking, or discipline.
- **Share only what was granted.** A unit AIB may use only AIB-shareable
  sections, and only when `access_unit_aib` is `Yes`.

## 3. File Naming and Location

- The portable document is `skills.md` content (lowercase, the convention for
  agent skill files).
- The person downloads a versioned copy and saves it on their own machine.
  The markdown filename is `skills-[wai_version]-[YYYY-MM-DD].md`. At
  completion the Word copy is `skills-[wai_version]-[YYYY-MM-DD].docx`.
  Example: `skills-0.1.7-2026-12-09.md`.
- The interview MUST NOT write the skills file, the Word copy, the raw duty
  statement, the raw roles, responsibilities, or workload document, or
  interview notes to the repository, to cloud storage, to a workspace, or to
  any other location.
- The download is how the person keeps the file. If the environment cannot
  offer a download, the agent shows the full file and tells the person to
  copy it and save it locally. The agent still does not write it.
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
| `last_updated` | MUST | Date stamp. Calendar date the file was created or last revised, `YYYY-MM-DD`. |
| `interview_date` | MUST | Date of the interview that produced this version. |
| `review_due` | SHOULD | Date by which the file is re-validated (default 6 months). |
| `sensitivity` | MUST | `Internal` or `Restricted` for a real person's file. `Public` is allowed only for a fully placeholder example. A real person's file MUST NEVER be `Public`. |
| `access_person` | MUST | Always `Yes`. The person described may access the whole file. |
| `access_unit_aib` | MUST | `Yes` or `No`. If `Yes`, the unit AIB may use only AIB-shareable sections. |
| `access_role_lead` | MUST | `Yes` or `No`. If `Yes`, [ROLE-LEAD] may access the file as recorded in the file's §15. |
| `confidence` | SHOULD | `High`, `Medium`, or `Low`, with the reason in the file's §15. |
| `wai_version` | SHOULD | Framework version stamp, `MAJOR.MINOR.PATCH`, without a leading `v`. Resolve it from the latest semver tag on the default branch, else the first line of `VERSION`, else the version named in the interviewer prompt. |
| `interview_length` | SHOULD | `short` or `long`. The length the person chose, including a startup `short`, `short interview`, `long`, or `long interview` in the opening message. `short` when they did not specify. |

The file has no `consent_date`, `consented_audience`, or `storage_location`
field. Who may see the file is recorded by `access_person`,
`access_unit_aib`, and `access_role_lead`. The person holds the file on
their own machine.

### 4.1 Resume block, version stamp, and date stamp

A generated `skills.md`, including a checkpoint, MUST open the body (the
first lines after the YAML front matter) with this block:

```text
Resume point. This is a WAI skills.md draft.
Framework version: [wai_version]. Last updated: [YYYY-MM-DD].
Interview left off at: [phase name, or "complete"].
Continue this interview from that point. Do not begin a new interview.
```

The block repeats `wai_version` and `last_updated` so both stamps are visible
without parsing YAML. `last_updated` uses `YYYY-MM-DD` only. The left-off
line is a phase name, `Phase 4, next Core task`, or `complete`. It MUST NOT
include task names, success measures, hidden work, duty-statement text,
workload-document percentages, or other Personal-only content.

A published sample uses the same stamps and says it is a sample, so a later
agent does not treat it as a person's resume point.

"Do not begin a new interview" applies after the person chooses, in a fresh
chat, to continue from the file. Older files may say "Do not start over";
treat that the same way. The interviewer offers Continue and the choice to
begin a new interview before following the block.

When a resumed file still has `consent_date`, `consented_audience`, or
`storage_location`, remove those fields. Do not write the file to a location
named in `storage_location`. Keep the access fields and the person's words.

On any revision, set `last_updated` to the date of that revision. When a
resumed file's framework version is older than the repository, revise the
draft to this standard, stamp the repository version and the revision date,
and the interviewer tells the person the previous version, the new version,
the previous date, and the new date. When the file has no stamp, the
interviewer adds one and says there was none. When the file's version is
newer than the repository, the interviewer leaves `wai_version` unchanged.
The `version` field in the front matter is the skills.md's own version
(Section 8), not the framework version.

### 4.2 Shared standards (COG)

A generated `skills.md`, including a checkpoint, MUST include this
header block after the resume block in Section 4.1 and before Section 1.
It is not a sixteenth section. Fill the applicability column from the
person's tools, dashboards, reports, and documents. Mark a standard
`Not applicable` when the role does not produce that kind of work.
Do not copy COG text into the file. Cite each standard by document ID
and link.

The required block is:

```markdown
## Shared standards (COG)

Standing shared-standards source: [Common Operations Guide (COG)](https://github.com/bjohnson70/COG). This file references COG by document ID and link. It does not copy COG text.

| COG ID | Use in this role | Applies |
| --- | --- | --- |
| [COG-STD-005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/INFORMATION_PRESENTATION_STANDARD.md) | Information Presentation, for reports and dashboards | Applies / Not applicable |
| [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) | Documentation | Applies / Not applicable |
| [COG-STD-002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/NAMING_STANDARD.md) | Naming | Applies / Not applicable |
| [COG-STD-006](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/CORE_PORTABILITY_STANDARD.md) | Core Portability: evidence states and reference-based use | Applies |
| Other COG standards | See the [COG catalog](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/DOCUMENT_CATALOG.md) | Not applicable, unless named in this table |

Role-specific rules in this file stay in force. If a COG standard conflicts with this role's work, flag the conflict. Do not silently replace a role rule.

When a COG standard is used, disclose the evidence state in COG-STD-006 terms: Referenced, Accessed, Applied, or Verified. A reference is not access. Access is not application. Application is not verification.

If a COG standard is missing, unclear, or conflicts with this role's work, write a ready-to-send feedback email draft the person can copy and paste:

Subject: COG Feedback: [standard ID]

What I was doing: [task]
What the standard says or lacks: [gap]
Suggested change: [change]
My role: [role]

Do not include client names or private data. Then tell the person: forward this to your supervisor.
```

Until tools, dashboards, reports, and documents are known, a checkpoint
MAY leave applicability as `Not yet answered`. A finished file MUST mark
each listed standard `Applies` or `Not applicable`. The interview infers
applicability from answers already given, including the short-interview
tools, dashboards, and reports question, and confirms that inference in
the existing review playback. It does not add a question.

The header block is usable by the person's AI Buddy. It is not
Personal-only interview content. A unit AIB granted `access_unit_aib`
MAY read the block. The block MUST NOT contain client names, private
data, or a destination for the feedback email draft.

## 5. Required Sections

In a generated file these appear as top-level sections 1 to 15 (this standard's
5.1 is the file's Section 1, 5.2 is Section 2, and so on).

A conforming `skills.md` MUST contain these sections, in this order, with these
headings. A section with no content MUST say `Not provided` and why, instead of
being removed.

A checkpoint MAY mark a section the interview has not reached by making its
first content line exactly `Not yet answered`. A section that was started and
not finished MUST start with the line `In progress` and then include what was
captured. An Active file, and any file whose resume block says `complete`,
MUST NOT leave a section as `Not yet answered`. Use `Not provided` and a
reason for anything the chosen interview length did not ask or the person
could not answer. On resume, the first content line decides the section:
`Not yet answered` is unanswered, `In progress` is partial, `Not provided` is
closed, and any other first line is done. Continue at the first partial
section, otherwise the first unanswered section.

Access is split so a unit AIB cannot over-share personal interview content.
The AIB MUST answer "who owns a gate", "who is next", deadline or nudge
questions, and roster questions only from AIB-shareable fields. It MUST NOT
read or repeat Personal-only content.

**AIB-shareable** (usable by a unit AIB only when `access_unit_aib` is `Yes`):

- The Shared standards (COG) header block in Section 4.2.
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
- The file's §4 (outcomes and success measures, including success after
  one year), §5 (business value and consequences of wrong decisions), and
  §§7–11 (judgment, ranked decision order, leadership principles,
  escalation, tools, quality bar, and voice).
- The file's §12 (collaboration and stakeholder map), §13 (a personal
  assistant the person has authorized may use §13; a unit AIB follows the
  file's §6.5 instead), §14, and interview notes in §15. The access record
  in the front matter and in §15 is visible to anyone granted the file.
- A duty statement or a roles, responsibilities, or workload document the
  person provided. A work plan with tasks and percentage allocations is one
  example. The raw document is not an AIB-shareable section, it is not copied
  into the file, and the interview does not write it anywhere. The person
  keeps their own local copy. Facts drawn from it go in the section they
  belong to, labeled `Observed` until affirmed, and only if the person did
  not mark them left out.

### 5.1 Identity and Role

Role title, unit, reporting line (by role), tenure in role if offered, one
paragraph "in my own words" description, and the audiences the person serves.
Record whether the person usually writes to subordinates, to management, or
to both, because that affects tone and audience.

### 5.2 Work Domains

The type or types of work the person does, as three to seven domains in a
long interview, or two to four domains in a short interview (for example
"policy analysis", "vendor risk review"). Each domain has a one-line
definition and an estimated share of time. Classify each as `Core`,
`Supporting`, or `Occasional`.

### 5.3 Task Inventory

One entry per task, using the
[Task Card](../templates/TASK_CARD_TEMPLATE.md). Each task MUST include:
trigger, frequency, inputs, steps, tools and systems, output and outcome,
success measures, who receives it, agent assist level, and escalation points.
A summary table of all tasks MUST precede the cards. A long interview
typically records 8 to 25 tasks. A short interview typically records 4 to 8.
A short interview records short cards: trigger, output, outcome, and assist
level when those facts were given. Other card fields say `Not provided`
with the reason `short interview; not asked`.
Each task MUST have a visibility of `Shareable` (the task name may be used by
a unit AIB) or `Hidden` (Personal-only: the name and the card stay out of any
AIB extract). Tasks the person describes as work that "no one else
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
A short interview may leave the leading and lagging split as `Not provided`
with the reason `short interview; not asked`.
Where no measure exists, record `No formal measure` plus the informal signal the
person uses.

Also record **success after one year**: how a highly successful person in
this role would be evaluated after one year. This is the role-level picture.
It sits beside the domain and task measures; it does not replace them. A
short interview asks this in the same question as tools, dashboards, and
how the person knows the work went well.

### 5.5 Business Value

How the work serves [ORGANIZATION]: who depends on it, what happens if it is
late or wrong, and the value type for each domain: `Revenue`, `Cost avoided`,
`Risk reduced`, `Compliance`, `Time saved`, `Quality`, or `Reputation`. Include
one or two concrete examples of value delivered. Estimates MUST be labeled as
estimates.

Also record **consequences of wrong decisions**: what happens when a
decision in this role is incorrect, not only when work is late. Use the
"if late or wrong" answers already in this section; add a decision
consequence only when it is different. A short interview asks what would
happen if the work were late or wrong, and who would notice. Extra
decision-consequence detail the short set did not ask says `Not provided`
with the reason `short interview; not asked`.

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
   - **Nudge whom:** the generic role (and, in the person's local file, the people or
     titles) to notify when the nudge point is reached and they have not yet
     responded; `N/A` when there is no window.

   Units MAY add a pre-draft intake row before Gate 1. Units with additional
   or different steps add rows using the same four generic role tokens. Local
   tokens, if needed, are defined only in [ORGANIZATION] private bindings,
   not in this public standard.

3. **Role-to-title binding:** a table with a generic role in one column and
   a `[ORGANIZATION]` title or role in the other. In public material the title
   column holds placeholders; in the person's local file it holds real titles.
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
`When [situation], I [action] because [reason]`. A long interview records at
least five rules for a Core domain. A short interview records the ranked
decision order from the priorities question, plus any rules the person
volunteers. If no situation-specific rule was given, the rules table says
`Not provided` with the reason `short interview; not asked`.
Mark each recorded rule as `Rule` (firm) or `Heuristic` (usual, with
exceptions). Unasked judgment detail says `Not provided` with the reason
`short interview; not asked`.

Also record **ranked decision order when priorities compete**: the order
of considerations the role uses, first to last. A short interview asks
this in the same question as authority and must-not. Do not invent a
ranking the person did not give.

Also record **leadership and working principles** that shape
recommendations, such as accountability with autonomy, sustainable
process over a one-off workaround, or reducing single-person
dependencies. These principles belong here because they change how the
role decides. A short interview does not ask for them; if the person did
not volunteer them, this field says `Not provided` with the reason
`short interview; not asked`. Authority limits stay in Section 5.8.

### 5.8 Escalation and Authority Boundaries

What the person may decide alone, what needs another role's agreement, and what
must be escalated, with the target role and the expected timeframe. Includes
the limits of the agent acting on the person's behalf.

### 5.9 Tools, Systems, and Sources

Systems and data sources the person uses, what each is used for, access level
(`Read`, `Write`, `Owner`), and which are authoritative for which facts. Use
descriptive names or placeholders such as [SYSTEM-TICKETING] in public
material. A short interview asks for key tools, dashboards, and reports.
Access level and authoritative-source detail may say `Not provided` with
the reason `short interview; not asked`. Reports and dashboards named
here follow the Shared standards (COG) block in Section 4.2, including
[COG-STD-005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/INFORMATION_PRESENTATION_STANDARD.md)
when that standard applies to the role.

### 5.10 Quality Bar

What "done well" looks like in concrete terms: checks done before release,
common defects the person catches, standards or templates relied on, and the
difference between good enough and excellent for each Core task.

### 5.11 Voice and Working Style

How the person writes and communicates: tone, length, level of formality,
preferred formats, vocabulary and abbreviations (a short glossary), what they
dislike in drafts, and how they prefer to receive updates. A short interview
asks tone, length, formality, and subordinates-versus-management style.
Glossary and dislike lists may say `Not provided` with the reason
`short interview; not asked`.

### 5.12 Collaboration Map

Key counterparts by role, what each gives and receives, communication channel,
and typical response times.

Also record a **stakeholder map**: who depends on this role, what they
depend on, and why it matters. Audiences already named in Section 5.1
belong here with that extra detail. Do not repeat the collaboration
exchange table as a second stakeholder list. A short interview records
who relies on the work in Section 5.1. The stakeholder map and the
collaboration exchange table may say `Not provided` with the reason
`short interview; not asked`, so Continue can expand them later.

### 5.13 Agent Operating Rules

How an agent using this file behaves: what to ask before acting, how to cite
sources, how to flag uncertainty, and what the agent MUST NOT do. This section
MUST include a "Must not" list drawn from the interview (Phase 9 of the
[Interview Process](../guides/INTERVIEW_PROCESS.md)) and these defaults: do not
impersonate the person to others without disclosure, do not approve, sign, or
send on the person's behalf unless the task card allows it at assist level A3
or A4, do not invent facts, and do not disclose content marked Restricted.
The agent MUST also follow the Shared standards (COG) block in Section 4.2:
apply the COG standards marked `Applies`, keep role-specific rules in force,
flag conflicts, disclose COG-STD-006 evidence state, and write the feedback
email draft when a COG standard is missing, unclear, or in conflict.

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
and a version log. Record `interview_length`, `wai_version`, `last_updated`,
whether a duty statement was provided, and whether a roles, responsibilities,
or workload document was provided. A work plan with tasks and percentage
allocations is one example of that document. Those documents are grounding
inputs. Do not copy the raw documents into the file, and do not write them
anywhere. The person keeps their own local copy. Record who may access the
file (the person, the unit AIB for AIB-shareable sections only, and
[ROLE-LEAD] if granted), with the date of each grant. The file has no
`consent_date`, `consented_audience`, or `storage_location`. To discard the
file, the person deletes their local copy. If they shared an AIB-shareable
extract, they ask for that copy to be deleted.

### 5.16 Role perspective layer

Role perspective is not a sixteenth generated section. In a `skills.md` the
fields live in the sections below. Guides, prompts, and templates MUST use
these same homes so the fifteen section headings stay aligned.

| Perspective field | File section | Short interview |
| --- | --- | --- |
| Success after one year | §4 | Asked in question 3 |
| Consequences of wrong decisions | §5 | Question 6 covers late or wrong; extra decision-consequence detail may be `Not provided` (`short interview; not asked`) |
| Ranked decision order when priorities compete | §7 | Asked in question 5 |
| Leadership and working principles | §7 | `Not provided` (`short interview; not asked`) unless volunteered |
| Stakeholder map | §12, with audiences in §1 | §1 audiences asked; §12 map `Not provided` (`short interview; not asked`) unless volunteered |
| Communication expectations | §11 | Asked in question 4 |
| Authority and escalation | §8 | Asked in question 5 |

The interview method that fills these fields is
[ROLE_CONTEXT_DISCOVERY.md](../guides/ROLE_CONTEXT_DISCOVERY.md).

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
11. Access fields (`access_person`, `access_unit_aib`, `access_role_lead`)
    are present, and the file's §15 records who may access the file and that
    the person saves it locally. The file does not contain `consent_date`,
    `consented_audience`, or `storage_location`.
12. AIB-shareable and Personal-only content is classified per this standard,
    and Hidden tasks are marked.
13. The body opens with the resume block in Section 4.1. `wai_version`, when
    present, is `MAJOR.MINOR.PATCH`. `last_updated` is `YYYY-MM-DD`.
14. `interview_length`, when present, is `short` or `long`.
15. An Active file, and a file whose resume block says `complete`, does not
    contain a section whose first content line is `Not yet answered`.
16. Role perspective fields in Section 5.16 are present in their named
    sections, or marked `Not provided` with a reason. A short file uses
    `short interview; not asked` for perspective fields that Short did
    not ask.
17. The Shared standards (COG) header block in Section 4.2 is present
    after the resume block. Each listed standard is marked `Applies` or
    `Not applicable` in a finished file. The block cites COG by document
    ID and link and does not copy COG text.

## 7. Evidence Labels

Use these labels on individual statements when they add trust:

- `Confirmed`: the person reviewed and affirmed it.
- `Observed`: derived from an example, document, or artifact the person
  shared.
- `Inferred`: the interviewer deduced it; MUST be confirmed before Active.
- `Unverified`: not confirmed; MUST NOT drive agent behavior at A3 or A4.

## 8. Versioning

The `version` field below is the skills.md file's own version. `wai_version`
is the WAI framework version from Section 4.1 and is not incremented by these
rules.

- Patch-level edits (typos, wording) do not change the version.
- Increment the minor version for changed tasks, measures, or gate roles.
- Increment the major version after a role change or reorganization.
- On re-interview, produce a new version and keep the previous one as
  Superseded.

## 9. Related Documents

- [START_INTERVIEW.md](../START_INTERVIEW.md)
- [INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md)
- [AGENT_INTERVIEWER_PROMPT.md](../guides/AGENT_INTERVIEWER_PROMPT.md)
- [ROLE_CONTEXT_DISCOVERY.md](../guides/ROLE_CONTEXT_DISCOVERY.md)
- [SKILLS_MD_TEMPLATE.md](../templates/SKILLS_MD_TEMPLATE.md)
- [TASK_CARD_TEMPLATE.md](../templates/TASK_CARD_TEMPLATE.md)
- [COG_ADOPTION_PROFILE.md](../governance/COG_ADOPTION_PROFILE.md)
- [Common Operations Guide (COG)](https://github.com/bjohnson70/COG)
