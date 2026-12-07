---
skill_id: SKILL-[ORGANIZATION]-[ROLE]-001
title: "Skills: [ROLE] ([PERSON-REF])"
subject: "[PERSON or ROLE]"
organization: "[ORGANIZATION]"
unit: "[UNIT]"
version: 0.1
status: Draft
owner: "[PERSON or ROLE]"
last_updated: YYYY-MM-DD
interview_date: YYYY-MM-DD
review_due: YYYY-MM-DD
sensitivity: Internal  # Internal or Restricted. Public only for fully placeholder examples. A real person's file is never Public.
consent_date: YYYY-MM-DD
consented_audience: "[PERSON]; unit AIB (AIB-shareable sections only) [Yes/No]; [ROLE-LEAD] [Yes/No]"
storage_location: "[ORGANIZATION]-controlled private storage"
access_person: Yes
access_unit_aib: Yes  # Yes or No. If Yes, AIB-shareable sections only.
access_role_lead: No  # Yes or No
confidence: Medium
wai_version: 0.1.0
---

<!-- Generated from WAI templates/SKILLS_MD_TEMPLATE.md. Conforms to
standards/SKILLS_MD_STANDARD.md. Keep the section order. Write "Not provided"
with a reason rather than deleting a section.

AIB-shareable: role title, unit, and reports-to from §1; Shareable task names
in §3; all of §6. Personal-only: everything else, including Hidden tasks,
§4 success measures, and §§7–11. Mark each task Shareable or Hidden. -->

# Skills: [ROLE]

## 1. Identity and Role

- Role title: [title]
- Unit: [unit]
- Reports to (role): [role]
- Audiences served: [who relies on this work]
- In my own words: [one paragraph in the person's voice]

## 2. Work Domains

| Domain | Definition | Share of time | Class |
| --- | --- | --- | --- |
| [domain] | [one line] | [~%] | Core / Supporting / Occasional |

## 3. Task Inventory

| ID | Task | Domain | Frequency | Assist level | Visibility | Outcome (short) |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | [verb + object] | [domain] | [freq] | A0-A4 | Shareable / Hidden | [outcome] |

### T-01: [task name]

<!-- Paste one completed templates/TASK_CARD_TEMPLATE.md per task. -->

## 4. Outcomes and Success Measures

| Domain / task | Outcome | Metric | Source | Target / direction | Cadence | Judged by |
| --- | --- | --- | --- | --- | --- | --- |
| [domain] | [outcome] | [metric] | [source] | [target] | [cadence] | [role] |

Leading indicators: [list]. Lagging indicators: [list].

## 5. Business Value

| Domain | Who depends on it | If late or wrong | Value type | Example of value delivered |
| --- | --- | --- | --- | --- |
| [domain] | [role] | [consequence] | [type] | [example; label estimates] |

## 6. Workflow Gate Roles

### 6.1 This person's gate role(s)

| Workflow | Generic role held | Backup / delegate |
| --- | --- | --- |
| [workflow] | [ROLE-STAFF] / [ROLE-LEAD] / [ROLE-REVIEWERS] / [ROLE-APPROVER] | [role] |

### 6.2 Gate map

<!-- Units MAY add a pre-draft intake row before Gate 1. Units with other
steps add rows using the same four role tokens, or define local tokens only
in [ORGANIZATION] private bindings. This person? is Yes / No / Partial.
Window / deadline, Nudge point (default 75% elapsed), and Nudge whom are
N/A when the step has no time box. -->

| Workflow | Gate / step | Generic role | This person? | Hands off to | Entry criteria | Exit criteria | Window / deadline | Nudge point | Nudge whom |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [workflow] | [Intake] | [ROLE-STAFF] | Yes / No / Partial | [ROLE-STAFF] | [entry] | [exit] | [dates or N/A] | [75% or N/A] | [role or N/A] |
| [workflow] | [Gate 1: draft] | [ROLE-STAFF] | Yes / No / Partial | [ROLE-LEAD] | [entry] | [exit] | [dates or N/A] | [75% or N/A] | [role or N/A] |
| [workflow] | [Gate 2: edit] | [ROLE-LEAD] | Yes / No / Partial | [ROLE-REVIEWERS] | [entry] | [exit] | [dates or N/A] | [75% or N/A] | [role or N/A] |
| [workflow] | [Gate 3: comment] | [ROLE-REVIEWERS] | Yes / No / Partial | [ROLE-LEAD] | [entry] | [exit] | [open–close dates] | 75% elapsed | [ROLE-REVIEWERS] who have not responded |
| [workflow] | [Gate 4: approve] | [ROLE-APPROVER] | Yes / No / Partial | [publication] | [entry] | [exit] | [dates or N/A] | [75% or N/A] | [role or N/A] |

### 6.3 Role-to-title binding

| Generic role | [ORGANIZATION] title / role |
| --- | --- |
| [ROLE-STAFF] | [title or Not applicable] |
| [ROLE-LEAD] | [title or Not applicable] |
| [ROLE-REVIEWERS] | [titles or Not applicable] |
| [ROLE-APPROVER] | [title or Not applicable] |

### 6.4 Hand-off rules

- I expect from the previous gate: [inputs and quality].
- I pass to the next gate: [outputs].
- Work returns to an earlier gate when: [conditions].

### 6.5 AIB behavior

- Use only AIB-shareable fields (this section, shareable task names, and role
  title / unit / reports-to). Do not read or repeat Personal-only sections.
- When asked "who does [step]?" or "who owns this gate?": answer with the
  generic role and the bound title from 6.3.
- When asked "who is next?": use the Hands off to column in 6.2.
- When asked "is this ready for the next gate?": check the exit criteria in 6.2
  and list what is missing; do not declare approval.
- When asked about a deadline or whether a nudge is due: compute elapsed time
  in the recorded window, compare it with the nudge point (default 75%
  elapsed), and list who among "Nudge whom" has not yet responded.
- Build the unit roster from shareable gate maps and the backups in 6.1.
  Flag conflicts and vacancies and route them to [ROLE-LEAD]; do not invent
  an assignment.
- Route to [role] instead of answering when: [conditions].
- The AIB is never a reviewer, approver, or signer.

## 7. Decision Rules and Judgment

| Situation | Action | Reason | Type |
| --- | --- | --- | --- |
| When [situation] | I [action] | [reason] | Rule / Heuristic |

## 8. Escalation and Authority Boundaries

| Decision or situation | I decide alone | Needs agreement from | Escalate to | Timeframe |
| --- | --- | --- | --- | --- |
| [item] | Yes / No | [role] | [role] | [time] |

## 9. Tools, Systems, and Sources

| Tool / source | Used for | Access | Authoritative for |
| --- | --- | --- | --- |
| [tool] | [purpose] | Read / Write / Owner | [facts] |

## 10. Quality Bar

- [what done well looks like]
- Checks before release: [list]
- Common defects: [list]

## 11. Voice and Working Style

- Tone and formality: [description]
- Length and format preferences: [description]
- Dislikes: [description]
- Glossary: [term: meaning]

## 12. Collaboration Map

| Counterpart (role) | Gives me | I give them | Channel | Typical response time |
| --- | --- | --- | --- | --- |
| [role] | [item] | [item] | [channel] | [time] |

## 13. Agent Operating Rules

<!-- Personal-only. A unit AIB follows §6.5 and must not use this section. -->

- Ask before acting when: [conditions].
- Cite sources and flag uncertainty.
- Default limits: do not impersonate the person without disclosure; do not
  approve, sign, or send on their behalf unless the task card allows it; do not
  invent facts; do not disclose Restricted content.
- Do not share Personal-only content with a unit AIB or with anyone not listed
  in the access fields.

### Must not

- [item from the interview]

## 14. Known Gaps and Open Questions

| Gap | Owner | Due |
| --- | --- | --- |
| [gap] | [role] | [date] |

## 15. Provenance and Review History

- Interviewer: [agent identity]
- Interview sessions: [dates]
- Consent date: [YYYY-MM-DD]
- Consented audience: [as granted]
- Storage location: [ORGANIZATION]-controlled private storage
- Access: person Yes; unit AIB [Yes, AIB-shareable only / No] (granted
  [date]); [ROLE-LEAD] [Yes / No] (granted [date])
- Withdrawal: if withdrawn, delete or return notes, drafts, the completed
  file, and any AIB copies per [ORGANIZATION] rules.
- Person reviewed each section: Yes / No / Partial
- Confidence by section: [list, with reasons]

| Version | Date | Change | Approved by |
| --- | --- | --- | --- |
| 0.1 | YYYY-MM-DD | Initial interview | [person] |
