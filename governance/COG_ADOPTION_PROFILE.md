---
title: WAI COG Adoption Profile
document_id: WAI-GOV-001
version: 0.1
status: Draft
owner: WAI Project
last_updated: 2026-12-30
---

# WAI COG Adoption Profile

## Purpose

This profile is the authoritative WAI record of which Common Operations Guide
(COG) documents this repository adopts by reference. It follows the
adoption-profile convention used by EIB
(`DOCUMENTATION/COG_ADOPTION_PROFILE.md`) and by the PCU scaffold. No
`MANIFEST.md` exists in COG.

WAI references COG. It does not copy COG content into this repository.

## COG Repository and Baseline

COG repository:

```text
https://github.com/bjohnson70/COG
```

COG has no release tags and no GitHub Releases. Until a tag is published, WAI
pins to a reviewed COG `main` commit:

```text
2af3d9773e867c9b5d53811cc6b459cfe1b1d850
```

Pin to a COG release tag when one exists. A later COG change does not take
effect in WAI until this profile is deliberately updated.

## Adoption Model

- COG is authoritative for the reusable standards identified below.
- WAI is authoritative for the `skills.md` schema, the interview process, and
  the templates and example in this repository.
- The person holds their `skills.md` on their own machine. The interview does
  not write it to a repository or to cloud storage. [ORGANIZATION] remains
  authoritative for local role bindings and for private operational data that
  this interview does not produce.
- Adoption does not require an identical physical layout to COG. This
  repository follows COG folder and naming conventions because it is new.

## Adopted COG Authorities

Paths are real paths in the COG repository at the pinned commit.

| COG ID | COG path | WAI use |
| --- | --- | --- |
| COG-STD-001 | `standards/REPOSITORY_STANDARD.md` | Repository discoverability, canonical sources, hygiene, and change discipline. |
| COG-STD-002 | `standards/NAMING_STANDARD.md` | Naming defaults for directories, files, branches, and identifiers. |
| COG-STD-004 | `standards/DOCUMENTATION_STANDARD.md` | Controlled-document identity, metadata, catalog, lifecycle, and references. |
| COG-STD-006 | `standards/CORE_PORTABILITY_STANDARD.md` | Reference-based adoption, evidence states, and public/private boundaries. |
| COG-GOV-001 | `governance/SHARED_VS_PROJECT_SPECIFIC.md` | What belongs in this public framework versus [ORGANIZATION] local context. |
| COG-DEV-002 | `development/GITHUB_WORKFLOW.md` | GitHub change discipline. |
| ADR-0001 | `governance/ADR-0001-cog-operating-model.md` | Shared standards live in COG; project authority stays with the project. |
| ADR-0002 | `governance/ADR-0002-information-lifecycle-architecture.md` | Public standard versus Local Context. WAI interview files stay with the person, on their own machine. |
| ADR-0005 | `governance/ADR-0005-reference-based-framework-adoption.md` | Adopt COG by reference, with no required install or bootstrap. |

## Non-Applicable COG Authorities

| COG ID | COG path | Reason |
| --- | --- | --- |
| COG-STD-003 | `standards/DECISION_RECORD_STANDARD.md` | WAI records no ADRs yet; adopt when the first consequential decision is recorded. |
| COG-STD-005 | `standards/INFORMATION_PRESENTATION_STANDARD.md` | Governs reports and dashboards, not WAI interview or skills-schema documents. A generated `skills.md` still cites COG-STD-005 when that person's role produces reports or dashboards. |
| COG-GDE-001 | `guides/PRESENTATION_DESIGN_GUIDE.md` | Advisory visual-design guidance; not required. |
| COG-ROAD-001 | `roadmap/ROADMAP.md` | COG's own planning document. |
| ADR-0003 | `governance/ADR-0003-shared-information-presentation-architecture.md` | Presentation architecture; not required. |
| ADR-0004 | `governance/ADR-0004-dependency-neutral-framework-architecture.md` | Partially superseded by ADR-0005 for adoption provisions. |

## WAI Authorities That Remain Project-Specific

- The `skills.md` schema and its required sections.
- The phased interview process and the agent interviewer prompt.
- The question bank, task card, and `skills.md` templates.
- Release tagging of this repository (matching `VERSION`, currently 0.1.7).
- Role Context Discovery, folded into the `skills.md` interview and schema.
- The Shared standards (COG) header block in each generated `skills.md`.
  That block cites COG by document ID and link. It does not copy COG text.
  It records which COG standards apply to the person's role and marks the
  others not applicable.

## Related COG Document Not in the COG Catalog

COG includes `standards/PRACTITIONER-DISCOVERY.md` at the pinned commit. The
document's own status is Draft. COG does not catalog it, and this profile
does not invent an identifier for it.

WAI adopts these principles from it:

- Do not judge the person. Discovery evaluates the work, not the person
  performing it.
- Use an [ORGANIZATION]-approved AI environment for the interview. The agent
  does not store the skills file or interview notes in that environment.
- The person downloads completed files and interview records and saves them
  on their own machine. COG does not require practitioner evidence in a
  public repository.

WAI remains authoritative for the `skills.md` schema and the interview
process in this repository.

COG Practitioner Discovery and WAI
[ROLE_CONTEXT_DISCOVERY.md](../guides/ROLE_CONTEXT_DISCOVERY.md) overlap
on capturing actual work, tools, decisions, handoffs, and a durable
Markdown record. They differ in purpose: COG aims at an AS-IS process
record and later improvement; WAI aims at one person's `skills.md` for an
AI Buddy. WAI references the COG document rather than duplicating it, and
does not produce a second practitioner record.

## Local Deviations

None. Record any justified exception here with a short rationale.

## Deferred enhancements

Automatic routing of COG feedback to a monitored inbox is deferred. Until
that exists, the AI Buddy writes a ready-to-send feedback email draft the person
can copy and paste, with Subject `COG Feedback: [standard ID]`, and tells
the person to forward it to their supervisor. The draft has no destination
line.

## Change Control

1. Identify the applicable COG authority and the pinned tag or commit.
2. Keep [ORGANIZATION] authority where COG does not govern the subject.
3. Document a justified exception or non-applicability when needed.
4. Reference COG for shared rules instead of copying them.
5. Update this profile and [DOCUMENT_CATALOG.md](../DOCUMENT_CATALOG.md) when
   the adoption record changes.

## Related Documents

- [DOCUMENT_CATALOG.md](../DOCUMENT_CATALOG.md)
- [SKILLS_MD_STANDARD.md](../standards/SKILLS_MD_STANDARD.md)
- [INTERVIEW_PROCESS.md](../guides/INTERVIEW_PROCESS.md)
