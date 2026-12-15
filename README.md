# Faculty Publications Repository

## Put it online
1. Create a public GitHub repository, for example `faculty-publications`.
2. Upload `index.html`, `README.md` and the `data` folder (Add file > Upload files).
3. Open Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a few minutes the site is at `https://YOUR-USERNAME.github.io/faculty-publications/`.

## Add or update faculty
Edit `data/faculty.json`. Copy one record, give it a unique `id`, and change the details.
A new `department` value creates a new section automatically.
Replace the sample records before sharing the site.

Everything here is public. Add only details that faculty have agreed to publish.

## Test on your computer
Run `python -m http.server` in this folder and open http://localhost:8000
(double-clicking index.html will not load the data).
