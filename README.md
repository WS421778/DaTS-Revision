# UWE Revision Academy

A free, single-page revision app for three UWE Bristol modules:

- **UFCE53 – Cyber Security Forensics**
- **UFCF8R-30-2 – WebApp Development**
- **UFCE57-30-3 – Artificial Intelligence** (the Level 3 module, built from its 2026–27 lecture notes)

**Live site:** https://ws421778.github.io/DaTS-Revision/

## Features

- **Topic units** that follow the lecture slides, plus extra topics from the module briefs that haven't been taught yet. WebApp also uses last year's (2025–26) slides, and sections taken only from them are labelled.
- **Question banks** in the style of the real mock papers, including code reading and code completion: about 1,280 questions (523 Forensics, 498 WebApp and 257 AI) and over 600 flashcards.
- **Mock exams that follow the real papers.** Forensics has 40 + 10 questions, with Section B as one case study whose questions come with exhibits such as hex dumps, `stat` output and logs. WebApp has 20 multiple-choice questions plus 4 written Section B questions, which you mark yourself against a mark scheme.
- **Written answers**: Section B practice questions with tick-box mark schemes, plus shorter explain and code prompts.
- **Time trial**: 10 timed questions. You earn a badge based on how many you get right out of 10 and how fast you answer, and stopping early counts the unanswered questions as wrong. Each module has its own set of eight badges, and a badge track shows your progress towards the top one. When you beat your best badge, a congratulations page shows your old badge turning into each new one in turn.
- **Progress tracking** saved in your browser.

## Using it

Open the live site, or download `index.html` and open it in any modern browser. You don't need to install anything or create an account.

> **Note:** progress is stored in your browser's local storage. It is lost if you use a private or InPrivate window or clear your site data. It also doesn't sync between devices.

## Project structure

```
app-source/
├── styles.css          # App styling
├── body.html           # Page markup
├── app.js              # App logic
├── lessons/<module>/   # Lesson content, one .txt per unit
├── bank/<module>/      # Question banks, one .txt per unit, plus exam.txt for case studies and Section B
├── FORMAT.md           # How to write lessons and questions
└── build.py            # Bundles everything into one HTML file
```

## Building

You need Python 3. From `app-source/`, run:

```bash
py build.py
```

This writes `UWE Revision Academy.html` to the parent folder.

## Updating the live site

1. Rebuild with the command above.
2. Rename `UWE Revision Academy.html` to `index.html`.
3. Upload it to this repository, replacing the old file, and commit.
4. GitHub Pages redeploys automatically within a minute or two.

## Disclaimer

This is an unofficial study aid and is not affiliated with or endorsed by UWE Bristol. Always check what you learn against the official module materials.
