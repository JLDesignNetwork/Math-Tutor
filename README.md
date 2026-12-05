# Math Studio — Visual Learning & Practice

An interactive, single-file visual math learning and practice web application.

**Live Demo:** https://jldesignnetwork.github.io/Math-Tutor/

## Features

- **14 Curriculum Categories across 3 strands:** Number & Algebra (Places, Rounding, Addition, Subtraction, Multiplication, Division, Decimals & Fractions, Factors & Multiples, Percentage & Ratio, Algebra); Measurement & Geometry (Time & Money, Area, Perimeter & Volume, Angles & Shapes); and Statistics (Graphs & Average)
- **6 Singapore MOE Primary Levels (`P1`–`P6`):** Grade-aligned progression from P1 whole-number foundations through P5 fraction multiplication/division and P6 PSLE synthesis
- **Learning Mode:** Step-by-step visual demonstrations using SVG diagrams, including number lines, bar models, fraction strips, clocks, shape and angle diagrams, and charts
- **Practice Mode:** Procedurally generated problems paired with a side-by-side worked Similar Example, hints, and flexible answer checking (integers, decimals, fractions, and currency)
- **Quizzes & Results:** Configurable quizzes (by topic, mixed, count, and level) with save/resume support, category accuracy breakdowns, timeframe filters, and inline "Retry Similar" review
- **Read-Aloud:** Built-in Web Speech API narration for prompts, examples, and hints
- **Themes & Persistence:** Light and dark studio themes plus quiz history saved locally in `localStorage` (`math_studio_v1`)

## Tech Stack

- Zero-dependency single-file HTML, CSS, and vanilla JavaScript (`index.html`)

## Running Locally

Open `index.html` directly in any modern browser, or serve the folder with any static HTTP server:

```sh
python3 -m http.server 8000
```

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for a history of notable changes.
