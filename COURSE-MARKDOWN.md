# Course Markdown

How the Noble Collective's Institute courses are written as plain Markdown files. A person can follow it, and so can an
AI agent. The same rules are used everywhere: this repo, the Institute's **Export** / **Import**, and the checker in
`tools/check.mjs`.

<!-- gen:version -->
Format **2**
<!-- /gen:version -->
(`course-format.json` at the repo root says which format the files are in.)

The tables and examples below are generated from the Institute's code, so they always match what it reads and writes.

---

## 1. A course is a folder

```
courses/
  Leadership/                        ← grouping folders: any names, any depth
    Elder Training/                  ← a course
      course.md                      ← title, status, description, objectives, rubrics
      01 Unit 1 - Exploring the Nature, Qualifications/
        unit.md                      ← the unit's title and details
        01 Module 1 - To Care for the Church of God - Core.md
        02 Module 2 - A Noble Work - Essential Qualifications.md
      02 Unit 2/
        unit.md
        01 New module.md
    Prayer Basics/                   ← a one-unit course: modules sit beside course.md
      course.md
      01 Why We Pray.md
```

- **Numbers set the order.** Start every unit folder and module file with a number (`01 `, `02 `…). The rest of the
  name is for people; the Institute reads the title from the file's `#` heading.
- **Names are short.** The Institute writes names of at most 60 characters, cut at a word, with `:` written as ` - `.
  The full title is always the `#` heading inside the file. (Windows can't handle very long paths.)
- **A one-unit course** whose unit is just "Unit 1" has no unit folder: its modules sit right beside `course.md`.
- **The hidden code at the end of a heading is the item's id** (`<!-- kkwcsCK4S8SE -->`). The Institute adds it; you
  never type one. Keep it when you edit or move an item: it's what ties the item to its place in the Institute (and to
  learners' answers). A heading with no id is a new item. Rename and move files and folders freely: the ids count, not
  the names.
- **`assets/`** (beside `course.md`) holds the files File items hand out: PDFs, documents, slides, images, audio and
  video. See §4a.

## 2. course.md

<!-- gen:example-course -->
````markdown
<!--
QUICK REFERENCE for course.md (hidden on GitHub · full rules in COURSE-MARKDOWN.md)

A course file looks like this:

  # Course title
  *status: draft · visible to: all*
  A description of the course, shown on its first page.

  ## Course objectives
  - **1** What learners will be able to do

  ## Rubrics
  ### Rubric name
  *key: reflection · assessed by: both · levels: Strong 3, Growing 2, Beginning 1*
  #### Criterion name
  What it measures.
  - **Strong** What strong looks like.

Settings:
  status:      draft, published or archived
  visible to:  all, member churches, or a list of organizations
Objectives: the bold number is the code that "teaches:" and "assesses:" use in module files
Units:      the numbered folders beside this file; modules are the numbered files inside them
Ids:        sync adds a hidden code to the end of each heading; you never type one
-->

# Elder Training <!-- E6W3mLvSYZNV -->
*status: draft · visible to: all*

## Course objectives
````
<!-- /gen:example-course -->

- `# Title`, then the settings line: `status` (draft, published or archived) and, for a library course, `visible to`.
- Then the description (shown on the course's first page), as Markdown.
- `## Course objectives`: one list item each, `- **code** what learners will be able to do`. Module files name them
  by code (`teaches: 1`).
- `## Rubrics`: each rubric is `### Rubric: Name`, its settings line, then each criterion as `#### Criterion name`
  with what it measures and one list item per level (`- **Strong** what strong looks like`). Module files name a
  rubric by its key (`rubric: growth-evaluation`); the key is the name in lower case with dashes unless you set one.

## 3. unit.md

<!-- gen:example-unit -->
````markdown
<!-- unit.md: the unit's title, then optionally its description, and a settings line
     *key passage: Acts 20 · memory verse: "…" · objectives: 1, 2*   (hidden on GitHub, ignored on import) -->

# Unit 1: Exploring the Nature, Qualifications, and Context of Eldership <!-- 2Iu2QuUeEOwS -->
````
<!-- /gen:example-unit -->

`# Title`, then optionally a settings line (`key passage`, `memory verse`, `objectives`) and a description.

## 4. A module file

A module is one lesson plan.

```markdown
# Module title

**Objectives**
- **1.1a** What learners will be able to do (supports 1)

**Instructions:** A note to learners for the whole module.

## Read the Passage
### Bible: Acts 20:17–38
*teaches: 1.1a*

Acts 20:17–38

**Instructions:** A note to learners for this item.

**Questions**
- A follow-up question (required)
- Another one
```

- **The `#` heading is the module's title.** Under it, optionally, `**Objectives**` (the module's own objectives:
  a code, the words, and `(supports 1)` to tie it to a course objective) and `**Instructions:**`.
- **Each item is a heading `## Type: Title`.** The types are in §5. The title is everything after the first colon.
- **A heading shown above an item** is its own line, one level up, with the item right under it: `## Read the Passage`
  then `### Bible: …`.
- **A group** is `## Group: Title`; its items sit under it as `###`. A heading above an item inside a group is `###`
  with the item as `####`.
- **A book section** is one line of intent: `## Book: The Call of Christ › Session 1: The Gospel › The Call`, written
  alone with nothing under it (book › session › heading, as the builder's book picker names them). The Institute
  brings in the book's own pieces under it. The book's words then show as `**From the book (read-only)**`:
  edits there are ignored. The book itself is changed in Noble-Imprint-Resources.
- **Settings** are one italic line right under the heading: `*name: value · name: value*`, only for values that
  aren't the default (§6). Most items have none.
- **The main text** comes next, after a blank line: what it is depends on the type (a Text's words, a Question's
  question, a Bible item's reference…; see §5).
- **Parts** are bold labels at the start of a line, after a blank line (§7): `**Instructions:** …`, `**Questions**`
  with a list, `**Passages**`, `**Steps**`, `**Facilitator notes:** …`.
- **Facilitator notes are public.** Everything in this repo can be read by anyone. Write teaching tips only, never
  names or pastoral details.
- **Ids** (`<!-- … -->` at the end of a heading or a list item) are added by the Institute. Keep them; never type them.
- If an item's text itself holds a heading line or a line that reads like a label, the Institute writes it inside a
  `~~~~markdown` fence so it stays the item's text. Leave that fence as it is.

## 4a. Files (assets)

A File item hands out files. The files sit in the course's `assets/` folder, and the item lists them under
`**Files**`, one link each. The link text is the file's name as people see it:

```markdown
## File: Handout

**Files**
- [Elder handbook.pdf](assets/Elder%20handbook.pdf)
- [Week 1 slides.pptx](../assets/Week%201%20slides.pptx)
```

- **Links are relative to the module file**, as GitHub reads them: `assets/…` beside `course.md`, `../assets/…` from
  a unit folder. Write a space as `%20` (or put the link in `<…>`). The Institute writes them this way.
- **Kinds of file:** pdf, doc, docx, ppt, pptx, txt, md, png, jpg, gif, webp, heic, mp3, m4a, aac, wav, weba, ogg,
  mp4, mov, webm. **Size:** 50 MB at most per file (larger files stay in the Institute; upload them there).
- **Adding or replacing a file** on GitHub: put it in `assets/` and link to it. The Institute stores the new bytes
  when the push syncs. A file uploaded in the builder appears in `assets/` with its link a few minutes later.
- **Removing a file:** take its line out of `**Files**`. A file in `assets/` that no File item links to is a
  warning, and the next sync from the Institute deletes it: the Institute owns `assets/`.
- Subfolders are fine (`assets/week 1/notes.pdf`). Two items can link to the same file.
- **Images in a Text item:** a Markdown image in a Text item's words can show a picture from `assets/` too:
  `![A map of the region](assets/map.png)` (png, jpg, gif or webp; relative to the module file, like the links above).
  The Institute stores it with the item and shows it to learners. Take the image line out and the file goes with the
  next sync. An image from the web (`https://…`) stays a web link.

## 5. Item types

<!-- gen:types -->
| Type | Also read as | What it is | Main text (right under the heading) |
|---|---|---|---|
| `Text` |  | Words to read (Markdown) | the text (Markdown) |
| `Bible` | `Bible passage`, `Scripture` | A Bible passage (BSB) | the Bible reference |
| `Question` | `Q&A`, `Q & A` | A question learners answer | the question / prompt |
| `Reflection` |  | A longer written reflection, submitted for review | the question / prompt |
| `Quote` |  | A quote to reflect on | the quote |
| `Link` | `Video`, `Link or video` | A web link or a YouTube/Vimeo video | the web address |
| `File` | `File to read` | Files to read or download (kept in the course's assets/ folder) | none |
| `Coram Deo` | `Catena` | A Coram Deo (Catena) piece | the Coram Deo slug |
| `Reading plan` |  | A Bible reading plan | none |
| `Self-check` | `Rubric`, `Rubric check` | Learners rate themselves on a rubric | the question / prompt |
| `Activity` | `Learning activity` | A learning activity from the library | the purpose |
| `Discipline` | `Spiritual discipline` | A spiritual discipline from the library | the purpose |
| `Custom activity` |  | An activity you write yourself | the purpose |
| `Upload` | `File upload` | Learners upload a file | the instructions |
| `Link submission` | `Submit a link` | Learners submit a link | the instructions |
| `Checkbox` |  | Learners tick a statement ("I certify that…") | the statement |
| `Group` | `Section` | Items shown together; its items sit under it one level down | — |
| `Book` |  | A book section: Book › Session › Heading (its wording stays locked) | — |
<!-- /gen:types -->

## 6. Settings

Written `name: value` on one italic line under the heading, separated by ` · `. Only write a setting when you want
something other than its default. A value that holds ` · ` is written in double quotes.

<!-- gen:settings -->
| Setting | On | Write | Default |
|---|---|---|---|
| `completion` | every item | optional, attest or verify | depends on the type (see the box) |
| `template` | Activity, Discipline, Custom activity | the library template's key, e.g. memorization | — |
| `practice` | Discipline | reading, fasting, prayer, memorization, community, examination, service, worship, journaling, simplicity, lament, silence | — |
| `practiced` | Discipline | alone, with a partner or in a group | alone |
| `kind` | Custom activity | learning activity or discipline | learning activity |
| `answer` | Question | line, paragraph or essay | paragraph |
| `by` | Quote | who said it | — |
| `display` | Link | link or embed | link |
| `provider` | Link | youtube, vimeo or other (read from the address) | read from the address |
| `catena id` | Coram Deo | the Coram Deo content id | — |
| `plan` | Reading plan | the reading plan's slug | — |
| `accepts` | Upload | document, slides, image, audio, video (a list) | document |
| `where` | Activity, Custom activity | in person, online or either | in person |
| `group size` | Activity, Custom activity | e.g. 2+, 3–4 | 2+ |
| `minutes` | Activity, Custom activity | how long, in minutes | 30 |
| `at gathering` | Activity, Custom activity | yes = at the gathering; no = with someone | no |
| `how often` | Discipline, Custom activity | once, daily or weekly (turns the practice log on) | — (no practice log) |
| `each time` | Discipline, Custom activity | e.g. a few minutes | — (no practice log) |
| `within` | Discipline, Custom activity | e.g. this week | — (no practice log) |
| `times to log` | Discipline, Custom activity | how many log entries complete it | — (no practice log) |
| `ask for a note` | Discipline, Custom activity | yes or no | no |
| `remind on the first day` | Discipline, Custom activity | yes or no | no |
| `show purpose` | Activity, Discipline, Custom activity | yes or no (show the purpose to learners) | yes |
| `show exercise` | Discipline | yes or no (show the book's exercise) | yes |
| `prompt at next gathering` | Discipline | yes or no | no |
| `rubric` | every item | the key of a rubric in course.md | — |
| `teaches` | every item | objective codes, e.g. 1.1a | — |
| `assesses` | every item | objective codes, e.g. 1, 1.1b | — |
<!-- /gen:settings -->

<!-- gen:file-settings -->
**course.md** (under the course title)

| Setting | Write |
|---|---|
| `status` | draft, published or archived |
| `visible to` | all, member churches, or a list of organizations |

**unit.md** (under the unit title)

| Setting | Write |
|---|---|
| `key passage` | e.g. Acts 20 |
| `memory verse` | the verse's words |
| `objectives` | course objective codes, e.g. 1, 2 |

**A rubric** (under `### Rubric: Name` in course.md)

| Setting | Write |
|---|---|
| `key` | what modules call it (default: the name in lower case with dashes) |
| `assessed by` | learner, facilitator or both |
| `learner sees` | after review or right away (the facilitator's marks) |
| `self-assess first` | yes or no |
| `note per rating` | yes or no |
| `status` | draft or published |
| `show points` | yes or no (default: yes when the levels have points) |
| `levels` | highest first, each a label with optional points: Strong 3, Growing 2, Beginning 1 |

**A group or a Book section** (under its heading)

| Setting | Write |
|---|---|
| `show as section` | yes or no |
| `collapsible` | yes or no |
| `title` | a Book section's title, when it isn't the heading's |
<!-- /gen:file-settings -->

## 7. Labels

<!-- gen:labels -->
| Label | On | What goes there |
|---|---|---|
| `**Objectives**` | a module | the module's objectives: - **1.1a** What learners will do (supports 1) |
| `**From the book (read-only)**` | Text, Question, Discipline | the book's own words (a discipline's: its description and exercise), shown for reading; edits here are ignored |
| `**Files**` | File | the files people download: one link each to a file in the course's assets/ folder |
| `**Scenario:**` | Activity, Custom activity | the scenario an activity sets up |
| `**Roles**` | Activity, Custom activity | - Name (optional): their goal |
| `**Steps**` | Activity, Custom activity | - Label (10 min): what happens |
| `**Section:**` | Custom activity | **Section: Name** then its text (custom activities) |
| `**Instructions:**` | every item, and a module | a note to learners |
| `**Passages**` | Discipline | - Acts 20:24 (one passage to memorize per line) |
| `**Days**` | Reading plan | - Day 1: Acts 2, Acts 3 |
| `**Questions**` | Text, Bible, Coram Deo, Link, File, Quote, Activity, Discipline, Custom activity | - A question (required) |
| `**Facilitator notes:**` | Activity, Discipline, Custom activity | PUBLIC: teaching tips for whoever leads it, never names or pastoral details |
<!-- /gen:labels -->

## 8. One example of each type

<!-- gen:examples -->
### Text

````markdown
## Text: Welcome

Welcome to the course. *Markdown* works here.

**Questions**
- What do you hope to learn? (required)
````

### Bible

````markdown
## Bible: The elders at Ephesus
*teaches: 1*

Acts 20:17–38

**Instructions:** Read it twice, slowly.
````

### Question

````markdown
## Question: Your calling
*completion: verify · answer: essay*

What strikes you as most challenging about this work?
````

### Reflection

````markdown
## Reflection: After the interview

Write a summary of what you learned.
````

### Quote

````markdown
## Quote: Our own tools
*by: Charles H. Spurgeon*

We are, in a certain sense, our own tools, and therefore must keep ourselves in order.
````

### Video

````markdown
## Video: A short talk

https://www.youtube.com/watch?v=example
````

### File

````markdown
## File: Handout

**Files**
- [Elder handbook.pdf](assets/Elder%20handbook.pdf)
````

### Coram Deo

````markdown
## Coram Deo: Romans 8

romans-8
````

### Reading plan

````markdown
## Reading plan: Acts in a week
*plan: acts-7*

**Days**
- Day 1: Acts 1, Acts 2
- Day 2: Acts 3, Acts 4
````

### Self-check

````markdown
## Self-check: How am I doing?
*rubric: growth-evaluation*

Rate yourself honestly.
````

### Activity

````markdown
## Activity: Think, pair, share
*template: think-pair-share · minutes: 20*

**Steps**
- Think (5 min): Alone, write down your answer.
- Pair (10 min): Share it with one other person.

**Questions**
- What did your partner see that you missed?

**Facilitator notes:** Keep pairs small.
````

### Discipline

````markdown
## Discipline: Memorize the passage
*template: memorization · how often: daily · each time: a few minutes · within: this week · times to log: 3*

**Passages**
- Acts 20:24
````

### Custom activity

````markdown
## Custom activity: Prayer walk
*where: either · how often: weekly · each time:  · within:  · times to log: 2*

Pray for your neighbours as you walk.

**Section: Before you go**
Pick a route.
````

### Upload

````markdown
## Upload: Your sermon outline
*accepts: document, slides*

Upload your outline.
````

### Link submission

````markdown
## Link submission: Your blog post

Share a link to your post.
````

### Checkbox

````markdown
## Checkbox: I read it all

I certify that I read the whole passage.
````

### Group

````markdown
## Group: Going deeper
*collapsible: no*

### Text: One more thing

A text inside a group.
````
<!-- /gen:examples -->

## 9. A whole module: Elder Training, Module 1

<!-- gen:example-module -->
````markdown
<!--
QUICK REFERENCE (hidden on GitHub · full rules in COURSE-MARKDOWN.md)

An item looks like this:

  ## Continued Reflection              ← optional: a heading shown above the item
  ### Question: Self-reflection        ← the item, "Type: Title" (use ## when there's no heading above it)
  *answer: essay*                      ← optional settings, only when you want something other than the default
  What strikes you as most exciting and challenging about the work of an elder?
  **Instructions:** A note to learners.
  **Questions**
  - A follow-up question (required)

Item types: Text, Bible, Question, Reflection, Quote, Video, Link, File, Coram Deo, Reading plan, Self-check, Activity, Discipline, Custom activity, Upload, Link submission, Checkbox, Group, Book

Settings are written "name: value", separated by " · ". All are optional. The common ones:
  completion: optional, attest or verify   (default: attest; optional for Text, Quote, Video, Link, File, Coram Deo)
  answer:     line, paragraph or essay     (Question only; default paragraph)
  by:         who said it                  (Quote only)
  rubric:     the key of a rubric in course.md
  teaches:    objective codes, e.g. 1.1a
  assesses:   objective codes, e.g. 1, 1.1b

Labels: **Instructions:**   **Questions**   **Passages**   **Steps**   **Facilitator notes:** (public!)
Groups: "## Group: Title", with its items as ### underneath
Ids:    sync adds a hidden code to the end of each heading; you never type one
-->

# Module 1: To Care for the Church of God: Core Responsibilities of Church Leadership <!-- 4gaSMyqces2Q -->

## Read the Passage
### Bible: Acts 20:17–38 <!-- kkwcsCK4S8SE -->

Acts 20:17–38

**Instructions:** Read the following passage and reflect on the nature of God's calling for elders.

**Questions**
- What was the nature of Paul's ministry? What did Paul do in his ministry work and how did he go about it? (required) <!-- IAmmGQiwcS8k -->
- What work did Paul call the Ephesian elders to? How were they supposed to go about their work? (required) <!-- oSo6mmEeQSEY -->

## Consider this Truth
### Quote: Quote from Charles H. Spurgeon <!-- 8Sm4KGEuSUCS -->
*completion: attest · by: Charles H. Spurgeon, Lectures to My Students*

We are, in a certain sense, our own tools, and therefore must keep ourselves in order. If I want to preach the gospel, I can only use my own voice; therefore I must train my vocal powers. I can only think with my own brains, and feel with my own heart, and therefore I must educate my intellectual and emotional faculties. I can only weep and agonise for souls in my own renewed nature, therefore must I watchfully maintain the tenderness which was in Christ Jesus. It will be in vain for me to stock my library, or organise societies, or project schemes, if I neglect the culture of myself; for books, and agencies, and systems, are only remotely the instruments of my holy calling; my own spirit, soul, and body, are my nearest machinery for sacred service; my spiritual faculties, and my inner life, are my battle axe and weapons of war. M’Cheyne, writing to a ministerial friend, who was travelling with a view to perfecting himself in the German tongue, used language identical with our own:—“I know you will apply hard to German, but do not forget the culture of the inner man—I mean of the heart. How diligently the cavalry officer keeps his sabre clean and sharp; every stain he rubs off with the greatest care. Remember you are God’s sword, his instrument—I trust, a chosen vessel unto him to bear his name. In great measure, according to the purity and perfection of the instrument, will be the success. It is not great talents God blesses so much as likeness to Jesus. A holy minister is an awful weapon in the hand of God.”

**Instructions:** Read the quote, reflect on its meaning, and answer the question below.

**Questions**
- How does Spurgeon describe the work of ministry? (required) <!-- C448Mk8gci2S -->

## Continued Reflection
### Question: Self-reflection <!-- EAosiY4Cw8Rq -->

What strikes you as most exciting and challenging about the work of an elder/pastor?

## Pastoral Interview
### Reflection: Interview a Pastor or Elders <!-- W0WmGCOCsEoU -->

Write a summary of the interview and your reflections on what you learned.

**Instructions:** Identify a pastor or elder. Write down 5-10 questions about their duties, challenges, and blessings of this work, then sit down with them and have a conversational interview.

## Scripture Memorization
### Discipline: Memorize the Passage <!-- YwiKiyEeyd06 -->
*template: memorization · how often: daily · each time: a few minutes · within: this week · times to log: 3 · show purpose: no*

**From the book (read-only)**
> Renewing our minds by **hiding God's word** in our hearts and minds.
>
> In the upcoming week, commit to memorizing a passage of Scripture. Take time to work on the passage every day. Read through it. Use the space below to write it out. Pray it back to God. Talk about it with others. Think about how it applies to your life. Afterward, consider how you can more intentionally make God's Word a central point of your life.

**Instructions:** Choose either Acts 20:24 or Acts 20:28 and commit it to memory.

**Passages**
- Acts 20:24 <!-- eqEo6icGMEwk -->
- Acts 20:28 <!-- g2KWowao8Go8 -->

**Questions**
- How does the passage apply to your life? (required) <!-- 46i2aQuSoamm -->
````
<!-- /gen:example-module -->

## 10. The quick-reference boxes

Every file starts with a short hidden comment that lists the types, settings and labels. It's invisible on GitHub and
in Obsidian's reading view. The Institute keeps it current; you don't need to edit it.

<!-- gen:boxes -->
A module file starts with:

````markdown
<!--
QUICK REFERENCE (hidden on GitHub · full rules in COURSE-MARKDOWN.md)

An item looks like this:

  ## Continued Reflection              ← optional: a heading shown above the item
  ### Question: Self-reflection        ← the item, "Type: Title" (use ## when there's no heading above it)
  *answer: essay*                      ← optional settings, only when you want something other than the default
  What strikes you as most exciting and challenging about the work of an elder?
  **Instructions:** A note to learners.
  **Questions**
  - A follow-up question (required)

Item types: Text, Bible, Question, Reflection, Quote, Video, Link, File, Coram Deo, Reading plan, Self-check, Activity, Discipline, Custom activity, Upload, Link submission, Checkbox, Group, Book

Settings are written "name: value", separated by " · ". All are optional. The common ones:
  completion: optional, attest or verify   (default: attest; optional for Text, Quote, Video, Link, File, Coram Deo)
  answer:     line, paragraph or essay     (Question only; default paragraph)
  by:         who said it                  (Quote only)
  rubric:     the key of a rubric in course.md
  teaches:    objective codes, e.g. 1.1a
  assesses:   objective codes, e.g. 1, 1.1b

Labels: **Instructions:**   **Questions**   **Passages**   **Steps**   **Facilitator notes:** (public!)
Groups: "## Group: Title", with its items as ### underneath
Ids:    sync adds a hidden code to the end of each heading; you never type one
-->
````

course.md starts with:

````markdown
<!--
QUICK REFERENCE for course.md (hidden on GitHub · full rules in COURSE-MARKDOWN.md)

A course file looks like this:

  # Course title
  *status: draft · visible to: all*
  A description of the course, shown on its first page.

  ## Course objectives
  - **1** What learners will be able to do

  ## Rubrics
  ### Rubric name
  *key: reflection · assessed by: both · levels: Strong 3, Growing 2, Beginning 1*
  #### Criterion name
  What it measures.
  - **Strong** What strong looks like.

Settings:
  status:      draft, published or archived
  visible to:  all, member churches, or a list of organizations
Objectives: the bold number is the code that "teaches:" and "assesses:" use in module files
Units:      the numbered folders beside this file; modules are the numbered files inside them
Ids:        sync adds a hidden code to the end of each heading; you never type one
-->
````

unit.md starts with:

````markdown
<!-- unit.md: the unit's title, then optionally its description, and a settings line
     *key passage: Acts 20 · memory verse: "…" · objectives: 1, 2*   (hidden on GitHub, ignored on import) -->
````
<!-- /gen:boxes -->

## 11. Checks

The same checks run in the Institute's import preview, in this repo's checker, and on every push:

- **Problems** mean the files can't be a course (no `course.md`, no title, a module file without its `#` title, no
  modules, a library template that doesn't exist). Nothing is imported until they're fixed.
- **Warnings** are likely mistakes, each with a suggestion: "`Reflections` isn't an item type. Did you mean
  Reflection?", an unknown setting, an objective code or rubric key that isn't in `course.md`, text under a heading
  that isn't an item. Warnings never stop an import, and nothing is dropped without one.

Run the checker before you push:

```
node tools/check.mjs "courses/Leadership/Elder Training"
```

It prints each problem and warning as `file:line: …` and exits with an error when there's a problem.

## 12. For AI agents

- Read this file first. Follow the examples in §8 and §9 exactly.
- Never invent ids, objective codes, rubric keys or library template keys: use the ones already in the course, or leave
  ids off (the Institute adds them).
- Don't edit `**From the book (read-only)**` parts or the quick-reference boxes.
- Run `node tools/check.mjs` on the course folder and fix every problem before you push.
