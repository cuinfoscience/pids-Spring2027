---
title: "Maintaining the course materials"
---

## Source of truth

`syllabus/syllabus.tex` ([PDF](../syllabus/syllabus.pdf)) is canonical. Where any other file disagrees with it, the syllabus wins. [`course-design.md`](course-design.md) expands the syllabus into a working design (dates, modules, cases, readings, assessments, and the textbook reading map), and the other artifacts follow both:

| Artifact | Derives |
|---|---|
| `docs/course-design.md` | Expanded design: week-by-week cases and readings, assessment, reading map, open items |
| `schedule.qmd`, `index.qmd`, `README.md` | Week-by-week table and summary |
| `slides/week-NN/*.qmd` | One outline deck per meeting |
| `handouts/` | Piece sheets, final project, labs, guides |
| Textbook (`Public-Interest-Data-Science-Book`) | Not derived: the book is thematic (20 chapters), and the course assigns its chapters out of order (reading map in `course-design.md`, Section 8) |

When something changes (a date, a case, a weight, a reading), edit `syllabus/syllabus.tex` first (for a reading, add or fix its entry in `references.bib`, which both the syllabus and `course-design.md` cite), then `course-design.md`, then search the repository for the old value and update each artifact.

## Pre-term checklist

- [ ] Re-check the dates against the Registrar's Spring 2027 academic calendar (classes begin Thu Jan 7; reading day Thu Feb 25; spring break Mar 15–19; last class Thu Apr 22; finals Apr 26–30).
- [ ] Re-check SB 26-189 (which repealed and reenacted the Colorado AI Act, SB 24-205; effective January 1, 2027) and any court challenge.
- [ ] Choose the target agencies for the class's CORA requests (filed Fri Jan 29), check each one's CORA page and fees, and update `handouts/module-2/cora-requests.qmd`. (Decided: student teams file in their own names after the instructor approves the text; the instructor decides fees case by case.)
- [ ] Set the rules for optional final-project CORA requests.
- [x] Choose the published finding(s) or local data story for Piece 1. (Done: an eight-story shortlist in the Piece 1 handout; answer key in `docs/research/piece-1-shortlist.md`.)
- [ ] Before Week 3, confirm the wording of shortlist stories 4 to 6 on the outlets' own pages, and check that Hub PR [CUPIDS-Lab/co-water-data#73](https://github.com/CUPIDS-Lab/co-water-data/pull/73) (the Palisade gauge, story 1) has merged.
- [ ] Approve the draft final-project rubric ([#8](https://github.com/cuinfoscience/pids-Spring2027/issues/8)), write the rubrics for Pieces 1 to 4, and decide the pending handout rules.
- [ ] Decide the INFO 5871 major chapter revision: expectations, due date, and grading.
- [x] Decide whether a Hub pull request that is not merged counts. (Decided: a substantive pull request counts when the student responds to review, merged or not; in `handouts/common/hub-contributions.qmd`.)
- [ ] Decide the minimum number and size of Hub contributions.
- [ ] Resolve point (4) of the syllabus's AI policy, which still mentions "the memo accompanying the final project" (the reflection memo was removed).
- [x] Choose the readings for the genre weeks 8, 12, and 15. (Done in the redesign; [#7](https://github.com/cuinfoscience/pids-Spring2027/issues/7) closed. Power (1997) is the Week 12 critical reading.)
- [ ] Choose the selections from Power (1997) and the page ranges for every reading marked "selections."
- [ ] Check that chapter numbers in slides and handouts match the reading map in `course-design.md` (Section 8).
- [ ] Resolve the `TODO` notes in slides and handouts (`grep -rn "TODO" slides handouts`).
- [x] Turn on GitHub Pages for this repository with **Source: GitHub Actions**. (Done December 9, 2026; the repository and the site are public.)

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which builds `syllabus/syllabus.pdf`, renders the Quarto site, and deploys `_site/` to GitHub Pages. Pull requests build but do not deploy. Commit the rebuilt `syllabus/syllabus.pdf` when the syllabus changes so the repository copy stays current.
