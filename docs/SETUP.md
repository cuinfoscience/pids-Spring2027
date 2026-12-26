---
title: "Setup before January 7"
---

This is the instructor's list of decisions and steps to finish before the first class on **Thursday, January 7, 2027, 12:30 pm, CLRE 104**. It was checked on December 26, 2026 against `main` of this repository and `main` of the Hub ([CUPIDS-Lab/co-water-data](https://github.com/CUPIDS-Lab/co-water-data)).

[`course-design.md`](course-design.md) (Section 9) and [`maintaining.md`](maintaining.md) hold the checklists for the whole term. Where they disagree with this page, this page is newer.

This page is published on the course website. Do not add student names, API keys, or private contact details.

## The largest problem: the Hub changed after the course was written

The syllabus, labs, and slides describe the Hub as it was in early December. On December 9 the Hub was renamed, reorganized, and narrowed to water and weather. Students meet the old description in the first lab.

| The course says | The Hub has now |
|---|---|
| The name is "Colorado Environmental Data Hub" | "Colorado Water Data Hub" |
| Four pipelines | Fourteen pipelines, including `water-rights`, `admin-calls`, and `groundwater` |
| A catalog of 56 sources in six themes | A current catalog of 16 water and weather sources; the 56-source version is kept as an earlier version |
| The catalog is `docs/planning/colorado_environmental_data_sources.json` | Every version is in `catalog/vintages/`; the old path is gone |
| Quality audits are in `audits/qa/` | `docs/audits/qa/` |
| `docs/planning/ROADMAP.md` | Removed; plans are in GitHub issues |
| Students fork the Hub | Students are collaborators, push branches, and do not fork (`CONTRIBUTING.md`) |
| `uv sync`, then `uv run pytest` | The tests fail without `uv sync --extra dev`. With it, all tests pass in `snowpack`, `streamflow`, `climate-stations`, and `reservoir-storage` |
| The streamflow pipeline reads the old USGS service | It reads the new one (`api.waterdata.usgs.gov`) |
| Story 1 in Piece 1 waits for Hub PR #73 | Done another way (PR #126). The Palisade gauge, 09106150, downloads correctly |

These out-of-date paths appear in 25 course files.

## Decisions

Each decision has a proposed answer, so that you can approve it or change it. Nothing here is decided until you say so.

### Needed for the first class

| # | Decision | Proposed answer | Then edit |
|---|---|---|---|
| 1 | Which catalog do the labs use? | The 56-source version, at `catalog/vintages/colorado_environmental_data_sources.json`, for the Week 2, 13, and 14 labs. Its counts still match the labs, and it covers more than water. Pull requests use the current version. | Labs 2, 13, and 14; the slides for those weeks; `setup.qmd` |
| 2 | How does the course describe the Hub now? | Use the new name. Say "fourteen pipelines" once, and name the four that the labs use. | Syllabus, `index.qmd`, `schedule.qmd`, `README.md`, handouts, Week 1 slides |
| 3 | Forks or branches? | Branches. You recorded this in the Hub on December 9, so only the course files need the change. | `setup.qmd`, `hub-contributions.qmd`, `portfolio-guide.qmd`, labs 2 and 10, slides for Weeks 2, 8, 9, and 10 |
| 4 | How do students get portfolio repositories? | Each student makes a private repository and adds you as a collaborator, as the setup handout says now. | `setup.qmd`, Week 2 slides |
| 5 | Where do students post reading responses, and does a late one count? | A Canvas discussion for each week. A response posted after class starts is incomplete. | `reading-responses.qmd` |
| 6 | Where do students get help between classes? | One Canvas discussion for setup problems, plus office hours. | Week 1 slides, `setup.qmd` |
| 7 | How many Hub pull requests are required, and how large? | Two: one in Week 2, and one by the April 22 showcase. | Syllabus (Evaluation), `hub-contributions.qmd`, Week 1 slides |
| 8 | What must an INFO 5871 chapter revision include, when is it due, and how is it graded? | A proposal by February 12 and a pull request by April 16, graded complete or revise within participation. | Syllabus (Evaluation), `graduate-chapter-revision.qmd` |
| 9 | How is the 15% for participation divided? | Reading responses 5, labs 5, Hub pull requests 3, discussion 2. For INFO 5871, choose where the chapter revision fits. | Syllabus, `hub-contributions.qmd` |
| 10 | What replaces point (4) of the AI policy, on the final-project "memo"? The project has no memo. | "Your README and AI-use disclosure must be your own work." | Syllabus (Generative AI Tools) |
| 11 | When the syllabus and Canvas disagree, which one wins? | The syllabus for policies and grades; Canvas announcements for changes to dates. | Syllabus, `maintaining.md` |
| 12 | Are three scholarly readings too many for Week 1? Students must read them before the first meeting. | Require Züger and Asghari (2023) and one news story for January 7. Move the others to additional readings, or make them due January 12. | Syllabus, `course-design.md`, Week 1 slides |

### Can wait, but have a date

| Needed by | Decision |
|---|---|
| Fri Jan 15 | Rubrics for Pieces 1 to 4 ([#17](https://github.com/cuinfoscience/pids-Spring2027/issues/17)); Piece 1 starts in class on January 19 |
| Tue Jan 19 | Wording of shortlist stories 4 to 6, checked on the outlets' own pages |
| Thu Jan 28 | Target agencies for the class's CORA requests, the number of teams, who pays fees, and where teams share responses. The requests are filed January 29 |
| Tue Feb 2 | Must a student ask you before submitting an op-ed or testifying for real? |
| Tue Feb 9 | Does the Week 6 lab still build its own water-rights table, now that the Hub has `water-rights` and `admin-calls` pipelines? |
| Tue Mar 2 | The list of agency data products for Piece 3, and the two NRCS report dates for the Week 9 lab |
| Tue Mar 30 | Piece 4: the list of funders and a budget limit. Its second option, "a catalog source with no pipeline," has fewer choices in the 16-source catalog |
| Tue Apr 20 | Rules for individual CORA requests in the final project. An earlier date is better, because agencies can take 10 working days |

## Steps

### 1. Repair the first two weeks

- [ ] In `handouts/common/setup.qmd`: change the fork steps to a clone, change `uv sync` to `uv sync --extra dev`, and correct the catalog path.
- [ ] Ask students to get their CDSS API key in Week 1. The Hub says Week 1; the setup handout says before Week 6.
- [ ] In `handouts/labs/lab-week-02.qmd`: correct the catalog path, and replace the `gh repo fork` steps with a branch and `git push -u origin <branch>`.
- [ ] Correct the Week 1 and Week 2 slides in the same way.
- [ ] Follow the setup handout yourself on a clean computer, on macOS and on Windows.
- [ ] Correct the other out-of-date Hub paths. This command lists them:

  ```bash
  grep -rnE 'docs/planning/|audits/qa|audits/after-action|waterservices|four pipelines' \
    handouts slides docs/course-design.md syllabus/syllabus.tex
  ```

### 2. Correct the syllabus

- [ ] Course Description: the Hub's name and "four Colorado water datasets."
- [ ] Course Outline: it promises "every deadline" but gives only the CORA date. Add the four piece dates and the final project date (April 29). Show the February 25 reading day.
- [ ] Course Outline: match the topics for Weeks 6 and 16 to the weekly sections.
- [ ] Learning objectives: the syllabus has four, and the website and `course-design.md` have five. Add the missing one, or remove it from the others.
- [ ] Generative AI Tools: point (2) is missing a word ("primary analytical, argumentative, or content"). Point (4) is decision 10.
- [ ] Computing: "Lectures include hands-on exercises" does not match the seminar and lab format.
- [ ] Course Schedule: "one or two scholarly readings" is not true for Week 1.
- [ ] Spell out CORA (Colorado Open Records Act) and CDSS (Colorado's Decision Support Systems) at first use.
- [ ] Confirm the college's DEI contact. The syllabus names a person who is not on the college's current team page.
- [ ] Replace the two `colorado.edu/policies/` links (Honor Code and classroom behavior). They now go to a general page.
- [ ] Correct the citations that print badly (names in lower case, double periods, and private notes in brackets) in `references.bib`.
- [ ] Build the syllabus and commit the new `syllabus/syllabus.pdf`. The committed copy is older than the last Overleaf edit.

  ```bash
  cd syllabus && latexmk -pdf -interaction=nonstopmode -halt-on-error syllabus.tex
  ```

### 3. Prepare the Hub

- [ ] **Protect the Hub's `main` branch before you invite students.** Its rules now stop only deletion and force pushes. They do not require a pull request, passing checks, or a review, so any collaborator can push directly to `main`. Set this in the repository's **Settings → Rules**.
- [ ] Collect GitHub usernames, and invite each student as a collaborator on `CUPIDS-Lab/co-water-data`. An invitation must be accepted before a student can push.
- [ ] Prepare first issues for January 14. One open issue has the `good-first-issue` label ([#127](https://github.com/CUPIDS-Lab/co-water-data/issues/127), on station classes). It lists about 200 stations to classify, so it can be divided into one small issue for each student.
- [ ] Plan who reviews. `CODEOWNERS` sends every pull request to one maintainer.

### 4. Prepare Canvas

- [ ] Publish the course, with links to the course website and the syllabus PDF.
- [ ] Create the assignment groups: participation 15%, four pieces at 15% each, final project 25%.
- [ ] Create the assignments. All are due at 11:59 pm: February 5, February 26, March 26, April 16, and April 29.
- [ ] Create the weekly reading-response discussions, first due **Tuesday, January 12, 12:30 pm**.
- [ ] Post the Week 1 and Week 2 readings that are not free online.
- [ ] Post the page numbers for the additional readings marked "Selections." Weeks 1 and 2 have one each: Righter (2005) and Edwards (2010).
- [ ] Post your GitHub username.

### 5. Invite guests

- [ ] Invite the Week 5 guest first (**Tuesday, February 2**). Nobody has been contacted. The leads are in [`environmental-materials.md`](environmental-materials.md), Section 4.
- [ ] Invite the guests for February 23, March 23, and April 13.

### 6. Finish the January 7 class

- [ ] Fill in the `TODO` notes in the Week 1 deck (`grep -n TODO slides/week-01/*.qmd`).
- [ ] Check for news on the two Week 1 cases: the water court case in Sackett (2026) and the data center bills in Slevin (2026). The legislature convenes January 11.
- [ ] Check that the projector, the Wi-Fi, and the power outlets in CLRE 104 can support a lab.

### 7. Email the class

- [ ] Send the course website, the reading for January 7, the laptop requirement, and the request for a GitHub username.
- [ ] Ask students who cannot bring a laptop to tell you before January 7.

## A suggested order

| When | Do |
|---|---|
| By Tue Dec 29 | Decisions 1 to 6; invite the Week 5 guest |
| By Fri Jan 1 | Decisions 7 to 12; steps 1 and 2 |
| By Mon Jan 4 | Steps 3 and 4; email the class |
| By Wed Jan 6 | Step 6; follow the setup handout one last time |
| Thu Jan 7 | First class |

## Final check

- [ ] The Hub setup steps work from a new clone.
- [ ] The website build passes, and the syllabus PDF on the site shows your last edit.
- [ ] Dates and weights match in the syllabus, the schedule page, and Canvas.
- [ ] No handout for Weeks 1 and 2 shows "to be decided."
