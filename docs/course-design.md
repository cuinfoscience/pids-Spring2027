---
title: "Course Design Specification"
subtitle: "INFO 4871/5871 Public Interest Data Science, Spring 2027"
---

This document expands the syllabus into a working design for the course. The
syllabus (`syllabus/syllabus.tex`) is canonical: where this file, the slide
outlines (`slides/`), the handouts (`handouts/`), or the site pages disagree
with it, the syllabus wins. Change the syllabus first, then update this file,
then propagate to the slides, handouts, and site. The companion textbook
([Public-Interest-Data-Science-Book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book))
is organized thematically and is assigned out of order (Section 8).

# 1. Course facts

| Item | Value |
|---|---|
| Course | INFO 4871 (undergraduate) / INFO 5871 (graduate), cross-listed |
| Title | Public Interest Data Science |
| Term | Spring 2027, University of Colorado Boulder |
| Meetings | Tuesdays and Thursdays, 12:30–1:45 pm |
| Classroom | [CLRE 104](https://www.colorado.edu/map?id=336#!m/193824) |
| First class | Thursday, January 7, 2027 |
| No class | Thursday, February 25 (Midsemester Reading Day); March 16 and 18 (Spring Break, March 15–19) |
| Last class | Thursday, April 22, 2027 |
| Final project due | Thursday, April 29, 2027, 11:59 pm (finals period is April 26–30) |
| Meetings in total | 28 |
| Instructor | Brian C. Keegan, Ph.D., Associate Professor, Information Science |
| Office | [INFO 203](https://www.colorado.edu/map/?id=336#!m/193981) |
| Office hours | Tuesdays and Thursdays, 11:00 am–12:00 pm MT, in INFO 203 |

Dates come from the CU Boulder Spring 2027 Main Campus Academic Calendar
(Registrar). Re-check them before the term starts.

# 2. Design in one paragraph

The course is built on the framework in Keegan (2026), "Public interest data
infrastructuring." Three **pressures** (enclosure, exemption, erosion) narrow the
public's capacity to observe and govern data-intensive systems. Three
**values** (openness, oversight, ownership) push back, and they last only when
they are built into an **installed base** of identifiers, records, access
tiers, retention rules, and pathways to remedy. The course teaches this
through four **professional lineages** that have already solved versions of the
problem: journalism, law, assurance (accounting and engineering, taught
together), and planning. Each lineage is a three-week module. Each module ends
in one **portfolio piece**: a technical artifact plus a public text written in
the genre that the lineage uses to reach the public (an op-ed, testimony, an
audit, and a proposal). The final project takes one piece deeper and recasts
it in a new genre.

# 3. Learning objectives

By the end of the course, students will be able to:

1. **Diagnose** a data-governance problem in terms of enclosure, exemption, and
   erosion, and identify which elements of the installed base (linkability,
   interpretability, continuity, safe scrutiny, authority, remedy) are missing.
2. **Borrow** the methods of a public interest profession (journalism, law,
   accounting, engineering, planning) and name the limits of that borrowing.
3. **Execute** the technical work of public interest data science: reproducing
   a published analysis, scraping responsibly, requesting and extracting public
   records, and similar work (in this course, also running a disaggregated
   audit, auditing link rot, documenting a dataset, and designing tiered access
   or a refusal specification).
4. **Write** for non-academic audiences in four genres: op-ed, testimony,
   audit, and proposal.
5. **Critique** their own interventions: whose interests they serve, whom they
   could harm, which communities were not consulted, and where the framework
   itself fails.

Graduate students (INFO 5871) also submit a **major revision of a chapter** of
the course textbook (Section 6).

# 4. Structure: the module map

| Module | Weeks | Lineage | Pressure → Value | Genre | Portfolio piece |
|---|---|---|---|---|---|
| Opening | 1–2 | (all) | All six, introduced | | Setup and first pull request |
| **M1** | 3–5 | Journalism | Enclosure → Openness | **Op-ed** | Piece 1 |
| **M2** | 6–8 | Law | Exemption → Oversight (remedy) | **Testimony** | Piece 2 |
| **M3** | 9–10, 12 | Assurance (accounting + engineering) | Exemption (audit-washing) → Oversight (verification) | **Audit** | Piece 3 |
| **M4** | 13–15 | Planning | Erosion → Ownership | **Proposal** | Piece 4 |
| Closing | 16 | | Limits of the framework | | Final project |

Week 11 is spring break. Module 3 straddles it on purpose: students run the
audit before the break and write it up as an audit after it.

## Meeting format

Every meeting is a hybrid of two parts:

- **Seminar (about 30 minutes).** Discussion of the readings and the cases.
  Tuesday's seminar takes up the week's **framing** reading; Thursday's takes
  up the **critical** reading and the week's cases (a US case and a non-US
  counter-case).
- **Lab (about 45 minutes).** Hands-on work that follows a tutorial in the
  course textbook. Each lab runs in **two parts**: students start it on Tuesday
  and finish it on Thursday.

Before each Tuesday, students post a **reading response** (about 150 words)
that the seminar draws on. Reading responses are graded complete/incomplete
within participation (Section 6).

In the last week of each module, Tuesday's lab becomes a **workshop** on the
module's genre, and the meeting before the piece is due is a full **studio**
(75 minutes) for the portfolio piece. In Week 8, the studio follows a
30-minute seminar on Tuesday, because Thursday is a reading day.

## Case design

Every module has three kinds of case:

- a national **anchor** case that teaches the method on well-documented public
  data;
- a **non-US counter-case** that tests the framework somewhere else; and
- a **local case**, which the portfolio piece uses.

Each module brings a new case, so students build range across the term; the
final project lets them go deep on one. In Module 4 the case the piece uses is
labeled the **policy case** (a federal dataset at risk), because Piece 4 works
with federal data.

The three speculative cases in Keegan (2026) are distributed across the
modules: *mining municipal archives* (Case 1) anchors Modules 1 and 2;
*supporting worker observatories* (Case 2) anchors Module 3; *sustaining
archives in the Anthropocene* (Case 3) anchors Module 4.

# 5. Week-by-week schedule

"Ch" refers to chapters of the companion textbook (Section 8). The book is
thematic, so chapters are assigned out of order. Each meeting lists its seminar
(about 30 minutes), its lab, workshop, or studio (about 45 minutes, or the full
75 minutes for a studio), its readings, and anything due. A reading response
(about 150 words) is due before every Tuesday class.

## Opening: the contested public interest

### Week 1

**Thu Jan 7: What is "the public interest," and who gets to say?**

- *Seminar (30 min):* course overview; the portfolio and final project; the
  term's emancipatory and exclusionary histories. Cases: Robert Moses and
  urban renewal (US); Aadhaar (India, non-US).
- *Lab (45 min):* start the setup handout: Python, Jupyter, git, GitHub, and
  Quarto.
- *Read:* Ch 1 (Introduction). Washington and Cheung (2024), "Towards defining
  the public interest in technology" (framing); Stapleton et al. (2022), "Who
  has an interest in 'public interest technology'?" (critical).
- *Due before Week 2:* complete the setup handout.

### Week 2

**Tue Jan 12: Public interest data infrastructuring.**

- *Seminar (30 min):* the three pressures, the three values, the installed
  base, and the five lineages.
- *Lab (45 min), part 1:* first request. Git, GitHub, and Quarto; the
  Wikimedia pageviews API.
- *Read:* Ch 2 (The Installed Base). Keegan (2026), "Public interest data
  infrastructuring," introduction through the framework (framing); Plantin,
  Lagoze, Edwards, and Sandvig (2016), "Infrastructure studies meet platform
  studies" (supplementary).
- *Due:* reading response, before class.

**Thu Jan 14: Public interest technology and data for good.**

- *Seminar (30 min):* public interest technology and data for good, briefly.
  Cases: GetCalFresh (US); Ushahidi (Kenya, non-US).
- *Lab (45 min), part 2:* a minimum viable installed base; open an
  introduction pull request to the course repository.
- *Read:* Ch 11 (PIT and Data for Good). McGuinness and Schank (2021), *Power
  to the Public*, selections (framing); Aula and Bowles (2023), "Stepping back
  from data and AI for good" (critical); Gray and Suri (2019), *Ghost Work*,
  introduction (supplementary).

## Module 1: Journalism

*Pressure → value:* enclosure → openness.
*Anchor:* ProPublica, "Machine Bias" (US). *Counter-cases:* the Pegasus
Project and Forbidden Stories' cross-border collaborations; EU Digital Services
Act Article 40 researcher access (non-US). *Enclosure case:* Reddit's API
pricing and the end of Pushshift (US). *Local case:* City of Boulder and City
and County of Denver open data and council records (Keegan 2026, Case 1).

### Week 3

**Tue Jan 19: Enclosure and the watchdog.**

- *Seminar (30 min):* who can observe? API shutdowns, paywalls, retired
  datasets, and when *not* collecting is legitimate. Journalism's watchdog
  role, verification, and provenance.
- *Lab (45 min):* reproduce "Machine Bias," part 1: pull ProPublica's COMPAS
  data and reproduce the false positive and false negative rates.
- *Read:* Ch 3 (enclosure), Ch 6 (Journalism). Bruns (2019), "After the
  APIcalypse" (framing); Angwin et al. (2016), "Machine Bias" and methods note
  (framing).
- *Due:* reading response, before class.

**Thu Jan 21: Critique: the rejoinder and data refusal.**

- *Seminar (30 min):* the rejoinder to "Machine Bias" and data refusal from
  below. Case: the Pegasus Project and Forbidden Stories' cross-border
  collaborations (non-US).
- *Lab (45 min):* reproduce "Machine Bias," part 2: apply the Flores, Bechtel,
  and Lowenkamp rejoinder and document where your numbers diverge.
- *Read:* Zong and Matias (2024), "Data refusal from below" (critical); Flores,
  Bechtel, and Lowenkamp (2016), "False positives, false negatives, and false
  analyses" (critical).

### Week 4

**Tue Jan 26: Openness: posting is not publishing.**

- *Seminar (30 min):* licensing as governance; what makes a city dataset
  reusable; city data portals versus city meeting records.
- *Lab (45 min):* a responsible scraper, part 1: `robots.txt`, terms of
  service, and rate limiting.
- *Read:* Ch 3 (openness). Keegan (2026), "Openness" and Case 1, "Mining
  municipal archives."
- *Due:* reading response, before class.

**Thu Jan 28: Enclosure cases.**

- *Seminar (30 min):* Cases: Reddit's API pricing and the end of Pushshift
  (US); EU Digital Services Act Article 40 researcher access (non-US).
- *Lab (45 min):* a city dataset, part 2: ingest, clean, and document a city
  dataset (for example, Boulder campaign finance or a Denver open data table).
  Preview Module 2: browse the **Public Records Archive** in Boulder County's
  Open Records Center and shortlist released requests to analyze.

### Week 5

**Tue Feb 2: The op-ed.**

- *Seminar (30 min):* hook, nut graf, argument, and ask; pitching; the local
  outlet ecosystem (for example, Boulder Reporting Lab, Daily Camera,
  Denverite, The Colorado Sun); who gets published where. Cases: op-eds by
  Emily Bender, Meredith Broussard, or Deborah Raji (US); an op-ed from *The
  Continent* or *Rest of World* (non-US).
- *Workshop (45 min):* outline and pitch your Piece 1 op-ed.
- *Read:* Ch 14 (Op-Eds). The OpEd Project handbook, selections (framing);
  Tressie McMillan Cottom, *Thick*, selections (critical).
- *Due:* reading response, before class.

**Thu Feb 4: Studio: Piece 1.**

- *Studio (75 min):* finish Piece 1.
- *Due:* **Piece 1, Fri Feb 5, 11:59 pm.**

## Module 2: Law

*Pressure → value:* exemption → oversight (as rights, duties, and remedy).
*Anchors:* *Sandvig v. Barr* and the Computer Fraud and Abuse Act (US); the
Allegheny Family Screening Tool (a US county system). *Counter-case:* *NJCM v.
the Netherlands* (SyRI) (non-US). *Local case:* records that **Boulder County**
has already released under the Colorado Open Records Act (CORA), as posted in
the Public Records Archive of the county's Open Records Center.

Records logistics: students **do not file new CORA requests in Module 2**. Each
student chooses records from one or more requests that someone else already
filed and the county already answered, works with the released records, and
treats the archive's request and response metadata (dates, offices, outcomes,
exemptions cited, fees) as data in its own right. Boulder County's other public
records (Board of County Commissioners agendas, minutes, and packets; county
budget documents) can supplement the archive. Filing a new CORA request is an
option for the final project (Section 6).

### Week 6

**Tue Feb 9: Exemption: who must answer?**

- *Seminar (30 min):* legal carve-outs, trade secrecy, terms of service as
  regulation, and the CFAA's chilling effect; public interest lawyering and its
  two tiers.
- *Lab (45 min), part 1:* a records tracker in SQLite built from the county's
  Public Records Archive (office, dates requested and closed, outcome,
  redactions, exemptions cited, fees).
- *Read:* Ch 4 (exemption), Ch 7 (Law). Pasquale (2016), *The Black Box
  Society*, selections (framing); Albiston (2017), "Public interest law
  organizations and the two-tier system of access to justice"
  (supplementary).
- *Due:* reading response, before class.

**Thu Feb 11: Critique: automating inequality.**

- *Seminar (30 min):* Cases: the Allegheny Family Screening Tool; *Sandvig v.
  Barr* and the CFAA (US).
- *Lab (45 min), part 2:* an evidence ledger for a deployed system (what you
  know, from where, and what you cannot learn).
- *Read:* Eubanks (2018), *Automating Inequality*, introduction and Allegheny
  chapter (critical); Warren et al. (2025), "RequestAtlas" (supplementary).

### Week 7

**Tue Feb 16: Oversight as remedy.**

- *Seminar (30 min):* routine auditability versus episodic audits; escalation
  pathways; discovery; the state as adversary.
- *Lab (45 min), part 1:* extract tables and text from records the county
  released through its Public Records Archive.
- *Read:* Ch 4 (oversight). SyRI judgment, selections; Amnesty International
  (2021), "Xenophobic Machines" (supplementary).
- *Due:* reading response, before class.

**Thu Feb 18: Critique: who practices public interest law.**

- *Seminar (30 min):* Case: *NJCM v. the Netherlands* (SyRI) (non-US).
- *Lab (45 min), part 2:* log which CORA exemptions were cited and how often;
  draft a remedy and escalation ledger. (The lab teaches the ledger; Piece 2
  does not require one.)
- *Read:* Nielsen and Albiston (2006), "The organization of public interest
  practice" (critical).

### Week 8

**Tue Feb 23: Testimony, and studio for Piece 2.**

- *Seminar (30 min):* written and oral testimony; the timed statement and the
  written addendum; anticipating questions; the format of a public hearing.
  Cases: Frances Haugen's 2021 Senate testimony (US); civil society
  submissions during the EU AI Act negotiations (non-US).
- *Studio (45 min):* Piece 2. Practice delivery in small groups.
- *Read:* Ch 17 (Testimony). Haugen (2021), Senate Commerce Committee
  testimony (framing); a reading on the limits of whistleblower testimony
  (critical).
- *Due:* reading response, before class.

**Thu Feb 25: No class (Midsemester Reading Day).** Use the day to finish
Piece 2.

- *Due:* **Piece 2, Fri Feb 26, 11:59 pm.**

## Module 3: Assurance

*Pressure → value:* exemption through audit-washing → oversight through
independent verification, testing, and incident learning.
*Anchors:* NYC Local Law 144 bias audits (US); a disaggregated audit of a model
trained on Colorado data from the American Community Survey (via
`folktables`). *Counter-cases:* the EU AI Act's conformity assessments;
Canada's Directive on Automated Decision-Making and its Algorithmic Impact
Assessment (non-US); worker observatories such as Worker Info Exchange (UK)
(Keegan 2026, Case 2). *Local case:* the Colorado AI Act and Colorado's
procurement of automated decision systems. SB 24-205 was repealed and
reenacted as **SB 26-189** (signed May 14, 2026; effective January 1, 2027), a
narrower disclosure law for automated decision-making technology.

### Week 9

**Tue Mar 2: Accounting's public interest mandate, and audit-washing.**

- *Seminar (30 min):* independence, standards, and disclosure; what Enron and
  Arthur Andersen teach; audits as accountability theater.
- *Lab (45 min):* a disaggregated audit, part 1: `fairlearn` and
  `scikit-learn` on a Colorado `folktables` task; metrics by intersectional
  group.
- *Read:* Ch 8 (Accounting and Auditing). Raji et al. (2020), "Closing the AI
  accountability gap" (framing); Buolamwini and Gebru (2018), "Gender Shades";
  Baker (2005), "What is the meaning of 'the public interest'?"
  (supplementary).
- *Due:* reading response, before class.

**Thu Mar 4: Critique: audit-washing.**

- *Seminar (30 min):* Cases: NYC Local Law 144 bias audits (US); the EU AI
  Act's conformity assessments (non-US).
- *Lab (45 min):* a disaggregated audit, part 2: an audit manifest,
  thresholds, and a changelog.
- *Read:* Goodman and Trehu (2023), "AI audit-washing and accountability"
  (critical).

### Week 10

**Tue Mar 9: Engineering's duty to the public.**

- *Seminar (30 min):* safety codes, normalization of deviance, and incident
  review; worker observatories as counter-records.
- *Lab (45 min):* test the audit, part 1: shape, range, and regression tests
  on a fixture; deliberately introduce a bug.
- *Read:* Ch 10 (Engineering). Petroski (1992), *To Engineer Is Human*,
  selections, or Vaughan (1996) on normalization of deviance (framing); Keegan
  (2026), Case 2 (supplementary).
- *Due:* reading response, before class.

**Thu Mar 11: Procurement as governance.**

- *Seminar (30 min):* GovTech, civic tech, and procurement clauses. Cases: the
  Colorado AI Act (SB 24-205, repealed and reenacted in 2026 as SB 26-189) and
  Colorado's procurement of automated decision systems; Canada's Directive on
  Automated Decision-Making; worker observatories such as Worker Info Exchange
  (UK).
- *Lab (45 min):* test the audit, part 2: continuous integration; a
  post-incident review. (The lab teaches tests and continuous integration;
  Piece 3 does not require them.)
- *Read:* Ch 12 (GovTech and Civic Tech). Miceli, Posada, and Yang (2022),
  "Studying up machine learning data" (critical); Bharosa (2022), "The rise of
  GovTech"; Taylor (2021), "Public actors without public values"
  (supplementary).

### Week 11: Spring Break (no class, March 16 and 18)

### Week 12

**Tue Mar 23: The audit.**

- *Seminar (30 min):* the audit as a public document: scope, criteria,
  evidence, findings, an overall opinion, and the response of the audited
  party; independence; audits that verify versus audits that wash; naming the
  body that can act. Cases: a published GAO or inspector general audit, or an
  NYC Local Law 144 bias audit summary (US); an EU AI Act conformity assessment
  or a Canadian Algorithmic Impact Assessment (non-US).
- *Workshop (45 min):* draft the scope, criteria, and opinion of your Piece 3
  audit.
- *Read:* Ch 8 (the audit), Ch 15 (writing for a named body). TBD: A published
  audit report, for example from the GAO or an inspector general (framing); TBD: a
  reading on audits as accountability theater (critical).
- *Due:* reading response, before class.

**Thu Mar 25: Studio: Piece 3.**

- *Studio (75 min):* finish Piece 3.
- *Due:* **Piece 3, Fri Mar 26, 11:59 pm.**

## Module 4: Planning

*Pressure → value:* erosion → ownership (stewardship, collective governance,
sovereignty, and refusal).
*Anchors:* federal environmental and public health dataset removals and the
volunteer preservation response (EDGI, DataRefuge, and successors) (US);
federal research infrastructure in Boulder (NOAA, NIST, NCAR). *Counter-cases:*
Māori data sovereignty (Te Mana Raraunga), the CARE Principles, and First
Nations OCAP principles (non-US). *Refusal case:* the Stop LAPD Spying
Coalition's "Algorithmic Ecology" (US). *Policy case:* a federal dataset at
risk (Keegan 2026, Case 3).

### Week 13

**Tue Mar 30: Erosion and the planner's conscience.**

- *Seminar (30 min):* link rot, dataset deprecation, and infrastructure time;
  advocacy planning; who was missing from the room.
- *Lab (45 min):* an erosion audit of a federal dataset, part 1: a link-rot
  audit; recovery with the Wayback Machine.
- *Read:* Ch 5 (erosion), Ch 9 (Planning). Davidoff (1965), "Advocacy and
  pluralism in planning" (framing); Gebru et al. (2021), "Datasheets for
  datasets"; Gaffney and Matias (2018), "Caveat emptor"; Keegan (2026), Case 3
  (supplementary).
- *Due:* reading response, before class.

**Thu Apr 1: Critique: the genealogy of datasets.**

- *Seminar (30 min):* Cases: federal environmental and public health dataset
  removals and the volunteer preservation response (EDGI, DataRefuge, and
  successors).
- *Lab (45 min), part 2:* a datasheet; a stakeholder map.
- *Read:* Denton et al. (2021), "On the genealogy of machine learning
  datasets" (critical).

### Week 14

**Tue Apr 6: Ownership, sovereignty, and refusal.**

- *Seminar (30 min):* data trusts and stewardship obligations; Indigenous data
  sovereignty as a foundational challenge to the installed base; refusal as
  design; data justice.
- *Lab (45 min), part 1:* a category audit of a classification schema; tiered
  access with a threat model.
- *Read:* Ch 5 (ownership), Ch 13 (Critical Data Studies, Data Justice, and
  Refusal). D'Ignazio and Klein (2020), *Data Feminism*, selections (framing);
  Taylor (2017), "What is data justice?"
- *Due:* reading response, before class.

**Thu Apr 8: Critique: Indigenous data governance and refusal.**

- *Seminar (30 min):* Cases: Māori data sovereignty (Te Mana Raraunga), the
  CARE Principles, and First Nations OCAP principles (non-US); the Stop LAPD
  Spying Coalition's "Algorithmic Ecology" (US).
- *Lab (45 min), part 2:* a stewardship plan (retention, custody, and
  wind-down) or a refusal specification.
- *Read:* Carroll et al. (2020), "The CARE Principles for Indigenous Data
  Governance" (critical); Garcia et al. (2022), "No!" (supplementary).

### Week 15

**Tue Apr 13: The proposal.**

- *Seminar (30 min):* the proposal as a planning genre: aims, approach,
  budget, and a data management plan; who funds stewardship, and who decides
  what gets funded.
- *Workshop (45 min):* outline your Piece 4 proposal: aims, approach, and
  budget.
- *Read:* Ch 16 (Research Proposals). TBD: A guide to writing grant proposals
  (framing); TBD: a reading on the political economy of what gets funded
  (critical).
- *Due:* reading response, before class.

**Thu Apr 15: Studio: Piece 4.**

- *Studio (75 min):* finish Piece 4.
- *Due:* **Piece 4, Fri Apr 16, 11:59 pm.**

## Closing

### Week 16

**Tue Apr 20: The limits of the framework.**

- *Seminar (30 min):* realist, critical, libertarian, positivist, and
  pessimist critiques of public interest data infrastructuring; US-centrism;
  records over refusal; labor; the state as partner and threat.
- *Studio (45 min):* plan your final project.
- *Read:* Ch 20 (The Limits of the Framework). Keegan (2026), "Anticipating
  critiques" and "Discussion" (framing); one critical reading the class
  selects in Week 15.
- *Due:* reading response, before class.

**Thu Apr 22: Book showcase and final studio.**

- *Studio (75 min):* each student presents their contributions to the
  textbook: what they changed, why, and what the book still gets wrong.
  Graduate students also present their major chapter revision.

**Final project due Thu Apr 29, 11:59 pm.** One piece, deepened and recast in a
new genre.

# 6. Assessment

| Component | Weight | Due |
|---|---|---|
| Participation (including book contributions) | 15% | Throughout |
| Piece 1: Journalism / Op-ed | 15% | Fri Feb 5 |
| Piece 2: Law / Testimony | 15% | Fri Feb 26 |
| Piece 3: Assurance / Audit | 15% | Fri Mar 26 |
| Piece 4: Planning / Proposal | 15% | Fri Apr 16 |
| Final project | 25% | Thu Apr 29 |

All deadlines are 11:59 pm Mountain Time. There is no midterm and no final
exam.

## Participation (15%)

- **Attendance and discussion.** Attendance is required, because the course
  depends on cumulative, hands-on practice in labs, case discussions, and
  writing workshops. Tell the instructor by e-mail when you will miss class.
- **Reading responses.** Post a reading response (about 150 words) before
  each Tuesday class. Responses are graded complete/incomplete.
- **Labs.** Commit lab work to your repository. Labs are graded
  complete/incomplete.
- **Textbook contributions.** Participation includes **required contributions
  to the course textbook**.
- **INFO 5871 only.** Graduate students also submit a **major revision of a
  chapter** of the textbook. Expectations and grading are still to be decided
  (Section 9).

## Portfolio pieces (4 × 15%)

Each module ends in one piece: a technical artifact plus a public text.

| Piece | Technical artifact | Public text |
|---|---|---|
| 1. Journalism | Reproduce one published finding and extend it with responsibly collected open data and a provenance file | 750-word op-ed for a named local outlet, with a pitch |
| 2. Law | Choose records from an open records request (Boulder County's Public Records Archive of released CORA requests is the suggested source) and turn them into a table | Testimony of about 1,000 words for a public hearing |
| 3. Assurance | Run a disaggregated audit with a manifest and thresholds | An audit of 1,000–2,000 words for a named body that can act: scope and criteria, methods, findings, an overall opinion, and recommendations |
| 4. Planning | Evaluate the erosion of a federal dataset and write a stewardship plan or a refusal specification | A proposal of 1,000–2,000 words to a named funder or public body to steward or recover the dataset: aims, approach, budget, and a data management plan |

Labs may teach ledgers, tests, and continuous integration; these are not piece
requirements. Each piece's README discloses any AI use (Section 7).

## Final project (25%)

Choose one of your four pieces and take it further:

- **Deepen** the analysis: new data, a second jurisdiction, a comparison with
  the counter-case, or a fix for gaps you found.
- **Recast** it in a different genre from the one you used (for example, turn
  the Piece 3 audit into an op-ed, or the Piece 2 testimony into a proposal).
- **Optional: file a new CORA request.** With the instructor's approval, a
  student may file a new CORA request for the final project. File early:
  agencies typically have 3 working days to respond and can extend by up to 7
  more.

Due **Thu Apr 29, 11:59 pm**. **Rubric for the final project:** to be decided.

## Late work

Without an approved excuse, late portfolio pieces and the final project lose
one letter grade for each day after the deadline. Ask early if you need an
extension.

# 7. Policies

The generative AI policy, in-class confidentiality (with the note that textbook
pull requests and public texts submitted to outlets, hearings, oversight
bodies, or funders are public), and the CU Boulder required statements
(accommodations, honor code, classroom behavior, harassment and
discrimination, religious observance, preferred names and pronouns) are as
stated in the syllabus. Under the AI policy, students disclose any AI use in
the piece or deliverable where it occurred, including the tool and its
purpose; **the piece's README** is the place for this disclosure.

# 8. Companion textbook map

The textbook is thematic, with 20 chapters in five parts. The course assigns
chapters out of order, following the modules.

| Part | Chapters |
|---|---|
| I. Pressures and Values | 1 Introduction; 2 The Installed Base; 3 Enclosure and Openness; 4 Exemption and Oversight; 5 Erosion and Ownership |
| II. Lineages | 6 Journalism; 7 Law; 8 Accounting and Auditing; 9 Planning; 10 Engineering |
| III. Adjacent Conversations | 11 PIT and Data for Good; 12 GovTech and Civic Tech; 13 Critical Data Studies, Data Justice, and Refusal |
| IV. Genres | 14 Op-Eds; 15 Reports; 16 Research Proposals; 17 Testimony; 18 Public Comments; 19 Archival Deposits |
| V. Closing | 20 The Limits of the Framework |

## Reading map by module

| Module | Week | Chapters assigned |
|---|---|---|
| Opening | 1 | Thu: Ch 1 |
| Opening | 2 | Tue: Ch 2; Thu: Ch 11 |
| M1 Journalism | 3 | Tue: Ch 3 (enclosure), Ch 6 |
| M1 Journalism | 4 | Tue: Ch 3 (openness) |
| M1 Journalism | 5 | Tue: Ch 14 |
| M2 Law | 6 | Tue: Ch 4 (exemption), Ch 7 |
| M2 Law | 7 | Tue: Ch 4 (oversight) |
| M2 Law | 8 | Tue: Ch 17 |
| M3 Assurance | 9 | Tue: Ch 8 |
| M3 Assurance | 10 | Tue: Ch 10; Thu: Ch 12 |
| M3 Assurance | 12 | Tue: Ch 8 (the audit), Ch 15 |
| M4 Planning | 13 | Tue: Ch 5 (erosion), Ch 9 |
| M4 Planning | 14 | Tue: Ch 5 (ownership), Ch 13 |
| M4 Planning | 15 | Tue: Ch 16 |
| Closing | 16 | Tue: Ch 20 |

Each pressure-and-value chapter (Ch 3, 4, 5) is read in two sittings within
its module: the pressure first, the value later. Ch 8 is also read twice: in
Week 9 for accounting and auditing, and again in Week 12 for the audit as a
genre. Ch 18 (Public Comments) and Ch 19 (Archival Deposits) are not assigned
in the schedule.

# 9. Open items to verify before the term

- [ ] Re-check the academic calendar dates.
- [ ] Re-check SB 26-189 (the Colorado AI Act's 2026 replacement for SB 24-205)
      and any court challenge before the term.
- [ ] Confirm that the Boulder County Open Records Center's Public Records
      Archive is still public and has enough released requests for the class;
      shortlist candidate requests before Week 4.
- [ ] Decide the rules for optional final-project CORA requests (approval,
      filing deadline, who pays fees). Boulder County Policy 5.04 section G
      lets the county treat related requests from one group as a single
      request for fees.
- [ ] Choose the critical reading marked "a reading on…" in Week 8.
- [ ] Choose the framing and critical readings for the audit (Week 12) and
      proposal (Week 15) genres.
- [ ] Update the slides and handouts, which still describe the old Tuesday
      ideas / Thursday lab rhythm and the report and public-comment genres:
      the Piece 3 and Piece 4 handouts; the Week 12 and Week 15 decks; and
      every deck's agenda, for the 30-minute seminar and 45-minute lab format.
- [ ] Choose the published finding(s) or local data story students may
      reproduce for Piece 1.
- [ ] Decide how students get portfolio repositories (GitHub Classroom or
      self-created).
- [ ] Decide the final-project rubric.
- [ ] Decide the INFO 5871 major chapter revision: what it must include, when
      it is due, and how it is graded within participation.
- [ ] Decide what the required textbook contributions consist of; the syllabus
      states the requirement without details.
- [ ] Resolve the syllabus's AI policy point (4), which still refers to "the
      memo accompanying the final project" although the final project no
      longer has a reflection memo.
- [ ] Decide the handout rules that the design does not yet state: asking
      before submitting an op-ed or testifying for real; no requests to the
      Sheriff or District Attorney.
