# Noble Collective Institute courses

The courses the Noble Collective builds and recommends in the
[Noble Collective Institute](https://institute.noblecollective.org), kept as plain Markdown under version control.

- **One folder per course.** Group courses in any folders you like (`courses/Leadership/…`).
- **One Markdown file per module**, written like a lesson plan. Units are numbered folders.
- **The rules are in [COURSE-MARKDOWN.md](COURSE-MARKDOWN.md)**, written for people and AI agents alike.

## How it stays in step with the Institute

Sync runs both ways, automatically:

- **Push to `main`:** the checker runs, and the Institute imports the courses you changed.
- **Edit in the Institute's course builder:** the Institute commits the changed files a few minutes after you stop
  editing.
- **Big removals made on the web** (a whole module or unit) wait for a click in the builder before they leave this repo.
- **If both sides change the same course**, nothing is overwritten: the web version is saved on a branch and a person
  chooses.

Git history is the backup: any change, from either side, is one revert away.

## Before you push

```
node tools/check.mjs courses/Leadership/Elder\ Training
```

## Public

This repository is public. Everything in a course file can be read by anyone, **facilitator notes included**: write
them as a leader's guide (teaching tips only, never names or pastoral details).

> Status: being set up (2026-11). Sync is not live yet.
