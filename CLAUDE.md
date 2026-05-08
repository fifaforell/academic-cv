# academic-cv — Project notes for Claude Code

## What this is
My academic CV. One LaTeX source file using a custom document class.
Public version lives at https://www.felixcorell.eu.

## Build setup
- Compile with `latexmk` (config in `latexmkrc`).
- Source and build artifacts in project root; PDF gitignored.
- Custom `.cls` file lives in `latex-common`, found via `TEXINPUTS`.

## Conventions
- Single `.tex` file, edited in place.
- Sections roughly: Education, Positions, Research, Teaching, Service, etc.

## How I work
- Short, direct edits.
- For new entries: ask me where they should go in the section ordering, dont assume reverse-chronological without checking.
- For formatting changes: be conservative; the .cls handles most layout, I just fill content.

## Things to avoid
- Never commit compiled PDFs.
- Don't modify the `.cls` file from this project — those edits should happen in `latex-common`.
