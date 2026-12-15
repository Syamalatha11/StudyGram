# StudyGram (no database): GitHub Pages

## Publish
1. On github.com create a **public** repo (e.g. `studygram`).
2. **Add file → Upload files**: upload `index.html` and `data.json`.
3. **Add file → Create new file**, type `pdfs/readme.txt` (this makes the `pdfs` folder), commit.
4. **Settings → Pages → Deploy from a branch → main / root → Save.**
5. Your site: `https://<your-username>.github.io/<repo>/` (about a minute).

## Add a PDF
1. Open the `pdfs` folder → **Add file → Upload files** → choose the PDF → commit.
2. Open `data.json` → pencil icon → add an entry → commit.

## Add a YouTube link
Open `data.json`, add an entry with `youtube`, commit.

## data.json example
```json
{
  "items": [
    { "title": "Arrays cheat sheet", "cat": "dsa", "sub": "", "file": "pdfs/arrays.pdf" },
    { "title": "DBMS in one shot", "cat": "core", "sub": "DBMS", "youtube": "https://youtu.be/XXXXXXXXXXX" },
    { "title": "TCS previous questions", "cat": "comp", "sub": "TCS", "file": "pdfs/tcs.pdf" }
  ]
}
```
- `cat` is one of: `dsa`, `apt`, `comp`, `core`, `dev`.
- `sub` is optional (core: OS, DBMS, CN, OOP, System Design; dev: Web, App, Git, Projects, AI/ML).
- Use file names without spaces. Commas go between entries, not after the last one.
- The newest entries should go at the top.

## Notes
- Hearts are saved on each visitor's own device only.
- Open the site through the GitHub link: opening index.html straight from your phone's files won't load data.json.
