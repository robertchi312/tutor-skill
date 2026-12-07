# Tutor: a Claude Code skill for studying

A [Claude Code](https://claude.com/claude-code) skill that turns Claude into a one-on-one tutor for any study material: slides, lecture notes, a textbook, or practice problems.

It was built and refined over a real exam-prep session, and every rule in it comes from something that actually helped or actually went wrong.

## What it does

- **Teaches in small pieces.** One slide or step at a time, followed by one or two quick questions that make you apply the idea (not ones you can guess).
- **Uses your answers as feedback.** Right answers get a quick confirm. Wrong or shaky ones get re-explained a different way, with a new example or a picture.
- **Leaves the pace to you.** You decide when to move on. The tutor handles splitting the material, judging what matters, and making sure nothing important gets missed.
- **Builds study notes that replace the source,** written in the background while you keep going, and checked by a fresh reader before you see them.
- **Runs practice, interactive quizzes, and flashcards,** and keeps track of your weak spots so they come back later.
- **Drafts exam formula / cheat sheets:** dense layout, clear writing, checked for both correctness and clarity.

The core idea: **clarity, not shortness.** Compressed explanations look efficient, but they leave you to rebuild what was cut. When something has to be shorter, the skill cuts whole pieces and explains what stays properly.

## Install

Copy the `tutor` folder into your Claude Code skills folder:

```bash
git clone https://github.com/robertchi312/tutor-skill.git
mkdir -p ~/.claude/skills
cp -r tutor-skill/tutor ~/.claude/skills/
```

## Use

Type `/tutor`, or just ask something like "help me study these slides" or "quiz me on chapter 4". Point it at your material (a PDF, slides, notes) and tell it what you're preparing for and how much time you have.

## Files

- `tutor/SKILL.md`: the main skill (roles, the teaching loop, response style, activities, planning)
- `tutor/references/checking.md`: how notes get checked before you see them
- `tutor/references/quizzes.md`: what an interactive quiz needs
- `tutor/references/cheat-sheets.md`: how to build an exam formula sheet

## Status

A working draft. The skill tells Claude to suggest changes when something isn't helping, and to wait for your OK before changing anything.
