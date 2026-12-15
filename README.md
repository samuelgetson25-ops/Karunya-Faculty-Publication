# Karunya Faculty Publications

This repository contains a standalone HTML publication page for Dr. Raju Nandhakumar. The page and its publication records are both in `index.html`; there is no separate data file or build step.

## Add or update a publication

Edit the `faculty.publications` array in `index.html`. Each record needs a unique `id`, which also forms its detail link (for example, `#essentials-of-moot-court`). Add the title, subtitle, authors, publication year, summary, and a verified book link. Optional fields include the poster, publisher, ISBN, and the date added to the repository. Use `linkLabel` to distinguish a book listing from a full-text link.

Only add details and images that are approved for public use. Leave the poster field out if no approved image is available.

## Preview locally

Open `index.html` in a browser. Select a title to see its details, then return to the publication list.

## Publish with GitHub Pages

In the repository's **Settings → Pages**, select **Deploy from a branch**, then select `main` and `/ (root)`. Use the site URL shown by GitHub once it deploys.
