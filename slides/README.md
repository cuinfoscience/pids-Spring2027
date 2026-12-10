# Slides

Outline decks (Quarto reveal.js) for the 28 class meetings of INFO 4871/5871 Public Interest Data Science, Spring 2027. Content follows the syllabus, [`syllabus/syllabus.tex`](../syllabus/syllabus.tex), which is canonical; if they disagree, the syllabus wins. Section 5 of [`docs/course-design.md`](../docs/course-design.md) has each meeting's seminar, cases, lab, and readings, with full citations in [`references.bib`](../references.bib). Labs run on the Colorado Environmental Data Hub ([CUPIDS-Lab/co-water-data](https://github.com/CUPIDS-Lab/co-water-data)), and all cases are environmental.

## Layout

- `week-NN/YYYY-MM-DD-tue.qmd` or `-thu.qmd`: one deck per meeting. No decks for Thu Feb 25 (reading day) or Week 11 (spring break).
- `index.qmd`: the table of all decks, linked from the site navbar.
- `week-NN/_metadata.yml`: reveal.js format, theme, and footer for the decks in that week (identical in every week folder).
- `custom.scss`: CU colors and the `.case-us`, `.case-nonus`, `.case-local` blocks used on case slides.

## Deck structure

Every meeting is a hybrid of about 30 minutes of seminar and about 45 minutes of lab, as in the syllabus's "Course Design." Readings are assigned by the week, and students do them before Tuesday's class. Each lab runs in two parts: part 1 on Tuesday, part 2 on Thursday. In the last week of each module, Tuesday is a 30-minute genre seminar with a guest lecturer (to be confirmed) plus a 45-minute workshop, and the studio before the piece is due is a full 75-minute meeting (Week 5 Thu, Week 12 Thu, Week 15 Thu, Week 16 Thu). Week 8 Tuesday is a 30-minute testimony seminar with a guest plus a 45-minute studio; Week 16 Tuesday is a 30-minute seminar plus a 45-minute final-project planning studio.

Each deck runs: goals · agenda (75 minutes, split into a seminar block and a lab, workshop, or studio block, each with its subtotal) · where we are (module, Hub work, cases, pressure → value, genre, next due date) · seminar content (concepts on Tuesdays; cases on Thursdays and in genre seminars, using `.case-us`, `.case-nonus`, and `.case-local` blocks; a discussion slide with a **Readings:** line naming the week's required readings it uses) · lab steps on the Hub (goal, setup, numbered steps that follow the lab handout or the Hub's documentation, checkpoints, pitfalls, commit), a workshop, or a studio (the piece checklist from the syllabus, peer-review protocol, help queue) · exit ticket · before next time (on the last meeting of a week, the next week's required readings, exactly as the syllabus lists them, and a reminder to post a reading response of about 150 words; on a Tuesday, "finish the week's readings").

Readings are cited author-year. A reading from a week's Additional readings may appear as background, marked "(additional reading)"; discussion prompts build on required readings. The companion book is not assigned, so decks do not cite its chapters.

Speaker notes (`::: {.notes}`) carry `TODO:` items for images, examples, and facts to verify. Search for them with `grep -rn "TODO" slides/`.

## Render

```bash
quarto render slides/                              # everything
quarto render slides/week-01/2027-01-07-thu.qmd    # one deck
```

Output goes to `_site/slides/`. `slides/index.qmd` renders as an ordinary HTML site page, because the reveal.js format is set only inside the `week-NN/` folders.
