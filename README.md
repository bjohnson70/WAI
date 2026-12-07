# Who Am I (WAI)

> Interview a person. Produce their skills.md. Humans own the result.

## Overview

WAI (Who Am I) is a generic, agent-run framework for taking an inventory of a
person's work and turning it into a `skills.md` file: an agentic projection of
that person and the work they do. An AI agent follows the WAI interview
process, asks the person about their role, tasks, outcomes, success measures,
and business value, and then generates a `skills.md` that captures the
person's role and functions within the organization.

An AI engine that reads a person's `skills.md` can tailor its responses to
that person's actual work: using the right vocabulary, knowing which tasks
matter, understanding what "good" looks like, and knowing where its authority
stops. The output is customized to better support staff by their role.

## Purpose

- Provide one standard, repeatable interview that any organization can use to
  help staff describe their work.
- Define the `skills.md` schema so that every generated file is complete,
  comparable, and machine-readable.
- Make sure each `skills.md` answers five questions: what type of work the
  person does, which tasks they perform, the outcome of each task, how they
  measure success, and what value they provide to the business.
- Let a per-unit AI Buddy (AIB) tell who performs which step of a unit
  workflow, by mapping each person to generic workflow gate roles.

## Scope

WAI covers the interview standard, the `skills.md` schema and template, an
interviewer prompt that an agent in an [ORGANIZATION]-approved AI environment
can run, a question bank, and a fully fictional worked example.

### What This Project Is Not

WAI is not a performance-review tool, a surveillance mechanism, or a way to
judge people. It does not decide pay, rank staff, or replace a manager. It does
not contain any real person's `skills.md`. Completed `skills.md` files are
personal-work records and stay in [ORGANIZATION]-controlled private storage,
not in this public repository.

## Repository Organization

- [`governance/`](governance/) records how WAI adopts COG, including
  [`COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).
- [`standards/`](standards/) contains the
  [`SKILLS_MD_STANDARD.md`](standards/SKILLS_MD_STANDARD.md) schema.
- [`guides/`](guides/) contains the
  [`INTERVIEW_PROCESS.md`](guides/INTERVIEW_PROCESS.md) and the ready-to-paste
  [`AGENT_INTERVIEWER_PROMPT.md`](guides/AGENT_INTERVIEWER_PROMPT.md).
- [`templates/`](templates/) contains the `skills.md` skeleton, the task card,
  and the interview question bank.
- [`examples/`](examples/) contains a fictional worked `skills.md` and an
  interview excerpt.
- [`DOCUMENT_CATALOG.md`](DOCUMENT_CATALOG.md) is the authoritative inventory
  of controlled documents.
- [`LICENSE`](LICENSE) is Apache License 2.0, matching COG.

## Documentation and Navigation

- [Document Catalog](DOCUMENT_CATALOG.md)
- [COG Adoption Profile](governance/COG_ADOPTION_PROFILE.md)
- [skills.md Standard](standards/SKILLS_MD_STANDARD.md)
- [Interview Process](guides/INTERVIEW_PROCESS.md)
- [Agent Interviewer Prompt](guides/AGENT_INTERVIEWER_PROMPT.md)
- Templates: [skills.md template](templates/SKILLS_MD_TEMPLATE.md),
  [task card](templates/TASK_CARD_TEMPLATE.md),
  [interview question bank](templates/INTERVIEW_QUESTION_BANK.md)
- Examples: [fictional skills.md](examples/EXAMPLE_SKILLS_PRIVACY_ANALYST.md),
  [interview excerpt](examples/EXAMPLE_INTERVIEW_EXCERPT.md)

The README is human navigation. The catalog is the authoritative inventory.

## Relationship to COG

WAI adopts applicable Common Operations Guide (COG) standards by reference. It
does not copy those standards into this repository.

The authoritative record of which COG documents WAI references, and the COG
commit it is pinned to, is
[`governance/COG_ADOPTION_PROFILE.md`](governance/COG_ADOPTION_PROFILE.md).

## Project Status

Version 0.1.0, initial framework. Controlled documents are in Draft status.
The intended first release tag is `v0.1.0`, created only after this content is
reviewed and merged.

## Getting Started

1. Read the [skills.md Standard](standards/SKILLS_MD_STANDARD.md) to see what a
   finished file contains.
2. In an [ORGANIZATION]-approved AI environment, paste the
   [Agent Interviewer Prompt](guides/AGENT_INTERVIEWER_PROMPT.md) as the
   system prompt. Do not paste interview content into an unapproved tool.
   Attach, or point the agent at, the standard and the `skills.md` template.
3. Run the interview. It takes about 60 to 90 minutes, and may be split across
   sessions. It runs under [ORGANIZATION]'s employment and privacy rules, and
   must not be used for performance evaluation, pay, ranking, or discipline.
4. Review the generated `skills.md` with the interviewee, correct it, and
   store it in [ORGANIZATION]-controlled private storage. A real person's
   file is Internal or Restricted, never Public.
5. Replace placeholders such as [ORGANIZATION], [ROLE], [ROLE-STAFF],
   [ROLE-LEAD], [ROLE-REVIEWERS], and [ROLE-APPROVER] with local values in the
   private copy only.
6. Record the COG baseline (a release tag when one exists, otherwise a commit)
   in the adoption profile.
7. After the first release is merged, create the initial annotated release tag
   so consumers can pin to it. These commands are documented here for the
   maintainer and are not run as part of preparing this content:

```text
git tag -a v0.1.0 -m "WAI v0.1.0: skills.md interview standard"
git push origin v0.1.0
```

Optional, on GitHub: open Releases, select tag `v0.1.0`, add short notes, and
publish the release.

### Using WAI with an AI assistant

**Run the interview**

```text
Act as the WAI interviewer. Follow guides/INTERVIEW_PROCESS.md and
standards/SKILLS_MD_STANDARD.md. Interview me one question at a time, play
back what you heard before you write anything, and then produce my skills.md
from templates/SKILLS_MD_TEMPLATE.md.
```

**Refresh an existing skills.md**

```text
Here is my current skills.md. Using the WAI review step, ask me what has
changed in my tasks, success measures, and workflow gate roles since the last
version, and produce an updated file with a new version number.
```

## Contributing and Workflow

Propose changes on a branch and open a pull request. For GitHub change
discipline, branch naming, and verification, reference
[COG-DEV-002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/development/GITHUB_WORKFLOW.md)
rather than duplicating it here.

Cut a new release tag only when a change has been vetted (`v0.1.1` for fixes,
`v0.2.0` when the schema gains new sections, `v1.0.0` when the standard becomes
an approved baseline). Point consumers at the tag, not at `main`.

## Security and Privacy

This public repository holds only generic structure, placeholders, and a
fictional example. A `skills.md` describes a real person's work and may expose
sensitive detail, so completed files belong in a private location controlled by
[ORGANIZATION]. The interview process includes explicit consent, redaction, and
sensitivity rules; see the privacy section of
[INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md). COG's public-framework and
Local Context boundary is defined in
[COG-STD-006](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/CORE_PORTABILITY_STANDARD.md)
and
[ADR-0002](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/ADR-0002-information-lifecycle-architecture.md).

## License

Apache License 2.0. See [LICENSE](LICENSE). Replace the copyright holder with
[ORGANIZATION] when the repository is published.
