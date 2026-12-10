---
title: "Course Design Specification"
subtitle: "INFO 4871/5871 Public Interest Data Science, Spring 2027"
bibliography: ../references.bib
---

This document expands the syllabus into a working design for the course. The syllabus (`syllabus/syllabus.tex`) is canonical: where this file, the slide outlines (`slides/`), the handouts (`handouts/`), or the site pages disagree with it, the syllabus wins. Change the syllabus first, then update this file, then propagate to the slides, handouts, and site. The companion book ([Public-Interest-Data-Science-Book](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book)) is an optional resource and is not assigned (Section 8).

# 1. Course facts

| Item | Value |
|---|---|
| Course | INFO 4871 (undergraduate) / INFO 5871 (graduate), cross-listed |
| Title | Public Interest Data Science |
| Term | Spring 2027, University of Colorado Boulder |
| Meetings | Tuesdays and Thursdays, 12:30 to 1:45 pm |
| Classroom | [CLRE 104](https://www.colorado.edu/map?id=336#!m/193824) |
| First class | Thursday, January 7, 2027 |
| No class | Thursday, February 25 (Midsemester Reading Day); March 16 and 18 (Spring Break, March 15 to 19) |
| Last class | Thursday, April 22, 2027 |
| Final project due | Thursday, April 29, 2027, 11:59 pm (finals period is April 26 to 30) |
| Meetings in total | 28 |
| Instructor | Brian C. Keegan, Ph.D., Associate Professor, Information Science |
| Office | [INFO 203](https://www.colorado.edu/map/?id=336#!m/193981) |
| Office hours | Tuesdays and Thursdays, 11:00 am to 12:00 pm MT, in INFO 203 |
| Shared project | The Colorado Environmental Data Hub, a CUPIDS Lab repository: [CUPIDS-Lab/co-water-data](https://github.com/CUPIDS-Lab/co-water-data) |

Dates come from the CU Boulder Spring 2027 Main Campus Academic Calendar (Registrar). Re-check them before the term starts.

# 2. Design in one paragraph

The course is built on the framework in Keegan (2026), "Public interest data infrastructuring." Three **pressures** (enclosure, exemption, erosion) narrow the public's capacity to observe and govern data-intensive systems. Three **values** (openness, oversight, ownership) push back, and they last only when they are built into an **installed base** of identifiers, records, access tiers, retention rules, and pathways to remedy. The course teaches this through four **professional lineages** that have already solved versions of the problem: journalism, law, assurance (accounting and engineering, taught together), and planning. Each lineage is a three-week module. Each module ends in one **portfolio piece**: a technical artifact plus a public text written in the genre that the lineage uses to reach the public (an op-ed, testimony, an audit, and a proposal). The final project takes one piece deeper and recasts it in a new genre.

The course takes up these questions in one domain: the **environment**. Every case and lab, and most readings, are about environmental data (water, air, snow, climate, and land). The opening adds two first moves of public interest data work next to the framework: **data rescue** (copying public data before it disappears) and **data liberation** (turning data that is technically public into data that people can use). Scholarly readings stay where no environmental reading teaches the same idea; every case and news reading is environmental.

One real project runs through the term: the **Colorado Environmental Data Hub** (the `co-water-data` repository, Section 4). Each module adds one kind of work on it: students **collect** in journalism, **document** in law, **verify** in assurance, and **sustain** in planning, and the final project **applies** it. Every piece uses the Hub's data, and students contribute to the Hub through pull requests.

# 3. Learning objectives

By the end of the course, students will be able to:

1. **Diagnose** a data-governance problem in terms of enclosure, exemption, and erosion, and identify which elements of the installed base (linkability, interpretability, continuity, safe scrutiny, authority, remedy) are missing.
2. **Borrow** the methods of a public interest profession (journalism, law, accounting, engineering, planning) and name the limits of that borrowing.
3. **Execute** the technical work of public interest data science on a shared, real data project: collecting data responsibly, documenting it, verifying it against its sources, and sustaining it (in this course: reproducing a published finding, requesting and extracting public records, auditing an agency's data product, auditing link rot, documenting a dataset, and designing tiered access or a refusal specification).
4. **Write** for non-academic audiences in four genres: op-ed, testimony, audit, and proposal.
5. **Critique** their own interventions: whose interests they serve, whom they could harm, which communities were not consulted, and where the framework itself fails.

Graduate students (INFO 5871) also submit a **major revision of a chapter** of the companion book (Section 6).

# 4. Structure: the module map

| Module | Weeks | Lineage | Hub work | Pressure → Value | Genre | Portfolio piece |
|---|---|---|---|---|---|---|
| Opening | 1 to 2 | (all) | Join | All six, introduced | | Setup and first Hub pull request |
| **M1** | 3 to 5 | Journalism | **Collect** | Enclosure → Openness | **Op-ed** | Piece 1 |
| **M2** | 6 to 8 | Law | **Document** | Exemption → Oversight (remedy) | **Testimony** | Piece 2 |
| **M3** | 9, 10, 12 | Assurance (accounting + engineering) | **Verify** | Exemption (audit-washing) → Oversight (verification) | **Audit** | Piece 3 |
| **M4** | 13 to 15 | Planning | **Sustain** | Erosion → Ownership | **Proposal** | Piece 4 |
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

**Contributions.** Students contribute through **pull requests to the Hub's repository**, under its `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `ROLES.md`, and `CODEOWNERS` review rules. These contributions replace the book contributions in participation. Pull requests are public. Students disclose any AI use in the pull request description (Section 7). A pull request counts when it is substantive and the student responds to its review, whether or not a maintainer merges it. How many pull requests are required is still to be decided (Section 9).

**Class CORA requests.** In Week 4, the class drafts a small number of shared CORA requests to water bodies, and the class files them by **Fri, Jan 29**. Agencies typically have 3 working days to respond and can extend by up to 7 more, so responses arrive by about Feb 12, before the Week 7 lab. **Teams of students** (about 3 to 5 each) file the requests **in their own names**, after the instructor approves each request's text. All students use the responses. The instructor decides each fee estimate case by case when it arrives; a team never pays a fee or a deposit without the instructor's approval. The target agencies are still to be decided (Section 9).

## Meeting format

Every meeting is a hybrid of two parts:

- **Seminar (about 30 minutes).** Discussion of the week's readings and cases. Students read the whole week's list before Tuesday; Tuesday's seminar usually starts from the scholarly readings, and Thursday's from the news stories and cases.
- **Lab (about 45 minutes).** Hands-on work on the Hub that follows its handout and the Hub's documentation. Each lab runs in **two parts**: students start it on Tuesday and finish it on Thursday.

Before each Tuesday, students post a **reading response** (about 150 words) that the seminar draws on. Reading responses are graded complete/incomplete within participation (Section 6).

In the last week of each module, Tuesday's seminar is a **guest lecture** by a practitioner of the module's genre: a Colorado environmental journalist or editor (Week 5), a water lawyer or advocate who testifies (Week 8), a public auditor or environmental data journalist (Week 12), and a data steward, program officer, or planner (Week 15). Candidate guests are listed as leads in `docs/environmental-materials.md`; nobody has been contacted. Tuesday's lab becomes a **workshop** on the module's genre, and the meeting before the piece is due is a full **studio** (75 minutes) for the portfolio piece. In Week 8, the studio follows a 30-minute seminar on Tuesday, because Thursday is a reading day.

## Case design

Every module has three kinds of case:

- a national **anchor** case that teaches the method on well-documented public data;
- a **counter-case** that tests the framework somewhere else, usually outside the US (Module 2 uses US courts and enforcement instead; see below); and
- a **Hub case**: the part of the Hub that the portfolio piece uses.

All cases are environmental. The anchors and counter-cases give range across the term; the Hub cases give depth in one place. Since the December 2026 reading revision, most required news readings come from Colorado and national outlets, and many non-US cases are carried by additional readings rather than required ones. Some modules also add a **local case** from Colorado news coverage (for example, Colorado's public health laboratory in Module 3). The December 2026 environmental cases replaced earlier non-environmental ones:

| Module | Earlier cases | Environmental cases |
|---|---|---|
| Opening | Robert Moses; Aadhaar; GetCalFresh; Ushahidi | Hetch Hetchy; the Narmada dams; EDGI, DataRefuge, and the 2025 screening-tool rescue; Canada's science library closures; Boulder's federal climate labs |
| M1 Journalism | "Machine Bias" and its rejoinder; the Pegasus Project; Reddit and Pushshift; DSA Article 40 | "Sacrifice Zones" and the limits of industry self-reports; "Green Blood"; PurpleAir's API pricing; US embassy air-quality feeds and China |
| M2 Law | *Sandvig v. Barr*; Allegheny; SyRI; Haugen testimony; EU AI Act submissions | Colorado's lawsuit over air pollution records; Suncor's self-reported violations; Boulder's climate suit; a Colorado River compact suit; EPA enforcement; LeeAnne Walters's Flint testimony; a Colorado River oversight hearing (the 2005 fracking exemption and *Urgenda* are additional readings; the Chile and Inuit petition cases were dropped in December 2026) |
| M3 Assurance | NYC Local Law 144; the EU AI Act; the Colorado AI Act; Canada's Directive; worker observatories | Volkswagen diesel emissions; rainforest carbon offsets; Colorado's public health lab; Flint; Walkerton; Public Lab; Safecast; Cañon City tap-water testing |
| M4 Planning | EDGI and DataRefuge; Stop LAPD Spying | the Colorado River's post-2026 guidelines; Boulder's federal research infrastructure; Cape Town's "Day Zero"; Te Awa Tupua; Standing Rock; tribal water access in Colorado |

The three speculative cases in Keegan (2026) are read across the modules: *mining municipal archives* (Case 1) in Module 1; *supporting worker observatories* (Case 2) in Module 3; *sustaining archives in the Anthropocene* (Case 3) in Module 4.

# 5. Week-by-week schedule

Readings are assigned by the week, as in the syllabus: each week lists one or two scholarly readings and two or three news stories (studio weeks are lighter: one scholarly reading and one or two news stories), plus **additional readings** that are optional. Students do the week's readings before Tuesday's class, and a reading response (about 150 words) is due before every Tuesday class. Readings are cited from the course bibliography, `references.bib` at the root of the repository (the syllabus prints the same entries in full with biblatex). Each meeting below lists its seminar (about 30 minutes), its lab, workshop, or studio (about 45 minutes, or the full 75 minutes for a studio), its cases, and anything due; the syllabus lists only the readings and what is due, so this section is where the seminar and lab design lives. Candidate replacements and extra cases are in `docs/environmental-materials.md`. "Selections" means the instructor chooses the pages.

## Opening: The Contested Public Interest, Rescue, and Liberation

### Week 1

**Thu, Jan 7: What is "the public interest," and who gets to say?**

- *Seminar (30 min):* course overview; the portfolio, the Hub, and the final project; the term's emancipatory and exclusionary histories. **Cases:** the Shoshone water right and the fight over its historical-use numbers (Colorado); the 2027 data center bills and their water and energy reporting (Colorado); the Hetch Hetchy dam and the Narmada dams as historical cases (additional readings).
- *Lab (45 min):* start the setup handout: Python, `uv`, Jupyter, git, GitHub, and Quarto; clone the Hub and run one pipeline in demo mode.
- *Due before Week 2:* complete the setup handout.

**Readings for the week** (before Tuesday's class):

- [@zuger2023ai]
- [@dadashpoor2021defining]
- [@chambers2025beyond]
- [@sackett2026cities]
- [@slevin2026colorado]

**Additional readings:**

- [@washington2024defining]
- [@cochran1974political]
- [@fox2022pipelines]
- [@righter2005battle], selections
- [@roy1999greater]
- [@bolster2026court]

### Week 2

**Tue, Jan 12: Public interest data infrastructuring.**

- *Seminar (30 min):* three pressures, three values, the installed base, and five lineages; environmental data as infrastructure.
- *Lab (45 min):* part 1: first request. Load the Hub's source catalog; find a source's enclosure and erosion flags; make a first request to one source's API.
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 14: Data rescue and data liberation.**

- *Seminar (30 min):* two opening moves. *Rescue*: copying public data before it disappears. *Liberation*: turning data that is technically public into data that people can use. Who does this work, for whom, and what it leaves out. **Cases:** EDGI and DataRefuge, and the volunteer rescue of the federal climate justice screening tool after its removal in 2025 (US); Climate.gov rebuilt as the nonprofit Climate.us, and what it costs (US); the closure of Canada's federal science libraries (non-US); the threat to Boulder's federal climate labs (local).
- *Lab (45 min):* part 2: rescue and liberate. Capture an at-risk source from the Hub's catalog with the Wayback Machine. Read the Hub's contributing guide, code of conduct, and roles; claim a first issue and open a first pull request to the Hub.

**Readings for the week** (before Tuesday's class):

- [@keegan2026public], introduction through the framework
- [@walker2018practicing]
- [@stephenson2025noaa]
- [@beamer2025canary]
- [@dhanesha2026trump]

**Additional readings:**

- [@edwards2010vast], selections
- [@dillon2017environmental]
- [@vera2019when]
- [@edgi2025climate]
- [@pedp2025data]
- [@waterdesk2020colorado]
- [@nikiforuk2013whats]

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
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 21: Critique: self-reported data and data refusal.**

- *Seminar (30 min):* the limits of the industry self-reports that "Sacrifice Zones" rests on, and data refusal from below. **Cases:** ProPublica's 2025 finding that self-reported emissions estimates understate real emissions (US); Forbidden Stories' "Green Blood" (non-US, additional reading).
- *Lab (45 min):* reproduce a Colorado water story, part 2: document where your numbers diverge from the story's and why.

**Readings for the week** (before Tuesday's class):

- [@bruns2019apicalypse]
- [@zong2024data]
- [@younes2021poison]
- [@younes2021how]
- [@song2025epa]

**Additional readings:**

- [@demarchi2006assessing]
- [@parasie2013data]
- [@forbiddenstories2019green]
- [@mullane2026colorado]
- [@lerner2025trumps]

### Week 4

**Tue, Jan 26: Openness: posting is not publishing.**

- *Seminar (30 min):* licensing as governance; what makes a public dataset reusable; agency data portals versus records available only by request.
- *Lab (45 min):* a responsible collector, part 1: `robots.txt`, terms of service, API keys, and rate limiting, on a source from the Hub's catalog.
- *Due:* reading response (about 150 words), before class.

**Thu, Jan 28: Enclosure cases.**

- *Seminar (30 min):* **Cases:** PurpleAir's API pricing (US); US embassy air-quality feeds, China's PM2.5 monitoring, and the end of embassy monitoring in 2025 (non-US); the failed 2026 Colorado bill to restrict public records (local).
- *Lab (45 min):* a responsible collector, part 2: collect a second catalog source to extend your Piece 1 finding, with a provenance file. Preview Module 2: draft the class's CORA requests to water bodies.
- *Due:* **class CORA requests filed, Fri, Jan 29**, so responses arrive before Week 7.

**Readings for the week** (before Tuesday's class):

- [@keegan2026public], "Openness" and Case 1, "Mining municipal archives"
- [@jha2022us]
- [@purpleair2023api]
- [@guo2025us]
- [@markus2026some]

**Additional readings:**

- [@gurstein2011open]
- [@warren2025requestatlas]
- [@cartier2025air]

### Week 5

**Tue, Feb 2: The op-ed, with a guest.**

- *Seminar (30 min):* **guest lecture** by a Colorado environmental journalist or editor. Hook, nut graf, argument, and ask; pitching; local outlets and who covers water; who gets published where. **Cases:** a pair of Colorado Sun op-eds on the Colorado River, one rebutting the other's numbers (US); who writes US opinion columns (Harp et al. 2014).
- *Workshop (45 min):* outline and pitch your Piece 1 op-ed.
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 4: Studio: Piece 1.**

- *Studio (75 min):* finish Piece 1.
- *Due:* **Piece 1, Fri, Feb 5, 11:59 p.m.**

**Readings for the week** (before Tuesday's class):

- [@opedprojectndoped]
- [@harp2014where]
- [@mitchell2026when]
- [@seiden2026colorado]

**Additional readings:**

- [@mcmillancottom2019thick], selections
- [@coppock2018long]
- [@shearston2025colorado]
- [@wichmann2016africa]
- [@keegan2026boulders]

## Module 2: Law

- *Hub work:* document.
- *Pressure → value:* Exemption → oversight as rights, duties, and remedy.
- *Anchors:* Colorado's lawsuit against the EPA over public access to air pollution records (US); self-reported violations at the Suncor refinery and the startup, shutdown, and malfunction exemption (Colorado); the 2005 exemption of hydraulic fracturing from the Safe Drinking Water Act (US, additional reading).
- *Courts and evidence:* Boulder's climate suit against Suncor and Exxon (Colorado); a possible Colorado River compact suit (US); the collapse of federal environmental enforcement (US). *Urgenda v. the Netherlands* is an additional reading for comparison.
- *Hub case:* Colorado water law as data: water rights, decrees, and administrative calls in Colorado's Decision Support Systems (CDSS and HydroBase), plus the responses to the class's CORA requests. The request and response metadata (dates, outcomes, exemptions cited, fees) is data too.

### Week 6

**Tue, Feb 9: Exemption: who must answer?**

- *Seminar (30 min):* legal carve-outs, trade secrecy, and self-reporting regimes: who must answer, and who reports on themselves; monitors switched off on bad-air days (Mu et al. 2026).
- *Lab (45 min):* part 1: a water-rights table in SQLite from CDSS: rights, decrees, priority dates, and structures.
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 11: Who self-reports, and who gets counted?**

- *Seminar (30 min):* environmental data justice: whose data counts as evidence, and who bears the harm when it is missing; residents' "just good enough" air data (Gabrys et al. 2016); the 1987 *Toxic Wastes and Race* report as background. **Cases:** Colorado's lawsuit over air pollution records; Suncor's 900 self-reported hours over its limits; state fights over environmental data after federal rollbacks (US).
- *Lab (45 min):* part 2: an evidence ledger for one water right or administrative call: what you know, from where, and what you cannot learn.

**Readings for the week** (before Tuesday's class):

- [@mu2026whats], framing sections
- [@gabrys2016just]
- [@coloradosun2023colorado]
- [@coloradosun2025suncor]
- [@kelly2025trump]

**Additional readings:**

- [@pasquale2015black], selections
- [@ucc1987toxic]
- [@congress2005energy], section 322
- [@patterson2017unconventional]
- [@konisky2021environmental]
- [@sherwin2024us]
- [@sax1970public]
- [@cprnews2025chemicals]
- [@coloradosun2024epa]

### Week 7

**Tue, Feb 16: Oversight as remedy.**

- *Seminar (30 min):* routine auditability versus episodic audits; escalation pathways; discovery; courts as overseers of the state; enforcement data as a measure of oversight.
- *Lab (45 min):* part 1: extract tables and text from the responses to the class's CORA requests.
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 18: Who practices public interest law, and with what evidence?**

- *Seminar (30 min):* public interest litigation in theory and practice (Cummings and Rhode 2009); attribution science as evidence in climate liability suits (Callahan and Mankin 2025). **Cases:** Boulder's climate suit at the US Supreme Court (local); a possible Colorado River compact suit (US); EPA enforcement under the Trump administration (US).
- *Lab (45 min):* part 2: a data dictionary and a provenance file for your table, modeled on the Hub's; log the CORA exemptions cited.

**Readings for the week** (before Tuesday's class):

- [@cummings2009public]
- [@callahan2025carbon]
- [@jaijongkit2026boulders]
- [@thakore2026colorado]
- [@price2026under]

**Additional readings:**

- [@nielsen2006organization]
- [@stuartsmith2021filling]
- [@womble2017multimodel]
- [@urgenda2019], selections
- [@herrick2026boulder]
- [@yachnin2026supreme]
- [@loomis2026feds]

### Week 8

**Tue, Feb 23: Testimony, with a guest, and studio for Piece 2.**

- *Seminar (30 min):* **guest lecture** by a water lawyer or advocate who testifies. Written and oral testimony; the timed statement and the written addendum; anticipating questions; the format of a public hearing. Community evidence in permit hearings (Kakade 2023). **Cases:** LeeAnne Walters's 2016 House testimony on Flint (US); a Colorado legislative oversight hearing on the Colorado River (local).
- *Studio (45 min):* Piece 2. Practice delivery in small groups.
- *Due:* reading response (about 150 words), before class.

**Thu, Feb 25: No class: Midsemester Reading Day.**

- *Due:* **Piece 2, Fri, Feb 26, 11:59 p.m.**

**Readings for the week** (before Tuesday's class):

- [@kakade2023environmental]
- [@house2016examining], testimony of LeeAnne Walters
- [@sackett2026western]

**Additional readings:**

- [@nixon2011slow], selections
- [@carroll2021all]
- [@wattcloutier2005petition], summary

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
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 4: Critique: audit-washing.**

- *Seminar (30 min):* **Cases:** Volkswagen's diesel emissions and the West Virginia lab that caught them (US); rainforest carbon offsets (non-US, additional readings); Colorado's public health laboratory (local).
- *Lab (45 min):* a disaggregated audit, part 2: an audit manifest, thresholds, and a changelog.

**Readings for the week** (before Tuesday's class):

- [@lee1995professionalization]
- [@oyler2015artificial]
- [@waterdesk2025scientists]
- [@glinton2015how]
- [@cpr2025culture]

**Additional readings:**

- [@baker2005what]
- [@dellaportas2008reflections]
- [@brouard2017professional]
- [@zou2021unwatched]
- [@raji2020closing]
- [@goodman2022ai]
- [@thompson2014inuse], executive summary
- [@west2023action]
- [@greenfield2023revealed]

### Week 10

**Tue, Mar 9: Engineering's duty to the public.**

- *Seminar (30 min):* safety codes, normalization of deviance, and incident review. **Cases:** the Flint water crisis, ten years on (US); Walkerton, Ontario (non-US, additional readings).
- *Lab (45 min):* test the audit, part 1: shape, range, and regression tests; screen impossible values; a deliberate bug.
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 11: Counter-records and civic technoscience.**

- *Seminar (30 min):* GovTech, civic tech, and community monitoring; who gets to produce official data, and what happens when residents produce their own. **Cases:** Public Lab after the Gulf oil spill (US); Safecast after Fukushima (non-US, additional reading); tap-water testing in Cañon City (local).
- *Lab (45 min):* test the audit, part 2: continuous integration in the Hub; a post-incident review of one of the Hub's quality audits.

**Readings for the week** (before Tuesday's class):

- [@masten2016flint]
- [@wylie2014institutions]
- [@clark2024ten]
- [@coloradosun2026whos]

**Additional readings:**

- [@hannaattisha2016elevated]
- [@roy2019citizen]
- [@petroski1992engineer], selections
- [@vaughan1996challenger], selections
- [@oconnor2002report], summary
- [@canadianpress2025deadly]
- [@keegan2026public], Case 2
- [@miceli2022studying]
- [@bharosa2022rise]
- [@taylor2021public]
- [@brown2016safecast]

### Week 11

**Mar 16 and 18: Spring Break: no class.**

### Week 12

**Tue, Mar 23: The audit, with a guest.**

- *Seminar (30 min):* **guest lecture** by a public auditor or an environmental data journalist. The audit as a public document: scope, criteria, evidence, findings, an overall opinion, and the response of the audited party; independence; audits that verify versus audits that wash; naming the body that can act. **Cases:** the Colorado State Auditor's 2025 audit of oil and gas reporting (local); a GAO audit of state drinking-water data (US); a European Court of Auditors audit of water use in agriculture (non-US).
- *Workshop (45 min):* draft the scope, criteria, and opinion of your Piece 3 audit. Practice on a local claim: Boulder's reported cut in greenhouse gas emissions.
- *Due:* reading response (about 150 words), before class.

**Thu, Mar 25: Studio: Piece 3.**

- *Studio (75 min):* finish Piece 3.
- *Due:* **Piece 3, Fri, Mar 26, 11:59 p.m.**

**Readings for the week** (before Tuesday's class):

- [@power2000audit]
- [@testa2025boulder]
- [@ventrelli2025audit]

**Additional readings:**

- [@power1997audit], selections
- [@power2003auditing]
- [@osa2025oil]
- [@gao2011drinking]
- [@eca2021sustainable]

## Module 4: Planning

- *Hub work:* sustain.
- *Pressure → value:* Erosion → ownership: stewardship, collective governance, sovereignty, and refusal.
- *Anchors:* the Colorado River and its post-2026 operating guidelines (US); federal research infrastructure in Boulder (NOAA, NIST, NCAR) and the threats to it (US).
- *Counter-cases:* Cape Town's 2018 "Day Zero" water crisis (South Africa); Māori data sovereignty (Te Mana Raraunga) and the Te Awa Tupua (Whanganui River) settlement, the CARE Principles, and First Nations OCAP principles.
- *Refusal case:* the Standing Rock water protectors and the Dakota Access Pipeline (US).
- *Hub case:* your choice of a catalog source that is eroding (for example, USGS's retirement of its legacy NWIS web pages and APIs), a catalog source that has no Hub pipeline yet, or the Hub itself.

### Week 13

**Tue, Mar 30: Erosion and the planner's conscience.**

- *Seminar (30 min):* link rot, dataset deprecation, and infrastructure time; how planners justify discretion in the public interest (Howe 1992); advocacy planning; who was missing from the room. **Cases:** the Colorado River (US); reduced support for CU Boulder's sea ice and snow data (local).
- *Lab (45 min):* an erosion audit of the Hub's catalog, part 1: a link-rot audit of the catalog's links; recovery with the Wayback Machine.
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 1: Critique: the genealogy of datasets.**

- *Seminar (30 min):* **Cases:** the threats to Boulder's federal research infrastructure (US); Cape Town's "Day Zero" (non-US).
- *Lab (45 min):* part 2: a datasheet for your Piece 4 choice, modeled on the Hub's data card; a stakeholder map.

**Readings for the week** (before Tuesday's class):

- [@howe1992professional]
- [@nost2021visualizing]
- [@mullane2026antiquated]
- [@stephenson2026nsf]
- [@aldhous2025trump]

**Additional readings:**

- [@davidoff1965advocacy]
- [@gebru2021datasheets]
- [@denton2021genealogy]
- [@millington2021day]
- [@reclamation2026post], executive summary
- [@kuhn2019science], selections
- [@keegan2026public], Case 3
- [@harvey2026all]

### Week 14

**Tue, Apr 6: Ownership, sovereignty, and refusal.**

- *Seminar (30 min):* data trusts and stewardship obligations; Indigenous data sovereignty as a foundational challenge to the installed base; refusal as design; data justice.
- *Lab (45 min):* part 1: a category audit of the catalog's themes and enclosure and erosion flags; tiered access with a threat model, using the Hub's governance tiers.
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 8: Critique: Indigenous data governance and refusal.**

- *Seminar (30 min):* **Cases:** Māori data sovereignty (Te Mana Raraunga) and the Te Awa Tupua (Whanganui River) settlement, the CARE Principles, and First Nations OCAP principles (non-US); the Standing Rock water protectors (US); tribal water access in Colorado and the Southern Ute Tribe's Animas-La Plata water (local); tribes' fight for their own health data (US).
- *Lab (45 min):* part 2: a stewardship plan (retention, custody, and wind-down) or a refusal specification for your Piece 4 choice.

**Readings for the week** (before Tuesday's class):

- [@carroll2020care]
- [@taylor2017what]
- [@mullane2026lawmakers]
- [@mullane2025southern]
- [@hassanein2025tribes]

**Additional readings:**

- [@dignazio2020data], selections
- [@kukutai2016indigenous]
- [@estes2019our], selections
- [@garcia2020no]
- [@odonnell2018creating]

### Week 15

**Tue, Apr 13: The proposal, with a guest.**

- *Seminar (30 min):* **guest lecture** by a data steward, a program officer, or a planner who funds or writes proposals. The proposal as a planning genre: aims, approach, budget, and a data management plan; who funds stewardship, and who decides what gets funded. **Cases:** Colorado's 2025 snowpack measurement program at the Colorado Water Conservation Board (local); Climate Central's relaunch of NOAA's billion-dollar disaster database (US).
- *Workshop (45 min):* outline your Piece 4 proposal: aims, approach, and budget.
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 15: Studio: Piece 4.**

- *Studio (75 min):* finish Piece 4.
- *Due:* **Piece 4, Fri, Apr 16, 11:59 p.m.**

**Readings for the week** (before Tuesday's class):

- [@michener2015ten]
- [@tann2025can]
- [@hurwitz2025trump]

**Additional readings:**

- [@frickel2010undone]

## Closing: Apply

### Week 16

**Tue, Apr 20: The limits of the framework.**

- *Seminar (30 min):* realist, critical, libertarian, positivist, and pessimist critiques; US-centrism; records over refusal; labor; the state as partner and threat; what the Hub leaves out. **Cases:** the mostly volunteer labor behind data rescue (US); Germany's backups of US climate data (non-US).
- *Studio (45 min):* plan your final project.
- *Due:* reading response (about 150 words), before class.

**Thu, Apr 22: Hub showcase and final studio.**

- *Studio (75 min):* present your contributions to the Hub: what you changed, why, and what the Hub still gets wrong. Graduate students also present their chapter revision.

### Finals

- *Due:* **Final project, Thu, Apr 29, 11:59 p.m.** One piece, deepened and recast in a new genre: the Hub applied to a public interest task.

**Readings for the week** (before Tuesday's class):

- [@keegan2026public], "Anticipating critiques" and "Discussion"
- [@aula2023stepping], default; the class may choose another critical reading
- [@mandel2026women]
- [@schwagerl2026why]

**Additional readings:**

- [@moynihan2026from]
- [@milan2019big]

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
- **Hub contributions.** Participation includes **required contributions to the Hub**: pull requests to the Hub's repository, reviewed under its contributing and review rules (Section 4). These replace the book contributions of earlier drafts.
- **INFO 5871 only.** Graduate students also submit a **major revision of a chapter** of the companion book. Expectations and grading are still to be decided (Section 9).

## Portfolio pieces (4 × 15%)

Each module ends in one piece: a technical artifact plus a public text. Each piece uses the Hub.

| Piece | Technical artifact | Public text |
|---|---|---|
| 1. Journalism (collect) | Reproduce one finding from a Colorado water story on the instructor's shortlist with data from a Hub pipeline; extend it with responsibly collected data from another catalog source and a provenance file | 750-word op-ed for a named local outlet, with a pitch |
| 2. Law (document) | Combine Colorado water-rights records (rights, decrees, and administrative calls in CDSS) with records from the class's CORA requests; turn them into a documented table with a data dictionary and a provenance file | Testimony of about 1,000 words for a public hearing |
| 3. Assurance (verify) | Audit an agency's data product (for example, a basin snowpack report or a drought declaration) with Hub data: a disaggregated audit with a manifest and thresholds | An audit of 1,000 to 2,000 words for a named body that can act: scope and criteria, methods, findings, an overall opinion, and recommendations |
| 4. Planning (sustain) | Choose one: an eroding catalog source, a catalog source with no Hub pipeline yet, or the Hub itself. Evaluate its erosion and write a stewardship plan or a refusal specification | A proposal of 1,000 to 2,000 words to a named funder or public body to steward, recover, or build it: aims, approach, budget, and a data management plan |

Labs may teach ledgers, tests, and continuous integration; these are not piece requirements. Each piece's README discloses any AI use (Section 7).

## Final project (25%)

**Apply** the Hub: choose one of your four pieces and take it further:

- **Deepen** the analysis: new data, a second jurisdiction, a comparison with another case, or a fix for gaps you found.
- **Recast** it in a different genre from the one you used (for example, turn the Piece 3 audit into an op-ed, or the Piece 2 testimony into a proposal).
- **Optional: file an individual CORA request.** With the instructor's approval, a student may file their own CORA request for the final project. File early: agencies typically have 3 working days to respond and can extend by up to 7 more.

Due **Thu Apr 29, 11:59 pm**. **Rubric for the final project (100 points):** deepen, the new work (25); reproducibility and provenance (20); recast, genre and audience (25); evidence and argument (15); limits (10); README and AI-use disclosure (5). The full rubric is in `handouts/final-project.qmd`.

## Late work

Without an approved excuse, late portfolio pieces and the final project lose one letter grade for each day after the deadline. Ask early if you need an extension.

# 7. Policies

The generative AI policy, in-class confidentiality (with the note that Hub pull requests, book pull requests, and public texts submitted to outlets, hearings, oversight bodies, or funders are public), and the CU Boulder required statements (accommodations, honor code, classroom behavior, harassment and discrimination, religious observance, preferred names and pronouns) are as stated in the syllabus. Under the AI policy, students disclose any AI use in the piece or deliverable where it occurred, including the tool and its purpose; **the piece's README** is the place for this disclosure, and **the pull request description** is the place for a Hub contribution. The Hub's own `AGENTS.md` and `.skills/` give guidance to AI agents that work in the repository; the course AI policy still applies to students' pull requests. Hub pull requests and graduate chapter revisions are public (MIT License for the Hub).

# 8. Companion book (optional)

The book [*Public Interest Data Science*](https://github.com/cuinfoscience/Public-Interest-Data-Science-Book) is an open-source, optional resource. The course does not assign its chapters, and the syllabus, schedule, slides, and handouts do not point to them. Every lab is self-contained: it follows the Hub's documentation and the steps in its handout. Graduate students (INFO 5871) still revise one chapter of the book (Section 6), and the [graduate chapter revision](../handouts/common/graduate-chapter-revision.qmd) handout explains how.

# 9. Open items to verify before the term

- [ ] Re-check the academic calendar dates.
- [ ] Choose the class CORA targets: how many teams and requests, and which water bodies (confirm each is subject to CORA). (Decided: student teams file in their own names after the instructor approves the text; the instructor decides fees case by case.)
- [ ] Decide the rules for optional individual final-project CORA requests (approval, filing deadline, who pays fees).
- [ ] Review the environmental readings and cases (December 2026). Entries in `references.bib` marked `% UNVERIFIED` have fields that could not be confirmed, for example the date of EDGI's "Climate of Suppression," the first appearance of Roy's essay, and the Water Desk bylines. Several news readings list the outlet instead of the reporter because the byline was not confirmed.
- [ ] Choose page ranges for every reading marked "selections."
- [ ] Review the December 10, 2026 reading revision (week-level readings, with additional readings per week). Unconfirmed details are marked `% UNVERIFIED` in `references.bib` (mostly Colorado Sun and CPR bylines, because those sites blocked automated fetches). In particular: the Colorado Sun op-eds by Mitchell and Seiden (Week 5) were not read in full; the Suncor story's byline (Week 6); the Kakade article's end page (Week 8); the coalition name in Beamer (2025) (Week 2).
- [ ] Week 12: Power (1997), *The Audit Society*, is now an additional reading because it is a book; the required reading is Power (2000), "The audit society: Second thoughts." Confirm, or choose selections from the book.
- [ ] Week 1 has three scholarly readings (Züger and Asghari 2023; Dadashpoor and Sheydayi 2021; Chambers 2025), one above the usual limit, because it adds both a review of public interest theory and the replacement for Stapleton et al. (2022). Trim one if the first week is too heavy.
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
- [x] Approve the final-project rubric in `handouts/final-project.qmd` ([#8](https://github.com/cuinfoscience/pids-Spring2027/issues/8); approved December 10, 2026).
- [ ] Write the rubrics for Pieces 1 to 4 ([#17](https://github.com/cuinfoscience/pids-Spring2027/issues/17)): all four piece handouts and the portfolio guide still say "Rubric: to be decided."
- [ ] Decide the INFO 5871 major chapter revision: what it must include, when it is due, and how it is graded within participation.
- [ ] Resolve the syllabus's AI policy point (4), which still refers to "the memo accompanying the final project" although the final project no longer has a reflection memo.
- [ ] Decide the handout rules that the design does not yet state: asking before submitting an op-ed or testifying for real; no requests to the Sheriff or District Attorney.

# 10. References

::: {#refs}
:::
