# Amazon KDP Publishing OS

A guided workspace for researching, producing, publishing, and managing Kindle eBooks, paperbacks, and hardcovers.

## Folder Map

```
amazon-kdp-publishing-os/
├── CLAUDE.md
├── CONTEXT.md
├── setup/                 (workspace configuration questionnaire)
├── publisher-vault/       (reusable publisher and editorial defaults)
├── shared/                (research, rights, publishing, and approval guidance)
├── skills/                (skill installation and routing notes)
└── stages/                (13 stages from setup to catalogue management)
```

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run `setup/questionnaire.md` when available, then replace configured placeholders |
| `status` | Scan stage output folders and show completion and artifact names |

## Routing

| Task | Go To |
|------|-------|
| Start a book project or revise its brief | `stages/01-publisher-and-project-setup/CONTEXT.md` |
| Research a niche or market | `stages/02-market-research-and-niche-validation/CONTEXT.md` |
| Develop a concept or specification | `stages/03-book-concept-and-specification/CONTEXT.md` |
| Build an outline | `stages/04-outline-and-book-structure/CONTEXT.md` |
| Draft or revise a manuscript | `stages/05-manuscript-development/CONTEXT.md` |
| Edit, proofread, or verify claims | `stages/06-editing-and-fact-checking/CONTEXT.md` |
| Format an interior | `stages/07-interior-formatting/CONTEXT.md` |
| Design a cover | `stages/08-cover-design/CONTEXT.md` |
| Prepare listing metadata or price | `stages/09-metadata-isbn-and-pricing/CONTEXT.md` |
| Check rights, compliance, or final quality | `stages/10-rights-compliance-and-quality-assurance/CONTEXT.md` |
| Assemble or submit a KDP package | `stages/11-publishing-package-and-kdp-submission/CONTEXT.md` |
| Plan a launch or promotion | `stages/12-launch-and-marketing/CONTEXT.md` |
| Track sales, royalties, or the catalogue | `stages/13-sales-royalties-and-catalogue-management/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Project setup | Stage 01, publisher-vault context, shared approval guidance | Later stages and prior project outputs |
| Research and concept | Relevant stage, approved project artifacts, value framework, research standards | Formatting and release references |
| Manuscript work | Relevant stage, approved specification and outline, publisher-vault voice rules, value framework, source register when present | KDP upload and pricing details |
| Interior or cover | Relevant stage, edited manuscript/specification, selected format references, applicable skill guide | Market research unless needed for a design decision |
| Metadata, compliance, or release | Relevant stage and approved source, asset, rights, and production records | Unrelated manuscript drafts |
| Post-publication | Stage 11 publication record and authorized performance data | Unrelated source material and drafts |

## Stage Handoffs

Stages write reviewed artifacts to their own `output/` folders. The next stage reads the approved artifacts it needs. The author may request revisions, reject an artifact, approve it, or return it to its producing stage.
