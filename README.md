# resume

Resume workspace.

## Contents

- `skills/resume-builder/`: the [resume-builder](https://github.com/dabydat/resume-builder-skill) Claude skill (MIT, see its `LICENSE`), copied from upstream commit `bf6355f`.
- `cv/`: CV files built with that skill (`.docx` to edit, `.pdf` to send) and the script that generates them.

## Install the skill

```bash
cp -r skills/resume-builder ~/.claude/skills/resume-builder
```

## Rebuild the CV

Needs Node with the `docx` package and LibreOffice:

```bash
cd cv && node build-cv.js Rishi_Battu_CV.docx && soffice --headless --convert-to pdf Rishi_Battu_CV.docx
```
