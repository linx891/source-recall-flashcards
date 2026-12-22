# Source Recall Flashcards

**[⬇ Download ZIP / 一键下载 v0.1.0](https://github.com/linx891/source-recall-flashcards/releases/download/v0.1.0/source-recall-flashcards.zip)**

A reusable Codex skill for making evidence-based study cards from lecture slides and other selected study material. Recall the answer, then reveal the original source pages and request feedback on what you wrote.

## Quick start / 快速开始

1. Click the download link above and unzip the file. / 点击上方链接下载并解压。
2. Open `SKILL.md` inside the complete `source-recall-flashcards` folder in Codex. / 在 Codex 中打开解压后的 `SKILL.md`，保留完整文件夹。
3. Export one PPT/PPTX lecture to PDF, make a card, recall the answer, then reveal its source page. / 将一讲 PPT 导出为 PDF，制作一张卡片，作答后回看原页。

Requires Codex and Node.js 22+. The included setup guide covers the local app and requirements. / 需要 Codex 和 Node.js 22+，详细安装说明已包含。

[Release notes / 版本说明](https://github.com/linx891/source-recall-flashcards/releases/tag/v0.1.0)

- Start with a personal deck per lecture. Hints and a reveal without an answer do not request AI feedback.
- A nonblank answer can request feedback through a configured Codex connection. This is not a promise of offline AI feedback.
- The starter runs locally; the archive contains no personal slides, saved decks, progress or credentials.

## Verification

The published copy fixes setup on an empty destination while keeping the existing nonempty-folder guard. All 26 bundled automated tests passed on Node.js 24. Live Codex authentication and feedback were not tested in this release check.
