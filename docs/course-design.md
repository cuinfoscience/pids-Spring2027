---
title: "Course Design Specification"
subtitle: "INFO 4871/5871 Public Interest Data Science, Spring 2027"
---

This document is the single source of truth for the course design. The syllabus
(`syllabus/syllabus.tex`), the slide outlines (`slides/`), the handouts
(`handouts/`), and the companion textbook
([Public-Interest-Data-Science-Book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book))
all derive from it. If they disagree, fix them to match this file, or change this
file first and then propagate.

# 1. Course facts

| Item | Value |
|---|---|
| Course | INFO 4871 (undergraduate) / INFO 5871 (graduate), cross-listed |
| Title | Public Interest Data Science |
| Term | Spring 2027, University of Colorado Boulder |
| Meetings | Tuesdays and Thursdays, 12:30–1:45 pm |
| First class | Thursday, January 7, 2027 |
| No class | Thursday, February 25 (Midsemester Reading Day); March 16 and 18 (Spring Break, March 15–19) |
| Last class | Thursday, April 22, 2027 |
| Final project due | Thursday, April 29, 2027, 11:59 pm (finals period is April 26–30) |
| Meetings in total | 28 |
| Instructor | Brian C. Keegan, Ph.D., Associate Professor, Information Science |

Dates come from the CU Boulder Spring 2027 Main Campus Academic Calendar
(Registrar). Re-check them before the term starts.

# 2. Design in one paragraph

The course is built on the framework in Keegan (2026), "Public interest data
infrastructuring." Three **pressures** (enclosure, exemption, erosion) narrow the
public's capacity to observe and govern data-intensive systems. Three
**values** (openness, oversight, ownership) push back, and they become durable
only when they are built into an **installed base** of identifiers, records,
access tiers, retention rules, and escalation pathways. The course teaches this
through four **professional lineages** that have already solved versions of the
problem: journalism, law, accounting and engineering (taught together as
*assurance*), and planning. Each lineage is a three-week module. Each module
works at one level of government, climbing a ladder from **city** to **county** to
**state** to **federal**. Each module ends in one **portfolio piece**: a
technical artifact plus a public text written in the genre that the lineage
uses to reach the public. The final project takes one piece deeper, recasts it
in a new genre, and archives it with a persistent identifier.

# 3. Learning objectives

By the end of the course, students will be able to:

1. **Diagnose** a data-governance problem in terms of enclosure, exemption, and
   erosion, and say which installed-base elements (linkability,
   interpretability, continuity, safe scrutiny, authority, remedy) are missing.
2. **Borrow** the methods of a public interest profession (journalism, law,
   accounting, engineering, planning) and name the limits of that borrowing.
3. **Execute** the technical work of public interest data science: reproducing
   a published analysis, scraping responsibly, requesting and extracting public
   records, running a disaggregated audit, testing a pipeline, auditing link
   rot, documenting a dataset, and designing tiered access or a refusal
   specification.
4. **Write** for four non-academic audiences in four genres: op-ed, testimony,
   report, and public comment.
5. **Work across levels of government**, matching the evidence, the genre, and
   the ask to the body (city, county, state, federal) that can act on it.
6. **Critique** their own interventions: whose interests they serve, whom they
   could harm, which communities were not consulted, and where the framework
   itself fails, including through US-centrism and its comfort with records over
   refusal.

Graduate students (INFO 5871) will also be able to:

7. **Situate** each piece in the research literature and defend its
   methodological choices against that literature.

# 4. Structure: the module map

| Module | Weeks | Lineage | Level | Pressure → Value | Genre | Portfolio piece |
|---|---|---|---|---|---|---|
| Opening | 1–2 | (all) | — | All six, introduced | — | Setup and first pull request |
| **M1** | 3–5 | Journalism | **City** | Enclosure → Openness | **Op-ed** | Piece 1 |
| **M2** | 6–8 | Law | **County** | Exemption → Oversight (remedy) | **Testimony** | Piece 2 |
| **M3** | 9–10, 12 | Assurance (accounting + engineering) | **State** | Exemption (audit-washing) → Oversight (verification) | **Report** | Piece 3 |
| **M4** | 13–15 | Planning (+ civic tech, refusal) | **Federal** | Erosion → Ownership | **Public comment** | Piece 4 |
| Closing | 16 | — | — | Limits of the framework | Archival deposit | Final project |

Week 11 is spring break. Module 3 straddles it on purpose: students do the
audit before the break and write the report after it.

## Weekly rhythm

- **Tuesday: ideas.** Lecture and case discussion. A framing reading and a
  critical reading. A US case and a non-US counter-case.
- **Thursday: lab.** A hands-on lab that maps to a book chapter's tutorial, or a
  genre workshop. The last Thursday of each module is a **studio** for the
  portfolio piece.

## Case design

Every module has three kinds of case:

- a **national anchor case** that teaches the method on well-documented public
  data;
- a **non-US counter-case** that tests the framework somewhere else; and
- a **local case at the module's level of government**, which the portfolio
  piece uses.

The three speculative cases in Keegan (2026) are distributed across the
modules: *mining municipal archives* (Case 1) anchors Modules 1 and 2;
*supporting worker observatories* (Case 2) anchors Module 3; *sustaining
archives in the Anthropocene* (Case 3) anchors Module 4.

# 5. Week-by-week schedule

Book chapters refer to the restructured companion textbook (Section 8).

## Opening: the contested public interest

### Week 1

**Thu Jan 7: What is "the public interest," and who gets to say?**
Course overview; portfolio and final-project logic; the term's emancipatory and
exclusionary histories.
Cases: Robert Moses and urban renewal (US); Aadhaar (India, non-US).
Read: Book Ch 1. Washington and Cheung (2024), "Towards defining the public
interest in technology" (framing); Stapleton et al. (2022), "Who has an
interest in 'public interest technology'?" (critical).
Before Week 2: complete the setup handout.

### Week 2

**Tue Jan 12: Public interest data infrastructuring.**
The three pressures, the three values, the installed base, and the five
lineages.
Read: Book Ch 2. Keegan (2026), introduction through "Public interest data
infrastructuring" (framing); Plantin et al. (2016), "Infrastructure studies meet
platform studies" (supplementary).

**Thu Jan 14: Lab: first request, first pull request.**
Public interest technology and data for good, briefly (GetCalFresh, US;
Ushahidi, Kenya, non-US). Lab: git, GitHub, Quarto; the Wikimedia pageviews API
(Ch 1 tutorial); a minimum viable installed base (Ch 2 tutorial). Open an
introduction pull request to the course repository.
Read: Book Ch 3. McGuinness and Schank (2021), *Power to the Public*, selections
(framing); Aula and Bowles (2023), "Stepping back from data and AI for good"
(critical); Gray and Suri (2019), *Ghost Work*, introduction (supplementary).

## Module 1: Journalism at the city level

*Pressure → value:* enclosure → openness.
*Anchor:* ProPublica, "Machine Bias" (US). *Counter-case:* the Pegasus Project
and Forbidden Stories' cross-border collaborations (non-US). *Enclosure cases:*
Reddit API pricing and the end of Pushshift (US); EU Digital Services Act
Article 40 researcher access (non-US). *City case:* City of Boulder and City
and County of Denver open data and council records (Keegan 2026, Case 1).

### Week 3

**Tue Jan 19: Enclosure and the watchdog.**
Who can observe? API shutdowns, paywalls, retired datasets; when *not* collecting
is legitimate. Journalism's watchdog role, verification, and provenance.
Read: Book Ch 4, Ch 5. Bruns (2019), "After the APIcalypse" (framing); Zong and
Matias (2024), "Data refusal from below" (critical); Keegan (2026),
"Journalism" (supplementary).

**Thu Jan 21: Lab: reproduce "Machine Bias."**
Pull ProPublica's COMPAS data; reproduce the false positive and false negative
rates; check divergence; apply the Flores, Bechtel, and Lowenkamp rejoinder.
Read: Angwin et al. (2016), "Machine Bias" and methods note (framing); Flores,
Bechtel, and Lowenkamp (2016), "False positives, false negatives, and false
analyses" (critical).

### Week 4

**Tue Jan 26: Openness: posting is not publishing.**
Licensing as governance; legibility; what makes a city dataset reusable. City
data portals versus city meeting records.
Read: Book Ch 6. Keegan (2026), "Openness" and Case 1, "Mining municipal
archives."

**Thu Jan 28: Lab: a responsible scraper and a city dataset.**
`robots.txt`, terms of service, rate limiting; ingest, clean, and document a
city dataset (Boulder campaign finance or a Denver open data table). Preview
Module 2: browse the **Public Records Archive** in Boulder County's Open
Records Center and shortlist released requests to analyze.

### Week 5

**Tue Feb 2: The op-ed.**
Hook, nut graf, argument, ask; pitching; the local outlet ecosystem (for
example, Boulder Reporting Lab, Daily Camera, Denverite, The Colorado Sun);
who gets published where.
Cases: op-eds by Bender, Broussard, or Raji (US); an op-ed from *The
Continent* or *Rest of World* (non-US).
Read: Book Ch 7. The OpEd Project handbook, selections (framing); Tressie
McMillan Cottom, *Thick*, selections (critical).

**Thu Feb 4: Studio: Piece 1.**

**Piece 1 due Fri Feb 5, 11:59 pm.**

## Module 2: Law at the county level

*Pressure → value:* exemption → oversight (as rights, duties, and remedy).
*Anchors:* *Sandvig v. Barr* and the CFAA (US federal courts); the Allegheny
Family Screening Tool (a US county system). *Counter-case:* *NJCM v. the
Netherlands* (SyRI) (non-US). *County case:* records that **Boulder County**
has already released under the Colorado Open Records Act (CORA), as posted in
the Public Records Archive of the county's Open Records Center.

Records logistics: students **do not file new CORA requests in Module 2**. Each
student chooses one or more requests that someone else already filed and the
county already answered, works with the released records, and treats the
archive's request and response metadata (dates, offices, outcomes, exemptions
cited, fees) as data in its own right. Boulder County's other public records
(Board of County Commissioners agendas, minutes, and packets; budget documents)
can supplement the archive. Filing a new CORA request is an option for the
final project (Section 6).

### Week 6

**Tue Feb 9: Exemption: who must answer?**
Legal carve-outs, trade secrecy, terms of service as regulation, the CFAA's
chilling effect. Public interest lawyering and its two-tier structure.
Read: Book Ch 8, Ch 9. Pasquale (2016), *The Black Box Society*, selections
(framing); Eubanks (2018), *Automating Inequality*, introduction and Allegheny
chapter (critical); Albiston (2017) (supplementary).

**Thu Feb 11: Lab: the records tracker and the evidence ledger.**
A records tracker in SQLite built from the county's Public Records Archive
(office, dates requested and closed, outcome, redactions, exemptions cited,
fees); an evidence ledger for a deployed system (what you know, from where, and
what you cannot learn).
Read: Warren et al. (2025), "RequestAtlas" (supplementary).

### Week 7

**Tue Feb 16: Oversight as remedy.**
Routine auditability versus episodic audits; escalation pathways; discovery;
the state as adversary.
Cases: SyRI (non-US); Allegheny Family Screening Tool redesigns (US).
Read: Book Ch 10. Nielsen and Albiston (2006), "The organization of public
interest practice" (critical); SyRI judgment, selections (supplementary);
Amnesty International (2021), "Xenophobic Machines" (supplementary).

**Thu Feb 18: Lab: from released PDFs to a table.**
Extract tables and text from records the county released through its Public
Records Archive; log which CORA exemptions were cited and how often; draft a
remedy and escalation log.

### Week 8

**Tue Feb 23: Testimony, and studio for Piece 2.**
Written versus oral testimony; the five-minute (or three-minute) statement; the
written addendum; anticipating questions; the format of a Boulder County Board
of County Commissioners public hearing. Practice delivery in small groups.
Cases: Frances Haugen's 2021 Senate testimony (US); civil society submissions
during the EU AI Act negotiations (non-US).
Read: Book Ch 11. Haugen (2021) testimony transcript (framing); a reading on
the limits of whistleblower spectacle (critical).

**Thu Feb 25: No class (Midsemester Reading Day).** Use the day to finish Piece 2.

**Piece 2 due Fri Feb 26, 11:59 pm.**

## Module 3: Assurance (accounting and engineering) at the state level

*Pressure → value:* exemption through audit-washing → oversight through
independent verification, testing, and incident learning.
*Anchors:* NYC Local Law 144 bias audits (US); a disaggregated audit of a model
trained on Colorado data from the American Community Survey (via
`folktables`). *Counter-cases:* the EU AI Act's conformity assessment regime;
Canada's Directive on Automated Decision-Making and its Algorithmic Impact
Assessment (non-US); worker observatories such as Worker Info Exchange (UK)
(Keegan 2026, Case 2). *State case:* the Colorado AI Act (SB 24-205) and its
amendments, and Colorado state procurement of automated decision systems.
Re-check the Act's effective date and current status before the term.

### Week 9

**Tue Mar 2: Accounting's public interest mandate, and audit-washing.**
Independence, standards, disclosure; what Enron and Arthur Andersen teach;
audits as accountability theater.
Read: Book Ch 12. Raji et al. (2020), "Closing the AI accountability gap"
(framing); Goodman and Trehu (2023), "AI audit-washing and accountability"
(critical); Buolamwini and Gebru (2018), "Gender Shades"; Baker (2005)
(supplementary).

**Thu Mar 4: Lab: a disaggregated audit.**
`fairlearn` and `scikit-learn` on a Colorado `folktables` task; metrics by
intersectional group; an audit manifest, thresholds, and a changelog.

### Week 10

**Tue Mar 9: Engineering's duty to the public; procurement as governance.**
Safety codes, normalization of deviance, incident review; worker observatories
as counter-records; GovTech, civic tech, and procurement clauses.
Read: Book Ch 13, Ch 14. Petroski (1992), *To Engineer Is Human*, selections, or
Vaughan (1996) on normalization of deviance (framing); Miceli, Posada, and Yang
(2022), "Studying up machine learning data" (critical); Bharosa (2022), "The
rise of GovTech" and Taylor (2021), "Public actors without public values"
(supplementary); Keegan (2026), Case 2.

**Thu Mar 11: Lab: test the audit.**
Shape, range, and regression tests on a fixture; deliberately introduce a bug;
continuous integration; a post-incident review.

### Week 11: Spring Break (no class, March 16 and 18)

### Week 12

**Tue Mar 23: The report.**
Executive summaries; methods transparency; recommendations; reports that inform
versus reports that mobilize; naming the institutional audience (a Colorado
legislative committee, a state agency, or a state task force).
Cases: an AI Now Institute or Data & Society report (US); an Access Now,
Derechos Digitales, or Paradigm Initiative report (non-US).
Read: Book Ch 15. *The Data Journalism Handbook* (Gray and Bounegru, eds.),
selections (framing); a reading on the "report and forget" cycle (critical).

**Thu Mar 25: Studio: Piece 3.**

**Piece 3 due Fri Mar 26, 11:59 pm.**

## Module 4: Planning at the federal level

*Pressure → value:* erosion → ownership (stewardship, collective governance,
sovereignty, and refusal).
*Anchors:* federal environmental and public health dataset removals and the
volunteer preservation response (EDGI, DataRefuge, and successors) (US);
federal research infrastructure in Boulder (NOAA, NIST, NCAR) as the local face
of federal memory. *Counter-cases:* Māori data sovereignty (Te Mana Raraunga),
the CARE Principles, and First Nations OCAP principles (non-US). *Refusal
case:* the Stop LAPD Spying Coalition's "Algorithmic Ecology" (US). *Federal
case:* a federal dataset at risk and a live federal rulemaking on
regulations.gov (Keegan 2026, Case 3).

### Week 13

**Tue Mar 30: Erosion and the planner's conscience.**
Link rot, dataset deprecation, project time versus infrastructure time; advocacy
planning; who was missing from the room; the geographic imagination.
Read: Book Ch 16, Ch 17. Davidoff (1965), "Advocacy and pluralism in planning"
(framing); Denton et al. (2021), "On the genealogy of machine learning datasets"
(critical); Gebru et al. (2021), "Datasheets for datasets"; Gaffney and Matias
(2018), "Caveat emptor" (supplementary); Keegan (2026), Case 3.

**Thu Apr 1: Lab: an erosion audit of a federal dataset.**
A link-rot audit; recovery with the Wayback Machine; a datasheet; a
stakeholder map.

### Week 14

**Tue Apr 6: Ownership, sovereignty, and refusal.**
Data trusts; stewardship obligations; Indigenous data sovereignty as a
foundational challenge to the installed base; refusal as design; data justice.
Read: Book Ch 18, Ch 19. D'Ignazio and Klein (2020), *Data Feminism*,
selections (framing); Carroll et al. (2020), "The CARE Principles for
Indigenous Data Governance" (critical); Taylor (2017), "What is data justice?";
Garcia et al. (2022), "No!" (supplementary).

**Thu Apr 8: Lab: stewardship plan or refusal specification.**
A category audit of a classification schema; a refusal specification; tiered
access with a threat model; retention, migration, custody, and wind-down.

### Week 15

**Tue Apr 13: The public comment.**
Notice-and-comment rulemaking; the substantive comment standard; the
regulations.gov API; reading an NPRM for its explicit questions.
Read: Book Ch 20. A guide to effective public comment (framing); a reading on
mass comment campaigns and who is heard (critical).

**Thu Apr 15: Studio: Piece 4.**

**Piece 4 due Fri Apr 16, 11:59 pm.**

## Closing

### Week 16

**Tue Apr 20: The limits of the framework; archiving.**
Realist, critical, libertarian, positivist, and pessimist critiques of public
interest data infrastructuring. US-centrism; records over refusal; thin
treatment of labor; the state as partner and threat. Workshop: deposit to
Zenodo (practice in the Zenodo sandbox) and mint a DOI.
Read: Book Ch 22, Ch 23. Keegan (2026), "Anticipating critiques" and
"Discussion" (framing); one critical reading the class chose in Week 15.
Graduate students: Book Ch 21.

**Thu Apr 22: Book showcase and final studio.**
Each student presents their merged chapter-scale pull request to the book: what
they changed, why, and what the book still gets wrong.

**Final project due Thu Apr 29, 11:59 pm.**

# 6. Assessment

| Component | Weight | Notes |
|---|---|---|
| Participation | 15% | Attendance, discussion, Thursday labs, and required book contributions |
| Piece 1: Journalism / City / Op-ed | 15% | Due Fri Feb 5 |
| Piece 2: Law / County / Testimony | 15% | Due Fri Feb 26 |
| Piece 3: Assurance / State / Report | 15% | Due Fri Mar 26 |
| Piece 4: Planning / Federal / Public comment | 15% | Due Fri Apr 16 |
| Final project | 25% | Due Thu Apr 29 |

There is no midterm and no final exam.

## Participation (15%)

- **Attendance and discussion.** Attendance is required. Tell the instructor
  in advance when you cannot attend.
- **Thursday labs.** Commit lab work to your course repository by the end of
  the day. Labs are graded complete/incomplete.
- **Book contributions (required).** Each student must:
  1. open an issue proposing one *chapter-scale* revision to the companion
     textbook by **Fri Feb 12**;
  2. open the pull request by **Fri Apr 2**;
  3. get it merged by **Thu Apr 22** and present it at the showcase; and
  4. give substantive reviews on **at least three** classmates' pull requests
     during the term.

  A chapter-scale revision is a new or rewritten section with narrative, a
  runnable tutorial, verified references, and curated resources, following the
  book's `claude.md` conventions. Typo fixes do not count toward the
  requirement.

## Portfolio pieces (4 × 15%)

Every piece has the same four parts:

1. **Technical artifact.** A reproducible notebook or small repository that a
   classmate can clone and run.
2. **Public text** in the module's genre, written for a named audience at the
   module's level of government.
3. **Installed-base note** (about 300 words). Which pressure did you meet? Which
   installed-base elements did your artifact build, and which are still
   missing? Include provenance, license, and an AI-use disclosure.
4. **Graduate methods memo** (INFO 5871 only; 750–1,000 words). Situate the
   piece in at least five scholarly sources and defend one methodological
   choice against the literature.

| Piece | Technical artifact | Public text |
|---|---|---|
| 1. Journalism / City | Reproduce one published finding (from "Machine Bias" or a local data story) and extend it with city data that you scraped or downloaded responsibly, with a documented provenance file | 750-word op-ed for a named local outlet, plus a one-paragraph pitch |
| 2. Law / County | Tracker entries for the released request(s) you chose from Boulder County's Public Records Archive; an extraction notebook that turns the released records into a table; an exemptions and remedy ledger | Written testimony (about 1,000 words) and a timed oral statement (recorded, 3–5 minutes) for a Boulder County Board of County Commissioners hearing |
| 3. Assurance / State | Disaggregated audit with manifest, thresholds, changelog, and tests that run in continuous integration | Report section for a named Colorado state body: executive summary, methods, findings, recommendations (about 2,000 words) |
| 4. Planning / Federal | Erosion audit of a federal dataset (link rot, Wayback recovery, datasheet) plus either a stewardship plan or a refusal specification | Substantive public comment on a live federal rulemaking, ready to submit on regulations.gov |

**Rubric for each piece (100 points):**

| Criterion | Points |
|---|---|
| Technical soundness and reproducibility | 30 |
| Public text: argument, evidence, and genre fit for the named audience | 30 |
| Installed-base note: provenance, documentation, honest gaps | 20 |
| Critical framing: pressure, value, lineage, and the counter-case | 20 |

Graduate students' methods memos are scored inside "critical framing," so
graduate pieces are graded out of the same 100 points with higher expectations
in that row.

## Final project (25%)

Choose one of your four pieces and take it further:

- **Deepen** the analysis: new data, a second level of government, a
  comparison with the non-US counter-case, or a fix for the gaps in your
  installed-base note.
- **Recast** it in a different genre from the four in the course (for example,
  turn the Piece 3 audit into an op-ed, or the Piece 2 records into a report).
  Graduate students may use the research-proposal genre (Book Ch 21).
- **Archive** the final technical artifact and text on Zenodo, or another
  repository that mints a **DOI**. A DOI is required; an Internet Archive item
  identifier does not meet the requirement.
- **Optional: file a new CORA request.** A student who deepens Piece 2 (or
  another piece with a county or state angle) may file a CORA request for new
  records, with the instructor's approval. Colorado agencies typically have 3
  working days to respond, extendable by up to 7 more, so file early enough for
  the records to arrive before the deadline.
- **Reflect** in a 500-word critical-reflection memo: whose interests the work
  serves and might harm; which affected communities were not consulted; where
  the framework fails for this case; and what you would do with more time.

A submission without the reflection memo or the deposit is incomplete.

**Rubric for the final project:** to be decided.

## Late work

Without an approved excuse, late portfolio pieces and the final project lose
one letter grade for each day after the deadline. Ask early if you need an
extension.

# 7. Policies kept from the earlier design

The generative AI policy, in-class confidentiality, and the CU Boulder required
statements (accommodations, honor code, classroom behavior, harassment and
discrimination, religious observance, preferred names and pronouns) carry over
from the earlier syllabus without change in substance.

# 8. Companion textbook map

The textbook is restructured into parts that match the modules. Chapter numbers
below are the new numbers.

| Part | Module and level | Chapters |
|---|---|---|
| I. Foundations | Opening | 1 Introduction; 2 The Installed Base; 3 Public Interest Technology and Data for Good |
| II. Journalism: The City | M1 | 4 Enclosure; 5 Journalism; 6 Openness; 7 Op-Eds |
| III. Law: The County | M2 | 8 Exemption; 9 Law; 10 Oversight; 11 Testimony |
| IV. Assurance: The State | M3 | 12 Accounting and Auditing; 13 Engineering; 14 GovTech and Civic Tech; 15 Reports |
| V. Planning: The Nation | M4 | 16 Erosion; 17 Planning; 18 Ownership; 19 Critical Data Studies, Data Justice, and Refusal; 20 Public Comments |
| VI. Beyond the Portfolio | Closing | 21 Research Proposals; 22 Archival Deposits; 23 The Limits of the Framework |

Each part follows the same order: **pressure → lineage → value → genre**.
Each part opens with a part page that states the module's level of government,
its anchor, counter-, and local cases, and its portfolio piece.

## Old-to-new chapter numbers

| Old | New | Chapter |
|---|---|---|
| 1 | 1 | Introduction |
| 5 | 2 | The Installed Base |
| 14 | 3 | Public Interest Technology and Data for Good |
| 2 | 4 | Enclosure |
| 9 | 5 | Journalism |
| 6 | 6 | Openness |
| 17 | 7 | Op-Eds |
| 3 | 8 | Exemption |
| 10 | 9 | Law |
| 7 | 10 | Oversight |
| 20 | 11 | Testimony |
| 11 | 12 | Accounting and Auditing |
| 13 | 13 | Engineering |
| 15 | 14 | GovTech and Civic Tech |
| 18 | 15 | Reports |
| 4 | 16 | Erosion |
| 12 | 17 | Planning |
| 8 | 18 | Ownership |
| 16 | 19 | Critical Data Studies, Data Justice, and Refusal |
| 21 | 20 | Public Comments |
| 19 | 21 | Research Proposals |
| 22 | 22 | Archival Deposits |
| — | 23 | The Limits of the Framework (new) |

## Tutorial moves

- The `fairlearn` disaggregated audit moves from Oversight (old Ch 7) to
  Accounting and Auditing (new Ch 12), because the audit is now taught in
  Module 3.
- Oversight (new Ch 10) gets a remedy-focused tutorial: an exemptions and
  escalation ledger built from the county's released CORA responses.

# 9. Open items to verify before the term

- [ ] Re-check the academic calendar dates.
- [ ] Re-check the Colorado AI Act's (SB 24-205) effective date and amendments.
- [ ] Confirm that the Boulder County Open Records Center's Public Records
      Archive is still public and has enough released requests for the class;
      shortlist candidate requests before Week 4.
- [ ] Decide the rules for optional final-project CORA requests (approval,
      filing deadline, who pays fees). Boulder County Policy 5.04 section G
      lets the county treat related requests from one group as a single
      request for fees.
- [ ] Pick the live federal rulemaking(s) on regulations.gov for Piece 4 in
      early April 2027.
- [ ] Choose the critical readings marked "a reading on…" in Weeks 8, 12, and
      15.
- [ ] Choose the local data story for Piece 1.
- [ ] Set the classroom location and office hours.
- [ ] Decide how students get portfolio repositories (GitHub Classroom or self-created) and how the Piece 2 recording is uploaded.
- [ ] Decide the final-project rubric.
- [ ] Decide the handout rules that the design does not yet state: asking
      before submitting an op-ed or testifying for real; no requests to the
      Sheriff or District Attorney; no deposits without approval.
