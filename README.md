# Portfolio site (GitHub Pages)

A single static page with screenshots. No build step, no framework, no dependencies.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: content and styles in one file |
| `shots/sahod-attendance.jpg` | Screenshot of Sahod Payroll |
| `shots/stockroom-inventory.png` | Screenshot of Stockroom |
| `resume.pdf` | The one-page resume, linked from the header |
| `shots/sahod-signin.jpg`, `shots/stockroom-sales.png` | Extra screenshots, not used yet |

## Deploy it (about 3 minutes, no git required)

1. Go to **github.com** and sign in as `francizjamez`.
2. Click **+** (top right) → **New repository**.
3. Name it exactly: `francizjamez.github.io`
   (The repository name must match your username. This gives you the clean URL.)
4. Set visibility to **Public**. Do not add a README or .gitignore.
5. Click **Create repository**.
6. On the empty repo page, click **uploading an existing file**.
7. Drag **index.html, the shots folder, and resume.pdf** into the window (keep the
   `shots/` folder name; the page references `shots/...`). Then click **Commit changes**.
8. Go to **Settings** → **Pages** (left sidebar).
9. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Click **Save**
10. Wait 1 to 2 minutes, then open **https://francizjamez.github.io**

If you upload `index.html` without the `shots/` folder, the page still works but the
screenshots will be broken.

## What is on the page

- Sahod Payroll, with a live link to https://sahod-3e526.web.app
- Stockroom, with a live link to https://stockroom-inv-7c4a.web.app
- Project documentation platform (Nanoninth), as a written case study with no link
- Realtime Card Game (Godot), marked as an early prototype, no link because the repo is private
- Stack and About sections

## Editing content

Everything is in `index.html`. Each project is an `<article class="project">` block:

- `<img class="shot">` is the screenshot; the `<a>` around it points to the live site
- `<h3>` is the project name
- `<p class="meta">` is the one-line summary: what it is, then the stack in bold
- The paragraphs are the description. First paragraph says what it does, second says
  what was interesting or hard about it.
- `<p class="note">` is the grey italic line
- `<a class="live">` is the green "Live site" button

To preview locally, open the file in a browser, or run
`python3 -m http.server` in this folder and visit `http://localhost:8000`.

## Before you publish

These are the places to make a call:

1. **The game is marked private.** If you make the repo public later, add a link.
2. **The Nanoninth case study has no link.** Correct: it is client work. If you can
   show anything public from that period, add it.
3. **Resume is included.** It has your phone number and email already visible in the
   header, so the PDF adds no new contact exposure. Delete resume.pdf and the
   "Résumé" link if you would rather not publish it.

## Optional later

- **Custom domain:** Settings → Pages → Custom domain. Buy a domain (about $12/year
  at Cloudflare or Porkbun), add a CNAME record. Nothing in this file needs to change.
- **More screenshots:** `shots/sahod-signin.jpg` and `shots/stockroom-sales.png`
  are already in the folder if you want a second image per project.
