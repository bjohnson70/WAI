# WAI Interview Question Bank

A pick-list for the interviewer agent in WAI (Workforce AI). Ask one
question at a time after the opening step. The opening step asks its two
optional questions together. Long interviews also cover the eight Role
Context Discovery steps in
[ROLE_CONTEXT_DISCOVERY.md](../guides/ROLE_CONTEXT_DISCOVERY.md).
The process in [INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md) controls
order, checkpoints, and resume. This bank is a template, not a controlled
document.

Short is the default when the person does not choose. In a short interview,
ask only the seven questions under Short interview, after the opening
step. About 5 to 10 minutes when a duty statement or workload document is
provided; closer to 15 to 20 minutes without those documents. If a
document was provided, pre-fill and confirm rather than re-asking from
scratch. In a long interview, ask the Long questions and skip a Short
question that the Long list replaces with a fuller set.
After each long-interview phase, and after each Phase 4 task, offer the
partial `skills.md` as a download the person must save locally. In a short
interview, offer it after the opening and purpose, after questions 2, 4,
and 6, and after the quick review. On pause or save and exit, do that
immediately. Do not write the file to a workspace, the repository, or
cloud storage.

## Phase 0: Preparation

A new chat settles Continue versus Begin a new interview on the first
turn. Short versus Long belongs only to the Begin / New path. Passing
`short`, `short interview`, `long`, or `long interview` is optional. If
the opening message includes one of those, confirm that length, lock it
in, and do not re-ask. Then offer Continue or Begin a new interview unless
they already chose. If it does not, the first response offers: Continue
from a saved skills file, or Begin a new interview — Short (default, about
5 to 10 minutes; fastest if you attach a duty statement or workload
document) or Long (about 60 to 90 minutes). Recognize `begin`,
`new`, and `new interview` as beginning a new interview, and still treat
`start over` as Begin / New if someone types it. If they answer `short` or
`long`, proceed directly into the opening step. If they begin a new
interview without picking a length, use Short. Continuing skips this list
and does not ask Short or Long. Beginning a new interview uses this list.
The opening step is first. Do not ask short versus long later. Do not
summarize the repository unless the person explicitly asks for a summary.

### Opening step (first)

Ask these two optional questions together, in one message, before every
other question in this bank. The person may skip either. Do not ask them
again later, and do not place them at different points in the interview.

We'll start with two optional questions. You can skip either one.

1. Do you have a duty statement for your role? If you do, paste it or attach
   it. I will use it as background and still ask what you actually do,
   because a duty statement can differ from the day-to-day work.
2. Do you have a roles, responsibilities, or workload document? A work plan
   with tasks and percentage allocations is one example. If you do, paste it
   or attach it. I will use it as background. If you don't have one, we
   continue.

### After the opening step

One question per message from here on. If a duty statement or workload
document was provided, pre-fill role, tasks, and time shares before the
first interview question.

1. Say this, and do not ask them to agree: "This interview produces a
   personal skills file so future AI conversations understand who you are
   and your role. It helps the AI know whether you are writing to
   subordinates or to management, which affects tone and audience. It also
   helps the AI know which metrics fit dashboards you might build. The file
   is not used for performance evaluation, pay, ranking, or discipline. This
   interview runs under [ORGANIZATION]'s employment and privacy rules, and
   only in an approved AI environment."
2. Long interview only: Before we continue, do you want to see a sample
   short skills.md? You can look at it or download
   `examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md`. If not, we will continue.
   In a short interview, mention the sample in the purpose message and do
   not wait on it.
3. Long interview only: Are we covering your whole role, or one part of it?
   A short interview defaults to the whole role unless they already named
   a part.
4. Long interview only: Is there anything I should leave out entirely?
   A short interview asks Restricted and Hidden items in the quick review.

Long interview only, after those:

5. Do you have a job description, SOP, org chart, workflow document, or
   other work product I can read as well?

## Short interview

After the opening step and the purpose message, ask only these seven
questions, one at a time. One probe if an answer is too thin, then move
on. Do not ask the Long lists below.

1. In your own words, what do you do, what is your title and unit, who
   relies on your work, and when you write, is it usually to subordinates,
   to management, or both?
   If a duty statement was provided, confirm the pre-fill instead: "From
   your duty statement, I have [title, unit, and one sentence of the
   role]. What do you actually do that this misses, what in it is not
   your day-to-day work, who relies on the work, and when you write, is
   it usually to subordinates, to management, or both?"
2. What are the main things you actually do, which recurring workflow
   passes work between people, and which steps are yours?
   If a roles, responsibilities, or workload document was provided,
   confirm the pre-filled tasks and percentages instead of asking from
   scratch.
3. What would success in this role look like after one year, which
   tools, dashboards, or reports do you use, and how do you know the
   work went well?
   From those tools, dashboards, reports, and any documents already
   named, infer which COG standards apply. Do not add a question.
4. How do you prefer to write and receive updates: tone, length,
   formality, and anything an assistant should match when writing to
   subordinates versus management?
5. When priorities compete, how do you decide? Give the ranked order.
   What can you decide alone, what do you escalate, and what should an
   AI never do on your behalf?
6. If this work were late or wrong, what would happen, and who would
   notice?
7. Here is the whole picture I heard. What did I get wrong, and what is
   missing? Then: is anything here too sensitive to include, which tasks
   should stay Hidden, and who may access this file besides you?
   In that same playback, confirm which COG standards apply to this role.
   Do not add an eighth question.

## Phase 1: Rapport and Role

### Short

Use Short interview question 1.

### Long

1. In your own words, what do you do at [ORGANIZATION]?
2. What is your title, and which unit are you in? (Skip if they already said.)
3. Who relies on your work most?
4. Who depends on this role?
5. How long have you been doing this work?
6. What would you tell a new hire your job really is, as opposed to what the
   title says?

If they provided a duty statement, ask this instead of question 1: "Your
duty statement says [one sentence]. What do you actually do that this
misses, and what in it is not your day-to-day work?"

## Phase 2: Work-Type Discovery

### Short

Use Short interview question 2. If a roles, responsibilities, or workload
document lists percentages (a work plan is one example), confirm the
pre-filled shares instead of asking from scratch.

### Long

Do not ask the short combined question. Ask:

1. Describe a typical week.
2. What would a new employee in this position spend most of their time
   doing?
3. What takes most of your time?
4. What matters most, even if it takes less time?
5. If you grouped your work into a few buckets, what would you call them?
6. About what share of your time goes to each bucket?
7. What changes during busy seasons or deadlines?
8. Which part of your work is routine and which is judgment-heavy?

## Phase 3: Task Inventory

### Short

Use Short interview question 2. Include "what do you do that no one else
knows you do?" in that confirmation. Those tasks default to Hidden unless
they say the task may be shareable.

### Long

1. What are the things you actually do in [domain], and how often? (Once per
   domain.)
2. What do you do that no one else knows about? (These default to Hidden
   unless you say they may be shareable.)
3. Is anything major missing from this list?
4. Walk me through the last two weeks, day by day.
5. What makes you drop everything?
6. What do you do daily, weekly, monthly, and only when something happens?
7. What tasks do you wish you could stop doing, or hand off?

## Phase 4: Per-Task Deep Dive

Long interview only. Checkpoint after each Core task. Long covers 5 to 10
Core tasks. A short interview does not deep-dive each Core task.

### Short

Not asked. Record short cards from the duties answer. Unasked card fields
say `Not provided` with the reason `short interview; not asked`.

### Long

Do not use the two short combined questions. Ask:

1. Walk me through the last time you did [task].
2. What started it?
3. What did you need before you could begin, and where did it come from?
4. What did you do first? Then what?
5. Which tools or documents did you use?
6. What did you produce, and who received it?
7. What changed because you did it?
8. How did you know it was good before releasing it?
9. Was there a moment you could have chosen differently? What decided it?
10. What goes wrong most often, and what do you do about it?
11. When would you bring someone else in?
12. Which parts would you want an assistant to draft, and which should stay
    yours?
13. Could an assistant do any part and just tell you afterward?

## Phase 5: Outcomes and Success

### Short

Use Short interview question 3. If the success answer is vague, one
follow-up only: what would someone else see, or what is counted?

### Long

1. What would success in this role look like after one year?
2. How do you, or your lead, know [task] went well?
3. What would a bad month in [domain] look like?
4. Is anything counted, reported, or reviewed regularly?
   From tools, dashboards, reports, and documents already named, infer
   which COG standards apply. Do not add a separate COG question.
5. Where is that data kept, and how often is it reviewed?
6. What number would you want to see go up, or down?
7. What is the earliest sign something is going wrong?
8. What is a fair target, and who decides it?
9. If nothing is measured, what signal do you rely on?

## Phase 6: Business Value

### Short

Use Short interview question 6.

### Long

1. If you were out for a month, what would happen?
2. Who would notice first?
3. What does [ORGANIZATION] gain from this work: money saved, risk reduced,
   compliance met, time saved, quality, or reputation?
4. What happens if this is late? If it is wrong?
5. What happens when a decision in this role is incorrect?
6. Tell me about a time your work made a real difference.
7. Can you estimate the size of that value? (I will label it an estimate.)

## Phase 7: Workflow Gate Roles

### Short

Use Short interview question 2. If they mention a deadline, record the
window. Otherwise record N/A and use no separate nudge question. The
default nudge point for a timed step is 75% of the window elapsed.

### Long

1. Which recurring workflows in your unit pass work between people?
2. What are the steps of [workflow], in order?
3. Who does each step? (By role is fine.)
4. Which step is yours? Do you ever cover another step?
5. Using these labels, where do you fit: staff who produces the first version
   ([ROLE-STAFF]), lead who edits and owns delivery ([ROLE-LEAD]), reviewers
   who comment ([ROLE-REVIEWERS]), or approver who signs ([ROLE-APPROVER])?
6. What must be true before work enters your step?
7. What must be true before it leaves?
8. What do you pass on, and to whom?
9. What sends work back to an earlier step?
10. Who covers for you, and who do you cover?
11. What are the titles behind each of those roles in your unit?
12. If an AI buddy in your unit were asked who does a step, what should it
    answer?
13. When should it send a question to a person instead of answering?
14. Are there deadlines or timing rules, such as comment windows, at any step?
15. For each timed step, what is the window, who should be nudged, and at
    what point (default: 75% of the window elapsed)?
16. If two people appeared to own the same step, or a step had no one
    assigned, should the unit AI Buddy flag that to [ROLE-LEAD]?

## Phase 8: Judgment, Boundaries, Voice

### Short

Use Short interview questions 4 and 5. Record the ranked decision order
from question 5, plus any decision rules they volunteer. Do not ask for
three extra rules. Glossary, collaboration, stakeholder map, and
leadership principles stay deferred unless they offer them. Unasked
perspective fields say `Not provided` with the reason
`short interview; not asked`.

### Long

1. When [situation] comes up, what do you do, and why? (At least five per
   Core domain.)
2. Is that a firm rule or a usual approach?
3. When priorities compete, how do you decide? Give the ranked order.
4. Which responsibilities need the most expertise or independent judgment?
5. Which working principles should an assistant follow when it recommends
   a course of action?
6. What can you decide alone?
7. What needs someone else's agreement or signature?
8. Which source do you trust when two disagree?
9. Show me, or describe, a message you were proud of. What made it yours?
10. How formal are you, and how long are your messages?
11. What communication style is most effective for this role?
12. What do you dislike seeing in a draft?
13. Which terms or abbreviations should an assistant know?
14. Who depends on this role?
15. Who do you work with most, and what do you need from them?

## Phase 9: Validation

### Short

Use Short interview question 7. The must-not list was already asked in
question 5; confirm it in the playback if needed.

### Long

1. Here is what I heard about [section]. What did I get wrong?
2. What is missing?
3. What should an AI never do on your behalf?
4. What would surprise someone new to your job?
5. Is anything here too sensitive to include?
6. Which statements are only my guess so I should mark them unverified?
   I will label each item Confirmed, Observed, Inferred, or Unverified.
7. Which tasks should stay Hidden from the unit AI Buddy?
8. Who may access this file besides you: the unit AI Buddy (shareable
   sections only), and/or [ROLE-LEAD]?
9. In that same playback, confirm which COG standards apply to this
   role, inferred from tools, dashboards, reports, and documents. Do not
   add a separate COG question.

Apply the four evidence labels in both lengths.

## Phase 11: Review

1. Having read the file, what feels least like you?
2. What has changed or is about to change in your role?
3. When should we revisit this?

## Measurement Prompts

Use the whole ladder in a long interview. In a short interview, use one
step only, and only when the success answer in question 3 was vague.

- "Fast compared with what?"
- "How would someone else see that?"
- "What number or report would show it?"
- "What was it before, and what is it now?"
- "What is the cost of a miss?"
