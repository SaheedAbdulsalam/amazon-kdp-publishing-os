# Toolchain Setup Guide

Use these tools only when the project selects a command-line formatting route. If the author uses Word, Google Docs, Kindle Create, InDesign, or another compatible workflow, do not install this toolchain unnecessarily.

## Kindle EPUB Conversion

1. Install Pandoc from its official instructions: <https://www.pandoc.org/installing.html>.
2. Install Python from <https://www.python.org/downloads/>.
3. Install a TeX distribution. For Windows, MiKTeX provides a basic installer and setup walkthrough: <https://miktex.org/howto/install-miktex>. For another operating system, use a TeX distribution documented for that system.
4. Open a new terminal and run `pandoc --version`, `xelatex --version`, and `python --version` (or `python3 --version`). If a command is missing, check the installation and PATH, then open a new terminal.
5. Review the current Kindle Book skill documentation and its script before use. Its paperback PDF route is not used for hardcover production. Use EPUB-only when selected for Kindle output.

## Print Interior and Cover Production

1. Install Quarto from <https://quarto.org/docs/getting-started/installation.html>.
2. Install a TeX distribution using current instructions for the operating system, such as MiKTeX on Windows: <https://miktex.org/howto/install-miktex>.
3. Install Ghostscript from its official download and FAQ pages: <https://ghostscript.com/faq/>. Review its licence for the intended use.
4. Install Inkscape from <https://inkscape.org/release/>.
5. Install Python from <https://www.python.org/downloads/> and uv from <https://docs.astral.sh/uv/getting-started/installation/> if the reviewed skill instructions require them.
6. Open a new terminal and verify using `quarto --version`, `gswin64c --version` on Windows or `gs --version` on other systems, `inkscape --version`, `python --version` (or `python3 --version`), and `uv --version` where used.
7. Read the current Book Typesetting getting-started guide, run its diagnostic only after reviewing the script, and resolve every reported prerequisite before producing files.

The Book Typesetting notice says the Adobe SWOP ICC profile is not included. Obtain a needed profile from an authorized source. Do not copy a restricted ICC profile into the workspace.
