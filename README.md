# Diego García Rojo · Portfolio

Single-page portfolio. No build tools, no dependencies. One HTML file plus an assets folder.

## Structure

```
portfolio/
├── index.html            ← the entire site (design + content)
├── README.md
└── assets/
    ├── diego.jpg                         ← hero photo
    ├── lean-six-sigma-green-belt.pdf     ← linked from the Green Belt badge
    ├── lean-six-sigma-yellow-belt.pdf    ← linked from the Yellow Belt badge
    └── DiegoA_Garcia_Rojo_CV.pdf         ← linked from the Download CV button
```

## How to publish on GitHub Pages (5 minutes)

1. Go to https://github.com/new and create a repository named exactly:
   `diegogrojo.github.io` (replace with your GitHub username if different).
   Set it to Public. Do not add a README from the template.
2. On the empty repo page, click "uploading an existing file".
3. Drag `index.html`, `README.md` and the whole `assets` folder into the upload area.
4. Commit. Wait 1 to 2 minutes.
5. Your site is live at `https://diegogrojo.github.io`

If you prefer a repo with another name (e.g. `portfolio`), go to
Settings → Pages → Source: Deploy from a branch → main → root.
The site will live at `https://<username>.github.io/portfolio/`.

To use a custom domain later (e.g. diegogarciarojo.com), add the domain in
Settings → Pages → Custom domain, and point a CNAME record at
`diegogrojo.github.io` from your domain registrar.

## How to update the site

Open `index.html` and find the block that starts with:

```js
const DATA = {
```

Everything you see on the page lives inside that object. The layout below it
rebuilds automatically. You never need to touch HTML or CSS.

- New project → copy any object inside `DATA.projects`, edit its fields,
  and place it in the position you want it to appear. Fields:
  `tag` ("client" | "competition" | "research"), `tagLabel`, `title`, `meta`,
  `summary`, `metrics` (the red numbers on the card), `problem`, `approach`
  (bullet list), `results`, `stack`. Optional: `phases` for multi-phase work,
  `current: true` for an "In progress" pill.
- New job or role → copy an object inside `DATA.timeline`. Set `now: true`
  on your current role (and remove it from the previous one).
- New certification → copy an object inside `DATA.certifications`. If it has
  a PDF, drop the file in `assets/` and set `link` to its path.
  Belt colors available: "green", "yellow", "black", "plain".
- Stats, awards, leadership, skills → same pattern, edit the matching array.

After editing, upload the new `index.html` to the repo (GitHub → open the
file → pencil icon → paste → commit). The site updates in about a minute.

## One pending fix

The current CV PDF still contains the placeholder text "GPA: 3.75 / 4.0
(insert actual)". Replace `assets/DiegoA_Garcia_Rojo_CV.pdf` with a corrected
version before sharing the site with recruiters.
