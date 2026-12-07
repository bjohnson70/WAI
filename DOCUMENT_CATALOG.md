---
title: WAI Document Catalog
document_id: WAI-DOCUMENT-CATALOG
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-06
---

# WAI Document Catalog

This is the authoritative inventory of controlled documents in Who Am I (WAI).

[README.md](README.md) provides human-oriented repository navigation. This
catalog provides the authoritative controlled-document inventory. Inclusion in
this catalog does not by itself make an incomplete document Active; each status
reflects the document's actual lifecycle state.

The identifier `WAI-DOCUMENT-CATALOG` identifies this catalog only. It does not
establish a universal WAI Document ID taxonomy.

Templates in [`templates/`](templates/) and examples in
[`examples/`](examples/) are starting points and illustrations, not controlled
documents, and are omitted from this inventory.

| Document ID | Document | Purpose | Status | Version | Dependencies |
| --- | --- | --- | --- | --- | --- |
| WAI-DOCUMENT-CATALOG | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md) | Authoritative inventory of WAI controlled documents. | Draft | 0.1 | [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) |
| WAI-GOV-001 | [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md) | Authoritative record of the COG authorities WAI adopts by reference, pinned to a COG commit. | Draft | 0.1 | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md); [COG-GOV-001](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/SHARED_VS_PROJECT_SPECIFIC.md); [ADR-0005](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/governance/ADR-0005-reference-based-framework-adoption.md) |
| WAI-STD-001 | [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md) | Schema, required sections, and quality rules for a skills.md file, including workflow gate roles. | Draft | 0.1 | [DOCUMENT_CATALOG.md](DOCUMENT_CATALOG.md); [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md); [COG-STD-004](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/DOCUMENTATION_STANDARD.md) |
| WAI-GDE-001 | [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md) | Phased, agent-run interview that produces a skills.md, with probing, stopping, and privacy rules. | Draft | 0.1 | [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md); [COG_ADOPTION_PROFILE.md](governance/COG_ADOPTION_PROFILE.md); [COG-STD-006](https://github.com/bjohnson70/COG/blob/2af3d9773e867c9b5d53811cc6b459cfe1b1d850/standards/CORE_PORTABILITY_STANDARD.md) |
| WAI-GDE-002 | [AGENT_INTERVIEWER_PROMPT.md](guides/AGENT_INTERVIEWER_PROMPT.md) | Ready-to-paste system prompt that runs the interview end to end and emits a skills.md. | Draft | 0.1 | [INTERVIEW_PROCESS.md](guides/INTERVIEW_PROCESS.md); [SKILLS_MD_STANDARD.md](standards/SKILLS_MD_STANDARD.md) |
