# Arjun Krishnan — public portfolio

A lightweight static portfolio for GitHub Pages, using HTML and one shared CSS stylesheet. No JavaScript framework, dependency installation or special build process is required.

## Structure

- `index.html` — Home page, biography and contact links.
- `projects.html` — Project directory, grouped by Mechanical design and AI and robotics.
- `projects/*.html` — Individual project case studies.
- `css/styles.css` — Shared colors, typography, spacing and responsive layouts.
- `images/` — Add approved profile and project media here.
- `.nojekyll` — Serve these files directly as static content.

## Preview locally

Run `python -m http.server 8000` from the repository root and open `http://localhost:8000`. The site also works by opening `index.html` directly. Commit and push updates to the configured GitHub Pages publishing branch to deploy.

## Updating content

1. **Home:** Edit the bio, credentials and contact links in `index.html`. Replace the profile-photo placeholder with the approved LinkedIn profile image, for example:
   `<div class="profile-photo"><img src="images/profile.jpg" alt="Arjun Krishnan"></div>`.
2. **Project cards:** Update titles, tool lists, brief introductions and the repository links in `projects.html`; update the corresponding page in `projects/` too.
3. **Thumbnails:** Save approved images in `images/projects/` with descriptive filenames. Replace the `thumb-placeholder` inside the card's `thumb` div with `<img src="images/projects/atop.jpg" alt="ATOP platform CAD assembly" loading="lazy">`. For detail pages use `../images/projects/...`.
4. **Project detail pages:** Replace provisional text with confirmed design decisions, metrics, results and conclusions. Replace media placeholders with images, videos or other relevant figures and meaningful captions. A video may use `<video controls preload="metadata" src="../images/projects/demo.mp4"></video>`.
5. **GitHub links:** Each project has a direct repository link where a public match is known; remaining projects point to the GitHub profile with a pending label. Update only after confirming repository ownership and public visibility. Do not expose private repository URLs or confidential assets in this public repository.

The current placeholders and provisional descriptions are deliberate. Review all claims and obtain permission for lab, group-project, or third-party media before adding them to the public site. Keep the comprehensive private portfolio in a separate private location.
