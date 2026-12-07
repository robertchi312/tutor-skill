# Tutor: a Claude Code skill for studying

A [Claude Code](https://claude.com/claude-code) skill that turns Claude into a one-on-one tutor for any study material: slides, lecture notes, a textbook, or practice problems.

It was built and refined over real exam-prep sessions, and every rule in it comes from something that actually helped or actually went wrong.

## What it does

- **Goes through your material one page at a time,** in the source's own order. Each turn explains one page, short and plain, with intuition first and the math after.
- **Asks one or two quick questions per page** that make you use the idea. Your answers get checked in a line or two, and then it moves to the next page. Say "next" to skip the questions.
- **Builds notes as it goes:** one file per lecture, written page by page, with a "Watch out" line for each mistake you made.
- **Starts with a map.** The first message splits the lecture into a few groups with page ranges, says which matter most for your exam (based on any practice exam or assignments in the folder), and begins page 1.
- **Makes each page easy to look at.** Where the app can draw, each page gets one card: typeset formulas, side-by-side columns for comparisons, and a small picture per idea.
- **Remembers where you stopped.** A `PROGRESS.md` file in your notes folder records where to resume and what you got wrong, so the next session opens with a couple of questions on your weak spots.
- **Adjusts without a fuss.** Say "too long" or "more examples" and it changes that one thing and keeps teaching. Say "stop" and it stops and listens.

Practice problems, an end-of-lecture quiz, flashcards and an exam formula sheet are available when you ask for them.

## Install

Copy the `tutor` folder into your Claude Code skills folder:

```bash
git clone https://github.com/robertchi312/tutor-skill.git
mkdir -p ~/.claude/skills
cp -r tutor-skill/tutor ~/.claude/skills/
```

## Use

Type `/tutor`, or just ask something like "help me study this lecture". Point it at your material (a PDF, slides, notes) and say what you're preparing for.

It works best when the folder also holds your practice exam, assignments and formula sheet, because it uses those to decide what matters.

## Files

- `tutor/SKILL.md`: the main skill (the loop, starting a session, what a turn looks like, the rules, notes)
- `tutor/references/page-card.md`: how a page should look when the app can draw, with a template
- `tutor/references/checking.md`: how notes get checked before you rely on them
- `tutor/references/quizzes.md`: what an interactive quiz needs
- `tutor/references/cheat-sheets.md`: how to build an exam formula sheet

## Status

Version 2: a short rewrite. The first version was a long list of principles, and in real use it produced heavy, over-built sessions. This version states the loop literally, shows one example exchange to imitate, and keeps only the rules that fixed something that went wrong. It was tested against scripted student conversations before release.
