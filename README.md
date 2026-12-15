# StudyGram  GitHub Pages

📚 StudyGram – The Instagram of Study Materials!

Inspired by Instagram's simple, scroll-friendly experience, StudyGram gives students a dedicated space to discover and access PDF study materials. Browse, explore, and find useful academic resources — all in one place.

Your feed, but filled with knowledge. 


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
