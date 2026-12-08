# INFO 4871/5871: Public Interest Data Science (Spring 2027)

Course materials for **INFO 4871 / INFO 5871: Public Interest Data Science**, University of Colorado Boulder, Spring 2027.

- **Meets:** Tuesdays and Thursdays, 12:30–1:45 pm (January 7 – April 22, 2027), in [CLRE 104](https://www.colorado.edu/map?id=336#!m/193824)
- **Instructor:** Brian Keegan, Ph.D. · <brian.keegan@colorado.edu>
- **Office hours:** Tuesdays and Thursdays, 11:00 am–12:00 pm MT, in [INFO 203](https://www.colorado.edu/map/?id=336#!m/193981) (the instructor's office)
- **Textbook:** the open-source [Public Interest Data Science book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book), which we read and revise together
- **Website:** <https://cuinfoscience.github.io/pids-Spring2027/> (published from `main` by GitHub Actions)

## Design at a glance

Four three-week modules. Each borrows one public interest lineage and ends in one portfolio piece: a technical artifact plus a public text in the lineage's genre. The final project deepens one piece and recasts it in a new genre. Every meeting pairs about 30 minutes of seminar (Tuesday: the framing reading; Thursday: the critical reading and the week's cases) with about 45 minutes of lab, and each lab runs in two parts (start Tuesday, finish Thursday).

| Module | Weeks | Lineage | Pressure → value | Genre |
|---|---|---|---|---|
| Opening | 1–2 | All five | All six, introduced | |
| M1 | 3–5 | Journalism | Enclosure → openness | Op-ed |
| M2 | 6–8 | Law | Exemption → oversight | Testimony |
| M3 | 9–10, 12 | Assurance (accounting + engineering) | Audit-washing → oversight | Audit |
| M4 | 13–15 | Planning | Erosion → ownership | Proposal |
| Closing | 16 | | Limits of the framework | |

The Piece 3 audit and the Piece 4 proposal are each 1,000–2,000 words. The framing and critical readings for the audit (Week 12) and proposal (Week 15) genres are placeholders, still TBD.

Grading: participation including reading responses (due before each Tuesday), lab work, and required contributions to the course textbook (15%; INFO 5871 students also submit a major revision of a textbook chapter), four pieces (4 × 15%), final project (25%).

**[`syllabus/syllabus.tex`](syllabus/syllabus.tex) is canonical.** Change it first, then [`docs/course-design.md`](docs/course-design.md) (the expanded design), then the slides, handouts, and site pages.

## Layout

| Path | Contents |
|---|---|
| [`docs/`](docs/) | Course design specification and maintainer documentation |
| [`syllabus/`](syllabus/) | LaTeX syllabus source (`syllabus.tex`, `mako-mem.sty`) and the built `syllabus.pdf` |
| [`slides/`](slides/) | Quarto reveal.js outline decks, one per meeting, in `week-NN/` folders |
| [`handouts/`](handouts/) | Piece assignments, the final project, labs, setup, and guides |
| `index.qmd`, `schedule.qmd`, `_quarto.yml` | The course website |
| [`.github/workflows/publish.yml`](.github/workflows/publish.yml) | Builds the PDF and site; publishes to GitHub Pages |

## Building locally

Syllabus (needs TeX Live with `memoir`, `fbb`, `biblatex`, `biber`, and `latexmk`; readings come from [`references.bib`](references.bib)):

```bash
cd syllabus && latexmk -pdf syllabus.tex
```

Website, slides, and handouts (needs [Quarto](https://quarto.org) 1.4+):

```bash
quarto preview          # live preview
quarto render           # full build into _site/
quarto render slides/   # just the slides
```

See [`docs/maintaining.md`](docs/maintaining.md) for the pre-term checklist and how to publish.

## License

Course text, slides, and handouts: CC BY 4.0. Code: MIT.
