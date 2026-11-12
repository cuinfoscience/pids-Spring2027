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
**values** (openness, oversight, ownership) push back, and they last only when
they are built into an **installed base** of identifiers, records, access
tiers, retention rules, and pathways to remedy. The course teaches this
through four **professional lineages** that have already solved versions of the
problem: journalism, law, assurance (accounting and engineering, taught
together), and planning. Each lineage is a three-week module. Each module ends
in one **portfolio piece**: a technical artifact plus a public text written in
the genre that the lineage uses to reach the public (an op-ed, testimony, a
report, and a public comment). The final project takes one piece deeper and
recasts it in a new genre.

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
   report, and public comment.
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
| **M3** | 9–10, 12 | Assurance (accounting + engineering) | Exemption (audit-washing) → Oversight (verification) | **Report** | Piece 3 |
| **M4** | 13–15 | Planning | Erosion → Ownership | **Public comment** | Piece 4 |
| Closing | 16 | | Limits of the framework | | Final project |

Week 11 is spring break. Module 3 straddles it on purpose: students do the
audit before the break and write the report after it.

## Weekly rhythm

- **Tuesday: ideas.** Lecture, case discussion, and the week's paired
  readings: a framing reading and a critical reading. A US case and a non-US
  counter-case.
- **Thursday: lab.** Hands-on work that follows a tutorial in the course
  textbook, or a genre workshop. The last Thursday of each module is a
  **studio** for the portfolio piece.

## Case design

Every module has three kinds of case:

- a national **anchor** case that teaches the method on well-documented public
  data;
- a **non-US counter-case** that tests the framework somewhere else; and
- a **local case**, which the portfolio piece uses.

Each module brings a new case, so students build range across the term; the
final project lets them go deep on one. In Module 4 the case the piece uses is
labeled the **policy case** (a federal dataset at risk and a live federal
rulemaking), because Piece 4 works with federal data and a federal rulemaking.

The three speculative cases in Keegan (2026) are distributed across the
modules: *mining municipal archives* (Case 1) anchors Modules 1 and 2;
*supporting worker observatories* (Case 2) anchors Module 3; *sustaining
archives in the Anthropocene* (Case 3) anchors Module 4.

# 5. Week-by-week schedule

"Ch" refers to chapters of the companion textbook (Section 8). The book is
thematic, so chapters are assigned out of order.

## Opening: the contested public interest

### Week 1

**Thu Jan 7: What is "the public interest," and who gets to say?**
Course overview; the portfolio and final project; the term's emancipatory and
exclusionary histories.
Cases: Robert Moses and urban renewal (US); Aadhaar (India, non-US).
Read: Ch 1 (Introduction). Washington and Cheung (2024), "Towards defining the
public interest in technology" (framing); Stapleton et al. (2022), "Who has an
interest in 'public interest technology'?" (critical).
Before Week 2: complete the setup handout.

### Week 2

**Tue Jan 12: Public interest data infrastructuring.**
The three pressures, the three values, the installed base, and the five
lineages.
Read: Ch 2 (The Installed Base). Keegan (2026), "Public interest data
infrastructuring," introduction through the framework (framing); Plantin,
Lagoze, Edwards, and Sandvig (2016), "Infrastructure studies meet platform
studies" (supplementary).

**Thu Jan 14: Lab: first request, first pull request.**
Public interest technology and data for good, briefly (GetCalFresh, US;
Ushahidi, Kenya, non-US). Lab: git, GitHub, Quarto; the Wikimedia pageviews
API; a minimum viable installed base. Open an introduction pull request to the
course repository.
Read: Ch 11 (PIT and Data for Good). McGuinness and Schank (2021), *Power to
the Public*, selections (framing); Aula and Bowles (2023), "Stepping back from
data and AI for good" (critical); Gray and Suri (2019), *Ghost Work*,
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
Who can observe? API shutdowns, paywalls, retired datasets; when *not* collecting
is legitimate. Journalism's watchdog role, verification, and provenance.
Read: Ch 3 (enclosure), Ch 6 (Journalism).
Bruns (2019), "After the APIcalypse" (framing); Zong and Matias (2024), "Data
refusal from below" (critical); Keegan (2026), "Journalism" (supplementary).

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
Read: Ch 3 (openness). Keegan (2026),
"Openness" and Case 1, "Mining municipal archives."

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
Cases: op-eds by Emily Bender, Meredith Broussard, or Deborah Raji (US); an
op-ed from *The Continent* or *Rest of World* (non-US).
Read: Ch 14 (Op-Eds). The OpEd Project handbook, selections (framing); Tressie
McMillan Cottom, *Thick*, selections (critical).

**Thu Feb 4: Studio: Piece 1.**

**Piece 1 due Fri Feb 5, 11:59 pm.**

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
Legal carve-outs, trade secrecy, terms of service as regulation, the CFAA's
chilling effect. Public interest lawyering and its two tiers.
Read: Ch 4 (exemption), Ch 7 (Law). Pasquale
(2016), *The Black Box Society*, selections (framing); Eubanks (2018),
*Automating Inequality*, introduction and Allegheny chapter (critical);
Albiston (2017), "Public interest law organizations and the two-tier system of
access to justice" (supplementary).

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
Read: Ch 4 (oversight). Nielsen and Albiston
(2006), "The organization of public interest practice" (critical); SyRI
judgment, selections; Amnesty International (2021), "Xenophobic Machines"
(supplementary).

**Thu Feb 18: Lab: from released PDFs to a table.**
Extract tables and text from records the county released through its Public
Records Archive; log which CORA exemptions were cited and how often; draft a
remedy and escalation ledger. (The lab teaches the ledger; Piece 2 does not
require one.)

### Week 8

**Tue Feb 23: Testimony, and studio for Piece 2.**
Written versus oral testimony; the timed statement and the written addendum;
anticipating questions; the format of a public hearing. Practice delivery in
small groups.
Cases: Frances Haugen's 2021 Senate testimony (US); civil society submissions
during the EU AI Act negotiations (non-US).
Read: Ch 17 (Testimony). Haugen (2021), Senate Commerce Committee testimony
(framing); a reading on the limits of whistleblower testimony (critical).

**Thu Feb 25: No class (Midsemester Reading Day).** Use the day to finish Piece 2.

**Piece 2 due Fri Feb 26, 11:59 pm.**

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
Independence, standards, disclosure; what Enron and Arthur Andersen teach;
audits as accountability theater.
Read: Ch 8 (Accounting and Auditing). Raji et al. (2020), "Closing the AI
accountability gap" (framing); Goodman and Trehu (2023), "AI audit-washing and
accountability" (critical); Buolamwini and Gebru (2018), "Gender Shades"; Baker
(2005), "What is the meaning of 'the public interest'?" (supplementary).

**Thu Mar 4: Lab: a disaggregated audit.**
`fairlearn` and `scikit-learn` on a Colorado `folktables` task; metrics by
intersectional group; an audit manifest, thresholds, and a changelog.

### Week 10

**Tue Mar 9: Engineering's duty to the public; procurement as governance.**
Safety codes, normalization of deviance, incident review; worker observatories
as counter-records; GovTech, civic tech, and procurement clauses.
Read: Ch 10 (Engineering), Ch 12 (GovTech and Civic Tech). Petroski (1992),
*To Engineer Is Human*, selections, or Vaughan (1996) on normalization of
deviance (framing); Miceli, Posada, and Yang (2022), "Studying up machine
learning data" (critical); Bharosa (2022), "The rise of GovTech"; Taylor
(2021), "Public actors without public values"; Keegan (2026), Case 2
(supplementary).

**Thu Mar 11: Lab: test the audit.**
Shape, range, and regression tests on a fixture; deliberately introduce a bug;
continuous integration; a post-incident review. (The lab teaches tests and
continuous integration; Piece 3 does not require them.)

### Week 11: Spring Break (no class, March 16 and 18)

### Week 12

**Tue Mar 23: The report.**
Executive summaries; methods transparency; recommendations; reports that inform
versus reports that mobilize; naming the body that can act.
Cases: an AI Now Institute or Data & Society report (US); an Access Now,
Derechos Digitales, or Paradigm Initiative report (non-US).
Read: Ch 15 (Reports). *The Data Journalism Handbook* (Gray and Bounegru,
eds.), selections (framing); a reading on the "report and forget" cycle
(critical).

**Thu Mar 25: Studio: Piece 3.**

**Piece 3 due Fri Mar 26, 11:59 pm.**

## Module 4: Planning

*Pressure → value:* erosion → ownership (stewardship, collective governance,
sovereignty, and refusal).
*Anchors:* federal environmental and public health dataset removals and the
volunteer preservation response (EDGI, DataRefuge, and successors) (US);
federal research infrastructure in Boulder (NOAA, NIST, NCAR). *Counter-cases:*
Māori data sovereignty (Te Mana Raraunga), the CARE Principles, and First
Nations OCAP principles (non-US). *Refusal case:* the Stop LAPD Spying
Coalition's "Algorithmic Ecology" (US). *Policy case:* a federal dataset at
risk and a live federal rulemaking on regulations.gov (Keegan 2026, Case 3).

### Week 13

**Tue Mar 30: Erosion and the planner's conscience.**
Link rot, dataset deprecation, project time versus infrastructure time; advocacy
planning; who was missing from the room.
Read: Ch 5 (erosion), Ch 9 (Planning). Davidoff
(1965), "Advocacy and pluralism in planning" (framing); Denton et al. (2021),
"On the genealogy of machine learning datasets" (critical); Gebru et al.
(2021), "Datasheets for datasets"; Gaffney and Matias (2018), "Caveat emptor";
Keegan (2026), Case 3 (supplementary).

**Thu Apr 1: Lab: an erosion audit of a federal dataset.**
A link-rot audit; recovery with the Wayback Machine; a datasheet; a
stakeholder map.

### Week 14

**Tue Apr 6: Ownership, sovereignty, and refusal.**
Data trusts; stewardship obligations; Indigenous data sovereignty as a
foundational challenge to the installed base; refusal as design; data justice.
Read: Ch 5 (ownership), Ch 13 (Critical Data
Studies, Data Justice, and Refusal). D'Ignazio and Klein (2020), *Data
Feminism*, selections (framing); Carroll et al. (2020), "The CARE Principles
for Indigenous Data Governance" (critical); Taylor (2017), "What is data
justice?"; Garcia et al. (2022), "No!" (supplementary).

**Thu Apr 8: Lab: stewardship plan or refusal specification.**
A category audit of a classification schema; a refusal specification; tiered
access with a threat model; retention, custody, and wind-down.

### Week 15

**Tue Apr 13: The public comment.**
Notice-and-comment rulemaking; the substantive comment standard; the
regulations.gov API; reading a proposed rule for its questions.
Read: Ch 18 (Public Comments). A guide to effective public comment (framing); a
reading on mass comment campaigns and who is heard (critical).

**Thu Apr 15: Studio: Piece 4.**

**Piece 4 due Fri Apr 16, 11:59 pm.**

## Closing

### Week 16

**Tue Apr 20: The limits of the framework.**
Realist, critical, libertarian, positivist, and pessimist critiques of public
interest data infrastructuring. US-centrism; records over refusal; labor; the
state as partner and threat.
Read: Ch 20 (The Limits of the Framework). Keegan (2026), "Anticipating
critiques" and "Discussion" (framing); one critical reading the class selects
in Week 15.

**Thu Apr 22: Book showcase and final studio.**
Each student presents their contributions to the textbook: what they changed,
why, and what the book still gets wrong. Graduate students also present their
major chapter revision.

**Final project due Thu Apr 29, 11:59 pm.** One piece, deepened and recast in a
new genre.

# 6. Assessment

| Component | Weight | Due |
|---|---|---|
| Participation (including book contributions) | 15% | Throughout |
| Piece 1: Journalism / Op-ed | 15% | Fri Feb 5 |
| Piece 2: Law / Testimony | 15% | Fri Feb 26 |
| Piece 3: Assurance / Report | 15% | Fri Mar 26 |
| Piece 4: Planning / Public comment | 15% | Fri Apr 16 |
| Final project | 25% | Thu Apr 29 |

All deadlines are 11:59 pm Mountain Time. There is no midterm and no final
exam.

## Participation (15%)

- **Attendance and discussion.** Attendance is required, because the course
  depends on cumulative, hands-on practice in labs, case discussions, and
  writing workshops. Tell the instructor by e-mail when you will miss class.
- **Thursday labs.** Commit lab work to your repository. Labs are graded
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
| 3. Assurance | Run a disaggregated audit with a manifest and thresholds | Report section of about 2,000 words with an executive summary, methods, findings, and recommendations, addressed to a named body that can act |
| 4. Planning | Evaluate the erosion of a federal dataset and write a stewardship plan or a refusal specification | Substantive public comment on a live federal rulemaking, ready to submit on regulations.gov |

Labs may teach ledgers, tests, and continuous integration; these are not piece
requirements. Each piece's README discloses any AI use (Section 7).

## Final project (25%)

Choose one of your four pieces and take it further:

- **Deepen** the analysis: new data, a second jurisdiction, a comparison with
  the counter-case, or a fix for gaps you found.
- **Recast** it in a different genre from the one you used (for example, turn
  the Piece 3 audit into an op-ed, or the Piece 2 records into a report).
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
pull requests and public texts submitted to outlets, hearings, or rulemakings
are public), and the CU Boulder required statements (accommodations, honor
code, classroom behavior, harassment and discrimination, religious observance,
preferred names and pronouns) are as stated in the syllabus. Under the AI
policy, students disclose any AI use in the piece or deliverable where it
occurred, including the tool and its purpose; **the piece's README** is the
place for this disclosure.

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
| Opening | 1 | Ch 1 |
| Opening | 2 | Tue: Ch 2; Thu: Ch 11 |
| M1 Journalism | 3 | Ch 3 (enclosure), Ch 6 |
| M1 Journalism | 4 | Ch 3 (openness) |
| M1 Journalism | 5 | Ch 14 |
| M2 Law | 6 | Ch 4 (exemption), Ch 7 |
| M2 Law | 7 | Ch 4 (oversight) |
| M2 Law | 8 | Ch 17 |
| M3 Assurance | 9 | Ch 8 |
| M3 Assurance | 10 | Ch 10, Ch 12 |
| M3 Assurance | 12 | Ch 15 |
| M4 Planning | 13 | Ch 5 (erosion), Ch 9 |
| M4 Planning | 14 | Ch 5 (ownership), Ch 13 |
| M4 Planning | 15 | Ch 18 |
| Closing | 16 | Ch 20 |

Each pressure-and-value chapter (Ch 3, 4, 5) is read in two sittings within
its module: the pressure first, the value later. Ch 16 (Research Proposals) and
Ch 19 (Archival Deposits) are not assigned in the schedule.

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
- [ ] Pick the live federal rulemaking(s) on regulations.gov for Piece 4 in
      early April 2027.
- [ ] Choose the critical readings marked "a reading on…" in Weeks 8, 12, and
      15.
- [ ] Choose the published finding(s) or local data story students may
      reproduce for Piece 1.
- [ ] Set the classroom location and office hours.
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
- [ ] Resolve the syllabus's statement that the textbook's "parts follow the
      course modules"; the book is now thematic and assigned out of order.
- [ ] Decide the handout rules that the design does not yet state: asking
      before submitting an op-ed or testifying for real; no requests to the
      Sheriff or District Attorney.
