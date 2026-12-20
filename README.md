# Source Recall Flashcards

A reusable Codex skill for making evidence-based study cards from lecture slides and other selected study material. Recall the answer, then reveal the original source pages and request feedback on what you wrote.

## Download

[Download the skill package](./source-recall-flashcards.zip). Unzip it and keep the entire `source-recall-flashcards` folder intact. Open `SKILL.md` inside the folder in Codex; the included setup guide covers the local app and requirements.

- Keep cards tied to the original PDF pages. If your slides are a PPT/PPTX, export the selected material to PDF first for the included viewer.
- Start with a personal deck per lecture. Hints and a reveal without an answer do not request AI feedback.
- A nonblank answer can request feedback through a configured Codex connection. This is not a promise of offline AI feedback.
- Node.js 22 or later. The starter runs locally; the archive contains no personal slides, saved decks, progress or credentials.

## Verification

The published copy fixes setup on an empty destination while keeping the existing nonempty-folder guard. All 26 bundled automated tests passed on Node.js 24. Live Codex authentication and feedback were not tested in this release check.
