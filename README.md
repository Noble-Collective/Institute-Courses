# Noble Collective Institute courses

The courses the Noble Collective builds and recommends in the
[Noble Collective Institute](https://institute.noblecollective.org), kept as plain Markdown under version control.

- **One folder per course.** Group courses in any folders you like (`courses/Leadership/…`).
- **One Markdown file per module**, written like a lesson plan. Units are numbered folders.
- **The rules are in [COURSE-MARKDOWN.md](COURSE-MARKDOWN.md)**, written for people and AI agents alike.

## Getting started

1. Clone this repo and read [COURSE-MARKDOWN.md](COURSE-MARKDOWN.md). Start from an existing course, such as
   `courses/Leadership/Elder Training`.
2. **Change a course:** edit its files, run the checker (below), and push to `main`. The Institute picks it up within a
   minute or so.
3. **Start a course:** add a new folder with a `course.md` (and module files) and push. The Institute creates it as a
   **draft** and commits the hidden ids back, so **pull before you edit again**.
4. Courses started in the Institute's builder show up here by themselves, in `courses/New/`. Move the folder wherever
   it belongs; the Institute follows.

## How it stays in step with the Institute

Sync runs both ways, automatically:

- **Push to `main`:** the checker runs, and the Institute imports the courses you changed. A course with a problem is
  refused (see the Actions tab); the rest still import.
- **Edit in the Institute's course builder:** the Institute commits the changed files a few minutes after you stop
  editing.
- **Big removals** (a whole module or unit, from either side) wait for a person to confirm before they go through.
- **If both sides change the same course**, nothing is overwritten: the web version is saved on a branch and a person
  chooses.
- **A deleted course** moves to `courses/_archived/`.

Git history is the backup: any change, from either side, is one revert away.

## Before you push

```
node tools/check.mjs "courses/Leadership/Elder Training"
```

A **problem** blocks the import; a **warning** only suggests ("did you mean…?"). `main` requires the `check` to pass.

## Files and images

A File item's files, and images inside a Text item, go in the course's `assets/` folder, linked from the item
(`- [Handout.pdf](assets/Handout.pdf)`, `![A map](assets/map.png)`). The limit is 50 MB a file. A file nothing links to
is removed on the next sync.

## Ids

The hidden `<!-- … -->` at the end of a heading is the item's id, which ties it to learners' answers. **Never type one,
and keep existing ones** when you move or rename things. A heading without one is a new item.

## Public

This repository is public. Everything in a course file can be read by anyone, **facilitator notes included**: write
them as a leader's guide (teaching tips only, never names or pastoral details).

Book wording marked `**From the book (read-only)**` is changed in the books, not here.

## License

The courses in this repository are © 2026 Noble Collective and licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0)](LICENSE). The tools in `tools/` may be
reused under the same terms.
