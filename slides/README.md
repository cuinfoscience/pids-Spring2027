# Slides

Outline decks (Quarto reveal.js) for the 28 class meetings of INFO 4871/5871
Public Interest Data Science, Spring 2027. Content follows
[`docs/course-design.md`](../docs/course-design.md); if they disagree, the
design document wins.

## Layout

- `week-NN/YYYY-MM-DD-tue.qmd` or `-thu.qmd`: one deck per meeting. No decks
  for Thu Feb 25 (reading day) or Week 11 (spring break).
- `index.qmd`: the table of all decks, linked from the site navbar.
- `week-NN/_metadata.yml`: reveal.js format, theme, and footer for the decks in that week (identical in every week folder).
- `custom.scss`: CU colors and the `.case-us`, `.case-nonus`, `.case-local`
  blocks used on case slides.

## Deck structure

Goals · agenda (75 minutes) · where we are · content (Tuesdays: concepts,
US / non-US / local cases, a discussion slide pairing the framing and critical
readings) or lab steps (Thursdays: goal, setup, numbered steps mapped to a book
chapter, checkpoints, commit, pitfalls) or studio (checklist, rubric,
peer-review protocol, help queue) · exit ticket · before next time.

Speaker notes (`::: {.notes}`) carry `TODO:` items for images, examples, and
facts to verify. Search for them with `grep -rn "TODO" slides/`.

## Render

```bash
quarto render slides/                              # everything
quarto render slides/week-01/2027-01-07-thu.qmd    # one deck
```

Output goes to `_site/slides/`. `slides/index.qmd` renders as an ordinary HTML
site page, because the reveal.js format is set only inside the `week-NN/`
folders.
