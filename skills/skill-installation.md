# Selected Skill Installation Notes

The workspace routes optional format production to two public skill repositories. Their repositories are not copied into this scaffold. Install only if the user chooses the associated tool route; inspect the repository version and its documentation before running any script.

## Kindle Book

- Source: <https://github.com/nikmcfly/kindle-book-skill>
- Scope: Markdown to Kindle EPUB and paperback PDF. Use the EPUB-only path when print layout is handled separately. It does not provide hardcover production.
- License shown by the repository: MIT.
- Clone from the workspace root: `git clone --depth 1 https://github.com/nikmcfly/kindle-book-skill.git skills/kindle-book`
- Standalone requirements listed upstream: Pandoc, XeLaTeX, and Python 3. Verify current documentation and the local environment before running.

## Book Typesetting

- Source: <https://github.com/yoelf22/book-typesetting-skill>
- Scope: print interiors, print wraparound covers, and PDF preflight for paperback and hardcover. Use its ebook guidance only if it matches the current ebook route.
- License shown by the repository: MIT. Its NOTICE says the Adobe SWOP ICC profile is not included and must be obtained from an authorized source; do not download or copy a restricted profile into this workspace.
- Clone from the workspace root: `git clone --depth 1 https://github.com/yoelf22/book-typesetting-skill.git skills/book-typesetting`
- Run its diagnostic script only after reviewing it and satisfying the current prerequisites described by upstream documentation. Never assume a press-ready file passed without checking its report and proof.

These community skills are production aids. They do not replace author approval, rights review, current official KDP requirements, or the workspace's stage contracts. Do not run downloaded scripts automatically.
