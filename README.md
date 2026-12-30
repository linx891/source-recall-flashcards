# Source Recall Flashcards v0.2.0

**[💬 Share feedback / 使用反馈](https://github.com/linx891/source-recall-flashcards/issues)** — Tell us whether you tried it, what worked, and what should improve. Issues are public; please omit personal data, study materials and secrets. / 欢迎反馈使用情况、问题和建议；留言公开，请勿提交个人信息、私密课件或密钥。

**[⬇ Download latest ZIP / 一键下载最新版](https://github.com/linx891/source-recall-flashcards/releases/download/v0.2.0/source-recall-flashcards-v0.2.0.zip)**

Study what your course actually teaches. Give Codex your learning outline and selected lecture materials; generate focused recall cards with exact source pages, a learning-objective map, and an explicit list of missing objectives. Answer first, then reveal the original page and request feedback.

**复习紧扣自己的大纲，而不是盲刷卡。** 将学习大纲、课件或指定资料交给 Codex，按目标生成闪卡；查看覆盖与遗漏，先作答再回看原始课件。

## What's new / v0.2 新功能

- **Learning objectives / 大纲对齐:** supplied or explicitly inferred goals, exact outline locators, and objective IDs on each card.
- **Coverage / 覆盖检查:** mapped, uncovered with reason, outside scope, and excluded cards. Mapping is not mastery or an exam prediction.
- **Fewer, better cards / 控制卡量:** optional authoring budget, core/detail priority, and recall, explain, compare, apply, interpret, diagram-related prompts. Prefer authentic practice for longer problems.
- **Traceable evidence / 回溯原文:** every syllabus-aware card requires an evidence annotation for each mapped physical PDF page; the existing source reveal, saved answers, review and revision summary are preserved. The validator checks structural links, not factual or semantic accuracy. Codex must inspect the selected material.
- **Compatibility / 兼容旧版:** original v0.1 decks remain valid; guarded upgrade for the unmodified v0.1.0 starter keeps existing files and study progress intact. Customized apps require a safe merge.

[What actual students said / 公开学生反馈](STUDENT-NEEDS.md) — qualitative evidence, not a representative survey or proof of demand for this skill.

## Quick start / 快速开始

1. Download the latest ZIP and unzip it. / 下载并解压。
2. Open `SKILL.md` in Codex with the complete `source-recall-flashcards` folder. / 在 Codex 中打开技能文件，保留完整目录。
3. Give Codex your selected outline and learning materials. Try: “Make a short, source-grounded Week 2 deck based only on my supplied learning objectives and lecture slides; show gaps rather than guessing.” / 给出学习大纲及资料，例如「按第2周考纲与课件生成精简闪卡，标出未覆盖目标，不编造内容。」

Requires Codex and Node.js 22+. PDF viewing uses the local starter; PPT/PPTX must be faithfully exported to PDF. Card authorship and nonblank answer feedback use the existing Codex workflow, not an offline AI generator. The objective coverage report itself is local and adds no paid API. Setup and guarded upgrade instructions are included.

## Verification / 验证

All 36 automated tests passed from the extracted v0.2 ZIP, including the 26 previous tests, new syllabus mapping and gap validation, rejection of an invalid deck through the register helper, actual loopback HTTP bootstrap and PDF source extraction, and non-destructive guarded upgrade. A separate fresh v0.1.0 starter upgraded successfully, preserved a test progress file, and re-running was idempotent. Tests used original synthetic study fixtures on Linux/Node 24.24.0. A full visual browser session and live Codex authentication/inference were **not** rerun; student outcomes and real-world use remain unverified. No personal slides, saved decks, credentials or progress in the ZIP.

[v0.2.0 release notes / 新版说明](https://github.com/linx891/source-recall-flashcards/releases/tag/v0.2.0) · [Previous v0.1.0 release / 旧版](https://github.com/linx891/source-recall-flashcards/releases/tag/v0.1.0) · [Previous ZIP / 旧版下载](https://github.com/linx891/source-recall-flashcards/releases/download/v0.1.0/source-recall-flashcards.zip)
