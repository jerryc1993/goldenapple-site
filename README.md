# Golden Apple website — responsive layout repair

This package contains the complete static website. All image files are in the same folder as `index.html`; image references in `index.html` have been corrected to match.

## Publish to GitHub
1. Open the existing repository.
2. Upload/replace every file in this folder at the repository root (the same level as the existing `index.html`). Do not upload the enclosing folder as a nested directory.
3. Commit the changes to the branch used by GitHub Pages (usually `main`).
4. Wait for GitHub Pages to finish deploying, then hard-refresh the site with Ctrl+F5.

The hero captions are placed below the hero image using CSS Grid rather than absolute positioning. Tablet/narrow laptop widths stack the hero into one column so the image and text cannot overlap.
