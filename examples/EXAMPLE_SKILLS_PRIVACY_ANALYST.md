---
skill_id: SKILL-[ORGANIZATION]-PRIVACY-ANALYST-001
title: "Skills: Privacy Analyst ([PERSON-REF])"
subject: "[PERSON-REF], Privacy Analyst"
organization: "[ORGANIZATION]"
unit: "[PRIVACY-UNIT]"
version: 0.1
status: Draft
owner: "[PERSON-REF]"
last_updated: 2026-12-30
interview_date: 2026-12-06
review_due: 2027-06-06
sensitivity: Internal
access_person: Yes
access_unit_aib: Yes
access_role_lead: No
confidence: Medium
wai_version: 0.1.7
interview_length: long
---

Resume point. This is a WAI skills.md draft.
Framework version: 0.1.7. Last updated: 2026-12-30.
Interview left off at: complete.
Continue this interview from that point. Do not begin a new interview.

## Shared standards (COG)

Standing shared-standards source: [Common Operations Guide (COG)](https://github.com/bjohnson70/COG). This file references COG by document ID and link. It does not copy COG text.

| COG ID | Use in this role | Applies |
| --- | --- | --- |
| [COG-STD-005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/INFORMATION_PRESENTATION_STANDARD.md) | Information Presentation, for reports and dashboards | Not applicable |
| [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) | Documentation | Applies |
| [COG-STD-002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/NAMING_STANDARD.md) | Naming | Applies |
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

<!-- FICTIONAL EXAMPLE. The person, organization, unit, systems, figures, and
events below are invented to illustrate the WAI skills.md standard. They do not
describe any real person or organization.

Only task T-01 is written as a complete task card. T-02 through T-06 are
short summaries, not full cards. T-04 is marked Hidden (Personal-only) to
show that convention. This role drafts policies and named work products and
did not name a report or dashboard, so COG-STD-004 and COG-STD-002 apply
and COG-STD-005 is Not applicable. -->

# Skills: Privacy Analyst

## 1. Identity and Role

- Role title: Privacy Analyst
- Unit: [PRIVACY-UNIT]
- Reports to (role): [ROLE-LEAD], Privacy Program Manager
- Audiences served: business-system owners, the legal team, the security team,
  and [ROLE-APPROVER] (the executive who signs privacy policy)
- Writing audience: both. Day-to-day notes go to system owners; findings and
  policy drafts go to management.
- In my own words: "I help teams find out whether the data they want to use is
  allowed to be used, and I make the rules for it readable. Most of my week is
  reviewing new projects for privacy impact and drafting or updating the
  policies and notices that go with them." (Confirmed)

## 2. Work Domains

| Domain | Definition | Share of time | Class |
| --- | --- | --- | --- |
| Privacy impact review | Assess new or changed systems and projects for privacy risk | ~40% | Core |
| Policy and notice drafting | Draft and update privacy policies, notices, and procedures | ~25% | Core |
| Data subject requests | Support handling of access and deletion requests | ~15% | Supporting |
| Training and guidance | Answer questions, run short briefings | ~10% | Supporting |
| Incident support | Assist the incident team with privacy assessment | ~10% | Occasional |

## 3. Task Inventory

| ID | Task | Domain | Frequency | Assist level | Visibility | Outcome (short) |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Review a privacy impact assessment (PIA) intake | Privacy impact review | Weekly, 3-5 per week | A2 | Shareable | Risk rating and required controls recorded |
| T-02 | Draft a policy update from a new requirement | Policy and notice drafting | Monthly | A2 | Shareable | Draft ready for lead edit |
| T-03 | Consolidate reviewer comments on a draft | Policy and notice drafting | Per policy | A3 | Shareable | Comment log with dispositions |
| T-04 | Log and route a data subject request | Data subject requests | Weekly | A3 | Hidden | Request logged and routed within one business day |
| T-05 | Answer a "can we use this data?" question | Training and guidance | Several per week | A1 | Shareable | Clear answer with the rule cited |
| T-06 | Assess a suspected privacy incident | Incident support | As needed | A1 | Shareable | Written assessment to the incident lead |

### T-01: Review a privacy impact assessment (PIA) intake

| Field | Value |
| --- | --- |
| Task ID | T-01 |
| Work domain | Privacy impact review |
| Domain class | Core |
| Visibility | Shareable |
| Frequency | Weekly, 3-5 per week |
| Typical effort | 1-3 hours per intake |
| Evidence | Confirmed |

**Trigger.** A system owner submits an intake form in [SYSTEM-TICKETING].

**Inputs.**

| Input | Source | Notes |
| --- | --- | --- |
| Completed PIA intake form | System owner | Often missing the data-sharing section |
| Data inventory entry | [SYSTEM-DATA-CATALOG] | May be out of date |
| Applicable privacy policy | Policy library | Use the current Active version |

**Steps.**

1. Check the intake for completeness; return to the owner if the data-sharing
   section is blank.
2. Identify the categories of personal data and the purposes of use.
3. Compare each purpose with policy and the notice given to individuals.
4. Rate the risk Low, Medium, or High using the unit's rating guide.
5. List required controls (for example minimization, retention, access).
6. Send the rating and controls to the owner; record them in the ticket.

Decision points: any High rating goes to [ROLE-LEAD] before it is sent.

**Tools and systems.**

| Tool / system | Used for | Access level |
| --- | --- | --- |
| [SYSTEM-TICKETING] | Intake and record | Write |
| [SYSTEM-DATA-CATALOG] | Data inventory lookup | Read |
| Policy library | Current policy | Read |

**Output.** A completed assessment note with risk rating and control list, sent
to the system owner and copied to [ROLE-LEAD].

**Outcome.** The project proceeds with known privacy controls, or is changed
before launch.

**Success measures.**

| Metric | Source | Target / direction | Cadence | Judged by | Leading / Lagging |
| --- | --- | --- | --- | --- | --- |
| Median days from complete intake to rating | [SYSTEM-TICKETING] | 5 business days or fewer | Monthly | [ROLE-LEAD] | Leading |
| Percent of ratings upheld on [ROLE-LEAD] review | Ticket history | 90% or more | Quarterly | [ROLE-LEAD] | Lagging |
| Privacy findings after launch for reviewed projects | Incident log | Downward trend | Annual | [ROLE-LEAD] | Lagging |

**Business value.** Risk reduced; Compliance. A launch without review risks
regulatory exposure and rework. (Estimate: avoids several weeks of rework on a
typical late finding.)

**Quality bar.**

- Before release I check that each stated purpose is matched to a policy
  statement.
- Common defects: vague purposes; retention not stated.
- Good enough: rating and controls correct. Excellent: the owner understands
  why and needs no follow-up.

**Workflow gate role.** Workflow: PIA review. Gate: assess. Role: [ROLE-STAFF].
Hands off to [ROLE-LEAD] for High ratings.

**Escalation.** Escalate to [ROLE-LEAD] when the rating is High or when the
owner disputes a control, within one business day.

**Agent assist.** A2. The agent may summarize the intake, suggest data
categories, and draft the control list. The agent must not set the final
rating or send it to the owner.

### T-02 to T-06 (abbreviated; only T-01 is a complete card)

<!-- In a real file, each of T-02 to T-06 has a full task card. This example
shows T-01 in full and abbreviates the rest to keep the file readable. -->

- **T-02 Draft a policy update.** Trigger: new requirement from
  [REGULATORY-BODY] or an internal mandate. Output: draft from the policy
  template, with each requirement traced to its source. Measure: percent of
  drafts that [ROLE-LEAD] passes to comment with minor edits only (target 75%).
- **T-03 Consolidate reviewer comments.** Trigger: comment window closes.
  Output: comment log, each comment marked Accept, Modify, or Decline with a
  rationale. Measure: all comments dispositioned within 5 business days.
- **T-04 Log and route a data subject request.** Visibility: Hidden
  (Personal-only; work others may not know about until a deadline is close).
  Trigger: request arrives. Output: logged and routed to the data owner
  within one business day. Measure: percent routed on time (target 98%).
- **T-05 Answer a "can we use this data?" question.** Output: a short answer
  citing the rule. Measure: repeat questions on the same topic (downward).
- **T-06 Assess a suspected privacy incident.** Output: written assessment for
  the incident lead within 4 hours. No formal measure; informal signal is the
  incident lead's reuse of the assessment as written.

## 4. Outcomes and Success Measures

| Domain / task | Outcome | Metric | Source | Target / direction | Cadence | Judged by |
| --- | --- | --- | --- | --- | --- | --- |
| Privacy impact review | Projects launch with controls | Median days to rating | [SYSTEM-TICKETING] | 5 days or fewer | Monthly | [ROLE-LEAD] |
| Policy and notice drafting | Policies current and readable | Share of drafts passed with minor edits | Draft history | 75% | Quarterly | [ROLE-LEAD] |
| Data subject requests | Individuals served on time | Percent routed in one business day | Request log | 98% | Monthly | [ROLE-LEAD] |
| Training and guidance | Fewer repeat questions | Repeat-question count | Question log | Downward | Quarterly | Self |
| Incident support | Fast, usable assessments | No formal measure | n/a | n/a | n/a | Incident lead (informal) |

Leading indicators: intake backlog size, days to first response. Lagging
indicators: findings after launch, audit results.

Success after one year: projects that needed a privacy review launched with
known controls, policies stayed current, and [ROLE-LEAD] could reuse the
analyst's ratings without rework. (Confirmed)

## 5. Business Value

| Domain | Who depends on it | If late or wrong | Value type | Example of value delivered |
| --- | --- | --- | --- | --- |
| Privacy impact review | System owners, legal | Launch delays; regulatory exposure | Risk reduced; Compliance | A review caught an undisclosed data-sharing purpose before launch (fictional) |
| Policy and notice drafting | Whole organization | Out-of-date policy; audit finding | Compliance; Quality | Policy updated within the requirement deadline (fictional) |
| Data subject requests | Individuals; legal | Missed statutory deadline | Compliance; Reputation | Requests routed on time for the quarter (fictional) |

Consequences of wrong decisions: a wrong rating can let a project launch
without needed controls, or can block a low-risk project. A wrong policy
answer spreads. High ratings go to [ROLE-LEAD] before they are sent.
(Confirmed)

## 6. Workflow Gate Roles

### 6.1 This person's gate role(s)

| Workflow | Generic role held | Backup / delegate |
| --- | --- | --- |
| Policy drafting and approval | [ROLE-STAFF] | Second Privacy Analyst |
| PIA review | [ROLE-STAFF] | Second Privacy Analyst |
| Policy comment period | [ROLE-REVIEWERS] for other units' policies; supports [ROLE-LEAD] on privacy policies | [ROLE-LEAD] |

### 6.2 Gate map

| Workflow | Gate / step | Generic role | This person? | Hands off to | Entry criteria | Exit criteria | Window / deadline | Nudge point | Nudge whom |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Policy drafting | Gate 1: staff draft | [ROLE-STAFF] | Yes | [ROLE-LEAD] | Intake logged with source and deadline | Draft complete, requirements traced | N/A | N/A | N/A |
| Policy drafting | Gate 2: lead edit | [ROLE-LEAD] | No | [ROLE-REVIEWERS] | Gate 1 draft | Lead marks ready; comment dates set | N/A | N/A | N/A |
| Policy drafting | Gate 3: comment period | [ROLE-REVIEWERS] with [ROLE-LEAD] | Partial | [ROLE-LEAD] | Comment log open | All comments dispositioned | Open and close dates recorded when the period opens | 75% elapsed | [ROLE-REVIEWERS] who have not responded |
| Policy drafting | Gate 4: approval | [ROLE-APPROVER] | No | Publication | Final draft and comment log | Signed and published | N/A | N/A | N/A |
| PIA review | Assess | [ROLE-STAFF] | Yes | [ROLE-LEAD] for High | Complete intake | Rating and controls recorded | 5 business days from complete intake | N/A | N/A |
| PIA review | Confirm High rating | [ROLE-LEAD] | No | System owner | High rating from staff | Rating confirmed or revised | 1 business day | N/A | N/A |

### 6.3 Role-to-title binding

| Generic role | [ORGANIZATION] title / role |
| --- | --- |
| [ROLE-STAFF] | Privacy Analyst |
| [ROLE-LEAD] | Privacy Program Manager |
| [ROLE-REVIEWERS] | Legal, Security, and affected business-unit owners |
| [ROLE-APPROVER] | Executive signing authority for privacy policy |

### 6.4 Hand-off rules

- I expect from the previous gate: a complete intake with the source
  requirement and deadline.
- I pass to the next gate: a draft with requirements traced to sources, and
  any open questions listed.
- Work returns to an earlier gate when: the source requirement changes, or the
  lead finds the scope wrong.

### 6.5 AIB behavior

- Use only AIB-shareable fields. Do not read or repeat Personal-only
  sections, including T-04 (Hidden) and success measures.
- "Who does the first draft?" Answer: [ROLE-STAFF], currently the Privacy
  Analyst.
- "Who is next after the draft?" Answer: [ROLE-LEAD] for edit.
- "Who is next after the comment period?" Answer: [ROLE-LEAD] (then
  [ROLE-APPROVER] at Gate 4).
- "Is this ready for the next gate?" Check the exit criteria in 6.2 and list
  anything missing. Do not declare approval.
- For the comment period: compute elapsed time in the recorded window; at
  75% elapsed, list [ROLE-REVIEWERS] who have not responded.
- Build the unit roster from shareable gate maps and the backups in 6.1.
  Flag conflicts and vacancies to [ROLE-LEAD]; do not invent an assignment.
- Route to [ROLE-LEAD] when the question is about priority, scope, or
  deadline changes.
- The AIB is never a reviewer, approver, or signer.

## 7. Decision Rules and Judgment

When priorities compete, ranked order:
1. External or statutory deadline
2. High privacy risk
3. Completeness of the facts needed to rate
4. Internal draft quality
5. Training and guidance questions

Leadership and working principles: do not guess when the facts are missing;
say so and route what you cannot answer; keep Hidden request work off any
unit AI Buddy extract. (Confirmed)

| Situation | Action | Reason | Type |
| --- | --- | --- | --- |
| When an intake has no data-sharing section | I return it unrated | A rating without sharing facts is unreliable | Rule |
| When a purpose is vague | I ask for a specific example before rating | Vague purposes hide risk | Heuristic |
| When two requests are due the same day | I do the one with an external deadline first | Missed external deadlines have legal effect | Rule |
| When a rating is High | I always send it to [ROLE-LEAD] first | High ratings need a second view | Rule |
| When asked a policy question I cannot answer | I say so and route it to [ROLE-LEAD] | Wrong answers spread | Rule |

## 8. Escalation and Authority Boundaries

| Decision or situation | I decide alone | Needs agreement from | Escalate to | Timeframe |
| --- | --- | --- | --- | --- |
| Low or Medium rating | Yes | n/a | n/a | n/a |
| High rating | No | [ROLE-LEAD] | [ROLE-LEAD] | 1 business day |
| Policy exception | No | [ROLE-LEAD] and [ROLE-APPROVER] | [ROLE-LEAD] | Same day |
| Suspected incident | No | n/a | Incident lead | Immediately |

## 9. Tools, Systems, and Sources

| Tool / source | Used for | Access | Authoritative for |
| --- | --- | --- | --- |
| [SYSTEM-TICKETING] | Intake, assessments, requests | Write | Request status |
| [SYSTEM-DATA-CATALOG] | Data inventory | Read | Categories of data held |
| Policy library | Policies | Read | Current policy text |

Reports and dashboards named here follow the Shared standards (COG) header block.

## 10. Quality Bar

- Every statement traces to a policy or requirement.
- Plain language; no unexplained jargon.
- Checks before release: purposes matched to policy, retention stated, no
  unresolved placeholder.
- Common defects: vague purposes, missing retention.

## 11. Voice and Working Style

- Tone and formality: plain, calm, professional.
- Length and format: short paragraphs and bullet lists; one clear ask.
- Dislikes: legal jargon; drafts that bury the decision.
- Glossary: PIA: privacy impact assessment. DSR: data subject request.

## 12. Collaboration Map

Stakeholder map (who depends on this role):

| Stakeholder (role) | What they depend on | Why it matters |
| --- | --- | --- |
| System owners | Ratings and required controls | They cannot launch safely without them |
| Legal | Readable policy drafts | Policy has to match the requirement |
| [ROLE-LEAD] | Flags, drafts, and High ratings | The lead owns delivery and exceptions |
| Individuals making requests | Timely routing | A missed deadline has legal effect |

| Counterpart (role) | Gives me | I give them | Channel | Typical response time |
| --- | --- | --- | --- | --- |
| System owners | Intake forms | Ratings and controls | Ticket | 2 days |
| Legal | Interpretation | Draft policy for review | Email | 3 days |
| [ROLE-LEAD] | Edits and priorities | Drafts and flags | Weekly meeting | Same day |

## 13. Agent Operating Rules

- Ask before acting when the request involves a High rating or a policy
  exception.
- Cite the policy statement or requirement for every claim; flag uncertainty.
- Default limits: do not impersonate the analyst without disclosure; do not
  approve, sign, or send on their behalf unless the task card allows it; do
  not invent facts; do not disclose Restricted content.
- Follow the Shared standards (COG) header block: apply standards marked
  Applies, keep role-specific rules in force, flag conflicts, disclose
  COG-STD-006 evidence state, and write the feedback email draft when a COG
  standard is missing, unclear, or in conflict.

### Must not

- Never set a final risk rating or send one to a system owner.
- Never tell a system owner a project is "approved".
- Never include real individuals' data in drafts or examples.

## 14. Known Gaps and Open Questions

| Gap | Owner | Due |
| --- | --- | --- |
| No formal measure for incident support | [ROLE-LEAD] | 2027-03-01 |
| Targets in Section 4 are the analyst's estimates; confirm with lead | [ROLE-LEAD] | 2027-01-15 |

## 15. Provenance and Review History

- Interviewer: WAI interviewer agent (fictional example)
- Interview sessions: 2026-12-06 (one session)
- Interview length: long
- Framework version: 0.1.7
- Date stamp: 2026-12-30
- Duty statement: not provided
- Roles, responsibilities, or workload document: not provided
- Local copy: the person downloads this file and saves it on their own machine. The interview does not write it anywhere.
- Access: person Yes; unit AIB Yes, AIB-shareable only (granted 2026-12-06);
  [ROLE-LEAD] No
- Discarding the file: the person deletes their local copy. If they shared an AIB-shareable extract, they ask for that copy to be deleted.
- Person reviewed each section: Partial (illustrative)
- Confidence by section: Medium overall; Sections 4 and 5 rest on estimates.

| Version | Date | Change | Approved by |
| --- | --- | --- | --- |
| 0.1 | 2026-12-06 | Initial interview (fictional) | [PERSON-REF] |
