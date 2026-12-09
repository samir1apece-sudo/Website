# Samiran Roy – Academic Website

Personal academic website of Samiran Roy, Assistant Professor of Physics, University of Barishal.
Plain HTML, CSS and JavaScript. No build step and no dependencies, so it runs on GitHub Pages as is.

## Project structure

```
.
├── index.html                  Page content (About, Research, Career, Teaching, Contact)
├── assets/
│   ├── css/style.css           Colours, fonts, layout (change colours in the :root block)
│   ├── js/main.js              Theme toggle, transistor diagram, publication filter
│   ├── js/publications.js      The publication list (edit this to add papers)
│   └── photo.jpg               Optional portrait (add this file yourself, square works best)
├── .nojekyll                   Tells GitHub Pages to serve files as they are
├── LICENSE
└── README.md
```

## Publish on GitHub Pages

1. Create a new repository on GitHub.
   - For a main address like `https://USERNAME.github.io`, name it exactly `USERNAME.github.io`.
   - Any other name works too; the site will then be at `https://USERNAME.github.io/REPO-NAME/`.
2. Upload this project, or push it from your computer:
   ```bash
   cd samiran-roy-website
   git init
   git add .
   git commit -m "Add academic website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO-NAME.git
   git push -u origin main
   ```
3. On GitHub open **Settings → Pages**. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at the address shown on that page.

To use your own domain, add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.

## Common edits

- **Add a publication:** open `assets/js/publications.js`, copy one line and edit it.
  Use `"j"` for a journal article and `"c"` for a conference paper. Leave the DOI as `""` if there is none.
- **Change text:** edit `index.html`. Each section is marked with an `id` (`about`, `research`, `publications`, `career`, `teaching`, `contact`).
- **Add a photo:** save a square image as `assets/photo.jpg`. It appears above your name; if the file is missing, nothing is shown.
- **Change colours or fonts:** edit the variables at the top of `assets/css/style.css`.
- **Add profile links** (Google Scholar, ORCID, ResearchGate): add buttons next to the two in the opening section of `index.html`, for example
  `<a class="btn" href="https://scholar.google.com/citations?user=YOUR_ID">Google Scholar</a>`.
- **Add a downloadable CV:** save a PDF as `assets/cv.pdf` and add `<a class="btn" href="assets/cv.pdf">Download CV</a>`.
  Check the PDF first: a public repository is visible to everyone, so leave out anything private such as a phone number.

## Preview on your computer

Open `index.html` in a browser. For a local server, run `python3 -m http.server` in this folder
and visit `http://localhost:8000`.

## Licence

Code is released under the MIT licence (see `LICENSE`). The text, publication list and portrait are
© Samiran Roy and are not covered by that licence.
