# Quiz CLI

## Project Overview
Quiz CLI is an interactive command-line quiz game for learning JavaScript and general programming concepts. It runs in the terminal, loads question banks from JSON, and guides the user through category selection, answering multiple-choice questions, and reviewing results.

Key characteristics:
- Node.js CLI app using ES Modules (`type: module`)
- No external runtime dependencies (uses built-in `readline` and `fs/promises`)
- Question bank stored in `data/questions.json`
- ANSI-colored output for a nicer terminal experience
