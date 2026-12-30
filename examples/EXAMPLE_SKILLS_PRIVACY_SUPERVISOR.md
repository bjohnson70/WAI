---
skill_id: SKILL-[ORGANIZATION]-PRIVACY-SUPERVISOR-001
title: "Skills: Privacy Section Supervisor ([PERSON-REF])"
subject: "[PERSON-REF], Privacy Section Supervisor"
organization: "[ORGANIZATION]"
unit: "[SECURITY-PRIVACY-UNIT]"
version: 0.1
status: Draft
owner: "[PERSON-REF]"
last_updated: 2026-12-30
interview_date: 2026-12-29
review_due: 2027-06-29
sensitivity: Public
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
| [COG-STD-005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/INFORMATION_PRESENTATION_STANDARD.md) | Information Presentation, for reports and dashboards | Applies |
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

<!-- ANONYMIZED EXAMPLE. This file is rewritten from a role-context profile
into the WAI skills.md format. Names, organization, unit, and other
identifying details are removed. Placeholders such as [ORGANIZATION] and
[PERSON-REF] stand in for local values. It does not describe a named
person.

The role is a supervisor who leads privacy operations. It is not primarily
an analyst role. Only T-01 is a complete task card. T-02 through T-06 are
short summaries. This role produces executive reports, status dashboards,
policies, and named work products, so COG-STD-005, COG-STD-004, and
COG-STD-002 apply. -->

# Skills: Privacy Section Supervisor

## 1. Identity and Role

- Role title: Privacy Section Supervisor
- Unit: [SECURITY-PRIVACY-UNIT]
- Reports to (role): [ROLE-LEAD], information security and privacy manager
- Audiences served: executive leadership, [ROLE-LEAD], program managers,
  project managers, procurement staff, field offices, privacy staff,
  security staff, and vendors
- Writing audience: both. Coaching and work assignment go to staff;
  risk decisions, status, and recommendations go to management.
- In my own words: "I lead privacy operations and the governance around
  them. I oversee analysts, set priorities, and make sure the program
  reduces privacy and information-governance risk. I am not the person
  who only drafts the assessment." (Confirmed)

## 2. Work Domains

| Domain | Definition | Share of time | Class |
| --- | --- | --- | --- |
| Privacy incident and breach management | Oversee incidents, escalation, corrective action, and executive reporting | ~25% | Core |
| Privacy impact and technology review | Oversee PIAs, threshold assessments, new technology, data sharing, and emerging-technology risk | ~25% | Core |
| Information governance | Own privacy policies, standards, compliance processes, and information-management initiatives | ~15% | Core |
| Procurement privacy support | Review contracts and advise on vendor privacy and security requirements | ~15% | Supporting |
| Workforce leadership | Supervise, coach, plan workload, and manage performance | ~20% | Core |

## 3. Task Inventory

| ID | Task | Domain | Frequency | Assist level | Visibility | Outcome (short) |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Decide escalation on a privacy incident | Privacy incident and breach management | Event-driven | A1 | Shareable | Escalation path, owner, and next report set |
| T-02 | Oversee a privacy impact assessment | Privacy impact and technology review | Weekly | A2 | Shareable | Risk decision and required controls recorded |
| T-03 | Approve a privacy policy or standard update | Information governance | Monthly | A2 | Shareable | Sustainable control ready for [ROLE-LEAD] |
| T-04 | Review privacy terms in a contract | Procurement privacy support | Weekly | A2 | Shareable | Requirements and residual risk stated |
| T-05 | Set weekly priorities for the section | Workforce leadership | Weekly | A1 | Shareable | Staff work matches program risk |
| T-06 | Brief executives on a high-visibility privacy issue | Privacy incident and breach management | As needed | A2 | Shareable | Decision-ready summary with a recommendation |

### T-01: Decide escalation on a privacy incident

| Field | Value |
| --- | --- |
| Task ID | T-01 |
| Work domain | Privacy incident and breach management |
| Domain class | Core |
| Visibility | Shareable |
| Frequency | Event-driven |
| Typical effort | 1-4 hours, longer if notice or executive reporting is required |
| Evidence | Confirmed |

**Trigger.** Staff report a suspected privacy incident, or monitoring
shows a possible unauthorized use or disclosure.

**Inputs.**

| Input | Source | Notes |
| --- | --- | --- |
| Incident facts and timeline | Privacy or security staff | Often incomplete at first notice |
| Applicable notice and reporting rules | Policy library | Use the current Active version |
| System and data-owner account | Program or system owner | Needed before an external statement |

**Steps.**

1. Confirm what is known, what is missing, and who owns the facts.
2. Rate privacy risk and whether the event may be a breach.
3. Decide whether the section can contain it or must escalate.
4. Assign corrective action and the next reporting point.
5. Brief [ROLE-LEAD] and, when visibility is high, executives.

Decision points: incomplete facts block an external statement; high
visibility or possible breach escalates the same day.

**Tools and systems.**

| Tool / system | Used for | Access level |
| --- | --- | --- |
| [SYSTEM-TICKETING] | Incident record | Write |
| Policy library | Notice and reporting rules | Read |
| [SYSTEM-REPORTING] | Executive status | Write |

**Output.** An escalation decision, assigned owner, and next report, sent
to staff, [ROLE-LEAD], and executives when required.

**Outcome.** The organization contains the event, meets reporting duties,
and does not leave a high-risk incident with an analyst alone.

**Success measures.**

| Metric | Source | Target / direction | Cadence | Judged by | Leading / Lagging |
| --- | --- | --- | --- | --- | --- |
| Hours from first notice to escalation decision | [SYSTEM-TICKETING] | Same day | Per incident | [ROLE-LEAD] | Leading |
| Corrective actions closed by the due date | Action log | 90% or more | Monthly | [ROLE-LEAD] | Lagging |
| Repeat incidents of the same type | Incident log | Downward trend | Quarterly | [ROLE-LEAD] | Lagging |

**Business value.** Risk reduced; Compliance; Reputation. A late or wrong
escalation can miss a reporting duty and damage executive confidence.
(Estimate: one missed notice can cost more than a week of recovery work.)

**Quality bar.**

- Before release I check that facts, risk, owner, and next report are
  all named.
- Common defects: escalating without an owner; reporting before facts
  are confirmed.
- Good enough: the right people know and the clock is met. Excellent:
  corrective action also reduces the chance of a repeat.

**Workflow gate role.** Workflow: privacy incident. Gate: escalate.
Role: [ROLE-LEAD] for the section, with [ROLE-APPROVER] for executive
notice.

**Escalation.** Escalate to [ROLE-LEAD] the same day when the event may
be a breach or has executive visibility. Escalate to [ROLE-APPROVER]
when notice or an external statement is required.

**Agent assist.** A1. The agent may assemble the timeline, list missing
facts, and draft a briefing. The agent must not decide that an event is
or is not a breach, and must not send notice.

### T-02 to T-06 (abbreviated; only T-01 is a complete card)

- **T-02 Oversee a privacy impact assessment.** Trigger: new or changed
  system, sharing, or technology. Output: risk decision and controls,
  with privacy considered before deployment. Measure: percent of in-scope
  projects reviewed before launch (target 95%).
- **T-03 Approve a privacy policy or standard update.** Trigger: new
  requirement or gap. Output: sustainable control, not a temporary
  workaround. Measure: policies reviewed on the planned cycle.
- **T-04 Review privacy terms in a contract.** Trigger: procurement
  request. Output: required terms and residual risk. Measure: reviews
  finished before award.
- **T-05 Set weekly priorities for the section.** Trigger: Monday
  planning. Output: staff work ordered by privacy risk and deadlines.
  Measure: high-risk items not left unowned.
- **T-06 Brief executives on a high-visibility privacy issue.** Trigger:
  incident, audit, or launch risk. Output: short summary, risks,
  tradeoffs, and a recommendation. Measure: executives can decide
  without a second briefing.

## 4. Outcomes and Success Measures

| Domain / task | Outcome | Metric | Source | Target / direction | Cadence | Judged by |
| --- | --- | --- | --- | --- | --- | --- |
| Privacy incident and breach management | Incidents contained and reported on time | Same-day escalation decision | [SYSTEM-TICKETING] | Same day | Per incident | [ROLE-LEAD] |
| Privacy impact and technology review | Projects launch with known privacy controls | In-scope projects reviewed before launch | Review log | 95% | Monthly | [ROLE-LEAD] |
| Information governance | Controls stay current and usable | Policies reviewed on cycle | Policy library | On cycle | Quarterly | [ROLE-LEAD] |
| Procurement privacy support | Contracts carry needed privacy terms | Reviews finished before award | Procurement log | 100% of in-scope awards | Monthly | [ROLE-LEAD] |
| Workforce leadership | Staff work matches program risk | High-risk items with a named owner | Weekly plan | 100% | Weekly | Self |

Leading indicators: open high-risk incidents, reviews waiting on facts,
unowned corrective actions. Lagging indicators: missed notice, findings
after launch, repeat incidents, audit results.

Success after one year: sound risk decisions, effective operations,
regulatory compliance, a more mature program, a capable workforce, and
executive confidence that privacy risk is being managed. (Confirmed)

## 5. Business Value

| Domain | Who depends on it | If late or wrong | Value type | Example of value delivered |
| --- | --- | --- | --- | --- |
| Privacy incident and breach management | Executives, legal, affected programs | Missed notice; wider harm; lost confidence | Risk reduced; Compliance; Reputation | A same-day escalation kept notice on the clock (anonymized) |
| Privacy impact and technology review | Project managers, system owners | Launch with unmanaged privacy risk | Risk reduced; Compliance | A sharing purpose was narrowed before launch (anonymized) |
| Information governance | Whole organization | Temporary workaround becomes the real process | Compliance; Quality | A policy closed a repeat finding (anonymized) |
| Procurement privacy support | Procurement, vendors, program managers | Award without needed terms | Risk reduced; Compliance | A contract added retention and access limits before award (anonymized) |
| Workforce leadership | Section staff, [ROLE-LEAD] | High-risk work sits with no owner | Quality; Time saved | Weekly priorities moved staff onto an open incident (anonymized) |

Consequences of wrong decisions: a wrong incident call can miss a
reporting duty or over-notify; a late privacy review can put a system
into use without controls; a weak contract term can leave vendor risk
with [ORGANIZATION]; a staffing decision that leaves one person as the
only expert creates a single-person dependency. (Confirmed)

## 6. Workflow Gate Roles

### 6.1 This person's gate role(s)

| Workflow | Generic role held | Backup / delegate |
| --- | --- | --- |
| Privacy incident | [ROLE-LEAD] | [ROLE-LEAD] above the section |
| Privacy impact review | [ROLE-LEAD] | Senior privacy analyst |
| Policy and standard update | [ROLE-LEAD] | [ROLE-LEAD] above the section |
| Contract privacy review | [ROLE-REVIEWERS] | Senior privacy analyst |

### 6.2 Gate map

| Workflow | Gate / step | Generic role | This person? | Hands off to | Entry criteria | Exit criteria | Window / deadline | Nudge point | Nudge whom |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Privacy incident | Intake and facts | [ROLE-STAFF] | Partial | [ROLE-LEAD] | First notice logged | Facts and timeline recorded | Same day | N/A | N/A |
| Privacy incident | Escalation decision | [ROLE-LEAD] | Yes | [ROLE-APPROVER] when notice is required | Facts sufficient to decide | Owner, path, and next report set | Same day | N/A | N/A |
| Privacy incident | Executive notice | [ROLE-APPROVER] | No | Program and legal | Escalation decision | Notice decision recorded | As required by rule | N/A | N/A |
| Privacy impact review | Analyst assessment | [ROLE-STAFF] | No | [ROLE-LEAD] | Complete intake | Draft rating and controls | 5 business days | N/A | N/A |
| Privacy impact review | Supervisor decision | [ROLE-LEAD] | Yes | System owner | Draft rating | Decision and controls confirmed | 2 business days | N/A | N/A |
| Policy update | Draft | [ROLE-STAFF] | No | [ROLE-LEAD] | Requirement logged | Draft traced to source | N/A | N/A | N/A |
| Policy update | Supervisor edit | [ROLE-LEAD] | Yes | [ROLE-REVIEWERS] | Draft complete | Ready for comment | N/A | N/A | N/A |
| Policy update | Comment | [ROLE-REVIEWERS] | Partial | [ROLE-LEAD] | Comment window open | Comments dispositioned | Open and close dates | 75% elapsed | [ROLE-REVIEWERS] who have not responded |
| Policy update | Approval | [ROLE-APPROVER] | No | Publication | Final draft | Signed and published | N/A | N/A | N/A |

### 6.3 Role-to-title binding

| Generic role | [ORGANIZATION] title / role |
| --- | --- |
| [ROLE-STAFF] | Privacy analyst |
| [ROLE-LEAD] | Privacy Section Supervisor |
| [ROLE-REVIEWERS] | Legal, security, procurement, and affected program owners |
| [ROLE-APPROVER] | Executive signing authority for privacy notice or policy |

### 6.4 Hand-off rules

- I expect from the previous gate: facts, a draft, or a contract
  package complete enough to decide.
- I pass to the next gate: a decision, required controls, and the
  remaining risk.
- Work returns to an earlier gate when: facts are incomplete, the
  rating is not supported, or a reviewer finds a missed privacy impact.

### 6.5 AIB behavior

- Use only AIB-shareable fields. Do not read or repeat Personal-only
  sections, including success measures and decision order.
- "Who decides escalation on a privacy incident?" Answer: [ROLE-LEAD],
  currently the Privacy Section Supervisor.
- "Who is next after the analyst assessment?" Answer: [ROLE-LEAD].
- "Is this ready for the next gate?" Check the exit criteria in 6.2 and
  list anything missing. Do not declare approval or breach status.
- For the policy comment period: compute elapsed time; at 75% elapsed,
  list [ROLE-REVIEWERS] who have not responded.
- Build the unit roster from shareable gate maps and the backups in 6.1.
  Flag conflicts and vacancies to [ROLE-LEAD]; do not invent an
  assignment.
- Route to [ROLE-LEAD] when the question is about priority, notice, or
  a High rating.
- The AIB is never a reviewer, approver, or signer.

## 7. Decision Rules and Judgment

When priorities compete, ranked order:
1. Privacy risk
2. Compliance requirements
3. Organizational impact
4. Operational feasibility
5. Resource constraints
6. Long-term sustainability
7. Stakeholder relationships

Leadership and working principles: accountability with autonomy;
empower staff; prefer continuous improvement and sustainable process
over a temporary workaround; document decisions; share knowledge;
cross-train; reduce single-person dependencies; do not reward
individual heroics over operational maturity. (Confirmed)

| Situation | Action | Reason | Type |
| --- | --- | --- | --- |
| When incident facts are incomplete | I do not make an external statement | A wrong notice is itself a privacy harm | Rule |
| When a project wants to review privacy after deployment | I require the review before launch | Late review leaves unmanaged risk | Rule |
| When a workaround would close today's gap | I ask whether the control will still work next quarter | Temporary fixes become the real process | Heuristic |
| When only one person can do a high-risk task | I assign a backup and a written path | Single-person dependency is an operational risk | Rule |
| When executives need a privacy recommendation | I give the risk, the tradeoff, and one recommended option | A list of possibilities is not a decision | Rule |

## 8. Escalation and Authority Boundaries

| Decision or situation | I decide alone | Needs agreement from | Escalate to | Timeframe |
| --- | --- | --- | --- | --- |
| Section priorities and analyst assignment | Yes | n/a | n/a | Same day |
| Confirm a privacy impact rating | Yes | n/a | [ROLE-LEAD] if disputed | 2 business days |
| Possible breach or executive-visibility incident | No | [ROLE-LEAD] | [ROLE-LEAD], then [ROLE-APPROVER] if notice is required | Same day |
| Policy exception | No | [ROLE-LEAD] and [ROLE-APPROVER] | [ROLE-LEAD] | Same day |
| Contract award with residual privacy risk | No | Procurement and [ROLE-LEAD] | [ROLE-LEAD] | Before award |

Agent limits: the agent may draft briefings and option lists. It must
not decide breach status, approve a rating, sign a policy, or send
notice.

## 9. Tools, Systems, and Sources

| Tool / source | Used for | Access | Authoritative for |
| --- | --- | --- | --- |
| [SYSTEM-TICKETING] | Incidents, reviews, corrective action | Write | Status and dates |
| Policy library | Policies and standards | Read | Current control text |
| [SYSTEM-REPORTING] | Executive status | Write | What leadership was told |
| Procurement package | Contract privacy terms | Read | Award documents |

Reports and dashboards named here follow the Shared standards (COG) header block.

## 10. Quality Bar

- Recommendations name the risk, the tradeoff, and one preferred option.
- Checks before release: facts confirmed, owner named, audience fit,
  no unexplained jargon.
- Common defects: analyst-level detail sent to executives; a workaround
  recorded as if it were the control.
- Good enough: the decision is supportable. Excellent: staff can carry
  it out without a second explanation.

## 11. Voice and Working Style

- Tone and formality: clear and practical with staff; concise and
  decision-ready with management.
- Length and format preferences: executive summary first; then risks,
  tradeoffs, recommendation, and why.
- Dislikes: a list of options with no recommendation; unnecessary
  technical jargon; drafts that hide the decision.
- Glossary: PIA: privacy impact assessment. PTA: privacy threshold
  assessment.
- Updates: prefers a short note when risk, notice, or a deadline
  changes.

## 12. Collaboration Map

Stakeholder map (who depends on this role):

| Stakeholder (role) | What they depend on | Why it matters |
| --- | --- | --- |
| Executive leadership | Risk decisions and timely notice | They carry organizational accountability |
| [ROLE-LEAD] | Escalations, priorities, and program status | The manager owns the wider security and privacy program |
| Program and project managers | Early privacy review | Late findings delay launch |
| Procurement staff | Contract privacy requirements | Award without terms leaves residual risk |
| Field offices | Usable guidance and incident direction | Local operations need a clear path |
| Privacy and security staff | Priorities, coaching, and decisions | They produce the first version of the work |
| Vendors and contractors | Stated privacy and security requirements | Unclear terms become operating risk |

| Counterpart (role) | Gives me | I give them | Channel | Typical response time |
| --- | --- | --- | --- | --- |
| Privacy analysts | Draft assessments and incident facts | Decisions, priorities, and coaching | Daily huddle; ticket | Same day |
| Program managers | Project facts and launch dates | Review decisions and required controls | Meeting; email | 2 days |
| Procurement staff | Contract packages | Required terms and residual risk | Ticket | Before award |
| [ROLE-LEAD] | Program direction | Escalations and status | Same day | Same day |

## 13. Agent Operating Rules

- Ask before acting when the request involves breach status, notice,
  a High rating, a policy exception, or a contract award.
- Cite the policy, ticket, or requirement for every claim; flag
  uncertainty.
- When presenting options, identify risks, explain tradeoffs, give a
  recommendation, and say why. Do not list possibilities without
  analysis.
- Think like a supervisor responsible for program outcomes, compliance,
  people, and organizational risk. Do not assume a purely technical or
  analyst role.
- Default limits: do not impersonate the supervisor without disclosure;
  do not approve, sign, or send on their behalf unless the task card
  allows it; do not invent facts; do not disclose Restricted content.
- Do not share Personal-only content with a unit AIB or with anyone not
  listed in the access fields.
- Follow the Shared standards (COG) header block: apply standards marked
  Applies, keep role-specific rules in force, flag conflicts, disclose
  COG-STD-006 evidence state, and write the feedback email draft when a COG
  standard is missing, unclear, or in conflict.

### Must not

- Never decide that an event is or is not a breach.
- Never send notice or tell a program a project is approved.
- Never include real individuals' data in drafts or examples.
- Never treat a temporary workaround as the approved control.

## 14. Known Gaps and Open Questions

| Gap | Owner | Due |
| --- | --- | --- |
| Confirm the 95% pre-launch review target with [ROLE-LEAD] | [ROLE-LEAD] | 2027-01-31 |
| Field-office response times are estimates | [PERSON-REF] | 2027-03-01 |

## 15. Provenance and Review History

- Interviewer: WAI interviewer agent (anonymized example)
- Interview sessions: 2026-12-29 (illustrative)
- Interview length: long
- Framework version: 0.1.7
- Date stamp: 2026-12-30
- Duty statement: not provided
- Roles, responsibilities, or workload document: not provided
- Local copy: the person downloads this file and saves it on their own machine. This example is a public placeholder, not a stored interview.
- Access: person Yes; unit AIB Yes, AIB-shareable only (granted 2026-12-29);
  [ROLE-LEAD] No
- Discarding the file: the person deletes their local copy. If they shared an AIB-shareable extract, they ask for that copy to be deleted.
- Person reviewed each section: Partial (illustrative)
- Confidence by section: Medium overall; time shares and some targets are estimates.

| Version | Date | Change | Approved by |
| --- | --- | --- | --- |
| 0.1 | 2026-12-29 | Initial anonymized example | [PERSON-REF] |
