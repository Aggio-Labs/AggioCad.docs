# AggioCad Docs

Instructions for any AI model or coding agent working in this repository (Claude
Code, Codex, Cursor, Copilot, Gemini...). There is no `CLAUDE.md`: Claude Code
reads this file too.

This repository is the docs website of AggioCad
(<https://aggio-labs.github.io/AggioCad.docs/>), and it is **generated**:
`Installer/Docs/BuildSite.py` of
[AggioCad.bundle](https://github.com/Aggio-Labs/AggioCad.bundle) writes every
file of it, this one too, and `.github/workflows/docs.yml` pushes it here. Never
edit, add or remove a file here: the next publication overwrites the change.
Make it in AggioCad.bundle instead (the `Docs` and `DevDocs` folders of the host
and of each module, or `BuildSite.py`), following its `AGENTS.md`, its
conventions (`Conventions/README.md`) and those of Aggio Labs
(<https://github.com/Aggio-Labs/.github/tree/main/conventions>).
