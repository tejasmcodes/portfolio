# Tejas M. — personal portfolio

Responsive, light-theme static site. No dependencies, external fonts, build step, tracking, or backend. Content is editable HTML; shared styles are in `assets/style.css`.

## Run locally

Open the folder in VS Code, then run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. On Windows use `py -m http.server 8000`. You can also open `index.html` directly.

## Structure

- `index.html`: homepage, current work, projects, lab, notes, about and contact
- `projects/`: three project case studies
- `lab/`: two experiment pages (one planned)
- `notes/`: two draft engineering notes
- `resume.html`: printable web résumé, not your official PDF
- `assets/`: CSS, favicon and print button script

## Before publishing

- Review wording and benchmark figures, which describe a particular 150 rps test, not universal performance.
- DPE and inference are marked as in development; keep their status current.
- Review the two draft notes before publishing.
- GitHub and LinkedIn profile links and professional email use previously shared details. Add individual project repo URLs and X/Bluesky links if desired; none were guessed.
- Replace the web résumé with your latest official PDF if preferred: add `resume.pdf` and update the links.
- Review contact details and personal information before publishing.

## Use with Codex

Open this folder in VS Code or your Codex workspace. Ask Codex to inspect `AGENTS.md`, run the local server and modify the files. The site is intentionally dependency-free.

## Deploy

Push files to a GitHub repository and enable GitHub Pages from the root of the main branch, or import the repo into Vercel as a static/Other project (no build command, output directory repository root). Relative paths work on project pages too. This ZIP does not deploy or publish the site automatically.
