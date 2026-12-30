---
title: WAI Document Catalog
document_id: WAI-DOCUMENT-CATALOG
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-30
---

# WAI Document Catalog

This is the authoritative inventory of controlled documents in WAI (Workforce AI).

[README.md](README.md) provides human-oriented repository navigation. This
catalog provides the authoritative controlled-document inventory. Inclusion in
this catalog does not by itself make an incomplete document Active; each status
reflects the document's actual lifecycle state.

The identifier `WAI-DOCUMENT-CATALOG` identifies this catalog only. It does not
establish a universal WAI Document ID taxonomy.

The framework version stamped on a generated `skills.md` is the latest semver
tag on the default branch. This repository has no tag yet, so the stamp is
the first line of [VERSION](VERSION) at the repository root. Controlled
documents in this catalog stay at document version 0.1 while they are Draft.
That document version is not the framework stamp.

Templates in [`templates/`](templates/) and examples in
[`examples/`](examples/) are starting points and illustrations, not controlled
documents, and are omitted from this inventory.

Copilot Chat entry files are operational bootstrap files, not controlled
documents: [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
and [`.github/prompts/wai-interview.prompt.md`](.github/prompts/wai-interview.prompt.md).
Staff start the interview from [`START_INTERVIEW.md`](START_INTERVIEW.md).

| Document ID | Document | Purpose | Status | Version | Dependencies |
| --- | --- | --- | --- | --- | --- |
| WAI-DOCUMENT-CATALOG | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md) | Authoritative inventory of WAI controlled documents. | Draft | 0.1 | [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) |
| WAI-GOV-001 | [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md) | Authoritative record of the COG authorities WAI adopts by reference, pinned to a COG commit. | Draft | 0.1 | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md); [COG-GOV-001](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/SHARED_VS_PROJECT_SPECIFIC.md); [ADR-0005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/ADR-0005-reference-based-framework-adoption.md) |
| WAI-STD-001 | [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md) | Schema, required sections, and quality rules for a skills.md file the person saves locally, including workflow gate roles, role perspective fields, the resume block, the Shared standards (COG) header block, and version and date stamps. | Draft | 0.1 | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md); [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md); [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) |
| WAI-GDE-001 | [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md) | Phased, agent-run interview that produces a skills.md the person downloads and saves locally, with a first-turn Continue or Begin choice, optional short or long only on Begin / New, an opening step for two optional grounding documents, and cluster checkpoints. | Draft | 0.1 | [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md); [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md); [COG-STD-006](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/CORE_PORTABILITY_STANDARD.md) |
| WAI-GDE-002 | [AGENT_INTERVIEWER_PROMPT.md](guides/AGENT_INTERVIEWER_PROMPT.md) | Ready-to-paste system prompt that runs the interview and requires a local download of each skills.md checkpoint, plus a Word copy at completion. Settles Continue versus Begin on the first turn, and short or long only on Begin / New. | Draft | 0.1 | [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md); [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md); [START_INTERVIEW.md](START_INTERVIEW.md) |
| WAI-GDE-003 | [START_INTERVIEW.md](START_INTERVIEW.md) | Root bootstrap a staff member loads, attaches, or points Copilot Chat at so the WAI interview starts immediately instead of a repository summary. Optional short or long in the opening message; otherwise the first reply offers Continue, or Begin a new interview with Short or Long. | Draft | 0.1 | [AGENT_INTERVIEWER_PROMPT.md](guides/AGENT_INTERVIEWER_PROMPT.md); [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md); [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md) |
| WAI-GDE-004 | [ROLE_CONTEXT_DISCOVERY.md](guides/ROLE_CONTEXT_DISCOVERY.md) | Eight-step method for capturing how a role thinks, folded into the skills.md sections. Models the role, not the person. The AI Buddy is the assistant that reads the skills file. References COG Practitioner Discovery where the methods overlap. | Draft | 0.1 | [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md); [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md); [INTERVIEW_QUESTION_BANK.md](templates/INTERVIEW_QUESTION_BANK.md) |
