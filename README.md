# UML Academy — Software Modeling & UML

A free, static tutorial website built from the lecture sheet **“Software Modeling – UML”** (48 slides; slide material based on Lethbridge & Laganière, 2005). No backend, no login, no build step.

**Live visit:** `https://YOUR-USERNAME.github.io/UML-Academy/` → click **Live Visit → Dashboard**.

## Folder structure

```
UML-Academy/
├── index.html        Landing page (button: Live Visit → dashboard)
├── dashboard.html    The learning app (dashboard + all modules)
├── 404.html          Custom "page not found"
├── css/style.css     Theme (black/blue, light mode), layout, diagram styles
├── js/
│   ├── diagrams.js   UML diagrams (SVG generators)
│   ├── data.js       All lecture content, quizzes, glossary
│   └── app.js        Navigation, search, progress, bookmarks, notes, quiz, theme, clock
├── assets/favicon.svg
└── README.md
```

## Modules (follows the lecture sheet order)

| # | Module | Slides |
|---|--------|--------|
| 01 | Use Case Diagrams | 2–6 |
| 02 | Package Diagrams | 7–8 |
| 03 | Class Diagrams | 9–20 |
| 04 | Sequence Diagrams | 21–27 |
| 05 | Advanced Use Cases (generalization, include, extend) | 29–38 |
| 06 | State Diagrams | 39–44 |
| 07 | Activity Diagrams | 45–48 |

Each module page has separate boxes: objectives, why it matters, key terms, theory sections, UML diagram(s), step-by-step workflow, worked example, real-life examples, alternatives & related concepts, common mistakes, key takeaways, quiz, and personal notes.

## Features

Dashboard with progress · search (topics, sections, glossary; press `/`) · dark/light theme (saved) · live clock with timezone · mark complete · bookmarks · personal notes · quizzes with instant feedback and score · glossary · prev/next navigation · print layout · responsive mobile drawer · custom 404. Progress, bookmarks and notes are stored in the browser (`localStorage`) on that device only.

## Run locally

Open `index.html` in a browser (double-click). No server needed.

## Deploy on GitHub Pages (free)

### Option A — Browser only
1. Sign in to GitHub → **New repository** → name it `UML-Academy` → **Public** → Create.
2. Click **uploading an existing file**. Drag **everything inside** the `UML-Academy` folder (`index.html`, `dashboard.html`, `404.html`, `css`, `js`, `assets`, `README.md`) into the page. `index.html` must be at the repo root, not inside another folder.
3. Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/(root)** → **Save**.
5. Wait about 1 minute. Your site: `https://YOUR-USERNAME.github.io/UML-Academy/`

### Option B — Git commands
```bash
cd UML-Academy
git init
git add .
git commit -m "UML Academy"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/UML-Academy.git
git push -u origin main
```
Then do step 4 above.

### Checklist
- [ ] `index.html` is at the repo root
- [ ] Repository is Public
- [ ] Pages source = main / root
- [ ] Open the URL, click **Live Visit**, open every module
- [ ] All paths are relative, so it works inside a repo sub-folder

## Customise before submitting
- Student name, ID, department, university, instructor: `js/app.js`, search for `About` (the `page()` function).
- Content and quiz questions: `js/data.js`.

## Testing done
All pages and all 7 modules were loaded in an automated browser-like test (jsdom) with no script errors; search, quiz rendering and routing ran. Layout was not checked on real phones or browsers, so please open it once on your device.

## Limitations
- The lecture sheet has 48 slides, so the site covers 7 modules (not 150 pages).
- No UML playground and no real "submit feedback" form yet.
- Some slides (cartoon, use case template slides) are covered in summary.

## References
- Lecture sheet: *Software Modeling – UML* (source: www.cs.uoi.gr/~zarras)
- Lethbridge & Laganière, *Object-Oriented Software Engineering: Practical Software Development using UML and Java*, 2005
- OMG, *Unified Modeling Language (UML) Specification* — https://www.omg.org/spec/UML
