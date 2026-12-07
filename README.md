# Are You Smarter Than a 5th Grader?

> A multiple-choice quiz with instant feedback and a report card at the end.

![Are You Smarter Than a 5th Grader? screenshot](screenshot.webp)

**Play it live:** <https://devinleetech.com/games/quiz-app/index.html>  
Part of my [browser games collection](https://devinleetech.com/games.html) · Category: Quick classics · Build level: Beginner

## How to play

- Press **Start quiz**. The questions are shuffled each time.
- Pick an answer. The buttons lock and the background turns green (right) or red (wrong).
- Press **Next** for the following question. At the end you get a report card with your score, a letter grade and a rating.

## Features

- 32 fifth-grade-level questions in a shuffled order
- Instant colour feedback and a running score
- Report card with letter grade and a rating title (for example "Way smarter than a 5th grader!")
- **Play again** shuffles a new round

## What I built and what it shows

- Kept the questions in one easy-to-edit list so adding a question takes a few lines.
- Built three screens (intro, quiz, results) that are shown and hidden from JavaScript.
- Used a ratings table (minimum score to grade and message) so the grading can be changed without editing the logic.

## Tech

Plain HTML, CSS and JavaScript only: no images, libraries or build steps. It is a static site: no server, no build step and no external libraries, so it runs from any static host (I use GitHub and Cloudflare Pages).

## Files

```text
index.html  Page layout for the three screens
styles.css  All styling
script.js   Question list, shuffling, scoring, ratings
```

## Run it on your own computer

Open `index.html` in a browser. Nothing else is needed. (Optional: run `python3 -m http.server 8000` in this folder and open <http://localhost:8000/index.html>.)

## Customising

The `questions` list and the `ratings` table in `script.js`. Each file starts with comments explaining how it is organised.

## Saved data

None. If the browser blocks storage (for example in private mode) the game still works, it just won't remember anything.

## Notes

- The **Back to Games** link in `index.html` points to `../../games.html`, the Games page of my website. If you run this folder on its own, change or remove that link.
- Works with mouse, touch and keyboard where the game allows it, on both phones and desktops.
