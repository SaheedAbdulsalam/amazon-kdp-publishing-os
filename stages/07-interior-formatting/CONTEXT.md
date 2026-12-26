# Stage 07: Interior Formatting

Create and validate the interior for each selected format.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../06-editing-and-fact-checking/output/edited-manuscript.md` | Full file | Approved content |
| Project settings | `../01-publisher-and-project-setup/output/project-brief.md` and `../03-book-concept-and-specification/output/book-specification.md` | Format and design choices | Select output branches |
| References | `../../shared/publishing-production-guide.md` and `../../skills/skill-installation.md` | Full files | Current-source rules and optional production tools |
| Reference | `references/toolchain-setup.md` | Full file | Optional tool prerequisites and verification |

## Process

1. Confirm selected formats, trim, illustration, and layout requirements.
2. Select a reviewed tool route from `references/toolchain-setup.md`; use the Kindle skill for EPUB only and the print skill for selected print formats when available. If a skill is unavailable or unsuitable, use another supported tool.
3. Produce the Kindle and selected print interiors.
4. Validate each file against current authoritative requirements and inspect appropriate previews.
5. Record final page count, resolve failures, and obtain author approval.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|----------------|---------------|
| After Step 3 | Representative pages, navigation, and format issues | Approve design direction or request changes |
| After Step 5 | Final files and QA report | Approve or return for correction |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Content integrity | Formatted content matches the approved manuscript |
| Format branches | Only selected formats are produced and each has its own validation |
| Readability | Navigation, typography, images, and tables are reviewed at reader scale |
| QA record | File checks, page count, and unresolved issues are documented |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Interior Formatting | `output/` format-specific interiors and `interior-qa-report.md` | EPUB/KPF and selected print PDFs |
