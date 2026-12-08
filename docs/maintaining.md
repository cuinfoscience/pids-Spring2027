---
title: "Maintaining the course materials"
---

## Source of truth

`syllabus/syllabus.tex` ([PDF](../syllabus/syllabus.pdf)) is canonical. Where any
other file disagrees with it, the syllabus wins.
[`course-design.md`](course-design.md) expands the syllabus into a working
design (dates, modules, cases, readings, assessments, and the textbook reading
map), and the other artifacts follow both:

| Artifact | Derives |
|---|---|
| `docs/course-design.md` | Expanded design: week-by-week cases and readings, assessment, reading map, open items |
| `schedule.qmd`, `index.qmd`, `README.md` | Week-by-week table and summary |
| `slides/week-NN/*.qmd` | One outline deck per meeting |
| `handouts/` | Piece sheets, final project, labs, guides |
| Textbook (`Public-Interest-Data-Science-Book`) | Not derived: the book is thematic (20 chapters), and the course assigns its chapters out of order (reading map in `course-design.md`, Section 8) |

When something changes (a date, a case, a weight, a reading), edit
`syllabus/syllabus.tex` first, then `course-design.md`, then search the
repository for the old value and update each artifact.

## Pre-term checklist

- [ ] Re-check the dates against the Registrar's Spring 2027 academic calendar
      (classes begin Thu Jan 7; reading day Thu Feb 25; spring break Mar 15–19;
      last class Thu Apr 22; finals Apr 26–30).
- [ ] Re-check SB 26-189 (which repealed and reenacted the Colorado AI Act,
      SB 24-205; effective January 1, 2027) and any court challenge.
- [ ] Confirm that Boulder County's Public Records Archive (Open Records
      Center) is public and has enough released requests for Module 2;
      shortlist candidates and update `handouts/module-2/`.
- [ ] Set the rules for optional final-project CORA requests.
- [ ] Choose the published finding(s) or local data story for Piece 1.
- [ ] Decide the final-project rubric and the pending handout rules.
- [ ] Decide the INFO 5871 major chapter revision: expectations, due date, and
      grading.
- [ ] Decide what the required textbook contributions consist of.
- [ ] Resolve point (4) of the syllabus's AI policy, which still mentions "the
      memo accompanying the final project" (the reflection memo was removed).
- [ ] Choose the critical reading marked "a reading on…" in Week 8, and the
      framing and critical readings for the audit (Week 12) and proposal
      (Week 15) genres.
- [ ] Update the slides and handouts to the 30-minute seminar and 45-minute
      lab format and to the audit and proposal genres: the Piece 3 and Piece 4
      handouts, the Week 12 and Week 15 decks, and every deck's agenda.
- [ ] Check that chapter numbers in slides and handouts match the reading map
      in `course-design.md` (Section 8).
- [ ] Resolve the `TODO` notes in slides and handouts
      (`grep -rn "TODO" slides handouts`).
- [ ] Turn on GitHub Pages for this repository with **Source: GitHub Actions**.

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which builds
`syllabus/syllabus.pdf`, renders the Quarto site, and deploys `_site/` to GitHub
Pages. Pull requests build but do not deploy. Commit the rebuilt
`syllabus/syllabus.pdf` when the syllabus changes so the repository copy stays
current.
