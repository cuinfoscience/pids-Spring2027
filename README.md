# INFO 4871/5871: Public Interest Data Science (Spring 2027)

Course materials for **INFO 4871 / INFO 5871: Public Interest Data Science**,
University of Colorado Boulder, Spring 2027.

- **Meets:** Tuesdays and Thursdays, 12:30–1:45 pm (January 7 – April 22, 2027)
- **Instructor:** Brian Keegan, Ph.D. · <brian.keegan@colorado.edu>
- **Textbook:** the open-source [Public Interest Data Science book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book), which we read and revise together
- **Website:** <https://cuinfoscience.github.io/pids-Spring2027/> (published from `main` by GitHub Actions)

## Design at a glance

Four three-week modules. Each borrows one public interest lineage, works at one
level of government (city → county → state → federal), and ends in one portfolio
piece: a technical artifact plus a public text in the lineage's genre. The final
project deepens one piece, recasts it in a new genre, and archives it with a DOI.

| Module | Weeks | Lineage | Level | Pressure → value | Genre |
|---|---|---|---|---|---|
| Opening | 1–2 | All five | — | All six, introduced | — |
| M1 | 3–5 | Journalism | City | Enclosure → openness | Op-ed |
| M2 | 6–8 | Law | County | Exemption → oversight | Testimony |
| M3 | 9–10, 12 | Assurance (accounting + engineering) | State | Audit-washing → oversight | Report |
| M4 | 13–15 | Planning, civic tech, refusal | Federal | Erosion → ownership | Public comment |
| Closing | 16 | — | — | Limits of the framework | Archival deposit |

Grading: participation including a required textbook contribution (15%), four
pieces (4 × 15%), final project (25%).

**[`docs/course-design.md`](docs/course-design.md) is the single source of
truth.** Change it first, then update the syllabus, slides, handouts, and book.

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

Syllabus (needs TeX Live with `memoir`, `fbb`, `latexmk`):

```bash
cd syllabus && latexmk -pdf syllabus.tex
```

Website, slides, and handouts (needs [Quarto](https://quarto.org) 1.4+):

```bash
quarto preview          # live preview
quarto render           # full build into _site/
quarto render slides/   # just the slides
```

See [`docs/maintaining.md`](docs/maintaining.md) for the pre-term checklist and
how to publish.

## License

Course text, slides, and handouts: CC BY 4.0. Code: MIT.
