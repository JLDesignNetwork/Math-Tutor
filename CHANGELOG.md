# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- **Rounding Section:** Added `Rounding` as a dedicated category across **Learning**, **Practice**, **Quizzes**, and **Results**, with 4 level-differentiated visual methods (`Nearest-Neighbor Line`, `Halfway Benchmark (5+)`, `Target Place & Peek Right`, `Round to Estimate`) and problem generators for `Basics`, `Mid`, and `P6`.
- `README.md` with project overview, features, and local usage instructions.
- `CHANGELOG.md` to track notable changes.

## [2026-12-05]

### Fixed
- **Japanese Intersecting Lines (`svgIntersectingLines`):** Fixed inverted vertical dot coordinates by computing exact line-line intersections, added 2-digit × 2-digit support, scaled line span dynamically so all intersections stay strictly inside the line segments, and added dashed place-value dividing lines with stacked `Hundreds` / `Tens` / `Ones` labels.
- **Multiplication Learning Levels (`getLearningDemo`):** Differentiated examples across `Basics`, `Mid`, and `P6` for all 5 multiplication methods (`Area Model / Grid`, `Doubling & Halving`, `Anchor Facts`, `Japanese Intersecting Lines`, and `Equal Groups / Arrays`).

### Changed
- Initialized Git repository on `main`, published to GitHub, and enabled GitHub Pages.

## [2026-12-02]

### Added
- Initial single-file `index.html` Math Studio application (Learning, Practice, Quizzes, Results, Web Speech API read-aloud, and Light/Dark themes).

### Fixed
- **Solved Prompt Formatting (`formatSolvedPrompt`):** Prevented `.replace("?", answer)` from clobbering the trailing `?` on prose questions or omitting answers on imperative prompts.
- **Unambiguous Place-Value Questions (`pickDistinctDigits`):** Ensured `digit_value` problems across `Basics`, `Mid`, and `P6` use distinct digits so the target digit never appears more than once in the same number.
