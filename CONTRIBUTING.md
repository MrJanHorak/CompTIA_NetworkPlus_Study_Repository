# Contributing to the CompTIA Network+ Study Repository

Thank you for taking the time to contribute. This repository is a community effort, and every improvement — from a typo fix to a full domain rewrite — helps fellow students succeed on the N10-009 exam.

---

## Ways to Contribute

- **Fix errors** — Incorrect facts, outdated specifications, or broken links
- **Add content** — Expand existing notes with additional objective coverage
- **Create flashcard decks** — Export Anki or Quizlet decks and share them in `Resources/Flashcards/`
- **Write lab guides** — Step-by-step exercises that reinforce specific exam objectives
- **Improve clarity** — Simplify explanations, add examples, or improve formatting
- **Share success stories** — Submit an "I Passed" report in `Resources/I_Passed/` describing what resources and strategies helped you

---

## Guidelines

### Accuracy

All technical content must align with the current **CompTIA Network+ N10-009** objectives. When referencing differences from the N10-008 version, label them clearly:

```
> **N10-008 Note:** In the N10-008 version, this objective covered X. The N10-009 version now emphasizes Y.
```

### Formatting

- Use Markdown for all documentation files.
- Tables should use standard Markdown pipe syntax.
- Code blocks should specify the language for syntax highlighting (e.g., ` ```bash `).
- Keep headings consistent with the existing hierarchy in each file (H1 for title, H2 for sections, H3 for sub-topics).
- End every domain content file with an **Active Recall Questions** section.
- End every domain content file with a navigation line: `Previous: [...] | Next: [...]`

### Citing Sources

If you add content derived from a specific resource (book, video, official objective document), add a brief inline note:

```
> Source: CompTIA Network+ Exam Objectives N10-009, Domain 1.0
```

### Scope

- Do not add content that is not testable on the N10-009 exam.
- Do not include exam dumps, leaked questions, or content from paid exam banks.
- Do not add affiliate links.
- Do not add content that is specific only to vendor-proprietary implementations (e.g., Cisco IOS syntax that is not reflected in the general exam objectives).

---

## How to Submit Changes

1. Fork the repository.
2. Create a descriptive branch: `fix/subnetting-table` or `add/lab-06-acl-configuration`.
3. Make your changes.
4. Open a Pull Request with a clear title and description of what was changed and why.
5. A maintainer will review and merge or request adjustments.

---

## Reporting Issues

If you find an error but cannot fix it yourself, open an Issue describing:

- The file and section where the error appears
- What is incorrect
- What the correct information should be (with a source if possible)

---

Thank you for helping other students pass their Network+ exam.
