# Quiz CLI

## Project Overview
Quiz CLI is an interactive command-line quiz game for learning JavaScript and general programming concepts. It runs in the terminal, loads question banks from JSON, and guides the user through category selection, answering multiple-choice questions, and reviewing results.

Key characteristics:
- Node.js CLI app using ES Modules (`type: module`)
- No external runtime dependencies (uses built-in `readline` and `fs/promises`)
- Question bank stored in `data/questions.json`
- ANSI-colored output for a nicer terminal experience

## Setup Instructions

### Prerequisites
- Node.js >= 18 (see `package.json -> engines`)

### Install
```bash
npm install
```

### Run
```bash
npm start
```

(Equivalent: `node index.js`)

## Usage Examples

### Typical flow
1. Start the app: `npm start`
2. Choose a category (e.g., **JavaScript Basics**)
3. Choose how many questions (All / 3 / 5 depending on availability)
4. Answer by entering the option number
5. Review final score and any incorrect answers

### Non-interactive notes
This app is intentionally interactive. It reads from `stdin` and writes to `stdout` using Node’s `readline` interface.

## File Structure

```text
.
├── index.js
├── package.json
├── data/
│   └── questions.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

## Other relevant details extracted from the codebase

### How it works
- **Entry point (`index.js`)**
  - Loads questions from `data/questions.json` via `fs/promises.readFile` and `JSON.parse`.
  - Shows a banner, then loops until the user chooses not to play again.
  - Uses helpers from `src/input.js` to render menus and capture user selections.

- **Quiz engine (`src/quiz.js`)**
  - Implements a `Quiz` class that shuffles questions (Fisher–Yates), tracks score/progress, and prints a results summary.
  - After completion, it lists incorrect answers for review (question, your answer, correct answer).

- **Input utilities (`src/input.js`)**
  - Wraps `readline` in Promise-based helpers:
    - `prompt()` for free-text input
    - `select()` for numbered multiple-choice selection with validation
    - `confirm()` for yes/no prompts
    - `pressEnter()` for pausing between screens

- **Color utilities (`src/colors.js`)**
  - Provides ANSI escape code helpers like `success()`, `error()`, `warning()`, `highlight()`.

### Adding or editing questions
Questions live in `data/questions.json` under `categories`.
Each question uses the shape:
- `question` (string)
- `options` (string[])
- `answer` (number, **0-based index** into `options`)
- `explanation` (string, optional)

### Testing
A test script exists in `package.json`:
```bash
npm test
```
(Uses Node’s built-in test runner: `node --test`. This repository may or may not currently include test files.)

### License
MIT (per `package.json`).
