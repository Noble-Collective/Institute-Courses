# CLAUDE.md

This repo holds Noble Collective Institute courses as Markdown. It syncs both ways with the Institute.

- **Read `COURSE-MARKDOWN.md` before writing or changing a course.** Follow it exactly; every module file starts with
  a short quick-reference box.
- **Never type an id.** Sync adds the hidden `<!-- id -->` at the end of headings. Keep existing ones when you move or
  rename things.
- **Run `node tools/check.mjs <course folder>` before you push.** Problems block the import; warnings say
  "did you mean…?".
- **This repo is public.** Facilitator notes are public too: teaching tips only, never names or pastoral details.
- **Files a File item hands out** go in the course's `assets/` folder, linked from the item's `**Files**` list
  (`- [Handout.pdf](assets/Handout.pdf)`, COURSE-MARKDOWN.md §4a). 50 MB a file at most. The Institute owns `assets/`:
  a file no item links to is removed on its next sync.
- **Book wording is read-only** (`**From the book (read-only)**`). Change books in Noble-Imprint-Resources instead.
- **Library-facing text is the authors' own words.** Don't reword course content unless you're asked to.
