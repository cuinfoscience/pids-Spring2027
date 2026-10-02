---
title: "Maintaining the course materials"
---

## Source of truth

[`course-design.md`](course-design.md) holds the dates, modules, cases,
readings, assessments, and textbook map. Every other artifact derives from it:

| Artifact | Derives |
|---|---|
| `syllabus/syllabus.tex` | Description, objectives, evaluation, policies, outline, schedule |
| `schedule.qmd`, `index.qmd` | Week-by-week table and summary |
| `slides/week-NN/*.qmd` | One outline deck per meeting |
| `handouts/` | Piece sheets, final project, labs, guides |
| Textbook (`Public-Interest-Data-Science-Book`) | Part structure, chapter order, portfolio exercises |

When something changes (a date, a case, a weight), edit `course-design.md`
first, then search the repository for the old value and update each artifact.

## Pre-term checklist

- [ ] Re-check the dates against the Registrar's Spring 2027 academic calendar
      (classes begin Thu Jan 7; reading day Thu Feb 25; spring break Mar 15–19;
      last class Thu Apr 22; finals Apr 26–30).
- [ ] Set classroom and office hours in `syllabus/syllabus.tex`
      (`\classroom`, `\instructorofficehours`) and `index.qmd`.
- [ ] Re-check SB 26-189 (replacing the Colorado AI Act, SB 24-205) and any
      court challenge.
- [ ] Confirm that Boulder County's Public Records Archive (Open Records
      Center) is public and has enough released requests for Module 2;
      shortlist candidates and update `handouts/module-2/`.
- [ ] Set the rules for optional final-project CORA requests.
- [ ] Choose the local data story for Piece 1.
- [ ] Choose live Boulder County planning or land use matters open for comment
      in February (Piece 2) and Colorado General Assembly bills or hearings in
      March (Piece 3); shortlist federal bodies for Piece 4 reports.
- [ ] Decide the final-project rubric and the pending handout rules.
- [ ] Choose the critical readings marked "a reading on…" (Weeks 8, 12, 15).
- [ ] Resolve the `TODO` notes in slides, handouts, and the textbook
      (`grep -rn "TODO" slides handouts`).
- [ ] Turn on GitHub Pages for this repository with **Source: GitHub Actions**.

## Publishing

Pushing to `main` runs `.github/workflows/publish.yml`, which builds
`syllabus/syllabus.pdf`, renders the Quarto site, and deploys `_site/` to GitHub
Pages. Pull requests build but do not deploy. Commit the rebuilt
`syllabus/syllabus.pdf` when the syllabus changes so the repository copy stays
current.
