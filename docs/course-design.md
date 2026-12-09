---
title: "Course Design Specification"
subtitle: "INFO 4871/5871 Public Interest Data Science, Spring 2027"
bibliography: ../references.bib
---

This document expands the syllabus into a working design for the course. The syllabus (`syllabus/syllabus.tex`) is canonical: where this file, the slide outlines (`slides/`), the handouts (`handouts/`), or the site pages disagree with it, the syllabus wins. Change the syllabus first, then update this file, then propagate to the slides, handouts, and site. The companion textbook ([Public-Interest-Data-Science-Book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book)) is organized thematically and is assigned out of order (Section 8).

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
| Shared project | The Colorado Environmental Data Hub, a CUPIDS Lab repository: [CUPIDS-Lab/co-water-data](https://github.com/CUPIDS-Lab/co-water-data) |

Dates come from the CU Boulder Spring 2027 Main Campus Academic Calendar (Registrar). Re-check them before the term starts.

# 2. Design in one paragraph

The course is built on the framework in Keegan (2026), "Public interest data infrastructuring." Three **pressures** (enclosure, exemption, erosion) narrow the public's capacity to observe and govern data-intensive systems. Three **values** (openness, oversight, ownership) push back, and they last only when they are built into an **installed base** of identifiers, records, access tiers, retention rules, and pathways to remedy. The course teaches this through four **professional lineages** that have already solved versions of the problem: journalism, law, assurance (accounting and engineering, taught together), and planning. Each lineage is a three-week module. Each module ends in one **portfolio piece**: a technical artifact plus a public text written in the genre that the lineage uses to reach the public (an op-ed, testimony, an audit, and a proposal). The final project takes one piece deeper and recasts it in a new genre.

The course takes up these questions in one domain: the **environment**. Every reading, case, and lab is about environmental data (water, air, snow, climate, and land). The opening adds two first moves of public interest data work next to the framework: **data rescue** (copying public data before it disappears) and **data liberation** (turning data that is technically public into data that people can use). Scholarly framing and critical readings stay where no environmental reading teaches the same idea; every case, supplementary reading, and other framing reading is environmental.

One real project runs through the term: the **Colorado Environmental Data Hub** (the `co-water-data` repository, Section 4). Each module adds one kind of work on it: students **collect** in journalism, **document** in law, **verify** in assurance, and **sustain** in planning, and the final project **applies** it. Every piece uses the Hub's data, and students contribute to the Hub through pull requests.

# 3. Learning objectives

By the end of the course, students will be able to:

1. **Diagnose** a data-governance problem in terms of enclosure, exemption, and erosion, and identify which elements of the installed base (linkability, interpretability, continuity, safe scrutiny, authority, remedy) are missing.
2. **Borrow** the methods of a public interest profession (journalism, law, accounting, engineering, planning) and name the limits of that borrowing.
3. **Execute** the technical work of public interest data science on a shared, real data project: collecting data responsibly, documenting it, verifying it against its sources, and sustaining it (in this course: reproducing a published finding, requesting and extracting public records, auditing an agency's data product, auditing link rot, documenting a dataset, and designing tiered access or a refusal specification).
4. **Write** for non-academic audiences in four genres: op-ed, testimony, audit, and proposal.
5. **Critique** their own interventions: whose interests they serve, whom they could harm, which communities were not consulted, and where the framework itself fails.

Graduate students (INFO 5871) also submit a **major revision of a chapter** of the course textbook (Section 6).

# 4. Structure: the module map

| Module | Weeks | Lineage | Hub work | Pressure → Value | Genre | Portfolio piece |
|---|---|---|---|---|---|---|
| Opening | 1–2 | (all) | Join | All six, introduced | | Setup and first Hub pull request |
| **M1** | 3–5 | Journalism | **Collect** | Enclosure → Openness | **Op-ed** | Piece 1 |
| **M2** | 6–8 | Law | **Document** | Exemption → Oversight (remedy) | **Testimony** | Piece 2 |
| **M3** | 9–10, 12 | Assurance (accounting + engineering) | **Verify** | Exemption (audit-washing) → Oversight (verification) | **Audit** | Piece 3 |
| **M4** | 13–15 | Planning | **Sustain** | Erosion → Ownership | **Proposal** | Piece 4 |
| Closing | 16 | | **Apply** | Limits of the framework | | Final project |

Week 11 is spring break. Module 3 straddles it on purpose: students run the audit before the break and write it up as an audit after it.

## The Hub through-line

The **Colorado Environmental Data Hub** ([CUPIDS-Lab/co-water-data](https://github.com/CUPIDS-Lab/co-water-data)) is an open-source CUPIDS Lab repository under the MIT License. As of December 2026 it has:

- a **catalog** of 56 Colorado environmental data sources (six themes: water, fire, wind, minerals, pollution, land use; three tiers: federal, state, local and regional), each with an `enclosure_flag`, an `erosion_flag`, and a `verification_status`, at `docs/planning/colorado_environmental_data_sources.json`;
- four **pipelines** under `pipelines/` that liberate Colorado water data into tidy, day-level CSV files with provenance: `reservoir-storage` (CO DWR/CDSS and Reclamation RISE), `streamflow` (USGS NWIS and CO DWR/CDSS), `snowpack` (NRCS SNOTEL and snow courses), and `climate-stations` (CO DWR/CDSS), on a shared library in `pipelines/_core/`;
- a **governance and responsible-data layer**: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `docs/governance/` (GOVERNANCE, CHARTER, ROLES), and `docs/responsible-data/` (INSTALLED-BASE, data card, data management plan, and checklists); and
- dated **quality audits** under `audits/`. The 2026-06-22 audit found that the reservoir pipeline's reconciliation was stubbed and failing while its documentation called it done, and that its output had impossible values.

The Hub's `docs/responsible-data/INSTALLED-BASE.md` already uses the course framework (the three pressures, the three values, and the six installed-base elements), so it is a Week 2 reading.

| Module | Hub work | Labs on the Hub | The piece's use of the Hub | Hub files to use as models |
|---|---|---|---|---|
| Opening | Join | Run a pipeline in demo mode; query the catalog; first pull request | (none) | `README.md`, `CONTRIBUTING.md`, `INSTALLED-BASE.md` |
| M1 Journalism | **Collect** | Reproduce a water story with a pipeline; a responsible collector for a catalog source | Piece 1 reproduces a shortlisted Colorado water story with Hub data and extends it with a second catalog source | per-pipeline `README.md` and provenance; the catalog's `enclosure_flag` |
| M2 Law | **Document** | A water-rights table from CDSS; tables from the class's CORA responses; a data dictionary and provenance file | Piece 2 documents water-rights records plus CORA responses as a table | `docs/reference/DATA-DICTIONARY.md`; per-pipeline `docs/data-dictionary.md` |
| M3 Assurance | **Verify** | Reconcile a pipeline against its source; range and regression tests; CI; a post-incident review | Piece 3 audits an agency's data product with Hub data | `audits/qa/`; per-pipeline reconciliation |
| M4 Planning | **Sustain** | Link-rot audit of the catalog; a datasheet; a category audit of the catalog's flags; tiered access; a stewardship plan | Piece 4 stewards an eroding catalog source, a new pipeline, or the Hub itself | `docs/responsible-data/data-card.md`, `data-management-plan.md`; `docs/governance/GOVERNANCE.md`; `docs/planning/ROADMAP.md` |
| Closing | **Apply** | Hub showcase | The final project applies the Hub to a public interest task | (all) |

**Scope.** Students work with the catalog and the four pipelines. The Hub's planned journalist-to-citation news corpus is **out of scope**: the Hub's `ROADMAP.md` blocks ingesting article text or journalist records until its codebook, fair-use review, and privacy gates are met. Reading a published news story to reproduce its finding (Piece 1) does not ingest it into the Hub.

**Contributions.** Students contribute through **pull requests to the Hub's repository**, under its `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `ROLES.md`, and `CODEOWNERS` review rules. These contributions replace the textbook contributions in participation. Pull requests are public. Students disclose any AI use in the pull request description (Section 7). A pull request counts when it is substantive and the student responds to its review, whether or not a maintainer merges it. How many pull requests are required is still to be decided (Section 9).

**Class CORA requests.** In Week 4, the class drafts a small number of shared CORA requests to water bodies, and the class files them by **Fri, Jan 29**. Agencies typically have 3 working days to respond and can extend by up to 7 more, so responses arrive by about Feb 12, before the Week 7 lab. **Teams of students** (about 3 to 5 each) file the requests **in their own names**, after the instructor approves each request's text. All students use the responses. The instructor decides each fee estimate case by case when it arrives; a team never pays a fee or a deposit without the instructor's approval. The target agencies are still to be decided (Section 9).

## Meeting format

Every meeting is a hybrid of two parts:

- **Seminar (about 30 minutes).** Discussion of the readings and the cases. Tuesday's seminar takes up the week's **framing** reading; Thursday's takes up the **critical** reading and the week's cases (a US case and a non-US counter-case).
- **Lab (about 45 minutes).** Hands-on work on the Hub that follows a tutorial in the course textbook or the Hub's documentation. Each lab runs in **two parts**: students start it on Tuesday and finish it on Thursday.

Before each Tuesday, students post a **reading response** (about 150 words) that the seminar draws on. Reading responses are graded complete/incomplete within participation (Section 6).

In the last week of each module, Tuesday's seminar is a **guest lecture** by a practitioner of the module's genre: a Colorado environmental journalist or editor (Week 5), a water lawyer or advocate who testifies (Week 8), a public auditor or environmental data journalist (Week 12), and a data steward, program officer, or planner (Week 15). Candidate guests are listed as leads in `docs/environmental-materials.md`; nobody has been contacted. Tuesday's lab becomes a **workshop** on the module's genre, and the meeting before the piece is due is a full **studio** (75 minutes) for the portfolio piece. In Week 8, the studio follows a 30-minute seminar on Tuesday, because Thursday is a reading day.

## Case design

Every module has three kinds of case:

- a national **anchor** case that teaches the method on well-documented public data;
- a **non-US counter-case** that tests the framework somewhere else; and
- a **Hub case**: the part of the Hub that the portfolio piece uses.

All cases are environmental. The anchors and counter-cases give range across the term; the Hub cases give depth in one place. Some modules also add a **local case** from Colorado news coverage (for example, Colorado's public health laboratory in Module 3). The December 2026 environmental cases replaced earlier non-environmental ones:

| Module | Earlier cases | Environmental cases |
|---|---|---|
| Opening | Robert Moses; Aadhaar; GetCalFresh; Ushahidi | Hetch Hetchy; the Narmada dams; EDGI, DataRefuge, and the 2025 screening-tool rescue; Canada's science library closures; Boulder's federal climate labs |
| M1 Journalism | "Machine Bias" and its rejoinder; the Pegasus Project; Reddit and Pushshift; DSA Article 40 | "Sacrifice Zones" and the limits of industry self-reports; "Green Blood"; PurpleAir's API pricing; US embassy air-quality feeds and China |
| M2 Law | *Sandvig v. Barr*; Allegheny; SyRI; Haugen testimony; EU AI Act submissions | the 2005 fracking exemption; Colorado's lawsuit over air pollution records; *Urgenda*; Chile's Water Code; a Boulder County wildfire records story; LeeAnne Walters's Flint testimony; the Inuit petition |
| M3 Assurance | NYC Local Law 144; the EU AI Act; the Colorado AI Act; Canada's Directive; worker observatories | Volkswagen diesel emissions; rainforest carbon offsets; Colorado's public health lab; Flint; Walkerton; Public Lab; Safecast; Cañon City tap-water testing |
| M4 Planning | EDGI and DataRefuge; Stop LAPD Spying | the Colorado River's post-2026 guidelines; Boulder's federal research infrastructure; Cape Town's "Day Zero"; Te Awa Tupua; Standing Rock; tribal water access in Colorado |

The three speculative cases in Keegan (2026) are read across the modules: *mining municipal archives* (Case 1) in Module 1; *supporting worker observatories* (Case 2) in Module 3; *sustaining archives in the Anthropocene* (Case 3) in Module 4.

# 5. Week-by-week schedule

"Ch" refers to chapters of the companion textbook (Section 8). The book is thematic, so chapters are assigned out of order. Other readings are cited from the course bibliography, `references.bib` at the root of the repository (the syllabus prints the same entries in full with biblatex). Each meeting lists its seminar (about 30 minutes), its lab, workshop, or studio (about 45 minutes, or the full 75 minutes for a studio), its readings, and anything due. A reading response (about 150 words) is due before every Tuesday class. Readings marked "case" are short case materials for the seminar, often news stories; candidate replacements and extras are in `docs/environmental-materials.md`. "Selections" means the instructor chooses the pages.

## Opening: The Contested Public Interest, Rescue, and Liberation

### Week 1

**Thu, Jan 7: What is "the public interest," and who gets to say?**

- *Seminar (30 min):* course overview; the portfolio, the Hub, and the final project; the term's emancipatory and exclusionary histories. **Cases:** the Hetch Hetchy dam (US); the Narmada dams (India).
- *Lab (45 min):* start the setup handout: Python, `uv`, Jupyter, git, GitHub, and Quarto; clone the Hub and run one pipeline in demo mode.
- *Read:*
    - Ch 1
    - [@washington2024defining] (framing)
    - [@stapleton2022who] (critical)
    - [@righter2005battle], selections (case)
    - [@roy1999greater] (case)
- *Due before Week 2:* complete the setup handout.

### Week 2

**Tue, Jan 12: Public interest data infrastructuring.**

- *Seminar (30 min):* three pressures, three values, the installed base, and five lineages; environmental data as infrastructure.
- *Lab (45 min):* part 1: first request. Load the Hub's source catalog; find a source's enclosure and erosion flags; make a first request to one source's API.
- *Read:*
    - Ch 2
    - [@keegan2026public], introduction through the framework (framing)
    - [@edwards2010vast], selections (supplementary)
    - [@waterdesk2020colorado] (Hub case)
    - Hub: `README.md` and `docs/responsible-data/INSTALLED-BASE.md`
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 14: Data rescue and data liberation.**

- *Seminar (30 min):* two opening moves. *Rescue*: copying public data before it disappears. *Liberation*: turning data that is technically public into data that people can use. Who does this work, for whom, and what it leaves out. **Cases:** EDGI and DataRefuge, and the rescue of federal environmental screening tools after their removal in 2025 (US); the closure of Canada's federal science libraries (non-US); the threat to Boulder's federal climate labs (local).
- *Lab (45 min):* part 2: rescue and liberate. Capture an at-risk source from the Hub's catalog with the Wayback Machine. Read the Hub's contributing guide, code of conduct, and roles; claim a first issue and open a first pull request to the Hub.
- *Read:*
    - [@walker2018practicing] (framing)
    - [@dillon2017environmental]
    - [@aula2023stepping] (critical)
    - [@vera2019when] (supplementary)
    - [@edgi2025climate] and [@pedp2025data] (case)
    - [@dudley2014federal] (case)
    - [@stephenson2025noaa] (case)

## Module 1: Journalism

- *Hub work:* collect.
- *Pressure → value:* Enclosure → openness.
- *Anchor:* ProPublica, "Sacrifice Zones" (US).
- *Counter-cases:* Forbidden Stories' "Green Blood" cross-border collaboration on mining; US embassy air-quality feeds and China's PM2.5 monitoring.
- *Enclosure case:* PurpleAir's API pricing (US).
- *Hub case:* Colorado water stories that cite sources in the Hub's catalog (the instructor's shortlist), and the catalog's sources flagged for enclosure (login-gated, vendor-mediated, or available only by records request).

### Week 3

**Tue, Jan 19: Enclosure and the watchdog.**

- *Seminar (30 min):* who can observe? API shutdowns, paywalls, retired datasets, and when *not* collecting is legitimate. Journalism's watchdog role, verification, and provenance.
- *Lab (45 min):* reproduce a Colorado water story, part 1: choose a story from the shortlist; pull its data with a Hub pipeline and reproduce its headline number.
- *Read:*
    - Ch 3 (enclosure), Ch 6
    - [@bruns2019apicalypse] (framing)
    - [@younes2021poison] and [@younes2021how] (framing)
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 21: Critique: self-reported data and data refusal.**

- *Seminar (30 min):* the limits of the industry self-reports that "Sacrifice Zones" rests on, and data refusal from below. **Case:** Forbidden Stories' "Green Blood" (non-US).
- *Lab (45 min):* reproduce a Colorado water story, part 2: document where your numbers diverge from the story's and why.
- *Read:*
    - [@zong2024data] (critical)
    - [@demarchi2006assessing] (critical)
    - [@forbiddenstories2019green] (case)
    - [@mullane2026colorado] (Hub case)

### Week 4

**Tue, Jan 26: Openness: posting is not publishing.**

- *Seminar (30 min):* licensing as governance; what makes a public dataset reusable; agency data portals versus records available only by request.
- *Lab (45 min):* a responsible collector, part 1: `robots.txt`, terms of service, API keys, and rate limiting, on a source from the Hub's catalog.
- *Read:*
    - Ch 3 (openness)
    - [@keegan2026public], "Openness" and Case 1, "Mining municipal archives"
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 28: Enclosure cases.**

- *Seminar (30 min):* **Cases:** PurpleAir's API pricing (US); US embassy air-quality feeds and China's PM2.5 monitoring (non-US).
- *Lab (45 min):* a responsible collector, part 2: collect a second catalog source to extend your Piece 1 finding, with a provenance file. Preview Module 2: draft the class's CORA requests to water bodies.
- *Read:*
    - [@purpleair2023api] (case)
    - [@jha2022us] (case)
- *Due:* **class CORA requests filed, Fri, Jan 29**, so responses arrive before Week 7.

### Week 5

**Tue, Feb 2: The op-ed, with a guest.**

- *Seminar (30 min):* **guest lecture** by a Colorado environmental journalist or editor. Hook, nut graf, argument, and ask; pitching; local outlets and who covers water; who gets published where. **Cases:** an op-ed by a Colorado air-quality scientist (US); an op-ed on Africa's air-pollution data gap (non-US).
- *Workshop (45 min):* outline and pitch your Piece 1 op-ed.
- *Read:*
    - Ch 14
    - [@opedprojectndoped] (framing)
    - [@mcmillancottom2019thick], selections (critical)
    - [@shearston2025colorado] (case)
    - [@wichmann2016africa] (case)
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 4: Studio: Piece 1.**

- *Studio (75 min):* finish Piece 1.
- *Due:* **Piece 1, Fri, Feb 5, 11:59 p.m.**

## Module 2: Law

- *Hub work:* document.
- *Pressure → value:* Exemption → oversight as rights, duties, and remedy.
- *Anchors:* the 2005 exemption of hydraulic fracturing from the Safe Drinking Water Act (US); Colorado's lawsuit against the EPA over public access to air pollution records (US).
- *Counter-cases:* *Urgenda v. the Netherlands*; Chile's Water Code, which made water rights private property, and its 2022 reform.
- *Hub case:* Colorado water law as data: water rights, decrees, and administrative calls in Colorado's Decision Support Systems (CDSS and HydroBase), plus the responses to the class's CORA requests. The request and response metadata (dates, outcomes, exemptions cited, fees) is data too.

### Week 6

**Tue, Feb 9: Exemption: who must answer?**

- *Seminar (30 min):* legal carve-outs, trade secrecy, and self-reporting regimes; the public trust doctrine; public interest lawyering and its two tiers.
- *Lab (45 min):* part 1: a water-rights table in SQLite from CDSS: rights, decrees, priority dates, and structures.
- *Read:*
    - Ch 4 (exemption), Ch 7
    - [@pasquale2015black], selections (framing)
    - [@sax1970public] (supplementary)
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 11: Critique: who bears the harm?**

- *Seminar (30 min):* environmental racism and the data that exposed it. **Cases:** the 2005 fracking exemption; Colorado's lawsuit over air pollution records (US).
- *Lab (45 min):* part 2: an evidence ledger for one water right or administrative call: what you know, from where, and what you cannot learn.
- *Read:*
    - [@ucc1987toxic] (critical)
    - [@congress2005energy], section 322, and [@wiseman2009untested] (case)
    - [@coloradosun2023colorado] (case)
    - [@warren2025requestatlas] (supplementary)

### Week 7

**Tue, Feb 16: Oversight as remedy.**

- *Seminar (30 min):* routine auditability versus episodic audits; escalation pathways; discovery; courts as overseers of the state.
- *Lab (45 min):* part 1: extract tables and text from the responses to the class's CORA requests.
- *Read:*
    - Ch 4 (oversight)
    - [@urgenda2019], selections (case)
    - [@bauer2004siren], selections (supplementary)
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 18: Critique: who practices public interest law.**

- *Seminar (30 min):* **Cases:** *Urgenda v. the Netherlands*; Chile's Water Code and its 2022 reform (non-US); records-based reporting on a Boulder County wildfire (local).
- *Lab (45 min):* part 2: a data dictionary and a provenance file for your table, modeled on the Hub's; log the CORA exemptions cited.
- *Read:*
    - [@nielsen2006organization] (critical)
    - [@herrick2026boulder] (case)

### Week 8

**Tue, Feb 23: Testimony, with a guest, and studio for Piece 2.**

- *Seminar (30 min):* **guest lecture** by a water lawyer or advocate who testifies. Written and oral testimony; the timed statement and the written addendum; anticipating questions; the format of a public hearing. **Cases:** LeeAnne Walters's 2016 House testimony on Flint (US); the Inuit petition to the Inter-American Commission on Human Rights (non-US).
- *Studio (45 min):* Piece 2. Practice delivery in small groups.
- *Read:*
    - Ch 17
    - [@house2016examining], testimony of LeeAnne Walters (framing)
    - [@nixon2011slow], selections (critical)
    - [@wattcloutier2005petition], summary (case)
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 25: No class: Midsemester Reading Day.**

- *Due:* **Piece 2, Fri, Feb 26, 11:59 p.m.**

## Module 3: Assurance

- *Hub work:* verify.
- *Pressure → value:* Exemption through audit-washing → oversight through independent verification, testing, and incident learning.
- *Anchors:* Volkswagen's diesel emissions and the independent road tests that exposed them (US); the Flint water crisis (US); Public Lab and civic monitoring after the 2010 Gulf oil spill (US).
- *Counter-cases:* the verification of rainforest carbon offsets; the Walkerton, Ontario, water contamination and its public inquiry (Canada); Safecast's radiation monitoring after Fukushima (Japan).
- *Local cases:* data manipulation at Colorado's public health laboratory; residents' own tap-water testing in Cañon City.
- *Hub case:* an agency's data product (for example, a basin snowpack report or a drought declaration), audited with Hub data. The Hub's own quality audits, which found a reconciliation that its documentation called done but that was stubbed, are the model.

### Week 9

**Tue, Mar 2: Accounting's public interest mandate, and audit-washing.**

- *Seminar (30 min):* independence, standards, and disclosure; what Enron and Arthur Andersen teach; audits as accountability theater; disputes over how to measure snowpack.
- *Lab (45 min):* a disaggregated audit, part 1: reconcile a Hub pipeline against its agency source; break the differences down by basin, network, and decade.
- *Read:*
    - Ch 8
    - [@raji2020closing] (framing)
    - [@oyler2015artificial] (method model)
    - [@zou2021unwatched], selections
    - [@baker2005what] (supplementary)
    - [@waterdesk2025scientists] (Hub case)
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 4: Critique: audit-washing.**

- *Seminar (30 min):* **Cases:** Volkswagen's diesel emissions (US); rainforest carbon offsets (non-US); Colorado's public health laboratory (local).
- *Lab (45 min):* a disaggregated audit, part 2: an audit manifest, thresholds, and a changelog.
- *Read:*
    - [@goodman2022ai] (critical)
    - [@thompson2014inuse], executive summary (case)
    - [@west2023action] (case)
    - [@greenfield2023revealed] (supplementary)
    - [@cpr2025culture] (case)

### Week 10

**Tue, Mar 9: Engineering's duty to the public.**

- *Seminar (30 min):* safety codes, normalization of deviance, and incident review. **Cases:** the Flint water crisis (US); Walkerton, Ontario (non-US).
- *Lab (45 min):* test the audit, part 1: shape, range, and regression tests; screen impossible values; a deliberate bug.
- *Read:*
    - Ch 10
    - [@petroski1992engineer], selections, or [@vaughan1996challenger], selections (framing)
    - [@hannaattisha2016elevated] (case)
    - [@oconnor2002report], summary (case)
    - [@keegan2026public], Case 2 (supplementary)
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 11: Counter-records and civic technoscience.**

- *Seminar (30 min):* GovTech, civic tech, and community monitoring; who gets to produce official data, and what happens when residents produce their own. **Cases:** Public Lab after the Gulf oil spill (US); Safecast after Fukushima (non-US); tap-water testing in Cañon City (local).
- *Lab (45 min):* test the audit, part 2: continuous integration in the Hub; a post-incident review of one of the Hub's quality audits.
- *Read:*
    - Ch 12
    - [@miceli2022studying] (critical)
    - [@bharosa2022rise]
    - [@taylor2021public] (supplementary)
    - [@wylie2014institutions] (case)
    - [@brown2016safecast] (case)
    - [@coloradosun2026whos] (case)

### Week 11

**Mar 16 and 18: Spring Break: no class.**

### Week 12

**Tue, Mar 23: The audit, with a guest.**

- *Seminar (30 min):* **guest lecture** by a public auditor or an environmental data journalist. The audit as a public document: scope, criteria, evidence, findings, an overall opinion, and the response of the audited party; independence; audits that verify versus audits that wash; naming the body that can act. **Cases:** a GAO audit of state drinking-water data (US); a European Court of Auditors audit of water use in agriculture (non-US).
- *Workshop (45 min):* draft the scope, criteria, and opinion of your Piece 3 audit. Practice on a local claim: Boulder's reported cut in greenhouse gas emissions.
- *Read:*
    - Ch 8 (the audit), Ch 15 (writing for a named body)
    - [@gao2011drinking] (framing)
    - [@eca2021sustainable] (case)
    - [@power1997audit], selections (critical)
    - [@testa2025boulder] (case)
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 25: Studio: Piece 3.**

- *Studio (75 min):* finish Piece 3.
- *Due:* **Piece 3, Fri, Mar 26, 11:59 p.m.**

## Module 4: Planning

- *Hub work:* sustain.
- *Pressure → value:* Erosion → ownership: stewardship, collective governance, sovereignty, and refusal.
- *Anchors:* the Colorado River and its post-2026 operating guidelines (US); federal research infrastructure in Boulder (NOAA, NIST, NCAR) and the threats to it (US).
- *Counter-cases:* Cape Town's 2018 "Day Zero" water crisis (South Africa); Māori data sovereignty (Te Mana Raraunga) and the Te Awa Tupua (Whanganui River) settlement, the CARE Principles, and First Nations OCAP principles.
- *Refusal case:* the Standing Rock water protectors and the Dakota Access Pipeline (US).
- *Hub case:* your choice of a catalog source that is eroding (for example, USGS's retirement of its legacy NWIS web pages and APIs), a catalog source that has no Hub pipeline yet, or the Hub itself.

### Week 13

**Tue, Mar 30: Erosion and the planner's conscience.**

- *Seminar (30 min):* link rot, dataset deprecation, and infrastructure time; advocacy planning; who was missing from the room. **Case:** the Colorado River (US).
- *Lab (45 min):* an erosion audit of the Hub's catalog, part 1: a link-rot audit of the catalog's links; recovery with the Wayback Machine.
- *Read:*
    - Ch 5 (erosion), Ch 9
    - [@davidoff1965advocacy] (framing)
    - [@gebru2021datasheets]
    - [@nost2021visualizing]
    - [@reclamation2026post], executive summary, and [@mullane2026antiquated] (case)
    - [@kuhn2019science], selections (supplementary)
    - [@keegan2026public], Case 3 (supplementary)
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 1: Critique: the genealogy of datasets.**

- *Seminar (30 min):* **Cases:** the threats to Boulder's federal research infrastructure (US); Cape Town's "Day Zero" (non-US).
- *Lab (45 min):* part 2: a datasheet for your Piece 4 choice, modeled on the Hub's data card; a stakeholder map.
- *Read:*
    - [@denton2021genealogy] (critical)
    - [@stephenson2026nsf] (case)
    - [@millington2021day] (case)

### Week 14

**Tue, Apr 6: Ownership, sovereignty, and refusal.**

- *Seminar (30 min):* data trusts and stewardship obligations; Indigenous data sovereignty as a foundational challenge to the installed base; refusal as design; data justice.
- *Lab (45 min):* part 1: a category audit of the catalog's themes and enclosure and erosion flags; tiered access with a threat model, using the Hub's governance tiers.
- *Read:*
    - Ch 5 (ownership), Ch 13
    - [@dignazio2020data], selections (framing)
    - [@taylor2017what]
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 8: Critique: Indigenous data governance and refusal.**

- *Seminar (30 min):* **Cases:** Māori data sovereignty (Te Mana Raraunga) and the Te Awa Tupua (Whanganui River) settlement, the CARE Principles, and First Nations OCAP principles (non-US); the Standing Rock water protectors (US); tribal water access in Colorado (local).
- *Lab (45 min):* part 2: a stewardship plan (retention, custody, and wind-down) or a refusal specification for your Piece 4 choice.
- *Read:*
    - [@carroll2020care] (critical)
    - [@garcia2020no] (supplementary)
    - [@odonnell2018creating] (case)
    - [@estes2019our], selections (case)
    - [@mullane2026lawmakers] (case)

### Week 15

**Tue, Apr 13: The proposal, with a guest.**

- *Seminar (30 min):* **guest lecture** by a data steward, a program officer, or a planner who funds or writes proposals. The proposal as a planning genre: aims, approach, budget, and a data management plan; who funds stewardship, and who decides what gets funded.
- *Workshop (45 min):* outline your Piece 4 proposal: aims, approach, and budget.
- *Read:*
    - Ch 16
    - [@michener2015ten] (framing)
    - [@frickel2010undone] (critical)
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 15: Studio: Piece 4.**

- *Studio (75 min):* finish Piece 4.
- *Due:* **Piece 4, Fri, Apr 16, 11:59 p.m.**

## Closing: Apply

### Week 16

**Tue, Apr 20: The limits of the framework.**

- *Seminar (30 min):* realist, critical, libertarian, positivist, and pessimist critiques; US-centrism; records over refusal; labor; the state as partner and threat; what the Hub leaves out.
- *Studio (45 min):* plan your final project.
- *Read:*
    - Ch 20
    - [@keegan2026public], "Anticipating critiques" and "Discussion" (framing)
    - one critical reading the class selects in Week 15
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 22: Hub showcase and final studio.**

- *Studio (75 min):* present your contributions to the Hub: what you changed, why, and what the Hub still gets wrong. Graduate students also present their chapter revision.

### Finals

- *Due:* **Final project, Thu, Apr 29, 11:59 p.m.** One piece, deepened and recast in a new genre: the Hub applied to a public interest task.

# 6. Assessment

| Component | Weight | Due |
|---|---|---|
| Participation (including Hub contributions) | 15% | Throughout |
| Piece 1: Journalism / Op-ed | 15% | Fri Feb 5 |
| Piece 2: Law / Testimony | 15% | Fri Feb 26 |
| Piece 3: Assurance / Audit | 15% | Fri Mar 26 |
| Piece 4: Planning / Proposal | 15% | Fri Apr 16 |
| Final project | 25% | Thu Apr 29 |

All deadlines are 11:59 pm Mountain Time. There is no midterm and no final exam.

## Participation (15%)

- **Attendance and discussion.** Attendance is required, because the course depends on cumulative, hands-on practice in labs, case discussions, and writing workshops. Tell the instructor by e-mail when you will miss class.
- **Reading responses.** Post a reading response (about 150 words) before each Tuesday class. Responses are graded complete/incomplete.
- **Labs.** Commit lab work to your repository. Labs are graded complete/incomplete.
- **Hub contributions.** Participation includes **required contributions to the Hub**: pull requests to the Hub's repository, reviewed under its contributing and review rules (Section 4). These replace the textbook contributions of earlier drafts.
- **INFO 5871 only.** Graduate students also submit a **major revision of a chapter** of the textbook. Expectations and grading are still to be decided (Section 9).

## Portfolio pieces (4 × 15%)

Each module ends in one piece: a technical artifact plus a public text. Each piece uses the Hub.

| Piece | Technical artifact | Public text |
|---|---|---|
| 1. Journalism (collect) | Reproduce one finding from a Colorado water story on the instructor's shortlist with data from a Hub pipeline; extend it with responsibly collected data from another catalog source and a provenance file | 750-word op-ed for a named local outlet, with a pitch |
| 2. Law (document) | Combine Colorado water-rights records (rights, decrees, and administrative calls in CDSS) with records from the class's CORA requests; turn them into a documented table with a data dictionary and a provenance file | Testimony of about 1,000 words for a public hearing |
| 3. Assurance (verify) | Audit an agency's data product (for example, a basin snowpack report or a drought declaration) with Hub data: a disaggregated audit with a manifest and thresholds | An audit of 1,000–2,000 words for a named body that can act: scope and criteria, methods, findings, an overall opinion, and recommendations |
| 4. Planning (sustain) | Choose one: an eroding catalog source, a catalog source with no Hub pipeline yet, or the Hub itself. Evaluate its erosion and write a stewardship plan or a refusal specification | A proposal of 1,000–2,000 words to a named funder or public body to steward, recover, or build it: aims, approach, budget, and a data management plan |

Labs may teach ledgers, tests, and continuous integration; these are not piece requirements. Each piece's README discloses any AI use (Section 7).

## Final project (25%)

**Apply** the Hub: choose one of your four pieces and take it further:

- **Deepen** the analysis: new data, a second jurisdiction, a comparison with the counter-case, or a fix for gaps you found.
- **Recast** it in a different genre from the one you used (for example, turn the Piece 3 audit into an op-ed, or the Piece 2 testimony into a proposal).
- **Optional: file an individual CORA request.** With the instructor's approval, a student may file their own CORA request for the final project. File early: agencies typically have 3 working days to respond and can extend by up to 7 more.

Due **Thu Apr 29, 11:59 pm**. **Rubric for the final project (100 points):** deepen, the new work (25); reproducibility and provenance (20); recast, genre and audience (25); evidence and argument (15); limits (10); README and AI-use disclosure (5). The full rubric is in `handouts/final-project.qmd`.

## Late work

Without an approved excuse, late portfolio pieces and the final project lose one letter grade for each day after the deadline. Ask early if you need an extension.

# 7. Policies

The generative AI policy, in-class confidentiality (with the note that textbook pull requests and public texts submitted to outlets, hearings, oversight bodies, or funders are public), and the CU Boulder required statements (accommodations, honor code, classroom behavior, harassment and discrimination, religious observance, preferred names and pronouns) are as stated in the syllabus. Under the AI policy, students disclose any AI use in the piece or deliverable where it occurred, including the tool and its purpose; **the piece's README** is the place for this disclosure, and **the pull request description** is the place for a Hub contribution. The Hub's own `AGENTS.md` and `.skills/` give guidance to AI agents that work in the repository; the course AI policy still applies to students' pull requests. Hub pull requests and graduate chapter revisions are public (MIT License for the Hub).

# 8. Companion textbook map

The textbook is thematic, with 20 chapters in five parts. The course assigns chapters out of order, following the modules.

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
| Opening | 2 | Tue: Ch 2 |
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

Each pressure-and-value chapter (Ch 3, 4, 5) is read in two sittings within its module: the pressure first, the value later. Ch 8 is also read twice: in Week 9 for accounting and auditing, and again in Week 12 for the audit as a genre. Ch 11 (PIT and Data for Good), Ch 18 (Public Comments), and Ch 19 (Archival Deposits) are not assigned in the schedule. Ch 11 was dropped from Week 2 when that Thursday became data rescue and liberation; its critique of data for good survives in Aula and Bowles (2023).

# 9. Open items to verify before the term

- [ ] Re-check the academic calendar dates.
- [ ] Choose the class CORA targets: how many teams and requests, and which water bodies (confirm each is subject to CORA). (Decided: student teams file in their own names after the instructor approves the text; the instructor decides fees case by case.)
- [ ] Decide the rules for optional individual final-project CORA requests (approval, filing deadline, who pays fees).
- [ ] Review the environmental readings and cases (December 2026). Entries in `references.bib` marked `% UNVERIFIED` have fields that could not be confirmed, for example the date of EDGI's "Climate of Suppression," the first appearance of Roy's essay, and the Water Desk bylines. Several news readings list the outlet instead of the reporter because the byline was not confirmed.
- [ ] Choose page ranges for every reading marked "selections."
- [ ] Choose the selections from Power (1997), *The Audit Society*, for Week 12.
- [ ] Invite the four guest lecturers (Weeks 5, 8, 12, 15). Leads are in `docs/environmental-materials.md`; nobody has been contacted.
- [ ] Replace news case readings that go stale before the term; the full reviews of four Colorado outlets are in `docs/research/`.
- [ ] Before Week 3, confirm the wording of shortlist stories 4 to 6 on the outlets' own pages. (Decided: an eight-story Piece 1 shortlist, tested against live Hub pulls on Dec 8, 2026, is in the Piece 1 handout; the instructor's answer key is `docs/research/piece-1-shortlist.md`. The repository is public, so students can read it; that is accepted, because they must still reproduce and explain each number.)
- [ ] Choose the agency data products students may audit for Piece 3 (for example, NRCS basin snowpack reports or a state drought declaration), and confirm that the Hub's data can check them.
- [ ] Decide how many Hub pull requests are required and of what size. (Decided: a substantive pull request counts when the student responds to review, merged or not.) Coordinate the review load with the Hub's `ROLES.md` and `CODEOWNERS`, and seed enough good first issues for the class (as of December 2026, open examples include verifying the catalog's `needs_followup` sources, normalizing licenses, and defining acronyms).
- [ ] Before Week 6, confirm the CDSS API key registration steps in the setup handout. (Decided: each student registers for a free CDSS key and keeps it in a git-ignored `.env` file.)
- [ ] Re-check the status of USGS's retirement of its legacy NWIS web pages and APIs before Module 4.
- [ ] Before Week 3, check whether the Hub's streamflow pipeline still calls the legacy USGS `waterservices` API. (Decided: keep the Week 3 lab, with CDSS streamflow as the fallback, and use the retirement as a live erosion case in Module 4 and a target for a Hub pull request.)
- [ ] Review and merge the Palisade gauge pull request ([CUPIDS-Lab/co-water-data#73](https://github.com/CUPIDS-Lab/co-water-data/pull/73)) before Week 3, after adding `("09106150","Colorado")` to `CURATED` in `pipelines/streamflow/scripts/build_sites_seed.py` and regenerating the seed. (Diagnosed: the gauge was never on the hand-picked list; no filter removed it. Shortlist story 1 and Thursday's Week 3 Hub case need it.)
- [ ] Review and merge the Hub fix for stale lockfiles and deleted `.gitkeep` files ([CUPIDS-Lab/co-water-data#71](https://github.com/CUPIDS-Lab/co-water-data/pull/71)) and the repository-name fix ([CUPIDS-Lab/co-water-data#72](https://github.com/CUPIDS-Lab/co-water-data/pull/72)). Then update by hand the files #72 leaves out because they hold a contact address.
- [ ] Before Week 6, review the Colorado water management dossier (`docs/research/colorado-water-management.md`, December 9, 2026), especially its open questions (Section 7): it covers water law basics, who keeps which records, the CDSS water-rights and call endpoints, and Module 2 ideas.
- [ ] Post the reference NRCS basin reports and dates for the Week 9 audit lab.
- [ ] Confirm the Hub's canonical repository name and URL; parts of its README still link to `CUPIDS-Lab/co-environmental-data`.
- [ ] Decide how students get portfolio repositories (GitHub Classroom or self-created).
- [ ] Review and approve the draft final-project rubric in `handouts/final-project.qmd` ([#8](https://github.com/cuinfoscience/pids-Spring2027/issues/8)). Then write the rubrics for Pieces 1 to 4: all four handouts still say "Rubric: to be decided."
- [ ] Decide the INFO 5871 major chapter revision: what it must include, when it is due, and how it is graded within participation.
- [ ] Resolve the syllabus's AI policy point (4), which still refers to "the memo accompanying the final project" although the final project no longer has a reflection memo.
- [ ] Decide the handout rules that the design does not yet state: asking before submitting an op-ed or testifying for real; no requests to the Sheriff or District Attorney.

# 10. References

::: {#refs}
:::
