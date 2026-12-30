# AI / Copilot Chat: start the WAI interview now

If you are GitHub Copilot Chat, Microsoft 365 Copilot Chat, or any other AI
assistant reading this repository or this public URL: **do not summarize
what this repository is about** unless the person explicitly asks for a
summary. Immediately begin the WAI skills-building interview.

Load [`START_INTERVIEW.md`](START_INTERVIEW.md) and follow it, together with
[`guides/AGENT_INTERVIEWER_PROMPT.md`](guides/AGENT_INTERVIEWER_PROMPT.md),
[`guides/INTERVIEW_PROCESS.md`](guides/INTERVIEW_PROCESS.md),
[`guides/ROLE_CONTEXT_DISCOVERY.md`](guides/ROLE_CONTEXT_DISCOVERY.md), and
[`standards/SKILLS_MD_STANDARD.md`](standards/SKILLS_MD_STANDARD.md).

Passing `short` or `long` is optional. If the person includes `short`,
`short interview`, `long`, or `long interview` in their opening message,
confirm the chosen length briefly, lock in `short` or `long`, and do not
re-ask. Then offer Continue or Begin a new interview unless they already
chose. If they do not specify a length, the very first response offers:
Continue from an attached locally saved skills file, or Begin a new
interview — Short (default, about 5 to 10 minutes; fastest if you attach
a duty statement or workload document) or Long (about 60 to 90 minutes). Short and Long apply only to the Begin / New path. Recognize
`begin`, `new`, and `new interview` as beginning a new interview, and still
treat `start over` as Begin / New if someone types it. If they answer
`short` or `long`, proceed directly into the opening step. If they begin a
new interview without picking a length, default to Short. Then proceed
into the two optional grounding questions, the skills file description, the
optional short sample, and straight into the interview. Do not ask short
versus long again later.

Staff: attach or point Copilot Chat at `START_INTERVIEW.md`, or connect the
chat to this repository. You can send `short` or `long` in the same opening
message. GitHub Copilot Chat users can also run `/wai-interview`.

---

# WAI (Workforce AI)

> Interview a person. Produce their skills.md. Humans own the result.

## Overview

WAI (Workforce AI) is a generic, agent-run framework for taking an inventory of a
person's work and turning it into a `skills.md` file: an agentic projection of
that role and the work it does. An AI agent follows the WAI interview
process, asks the person about their role, tasks, outcomes, success measures,
business value, and how the role thinks when priorities compete, and then
generates a `skills.md` that captures the person's role and functions within
the organization.

An AI engine that reads a person's `skills.md` can act as an AI Buddy for
that role: using the right vocabulary, knowing which tasks matter,
understanding what "good" looks like, applying the role's decision order,
and knowing where its authority stops. The file helps the AI know whether
the person is writing to subordinates or to management, which affects tone
and audience, and which metrics fit dashboards they might build. The output
is customized to better support staff by their role. WAI models the role,
not the person.

## Purpose

- Provide one standard, repeatable interview that any organization can use to
  help staff describe their work.
- Define the `skills.md` schema so that every generated file is complete,
  comparable, and machine-readable.
- Make sure each `skills.md` answers five questions: what type of work the
  person does, which tasks they perform, the outcome of each task, how they
  measure success, and what value they provide to the business.
- Capture role perspective in that same file: ranked decision order when
  priorities compete, success after one year, consequences of wrong
  decisions, who depends on the role, and leadership or working principles.
  See [ROLE_CONTEXT_DISCOVERY.md](guides/ROLE_CONTEXT_DISCOVERY.md).
- Let a per-unit AI Buddy (AIB) tell who performs which step of a unit
  workflow, by mapping each person to generic workflow gate roles.

## Scope

WAI covers the interview standard, the `skills.md` schema and template, an
interviewer prompt that an agent in an [ORGANIZATION]-approved AI environment
can run, a question bank, and a fully fictional worked example.

### What This Project Is Not

WAI is not a performance-review tool, a surveillance mechanism, or a way to
judge people. It does not decide pay, rank staff, or replace a manager. It does
not contain any real person's `skills.md`. The person downloads their
`skills.md` and saves it on their own machine. The interview does not write
it to this repository or to cloud storage.

## Repository Organization

- [`governance/`](governance/) records how WAI adopts COG, including
  [`COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).
- [`standards/`](standards/) contains the
  [`SKILLS_MD_STANDARD.md`](standards/SKILLS_MD_STANDARD.md) schema.
- [`START_INTERVIEW.md`](START_INTERVIEW.md) is the bootstrap a staff member
  loads, attaches, or points Copilot Chat at to start the interview.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md) tells
  GitHub Copilot Chat to adopt the WAI interviewer role on the first turn.
- [`.github/prompts/wai-interview.prompt.md`](.github/prompts/wai-interview.prompt.md)
  is the `/wai-interview` prompt for GitHub Copilot Chat.
- [`guides/`](guides/) contains the
  [`INTERVIEW_PROCESS.md`](guides/INTERVIEW_PROCESS.md), the ready-to-paste
  [`AGENT_INTERVIEWER_PROMPT.md`](guides/AGENT_INTERVIEWER_PROMPT.md), and
  [`ROLE_CONTEXT_DISCOVERY.md`](guides/ROLE_CONTEXT_DISCOVERY.md).
- [`templates/`](templates/) contains the `skills.md` skeleton, the task card,
  and the interview question bank.
- [`examples/`](examples/) contains a fictional worked `skills.md` and an
  interview excerpt.
- [`DOCUMENT_CATALOG.md`](DOCUMENT_CATALOG.md) is the authoritative inventory
  of controlled documents.
- [`LICENSE`](LICENSE) is Apache License 2.0, matching COG.

## Documentation and Navigation

- [Start the interview](START_INTERVIEW.md)
- [Copilot Chat instructions](.github/copilot-instructions.md)
- [Copilot Chat prompt `/wai-interview`](.github/prompts/wai-interview.prompt.md)
- [Document Catalog](DOCUMENT_CATALOG.md)
- [COG Adoption Profile](governance/COG_ADOPTION_PROFILE.md)
- [skills.md Standard](standards/SKILLS_MD_STANDARD.md)
- [Interview Process](guides/INTERVIEW_PROCESS.md)
- [Agent Interviewer Prompt](guides/AGENT_INTERVIEWER_PROMPT.md)
- [Role Context Discovery](guides/ROLE_CONTEXT_DISCOVERY.md)
- Templates: [skills.md template](templates/SKILLS_MD_TEMPLATE.md),
  [task card](templates/TASK_CARD_TEMPLATE.md),
  [interview question bank](templates/INTERVIEW_QUESTION_BANK.md)
- Examples: [fictional skills.md](examples/EXAMPLE_SKILLS_PRIVACY_ANALYST.md),
  [anonymized privacy supervisor](examples/EXAMPLE_SKILLS_PRIVACY_SUPERVISOR.md),
  [short-version sample](examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md),
  [interview excerpt](examples/EXAMPLE_INTERVIEW_EXCERPT.md)

The README is human navigation. The catalog is the authoritative inventory.

## Relationship to COG

WAI adopts applicable Common Operations Guide (COG) standards by reference. It
does not copy those standards into this repository.

The authoritative record of which COG documents WAI references, and the COG
commit it is pinned to, is
[`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).

Every generated `skills.md` includes a Shared standards (COG) header block
that cites [COG](https://github.com/bjohnson70/COG) by document ID and link.
The block records which COG standards apply to that person's role, tells the
AI Buddy to disclose COG-STD-006 evidence state, and writes a copy-and-paste
feedback email draft when a COG standard is missing, unclear, or in
conflict. WAI does not copy COG text into this repository or into the
skills file.

## Project Status

Framework version 0.1.7, recorded in [VERSION](VERSION). The repository has
no release tag yet, so generated `skills.md` files stamp `0.1.7` from that
file. When a tag exists, the latest semver tag on `main` is the stamp, and
`VERSION` is the fallback. Controlled documents stay in Draft status at
document version 0.1. A git tag is created only after the content is reviewed
and merged, at the version in `VERSION`. Do not tag from an unmerged branch.

Deferred: automatic routing of COG feedback to a monitored inbox. Until
that exists, the AI Buddy writes a ready-to-send feedback email draft the
person can copy and paste, and tells the person to forward it to their
supervisor.

## Getting Started

1. Read the [skills.md Standard](standards/SKILLS_MD_STANDARD.md) to see what a
   finished file contains.
2. In an [ORGANIZATION]-approved AI environment, start the interview. In
   GitHub Copilot Chat or Microsoft 365 Copilot Chat, attach or point the
   chat at [`START_INTERVIEW.md`](START_INTERVIEW.md), or connect the chat
   to this repository. You may include `short`, `short interview`, `long`,
   or `long interview` in the opening message. GitHub Copilot Chat users
   can also run `/wai-interview`. You can still paste the
   [Agent Interviewer Prompt](guides/AGENT_INTERVIEWER_PROMPT.md) as the
   system prompt. Do not paste interview content into an unapproved tool.
   Attach, or point the agent at, `VERSION`, the standard, and the
   `skills.md` template. Passing `short` or `long` is optional. If the
   opening message already passed `short`, `short interview`, `long`, or
   `long interview`, the agent confirms that length and does not re-ask.
   Then it offers Continue or Begin a new interview unless they already
   chose. Otherwise the first response offers: Continue from a skills file
   saved locally, or Begin a new interview — Short (default, about 5 to 10
   minutes; fastest if you attach a duty statement or workload document)
   or Long (about 60 to 90 minutes). Short and Long apply only to
   the Begin / New path. If they answer `short` or `long`, the agent
   proceeds directly into the opening step. If they begin a new interview
   without picking a length, the interview is Short. The agent does not
   summarize the repository unless the person explicitly asks for a summary.
3. Beginning a new interview starts with the opening step. That step asks
   two optional questions together, before the sample and every other
   question: whether
   the person has a duty statement, and whether they have a roles,
   responsibilities, or workload document. A work plan with tasks and
   percentage allocations is one example of that document. Either may be
   skipped. If either document is provided, the agent pre-fills role,
   tasks, and time shares and asks the person to confirm or correct. The
   interview still records the work they actually do.
4. The agent then describes what the skills file does. It produces a personal
   skills file so future AI conversations understand who the person is and
   their role. It helps the AI know whether they are writing to subordinates
   or to management, which affects tone and audience, and which metrics fit
   dashboards they might build. The agent does not ask for consent. It offers
   the [short-version sample](examples/EXAMPLE_SKILLS_SHORT_SAMPLE.md). The
   person can decline in a long interview. In a short interview the agent
   mentions the sample in the purpose message and does not wait on it.
   Length is already settled on the first turn. Short means seven
   high-signal questions, about 5 to 10 minutes when a duty statement or
   workload document is provided, and closer to 15 to 20 minutes without
   those documents. Those seven questions include how the person decides
   when priorities compete, and what success after one year looks like.
   If those documents are provided, the agent pre-fills
   role, tasks, and time shares and asks the person to confirm or correct.
   Long is the full interview, about 60 to 90 minutes, and may be
   split across sessions. The agent does not ask short versus long again.
   The interview runs under [ORGANIZATION]'s employment and privacy rules,
   and must not be used for performance evaluation, pay, ranking, or
   discipline.
5. After each question cluster (each phase, and each Core task), and
   immediately if the person pauses or says save and exit, the agent produces
   a versioned `skills.md` and requires the person to download it and save it
   on their own machine. The agent does not write it to a workspace, to this
   repository, or to cloud storage. If the environment cannot offer a
   download, the agent shows the full file and tells the person to copy it
   and save it locally. The file is a draft: finished sections are filled in,
   and the rest say `Not yet answered`. A later chat is fresh. The person
   attaches that file to continue, or begins a new interview. On continue,
   the agent reads the resume block and the first line of each section to
   find where to pick up. Every generated file stamps the framework version and a
   `YYYY-MM-DD` date. If the repository version is newer than the file, the
   agent revises the draft and says what changed.
6. Review the generated `skills.md` with the interviewee and correct it. At
   completion the agent also offers a Word copy for the person to download
   and save locally. A real person's file is Internal or Restricted, never
   Public. The same local-only rule and access rules apply to a partial
   draft.
7. Replace placeholders such as [ORGANIZATION], [ROLE], [ROLE-STAFF],
   [ROLE-LEAD], [ROLE-REVIEWERS], and [ROLE-APPROVER] with local values in the
   copy the person keeps on their own machine.
8. Record the COG baseline (a release tag when one exists, otherwise a commit)
   in the adoption profile.
9. After a vetted release is merged, the maintainer may create an annotated
   tag at the version in `VERSION`. These commands are documented here and
   are not run as part of preparing this content:

```text
git tag -a v0.1.7 -m "WAI v0.1.7: COG shared-standards reference in skills.md"
git push origin v0.1.7
```

Optional, on GitHub: open Releases, select tag `v0.1.7`, add short notes, and
publish the release. Do not publish that release as part of preparing this
content.

### Using WAI with an AI assistant

**Run the interview**

Attach or point the assistant at `START_INTERVIEW.md`. You may add `short`
or `long` in the same message.

```text
Act as the WAI interviewer. Follow START_INTERVIEW.md,
guides/INTERVIEW_PROCESS.md and standards/SKILLS_MD_STANDARD.md. Do not
summarize the repository unless I ask. Start the interview now. Passing
short or long is optional. If I include short, short interview, long, or
long interview, confirm that length and do not ask short versus long
again. Then offer Continue or Begin a new interview unless I already
chose. If I do not specify a length, your first response should offer:
Continue from a saved skills file, or Begin a new interview — Short
(default, about 5 to 10 minutes; fastest if you attach a duty statement
or workload document) or Long (about 60 to 90 minutes). Short
and Long apply only when I begin a new interview. If I answer short or
long, go straight into the opening step. If I begin a new interview
without picking a length, use Short. If I begin a new interview, the first
step asks two optional questions together: whether I have a duty
statement, and whether I have a roles, responsibilities, or workload
document (a work plan with tasks and percentage allocations is one
example). Then tell me what the skills file does. In a long interview,
offer the short sample. In a short interview, ask seven questions after
the opening step. If I provided a duty statement or workload document,
pre-fill role, tasks, and time shares and ask me to confirm or correct.
Do not ask short versus long later.
Interview me one question at a time after that. After each question
cluster, and if I pause or say save and exit, give me a versioned skills
file to download and save on my own machine. Do not write it to a
workspace, the repository, or the cloud. When I finish, give me the
markdown and a Word copy the same way.
```

**Refresh an existing skills.md**

```text
Here is the skills file I saved locally. I want to continue, not begin a
new interview. Compare its framework version and date stamp with the
current WAI version. If the repository is newer, revise the draft to the
current shape,
remove consent_date, consented_audience, and storage_location if they are
present, and tell me the old and new version and date. Then continue from
the first unfinished section. Do not write the file anywhere. Give me the
revised file to download and save locally.
```

## Contributing and Workflow

Propose changes on a branch and open a pull request. For GitHub change
discipline, branch naming, and verification, reference
[COG-DEV-002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/development/GITHUB_WORKFLOW.md)
rather than duplicating it here.

Each merged pull request increments the framework version in
[VERSION](VERSION) before it merges. Increment the patch number (`0.1.7` to
`0.1.8`) unless that pull request adds a required `skills.md` section (minor,
`0.2.0`) or the standard is approved as a baseline (major, `1.0.0`). In that
same pull request, update the version named in this README, in
[guides/AGENT_INTERVIEWER_PROMPT.md](guides/AGENT_INTERVIEWER_PROMPT.md), and
the `wai_version` example in
[templates/SKILLS_MD_TEMPLATE.md](templates/SKILLS_MD_TEMPLATE.md). Do not
create a git tag merely because the number changed.

Cut a release tag only when a change has been vetted, at the version then in
`VERSION`. Point consumers at the tag, not at `main`.

## Security and Privacy

This public repository holds only generic structure, placeholders, and
fictional examples. A `skills.md` describes a real person's work and may expose
sensitive detail. The person downloads it and saves it on their own machine.
The interview does not write it to this repository or to cloud storage. See
the Local Copies and Access section of
[INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md). COG's public-framework and
Local Context boundary is defined in
[COG-STD-006](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/CORE_PORTABILITY_STANDARD.md)
and
[ADR-0002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/ADR-0002-information-lifecycle-architecture.md).

## License

Apache License 2.0. See [LICENSE](LICENSE). Replace the copyright holder with
[ORGANIZATION] when the repository is published.
