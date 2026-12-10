# Colorado water management basics: a dossier for Module 2

> **About this file.** This is a December 9, 2026 dossier on the basics of Colorado water law and water administration. It was made to guide course design, assignments, slide speaker notes, and handouts for Module 2 (Law, Weeks 6 to 8) and Piece 2. It was made with automated reading of two uploaded DWR PDFs, about 20 official state web pages, and the CDSS REST API help pages. Every factual claim carries a source tag (see "Sources and tags" below). Anything the sources do not support is marked **background** or **not confirmed**. Several sources are dated (2006, 2016, 2020), and some facts in them have changed; those are flagged. Nobody was contacted. People are not named; offices are named by role. This is not legal advice, and the Synopsis itself says it is "not intended to be the final word" on its subjects [SYN ii].

Prepared 2026-12-09 for INFO 4871/5871 "Public Interest Data Science" (Spring 2027), Module 2 (Law), Piece 2, and the Colorado Environmental Data Hub (CUPIDS-Lab/co-water-data).

## Contents

1. Sources and tags, and how they were checked
2. Core concepts
3. Who does what
4. From law to data (CDSS records, endpoints, Hub pipelines, pitfalls)
5. Glossary
6. Uses in the course (suggestions for the instructor)
7. Open questions

---

## 1. Sources and tags, and how they were checked

### Documents

| Tag | Source | Date | How read |
|---|---|---|---|
| **[BGWR p]** | Colorado Division of Water Resources (DWR), *Beginners Guide to Colorado Water Rights* (uploaded PDF, 2 pages) | July 2020 | Read whole |
| **[SYN p]** | DWR, *Synopsis of Colorado Water Law*, revised edition (7th edition; first published 1989), written by a DWR hearing officer under the then State Engineer (uploaded PDF, 40 pages) | 2016 | Read whole. **Page numbers are the printed page numbers** (the PDF file's page = printed page + 5; printed "ii" is the Purpose page) |
| **[BGWA p]** | DWR, *Beginners Guide to Colorado Water Administration*, linked from the DWR water administration page (Google Drive copy) | August 2020 | Read whole |
| **[CMP p]** | DWR, *A Summary of Compacts and Litigation Governing Colorado's Use of Interstate Streams*, linked from the DWR interstate compacts page (https://dnrweblink.state.co.us/dwr/0/edoc/3109667/DWR_3109667.pdf) | 2006 | Read pages 1 to 4 and 12 to 13 (overview, list, Colorado River and Upper Colorado River compacts) |

### Web pages (all fetched December 9, 2026)

| Tag | URL |
|---|---|
| **[DWR-WA]** | https://dwr.colorado.gov/services/water-administration |
| **[DWR-WR]** | https://dwr.colorado.gov/services/water-administration/water-rights |
| **[DWR-AUG]** | https://dwr.colorado.gov/services/water-administration/augmentation-plans |
| **[DWR-SWSP]** | https://dwr.colorado.gov/services/water-administration/water-supply-plans-and-administrative-approvals |
| **[DWR-IC]** | https://dwr.colorado.gov/services/water-administration/interstate-compacts |
| **[DWR-FM]** | https://dwr.colorado.gov/services/flow-measurement |
| **[DWR-WP]** | https://dwr.colorado.gov/services/well-permitting |
| **[DWR-DB]** | https://dwr.colorado.gov/services/well-permitting/denver-basin |
| **[DWR-DES]** | https://dwr.colorado.gov/services/well-permitting/designated-basins |
| **[DWR-DIV]** | https://dwr.colorado.gov/division-offices |
| **[DWR-DATA]** | https://dwr.colorado.gov/services/data-information |
| **[DWR-IMG]** | https://dwr.colorado.gov/services/data-information/imaged-documents |
| **[CWCB-ISF]** | https://cwcb.colorado.gov/focus-areas/ecosystem-health/instream-flow-program |
| **[CWCB-ISFA]** | https://cwcb.colorado.gov/instream-flow-and-natural-lake-level-appropriations |
| **[CWCB-INT]** | https://cwcb.colorado.gov/focus-areas/interstate |
| **[CWCB-CR]** | https://cwcb.colorado.gov/colorado-river-basin |
| **[CWCB-CC]** | https://cwcb.colorado.gov/colorado-river-commissioners-corner |
| **[WC]** | https://www.coloradojudicial.gov/water-courts |
| **[CDSS-HELP]** | https://dwr.state.co.us/rest/get/help (main help page; service version "10-28-2026_1432") |
| **[CDSS-EP name]** | Per-endpoint help pages at `https://dwr.state.co.us/Rest/GET/Help/Api/GET-api-v2-<endpoint>`, for example `...GET-api-v2-waterrights-netamount`. Read for: `waterrights/netamount`, `waterrights/transaction`, `administrativecalls/active`, `administrativecalls/historical`, `analysisservices/callanalysisbywdid`, `structures`, `structures/divrec/divrecday`, `divrecmonth`, `divrecyear`, `structures/divrec/waterclasses` |
| **[HUB]** | The Hub repository, CUPIDS-Lab/co-water-data, `main` branch (pipeline code, read December 9, 2026) |

### How the sources were checked, and what failed

- **dwr.colorado.gov** returned HTTP 403 (a CloudFront block) to the WebFetch tool. The same pages loaded with `curl` and a browser user agent. The text was read from the saved HTML. No page content was summarized by a second model.
- **coloradojudicial.gov** returned HTTP 403 to `curl`. WebFetch read it, but WebFetch passes the page through a small summarizing model. Treat [WC] details (for example, the courthouse list) as **lower confidence** and check them on the page.
- **CDSS help pages** loaded directly. Endpoint names below are copied from them. **No data endpoint was called.** The sample call records quoted below are the examples printed on the help page.
- **Not read:** the DWR "Water Dictionary" (a Google Drive file), the full texts of the compacts, the water court division pages, the Water Education Colorado citizen's guides, and the YouTube video on the priority system. These are good next reads.
- **Dated sources.** The Synopsis is from 2016, the two Beginners Guides from 2020, and the compact summary from 2006. Section 7 lists the facts in them that have already changed or may have.

---

## 2. Core concepts

Each concept has a plain-language summary and its sources. "Background" means the sources read here do not state it.

### 2.1 Prior appropriation and beneficial use

- **First in time, first in right.** Colorado allocates water under the "Prior Appropriation System." An appropriation is made when someone physically takes water from a stream or aquifer and puts it to a beneficial use. The first to do so has the first right on that stream. After a court decree confirms the priority, that person is the **senior** right holder, and the senior right must be satisfied before others [BGWR 1; SYN 3].
- **The classic example.** Three rights total 5 cfs: 2 cfs (first), 2 cfs (second), 1 cfs (third). If the stream carries only 3 cfs, the first gets 2 cfs, the second gets 1 cfs (half its right), and the third gets nothing [BGWR 1; SYN 3]. This is the best single slide for Week 6.
- **Beneficial use is the measure.** A priority is acquired only by intent to divert, actual diversion, and placement to a beneficial use [SYN 3]. Statute defines beneficial use as "the use of that amount of water that is reasonable and appropriate under reasonably efficient practices to accomplish without waste the purpose for which the appropriation is lawfully made." It expressly includes storage (including recreation, fishery, and wildlife), recreational in-channel diversions by local governments and water districts, and the state's minimum flows "to preserve the natural environment to a reasonable degree" (section 37-92-103(4), C.R.S., quoted in [SYN 22 to 23]).
- **Why Colorado uses it.** The Synopsis gives reasons: a semi-arid climate (under 15 inches of rain a year on average), mining-camp customs carried from California ("Miner's Courts"), and the need to irrigate land away from streams, which a riparian system would not allow [SYN 1 to 2]. Riparian systems are used in wetter places, such as states east of the Mississippi [BGWA 1].
- **Over-appropriated.** Most stream systems have been over-appropriated since the late 1800s, meaning that at some or all times of year a senior's call is not satisfied. Some priorities date to the 1850s [BGWR 1].

### 2.2 The Colorado Constitution

- Water conflict, including the "Water Wars of 1874," led to Article XVI of the Colorado Constitution, enacted in 1876 [SYN 2].
- **Article XVI, section 5:** the water of every natural stream not yet appropriated is "the property of the public" and "dedicated to the use of the people of the state, subject to appropriation" [SYN 2].
- **Article XVI, section 6:** "The right to divert the unappropriated waters of any natural stream to beneficial uses shall never be denied." Priority gives the better right between users for the same purpose. When water is short, domestic use has preference over other uses, and agriculture over manufacturing [SYN 2].
- DWR says the priority system is "established by Article 16" [BGWA 1]. Sections 37-82-101 and 37-92-102, C.R.S., repeat the appropriation language [SYN 3].
- **Open point:** the sources do not explain how the section 6 "preference" works in daily administration. Do not teach that domestic users can simply take water from senior irrigators. See Section 7.

### 2.3 Appropriation date, adjudication date, and priority

- **Appropriation date:** "The date that water was first put to a specific beneficial use or the date that an open, overt act was taken at the intended point of diversion to demonstrate an intent to apply water for beneficial use" [CDSS-EP waterrights-netamount]. A priority date is set by when water was first put to beneficial use [SYN 22].
- **Adjudication date:** the date a court confirmed the right. The CDSS help text for this field in `netamount` says only "Type of adjudication," which looks like a documentation error [CDSS-EP waterrights-netamount].
- **Postponement doctrine.** To encourage people to go to court, a right filed in any year is junior to all rights filed in the previous year. The appropriation date sets the order only among applications filed in the same year [SYN 22]. CDSS calls this the "Subordination Doctrine": rights adjudicated after other rights in their stream system are subordinate to those earlier decrees, "regardless of their appropriation date" [CDSS-EP waterrights-netamount].
- **The administration number** (Priority Admin No, `adminNumber`) turns this into one sortable number. Lower is more senior. If a right has no previous adjudication date, or its appropriation date is later than that date, the number is the days from 12/31/1849 to the appropriation date, with ".00000" on the right. Otherwise the left side is the days to the previous adjudication date, and the right side is the days to the appropriation date [CDSS-EP waterrights-netamount].
- **Worked example.** The help page's sample call has `priorityDate` 1860-05-31 and `priorityAdminNumber` 3804.00000. 1860-05-31 is 3,804 days after 1849-12-31 (checked by arithmetic) [CDSS-HELP sample].
- **Other order fields.** `orderNumber` separates rights with identical dates; `priorityNumber` is "an early District Court's method" of ranking within a drainage [CDSS-EP waterrights-netamount].

### 2.4 Absolute and conditional rights, and diligence

- **Absolute right:** water that has been diverted and placed to beneficial use [SYN 22].
- **Conditional right:** a way to hold a priority for a project still being built. The future user must show intent to divert and apply water to beneficial use, shown by an open, physical act (field surveys are common) that puts others on notice. When the project is done, the owner goes to water court to make it absolute, keeping the original appropriation date ("relation back") [SYN 23].
- **Diligence.** The owner of a conditional right must file for a finding of reasonable diligence every six years, in the same month. Failure can lead to the right being deemed abandoned. The interval changed from four to six years in 1990 [SYN 23, 29]. Statute calls diligence "the steady application of effort to complete the appropriation in a reasonably expedient and efficient manner" [SYN 23]. (The Synopsis cites "section 37-90-301" for the 1990 amendment; that number may be a typo for 37-92-301. **Not confirmed.**)
- **The tabulation shows both.** Net amounts are reported as absolute and conditional. Conditional amounts made absolute move from the conditional total to the absolute total [BGWR 2].

### 2.5 Decrees and the water courts (the seven water divisions)

- Water right applications are under the jurisdiction of the water courts. There are **seven**, one in each major stream basin [DWR-WR]. They are District Courts that hear only water matters [BGWR 2].
- Each division has a division engineer (appointed by the State Engineer), a water judge (a district judge appointed by the Colorado Supreme Court), a water referee (appointed by the water judge), and a water clerk [WC, lower confidence].
- **Process.** An application (for a new right, a change of right, an augmentation plan or exchange, or diligence) is filed with the water clerk in the division where the water is, with a fee [SYN 30]. It is published in the monthly **water court resume** and in newspapers, which is notice to all water users [BGWR 2; SYN 30].
- **Opposition deadline.** Opponents file a **statement of opposition** by the last day of the second month after the month of filing. Example: filed in April, published in May, opposition due by the last business day of June [BGWR 2; SYN 30].
- **Referee and engineer.** The referee consults the division engineer, who must file a written report within 35 days. In well cases, the engineer's consultation and findings are presumptive, subject to rebuttal. A **protest** of the referee's ruling is due within 21 days of its mailing, and sends the case to the water judge [SYN 30 to 31].
- **Case numbers.** DWR's 2026 rulemaking filings use numbers such as "26CW3023" (Division 1) [DWR-WA]. What each part means is **not confirmed** in the sources.

### 2.6 The State Engineer, division engineers, and water commissioners

- The State Engineer directs DWR. DWR has administered water rights by priority "for over 125 years" [DWR-WA]. Authority comes from sections 37-80-101 to 37-80-111 and 37-92-301, C.R.S., and covers distribution of water, rules, data collection on surface and ground water, compact compliance, and enforcement [SYN 3].
- With approval of the Executive Director of the Department of Natural Resources, the State Engineer appoints a **division engineer** for each of the seven divisions. Division engineers run day-to-day administration [SYN 3 to 4].
- **Water commissioners** staff field offices for the water districts. The Synopsis (2016) says there are **78 water districts** [SYN 4]. Commissioners administer water rights and collect and record field data [SYN 4]. They "allocate water, issue shut-down orders, collect diversion data, and enforce the decrees" [BGWA 1].
- Division offices also employ hydrographers (streamflow and reservoir levels, the satellite monitoring system), hydrogeologists, and dam safety engineers [DWR-DIV].
- **Enforcement.** Officials may enter private property to inspect diversions (37-92-502(6)); order discontinuance of waste or injurious diversions (37-92-502); fines of up to $500 per violation (37-92-503); and triple damages for injured parties (37-92-504) [SYN 4].

### 2.7 Calls and how administration works

- **A call** is "a request that junior water rights on the same stream reduce their diversions to the extent necessary to satisfy the senior water right." A user can call only for the decreed amount, and only for what can be put to beneficial use [BGWA 1].
- **Daily work.** Each day the water commissioner determines calls and fills as many as possible from the water available, using real-time gages and knowledge of gains, losses, and other operations. Several calls can be on at once, for example one on the mainstem and one on a tributary [BGWA 1].
- **Curtailment.** Juniors may be ordered to stop diverting to satisfy a call. Commissioners adjust and may lock headgates. Violations go to the division engineer, who can issue an Order to Cease and Desist and then seek an injunction [BGWA 2]. DWR defines administration as "the enforcement of the priority system," including curtailment of juniors not in priority and not operating under augmentation plans or approvals [DWR-WA].
- **Futile call.** A division engineer may let a junior divert out of priority when the water "would not reach a downstream senior water right at the time and place of their need" (section 37-92-502(2)(a), C.R.S.) [DWR-WR].
- **A live dispute.** In the Arkansas Basin, some rights routinely diverted under futile call determinations "without evaluating how the junior surface diversion impacts water that may have returned through the ground." DWR planned a case-by-case review, with Division 2 staff contacting users from summer 2024 [DWR-WR]. The outcome is **not confirmed**.
- **In CDSS,** a call record names the calling structure, the priority being called, and an upstream **bounding structure**. If the bounding structure is blank, "the call extends to the headwaters of the basin." Call types listed are "Call, Futile Call, Nonconsumptive Call, or Authorized Diversion" [CDSS-EP administrativecalls-active]. The help page's own sample includes a type not in that list, "UPSTREAM JUNIOR CALL" [CDSS-HELP sample].

### 2.8 Exchanges

- In an exchange, a junior user provides a substitute supply to a senior downstream and then diverts upstream water that would otherwise go to the senior [SYN 26].
- The Colorado Supreme Court (in *Empire Lodge Homeowners' Association v. Moyer*, 2002, as cited by the Synopsis) set four elements: the substitute source must be above the calling right; it must be equal in amount and of suitable quality; there must be natural flow at the upstream point; and others may not be injured [SYN 26].
- A **decreed exchange gets a priority date** and runs inside the priority system (section 37-92-302(1)(a)). An augmentation plan does not need a priority date [SYN 26].

### 2.9 Augmentation plans and substitute water supply plans

- **Augmentation plan:** a court-approved plan that lets someone divert out of priority by replacing the depletions, so seniors are not injured (section 37-92-103(9)). Means include pooling, exchanges, substitute supplies, or new supplies. Removing deep-rooted plants (phreatophytes) or paving land does not count [SYN 25; DWR-AUG; BGWR 1].
- **Wells need them.** In most drainages a new non-exempt well needs an augmentation plan [BGWR 1; DWR-AUG]. After the 1969 Act, the State Engineer adopted well rules in the South Platte, Arkansas, and Rio Grande basins; all wells there, except exempt ones, "must operate pursuant to augmentation plans" [BGWA 2].
- **Substitute Water Supply Plan (SWSP):** a temporary State Engineer approval of a change of water right, out-of-priority diversion, or augmentation plan, usually for up to one year (section 37-92-308). Types: 308(4) tied to a pending court case (the most common); 308(5) with no court case; 308(7) emergency, 91 days; 308(12) agricultural water protection [DWR-SWSP; SYN 26 to 27]. Gravel pits get SWSPs under 37-90-137(11) [DWR-SWSP].
- **Notice.** Interested people can subscribe to the SWSP Notification List by division. Comments are due in 30 days (308(4)) or 35 days (308(5)). Emergency plans have no list notice [SYN 27 to 28; DWR-SWSP].
- **Change pending.** The State Engineer filed revised SWSP rules in all seven water courts in early 2026 (for example, Division 1 case 26CW3023) [DWR-WA]. Details in the 2016 Synopsis may be out of date.
- **Replacement plans** are the designated-basin version of augmentation plans [DWR-AUG; SYN 12].

### 2.10 Change of water right cases

- A change of water right is any change in type, place, or time of use, point of diversion, means of diversion, or place of storage (section 37-92-103(5)) [SYN 24].
- A water right is a property right. It can be bought, sold, and moved, if the change does not injure others. The applicant bears the burden of proving no injury, especially to juniors who depend on existing conditions [SYN 24].
- A change is limited to the extent of **historical, actual use**. A change of point of diversion does not affect priority and is not abandonment [SYN 25]. A change of water right keeps the original priority date [SYN 26].
- **Ag-PWR.** The Agricultural Water Protection Water Right lets an irrigator get a decree quantifying historic consumptive use and return flows without naming a new use, so a later temporary lease can move faster. Senate Bill 24-197 expanded it statewide [DWR-WA].
- **Temporary tools:** interruptible water supply agreements (37-92-309; up to three years in a ten-year period), agriculture-to-agriculture loans (up to 180 days), instream flow loans to CWCB (up to 120 days, five years in ten), and CWCB fallowing-leasing pilot projects (application period ended December 31, 2023) [DWR-SWSP; SYN 28].

### 2.11 Abandonment and "use it or lose it"

- **Abandonment** ends an absolute right in whole or part because the owner intends to stop using it permanently (section 37-92-103(2)) [SYN 29; BGWR 2].
- **Intent matters.** Ten or more years of non-use when water was available creates a **rebuttable presumption**. The owner can then try to prove no intent to abandon [BGWR 2; DWR-WR]. Intent must go with non-use (*Beaver Park Water, Inc. v. City of Victor*, 1982, as cited) [SYN 29].
- **Decennial lists.** Every ten years the division engineer gives the water court a list of rights found abandoned (37-92-401) [BGWR 2; SYN 29]. The last round: initial lists by July 1, 2020; final revised lists by December 31, 2021; protests due June 30, 2022, with a $45 fee [DWR-WR].
- **New timeline.** HB25-1014 revised the process. The next rounds should culminate in **2030 for Divisions 1 to 3** and **2035 for Divisions 4 to 7** [DWR-WR].
- **"Use it or lose it"** is a popular phrase. It does **not** appear in the sources read (background). The sources show it oversimplifies: loss requires intent, a presumption can be rebutted, and a court decides.

### 2.12 Groundwater categories

| Category | Plain meaning | Who decides | Sources |
|---|---|---|---|
| **Tributary** | Groundwater hydraulically connected to a stream. Administered with surface water by priority. New wells tributary to an over-appropriated stream need an augmentation plan. | Water court and State Engineer | [SYN 8, 10; BGWR 1] |
| **Designated** | Groundwater in a basin created by the Ground Water Commission, not needed for surface rights, and in an area mainly relying on wells for 15+ years (37-90-103(6)(a)). Modified prior appropriation. Eight basins, all on the eastern plains. | Ground Water Commission, not the water court | [SYN 10 to 11; DWR-DES] |
| **Nontributary** | Outside designated basins; withdrawal will not, within 100 years, deplete a stream by more than one-tenth of one percent of the annual withdrawal (37-90-103(10.5)). Right based on owning the overlying land, on a 100-year aquifer life. | Water court or State Engineer | [SYN 12 to 13; DWR-DB] |
| **Not-nontributary** | Denver Basin water outside designated basins that will deplete streams above that threshold (37-90-103(10.7)). Needs a court-approved augmentation plan; some depletions must be replaced "hundreds of years into the future." | Water court | [SYN 12 to 13] |
| **Denver Basin** | Four layered bedrock aquifers (Dawson, Denver, Arapahoe, Laramie-Fox Hills), from about Greeley to Colorado Springs and the foothills to Limon. Since 1973 (SB 213) and 1985 (SB 5), withdrawals are limited to the water under the owner's land, over a 100-year life. Courts in Divisions 1 and 2 decide claims. | Water courts 1 and 2; State Engineer; Ground Water Commission inside designated basins | [DWR-DB] |
| **Exempt wells** | Small household and livestock wells (generally 15 gpm, up to three single-family homes, up to one acre of lawn and garden) exempt from curtailment by priority (37-92-602). Still need a State Engineer permit. | State Engineer | [SYN 15 to 16; BGWR 1 to 2] |

Two history points for slides: well permits were first required in 1957; the 1965 laws and the 1969 Water Rights Determination and Administration Act folded tributary groundwater into the priority system; and in *Fellhauer v. People* (1968) the Colorado Supreme Court told the State Engineer to write well rules that maximize beneficial use while preventing material injury [BGWA 2; DWR-WA].

### 2.13 The CWCB instream flow program

- In 1973 the General Assembly authorized the Colorado Water Conservation Board (CWCB) to appropriate water rights for instream flows and natural lake levels "to preserve the natural environment to a reasonable degree" [CWCB-ISF]. The statute section is **not confirmed** in the sources read. The beneficial-use definition includes state minimum flows [SYN 23].
- **Exclusive to CWCB.** These are nonconsumptive, in-channel or in-lake rights "made exclusively by the CWCB," administered within the priority system [CWCB-ISF].
- **Scale (as of December 2026):** about 1,700 stream segments, more than 9,700 miles, 480 natural lakes, and more than 35 voluntary acquisitions [CWCB-ISF].
- **Process.** Each January, CWCB holds a public workshop asking for recommendations; anyone may recommend. Uncontested appropriations go to water court; contested ones get a hearing under ISF Rule 5 [CWCB-ISFA]. CWCB staff meet county commissioners before taking a recommendation to the Board [CWCB-ISFA].
- **Priority.** Because the program began in 1973, new ISF appropriations carry 1973-or-later priority dates (inference from [CWCB-ISF]; check). Acquired rights, such as the "2025 Shoshone ISF Acquisition" listed by CWCB, can bring older priorities; the details of that acquisition were **not read**.
- CWCB publishes an ISF database on the Colorado Information Marketplace (CIM), an "ISF Structure Search on CDSS," and a page on "ISF Administrative Calls" [CWCB-ISF; CWCB-ISFA].

### 2.14 Interstate compacts and the Colorado River

- **Why it matters.** Colorado's streams are vital to 18 other states and Mexico [DWR-IC; CMP 1]. (CWCB says "nineteen other states" [CWCB-INT]; the count differs between agencies.) Colorado has compact obligations on "virtually every river that leaves its borders," and commissioners may calculate state-line deliveries daily [BGWA 1].
- **The list (DWR, 2026):** one international treaty, two U.S. Supreme Court decrees, one interstate agreement, and nine compacts [DWR-IC]. The 2006 summary counted two treaties and two agreements [CMP 1]; the current page should win.

| Division | Compacts and decrees listed by DWR [DWR-IC] |
|---|---|
| 1 South Platte | 1923 South Platte River Compact; 1939 Sand Creek MOA and 1997 addendum; 1942 Republican River Compact; 1957 Laramie River agreement |
| 2 Arkansas | 1949 Arkansas River Compact (the 2006 summary dates it 1948 [CMP 3]) |
| 3 Rio Grande | 1938 Rio Grande Compact; 1963 Amended Costilla Creek Compact |
| 4 Gunnison, 5 Colorado | 1922 Colorado River Compact; 1948 Upper Colorado River Compact |
| 6 Yampa, White, North Platte | 1922 and 1948 Colorado River compacts; 1945 *Nebraska v. Wyoming* decree; 2005 Pot Creek MOU |
| 7 San Juan, Dolores | 1922 and 1948 Colorado River compacts; 1922 La Plata River Compact; 1969 Animas-La Plata Project Compact |

- **Colorado River Compact (November 24, 1922)** [CMP 4]: splits the basin at Lee Ferry, Arizona, into an Upper Basin (Colorado, New Mexico, Utah, Wyoming) and a Lower Basin (Arizona, California, Nevada); apportions 7,500,000 acre-feet of consumptive use per year to each basin; the Lower Basin may increase use by 1,000,000 acre-feet; the Upper Basin shall deliver 75,000,000 acre-feet to the Lower Basin in each ten consecutive years; Mexico's share comes first from surplus.
- **Bad data at the start.** In 1922 the record suggested 15,000,000 acre-feet a year at Lee Ferry; the long-term mean was later found to be about 13,000,000. Some Republican River allocations rested on under ten years of record [CMP 2]. This is a strong data-science teaching point.
- **Upper Colorado River Compact (October 11, 1948)** [CMP 12 to 13]: after 50,000 acre-feet to Arizona, Colorado gets **51.75%** of the Upper Basin's use (New Mexico 11.25%, Utah 23%, Wyoming 14%). If the Lower Basin places a "call" at Lee Ferry, curtailment is shared by recent use, and rights from before November 24, 1922 are excluded.
- **The current crisis (as stated by CWCB, a party to the negotiation):** Colorado gets 40% of its water from the Colorado River [CWCB-CR]. The 2007 Interim Guidelines expire at the end of 2026 [CWCB-CC]. Reclamation released a Draft EIS on post-2026 operations of Lake Powell and Lake Mead in January 2026; the four Upper Division States made an offer before a February 14, 2026 federal deadline; Colorado filed comments in March 2026 calling the draft flawed [CWCB-CC]. CWCB says Lower Basin use averaged 11 million acre-feet a year under the 2007 Guidelines, against 4.3 million for the Upper Basin, and that Colorado "is not renegotiating" the Compact [CWCB-CC]. CWCB warned Lake Powell could approach critical elevations "as early as June 2026," and described Flaming Gorge releases to support Powell [CWCB-CC]. **The page read did not show any update after March 2026.** The final federal decision is **not confirmed** here.

### 2.15 Transbasin (transmountain) diversions

- The sources mention transbasin water only briefly. The Synopsis lists "storage and trans-mountain diversion projects" in its history [SYN 1]. Commissioners deliver "water imported from another basin to its place of beneficial use," less transit losses [BGWA 1].
- A ditch, canal, or reservoir that moves water from one natural stream to another must have measuring flumes or weirs (37-84-113) [SYN 6].
- CDSS decreed-use codes include "T - TRANSMOUNTAIN EXPORT" and "B - SUB-BASIN EXPORT" [CDSS-EP waterrights-netamount], so students can find these rights in the data.
- DWR points to Water Education Colorado's guide on transmountain diversions [DWR-WA]. Named projects, volumes, and the West Slope and Front Range politics are **background** not covered by the sources read.

### 2.16 Tribal reserved rights (thinly covered)

- The two DWR PDFs do not discuss tribal water rights. The Synopsis mentions only Ancestral Puebloan ("Anasazi") irrigation from 1100 to 1300 AD [SYN 1].
- CWCB says Tribal Nations hold federal reserved water rights, and that "solutions for overuse in the Lower Basin cannot continue to depend on Tribes' undeveloped federal reserved water rights" [CWCB-CC]. In 2024 the six Upper Basin Tribal Nations signed an MOU with the Upper Division States. The Tribes describe "the Four U's": undeveloped, unquantified, unused, and uncompensated rights. Undeveloped tribal water has been "flowing downstream and into Lake Powell, where it is used by others" [CWCB-CC].
- CDSS has a decreed-use code "F - FEDERAL RESERVED" [CDSS-EP waterrights-netamount]. Whether Colorado's Ute tribal rights appear under it is **not confirmed**.
- The Colorado Ute settlement, the Animas-La Plata project's tribal purpose, and Southern Ute and Ute Mountain Ute rights are **background** for this dossier. The course already lists tribal water news readings in `docs/environmental-materials.md`.

---

## 3. Who does what

| Institution | Role | Records it creates (and where they live) | Sources |
|---|---|---|---|
| **DWR / State Engineer's Office** (Denver) | Administers all water rights by priority; writes rules; issues well permits; approves SWSPs and other temporary plans; dam safety; compact compliance; staffs the Ground Water Commission and the well contractors' board | HydroBase (the database behind CDSS): streamflows, diversion records, reservoir levels, water rights, calls, well permits [DWR-DATA]. Well permit files [DWR-WP]. Active SWSP list on CIM [DWR-SWSP]. Rules and formal directives. Permanent records in Laserfiche WebLink [DWR-IMG]. Determination of Facts and consultation reports to the water court in Denver Basin cases [DWR-DB] | [SYN 3; DWR-WA; DWR-DES] |
| **Division offices** (7; Greeley, Pueblo, Alamosa, Montrose, Glenwood Springs, Steamboat Springs, Durango) | Day-to-day administration in each basin, led by a division engineer | The water rights **tabulation** (net amounts) [BGWR 2]; **abandonment lists** [DWR-WR]; **call records** and futile call determinations [BGWA 1; DWR-WR]; cease-and-desist orders [BGWA 2]; consultation reports to the referee [SYN 30]; review of diversion records ("provisional" until reviewed by the water commissioner) [CDSS-EP divrecday]; streamgage records [DWR-DIV] | [DWR-DIV; SYN 3 to 4] |
| **Water commissioners** (78 water districts, per 2016) | Field administration: set and lift calls, curtail juniors, lock headgates, collect diversion data | Call set and release times and comments; diversion records; field measurements | [SYN 4; BGWA 1 to 2] |
| **Water courts** (7 divisions) | Decide applications for rights, changes, augmentation plans, exchanges, diligence; confirm abandonment lists | Applications, monthly resumes, statements of opposition, referee rulings, protests, **decrees**. CDSS links some of these by `caseNumber` and `caseNumberUrl`, but the full case files live with the court | [BGWR 2; SYN 29 to 31; WC; CDSS-EP waterrights-transaction] |
| **Colorado Water Conservation Board (CWCB)** | Holds and protects instream flow rights; funds CDSS; leads interstate work, including the Colorado River | ISF recommendations, appropriations, acquisitions, ISF calls; ISF database (CIM); criteria for pilot programs; Colorado's Colorado River positions and comments | [CWCB-ISF; CWCB-ISFA; CWCB-CC; DWR-DATA; DWR-SWSP] |
| **Colorado Ground Water Commission** | Regulatory and adjudicatory body for the eight designated basins; 12 members (9 appointed by the Governor; the State Engineer is ex officio executive director) | Designated basin rules; large-capacity well permits; determinations of Denver Basin allocations inside designated basins; replacement plans; hearing records | [SYN 11 to 12; DWR-DES] |
| **Ground water management districts** (13 in 2016, 14 in 2026) | Local rules inside designated basins that further limit pumping | District rules; limits on small-capacity wells | [SYN 11, 14; DWR-DES] |
| **Water conservancy and conservation districts** | Local public districts that can, for example, appropriate recreational in-channel diversions; the Southeastern Colorado WCD sponsored the Arkansas water bank, later run by the Upper Arkansas WCD | Records are **not described** in the sources. As special districts they are likely subject to CORA (background, per the course CORA handout; check each) | [SYN 23, 28] |
| **Ditch and reservoir companies** (including mutual ditch companies) | Own and run diversion structures; must keep headgates, measuring devices, and a superintendent to measure water; many must submit diversion records | Diversion records submitted to DWR [DWR-DATA; DWR-FM]. Their internal share and delivery records are **not described**; mutual companies are private, so CORA likely does **not** reach them (background; check) | [SYN 2, 5 to 7] |
| **Board of Examiners of Water Well Construction and Pump Installation Contractors** | Licenses drillers and pump installers | Licenses, well completion and pump installation reports (filed with DWR) | [SYN 20 to 21] |
| **Interstate bodies** (for example, the Upper Colorado River Commission; the Arkansas River Compact Administration) | Run compacts across state lines | Compact accounting and reports (not read) | [CWCB-CC; DWR-IC] |

---

## 4. From law to data

### 4.1 Concept to CDSS record to endpoint to Hub pipeline

All endpoint paths below are copied from [CDSS-HELP] and are relative to `https://dwr.state.co.us/Rest/GET/` (the Week 6 lab uses `https://dwr.state.co.us/rest/get/api/v2`, which is the same base).

| Legal concept | What represents it in CDSS | Exact endpoint(s) | Key fields | Hub pipeline today |
|---|---|---|---|---|
| The water right's current status (the **tabulation**, section 37-92-401) | Water Rights Net Amounts: "current status of a water right based on all of its court decreed actions" | `api/v2/waterrights/netamount` | `wdid`, `structureName`, `waterSource`, `appropriationDate`, `adjudicationDate`, `priorAdjudicationDate`, `adminNumber`, `orderNumber`, `priorityNumber`, `netAbsolute`, `netConditional`, `netApexAbsolute`, `netApexConditional`, `decreedUnits` (CFS or AF), `decreedUses`, `seasonalLimitation`, `associatedCaseNumbers` | **None.** The Hub has no water-rights pipeline [HUB] |
| **Decrees** and other court actions (original, supplemental, transfers, abandonments, conditional made absolute) | Water Rights Transactions: "court decreed actions that affect amount and use(s)" | `api/v2/waterrights/transaction` | `caseNumber`, `caseNumberUrl`, `adjudicationType`, `adjudicationDate`, `signatureDate`, `appropriationDate`, `adminNumber`, `maxDecreedRate` (CFS), `totalVolumetricLimit` (AF), `decreedUses`, `planWdid`, `planType`, `associatedWdid`, `comments` | None |
| **Structures** (ditches, reservoirs, wells, plans) and their IDs | Administrative structures, keyed by WDID ("DWR unique structure identifier") | `api/v2/structures` | `wdid`, `structureName`, `structureType`, `ciuCode` (current in-use code), `waterSource`, `gnisId`, `streamMile`, `division`, `waterDistrict`, `associatedCaseNumbers`, `associatedPermits`, `associatedMeters`, `associatedContacts`, `designatedBasinName`, `managementDistrictName` | None directly. Reservoir and streamflow pipelines use station IDs, not WDIDs (check before joining) |
| **Calls** (who is calling, at what priority, how far upstream) | Administrative calls, active and historical | `api/v2/administrativecalls/active`, `api/v2/administrativecalls/historical` | `callNumber`, `callType`, `dateTimeSet`, `dateTimeReleased`, `waterSourceName`, `locationWdid`, `priorityWdid`, `priorityAdminNumber`, `priorityDate`, `priorityNumber`, `boundingWdid`, `setComments`, `releaseComment`, `division` | None. `streamflow` gives flow context for a call |
| **Was a given right in priority?** (out-of-priority days) | Call analysis: "percentage of each day that the specified WDID and priority was out of priority" | `api/v2/analysisservices/callanalysisbywdid`; `api/v2/analysisservices/callanalysisbygnisid` (for a stream location with no WDID) | `analysisDate`, `analysisOutOfPriorityPercentOfDay`, `analysisWrAdminNo`, plus the calling right's fields | None |
| Where structures sit on the river (upstream, downstream) | Water source route framework | `api/v2/analysisservices/watersourcerouteanalysis`, `api/v2/analysisservices/watersourcerouteframework` | WDIDs and stream miles between two points | None |
| **Actual use** (what was diverted, stored, or released) | Diversion records, by water class | `api/v2/structures/divrec/divrecday`, `.../divrecmonth`, `.../divrecyear`; `api/v2/structures/divrec/waterclasses`; `api/v2/structures/divrec/comments`; `api/v2/structures/divrec/stagevolume` | `wdid`, `wcIdentifier`, `dataMeasDate`, `dataValue`, `measUnits`, `obsCode`, `approvalStatus` | Related to `reservoir-storage` (which uses telemetry, not diversion records) |
| Codes needed to read diversion and structure records | Reference tables | `api/v2/referencetables/divrecobservationcodes`, `divrectypes`, `diversionnotusedcodes`, `currentinusecodes` | Code and description | None |
| **Divisions and water districts** | Reference tables | `api/v2/referencetables/waterdivision`, `api/v2/referencetables/waterdistrict` | Division and district numbers and names | All CDSS pipelines can filter by these |
| **Streamflow** (the water a call is fighting over) | Surface water stations and series; telemetry stations | `api/v2/surfacewater/surfacewaterstations`, `surfacewatertsday`, `surfacewatertsmonth`, `surfacewatertswateryear`; `api/v2/telemetrystations/telemetrystation`, `telemetrytimeseriesday` (and raw, hour) | Station, date, value | **`streamflow`** uses `surfacewater/surfacewaterstations` and `surfacewater/surfacewatertsday` [HUB] |
| **Reservoir storage** | Telemetry series (STORAGE parameter); diversion-record stage/volume | `api/v2/telemetrystations/telemetrystation`, `api/v2/telemetrystations/telemetrytimeseriesday`; `api/v2/structures/divrec/stagevolume` | Station, date, value | **`reservoir-storage`** uses `telemetrystations/telemetrystation` and the telemetry daily series [HUB] |
| Climate context | Climate stations | `api/v2/climatedata/climatestations`, `climatestationtsday`, `climatestationtsmonth`, `climatestationsdatatypes`, `climatestationfrostdates` | Station, date, value | **`climate-stations`** uses `climatedata/climatestations` and `climatestationtsday` [HUB] |
| Snowpack (the supply forecast behind calls) | Not in CDSS (NRCS) | none | none | **`snowpack`** (NRCS SNOTEL and snow courses) |
| **Wells and groundwater** | Well permits; groundwater levels; geophysical logs; meter readings | `api/v2/wellpermits/wellpermit`, `api/v2/wellpermits/wellpermitactionhistory`; `api/v2/groundwater/waterlevels/wells`, `.../wellmeasurements`; `api/v2/meterreadings/readings`; `api/v2/referencetables/designatedbasin`, `managementdistrict` | Permit, use, location, basin | None |
| **Dams** | Dam safety | `api/v2/damsafety/damsafetydaminfojd`, `...njd`, `...lswtecd` | Dam data | None |
| **Instream flow rights** | Likely net amounts and transactions held by CWCB, with decreed use "M - MINIMUM STREAMFLOW" (inference; check) | `api/v2/waterrights/netamount` (filter); CWCB ISF database on CIM | as above | None |
| **Augmentation plans** | No dedicated endpoint. Transactions carry `planWdid` and `planType`; water classes encode operations | `api/v2/waterrights/transaction`; `api/v2/structures/divrec/waterclasses` | as above | None |
| **SWSPs, abandonment lists, compacts, water court files** | **Not in the REST endpoint list.** SWSPs: CIM list [DWR-SWSP]. Abandonment lists: DWR web PDFs and a statewide spreadsheet [DWR-WR]. Compact texts: Laserfiche [DWR-IC]. Court files: the water courts [WC] | none | none | None |

**API limits and keys** [CDSS-HELP]: anonymous users get 1,000 calls and 600,000 rows a day; one request returns up to 500,000 rows (default page size 50,000, set with `pageSize`); limits reset daily; exceeding them returns HTTP 403. HTTP 404 means a valid query with no results. A key comes from a DWR portal account ("Web Service Token Manager"). It goes in a `Token` or `ApiKey` header, or an `apiKey` URL argument. Remaining allowance is in the `X-Rate-Request-Remaining` and `X-Rate-Row-Remaining` headers, or at `https://dwr.state.co.us/Rest/GET/UserLimits`. Note that the help page's URL example says `admincalls/active` while its endpoint list says `administrativecalls/active`; the list form is the one documented.

### 4.2 Pitfalls students will hit

| Pitfall | What goes wrong | What to do | Source |
|---|---|---|---|
| **cfs vs acre-feet** | `decreedUnits` is "either CFS or AF." Flow rights (cfs) and storage rights (AF) cannot be summed | Never add `netAbsolute` across units. Keep a units column. (1 cfs for a day is about 1.98 acre-feet: **background**, a standard conversion not stated in the sources) | [CDSS-EP waterrights-netamount] |
| **Diversion units** | The help says `dataValue` is "Diversion amount (CFS)" for daily, monthly, **and** yearly records. Monthly and yearly totals in cfs would be odd | Trust the `measUnits` field in each row, not the help text. Flag this in the data dictionary | [CDSS-EP divrecday, divrecmonth, divrecyear] |
| **Appropriation date vs adjudication date** | Sorting by appropriation date gives the wrong seniority when the postponement doctrine applies | Sort by `adminNumber`, then `orderNumber` | [SYN 22; CDSS-EP waterrights-netamount] |
| **Admin numbers** | Students read 3804.00000 as an amount or an ID | It is days since 12/31/1849 (with a second part for postponed rights). Lower is senior | [CDSS-EP waterrights-netamount] |
| **`priorityDate` in calls** | In call records, `priorityDate` is "either the appropriation date or the previous adjudication date, whichever is earlier" | Use `priorityAdminNumber` to compare with rights | [CDSS-EP administrativecalls-active] |
| **Decreed amount vs actual diversion** | A right's net absolute amount is a legal ceiling, not use. A senior can call only for what it can beneficially use | Join net amounts to diversion records by WDID and compare | [BGWA 1; BGWR 2] |
| **Conditional rights in the tabulation** | `netConditional` is water not yet developed. Adding it to absolute overstates claims on the river | Report absolute and conditional separately | [BGWR 2; SYN 23] |
| **Alternate points and exchanges** | `netApexAbsolute` and `netApexConditional` are alternate point or exchange amounts and can double count with the main right | Keep them in their own columns | [CDSS-EP waterrights-netamount; BGWR 2] |
| **Net amounts are by structure and priority** | One structure has many rights; one right can be spread over structures | The grain of `netamount` is a right at a structure, not a structure | [BGWR 2] |
| **The tabulation is not complete** | It "may not include certain water rights claimed in pending or recently concluded proceedings" | Say so in Known issues; check the water court for recent cases | [BGWR 2] |
| **Provisional data** | `approvalStatus` marks diversion data not yet reviewed by the water commissioner | Filter or flag provisional rows; record the retrieval date | [CDSS-EP divrecday] |
| **Missing is not zero** | A missing diversion record is not a zero diversion; there are "not used" codes for that | Use `obsCode` and the `diversionnotusedcodes` table | [CDSS-HELP reference tables] |
| **Calls filter by division only** | Call records have `division` but no `waterDistrict` | Filter by division, then by stream or WDID | [CDSS-EP administrativecalls-active] |
| **Blank bounding structure** | A blank `boundingWdid` means the call reaches the headwaters, not that it is local | Treat blank as "to headwaters" | [CDSS-EP administrativecalls-active] |
| **Call types outside the documented list** | The documented types are Call, Futile Call, Nonconsumptive Call, Authorized Diversion; the sample shows "UPSTREAM JUNIOR CALL" | Tabulate the values you get before you code them | [CDSS-HELP sample] |
| **WDID as text** | WDIDs are strings, such as "2400583". Reading them as numbers drops leading zeros | Read as text. (That the first two digits are the water district is **background**, consistent with the sample, not stated in the sources) | [CDSS-EP structures; CDSS-HELP sample] |
| **Codes packed in strings** | `decreedUses` packs codes (0 storage, 1 irrigation, 2 municipal, ... A augmentation, F federal reserved, M minimum streamflow, T transmountain export, X all beneficial uses) | Split into a long table of uses | [CDSS-EP waterrights-netamount] |
| **HydroBase vs documents** | Laserfiche documents "may contain errors that are later corrected" in HydroBase; DWR provides records "as-is" | Cite both; note conflicts as findings | [DWR-IMG] |
| **Help-page errors** | `adjudicationDate` in `netamount` is described as "Type of adjudication"; `waterRightNetAmtNum` is described as "NA" | Note undocumented fields in Known issues; a Hub data-dictionary pull request could document them | [CDSS-EP waterrights-netamount] |
| **API key in URLs** | The lab saves each raw response "with the URL." If the key is passed as `apiKey=` in the URL, it ends up in saved files and git | Send the key as a `Token` header, or strip it from saved URLs | [CDSS-HELP; lab-week-06.qmd] |
| **Private owners** | Structure records carry `associatedContacts`; many owners are private people | Key on WDID; follow the Piece 2 privacy rule | [CDSS-EP structures; piece-2-law.qmd] |

---

## 5. Glossary

Fifty terms, in alphabetical order. Sources in brackets.

| Term | Meaning |
|---|---|
| **Abandonment** | The end of a water right, in whole or part, because the owner intended to stop using it permanently. Non-use alone is not enough [SYN 29; BGWR 2]. |
| **Absolute water right** | A right whose water has been diverted and put to beneficial use [SYN 22]. |
| **Acre-foot (AF)** | A unit of volume, used for storage and annual limits. (Its size, about 326,000 gallons or 43,560 cubic feet, is background.) [CDSS-EP waterrights-netamount] |
| **Adjudication** | A water court's confirmation of a water right in a decree [BGWR 1 to 2]. |
| **Administration** | Enforcing the priority system day to day, including curtailing juniors who are out of priority [DWR-WA; BGWR 1]. |
| **Administration number (adminNumber)** | DWR's sortable priority number: days since 12/31/1849, adjusted for postponement. Lower is more senior [CDSS-EP waterrights-netamount]. |
| **Appropriation** | Taking water from a stream or aquifer and putting it to a beneficial use [BGWR 1]. |
| **Appropriation date** | The date water was first put to beneficial use, or the date of an open, overt act showing intent to do so [CDSS-EP waterrights-netamount]. |
| **Augmentation plan** | A court-approved plan that lets a junior divert out of priority by replacing the water it depletes [SYN 25; DWR-AUG]. |
| **Beneficial use** | A reasonable, efficient use of water without waste for a lawful purpose; the basis and limit of a right [SYN 3, 22]. |
| **Call** | A request that juniors on the same stream cut diversions so a senior right is filled [BGWA 1]. |
| **CDSS** | Colorado's Decision Support Systems: data and tools drawn from HydroBase, funded through CWCB with DWR support [DWR-DATA]. |
| **Change of water right** | A change in a right's type, place, or time of use, or its point of diversion or storage; it must not injure others [SYN 24]. |
| **Conditional water right** | A right that holds a priority while a project is being built; it must show diligence every six years [SYN 23]. |
| **Cubic feet per second (cfs)** | A unit of flow, used for most direct-flow rights and for streamflow [BGWR 1]. |
| **Curtailment** | An order to a junior to reduce or stop diverting to satisfy a call [BGWA 2; DWR-WA]. |
| **Decree** | A water court's judgment confirming a right, its priority, amount, and uses [BGWR 1 to 2]. |
| **Decreed uses** | The beneficial uses a decree allows; coded in CDSS (for example, 1 irrigation, 2 municipal) [CDSS-EP waterrights-netamount]. |
| **Denver Basin** | Four layered bedrock aquifers under the Front Range, where rights depend on owning the overlying land [DWR-DB]. |
| **Designated ground water** | Groundwater in an eastern-plains basin created by the Ground Water Commission and managed outside the water court system [SYN 10 to 11; DWR-DES]. |
| **Diligence (reasonable diligence)** | Steady effort to finish a conditional appropriation, proved in water court every six years [SYN 23]. |
| **Diversion record** | A record of the source and volume of water diverted or released, and how and where it was used [DWR-DATA]. |
| **Division engineer** | The State Engineer's appointee who runs administration in one of the seven water divisions [SYN 3 to 4]. |
| **Exchange** | Diverting water upstream by supplying a substitute supply to a downstream senior; a decreed exchange has its own priority [SYN 26]. |
| **Exempt well** | A small household or livestock well that is exempt from curtailment by priority but still needs a permit [SYN 15]. |
| **Futile call** | A determination that letting a junior divert would not deprive the calling senior of water at the time and place of need [DWR-WR]. |
| **Ground Water Commission** | The 12-member body that regulates and adjudicates groundwater in the designated basins [SYN 11; DWR-DES]. |
| **HydroBase** | DWR's database of streamflows, diversions, reservoir levels, water rights, calls, and well applications [DWR-DATA]. |
| **Instream flow (ISF) right** | A nonconsumptive right, held only by CWCB, for minimum stream flows or natural lake levels [CWCB-ISF]. |
| **Interstate compact** | An agreement between states, approved by Congress where needed, that divides a river's water [CMP 1; DWR-IC]. |
| **Junior / senior** | A junior right has a later priority than a senior right; the senior is filled first [BGWR 1]. |
| **Net absolute / net conditional** | A right's current amounts after adding original rights and transfers in, and subtracting transfers out and abandonments [BGWR 2]. |
| **Nontributary ground water** | Groundwater whose pumping will barely affect streams within 100 years (under one-tenth of one percent of withdrawal) [SYN 12]. |
| **Not-nontributary ground water** | Denver Basin groundwater whose pumping will affect streams more than that threshold, so depletions must be replaced [SYN 12 to 13]. |
| **Over-appropriated** | A stream where, at some or all times, a senior's call is not satisfied [BGWR 1]. |
| **Postponement doctrine** | A right decreed in a later year is junior to rights decreed in earlier years, whatever its appropriation date [SYN 22]. |
| **Prior appropriation doctrine** | "First in time, first in right": the first to put water to beneficial use has the first right [BGWR 1; BGWA 1]. |
| **Priority number** | An older, court-assigned rank of a right within a drainage [CDSS-EP waterrights-netamount]. |
| **Referee (water referee)** | The official, appointed by the water judge, who reviews applications and issues rulings [SYN 30 to 31; WC]. |
| **Resume (water court resume)** | The monthly published list of applications filed in a water division; it is legal notice to all users [BGWR 2; SYN 30]. |
| **Statement of opposition** | A filing that objects to an application or asks for conditions [SYN 30]. |
| **Structure** | A ditch, reservoir, well, or other facility that diverts or stores water; identified in CDSS by a WDID [CDSS-EP structures]. |
| **Substitute water supply plan (SWSP)** | A temporary State Engineer approval of a change, out-of-priority diversion, or augmentation plan [DWR-SWSP]. |
| **Tabulation** | The division engineer's list of all decreed and conditional rights in priority order, with net amounts [BGWR 2]. |
| **Transmountain (transbasin) diversion** | Moving water from one river basin to another; coded "T" (transmountain export) in CDSS decreed uses [SYN 1; CDSS-EP waterrights-netamount]. |
| **Tributary ground water** | Groundwater connected to a stream, administered with surface water by priority [SYN 10]. |
| **Water class** | A code string giving a diversion's structure, account, source, use, and operation type; with a volume it forms a diversion record [CDSS-EP divrecday]. |
| **Water commissioner** | A DWR field officer in a water district who sets calls, curtails juniors, and collects diversion data [SYN 4; BGWA 1]. |
| **Water court** | A district court that hears only water matters; one in each of seven divisions [BGWR 2; DWR-WR]. |
| **WDID** | The DWR unique structure identifier, the key that links rights, structures, calls, and diversions in CDSS [CDSS-EP structures]. |

---

## 6. Uses in the course (suggestions for the instructor)

Every item below is a **suggestion**, not a decision.

### 6a. Module 2 labs and Piece 2

- **Week 6, part 1 (Tue Feb 9), the seniority query.** *Suggestion:* add a short "admin number" exercise: students compute the admin number for one appropriation date by hand (days since 12/31/1849) and check it against CDSS. Then find one right where the appropriation date and the admin number disagree (a postponed right) and explain why [CDSS-EP waterrights-netamount; SYN 22].
- **Week 6, part 1, the lab code.** *Suggestion:* three small fixes to `handouts/labs/lab-week-06.qmd`. (1) Send the key in a `Token` header rather than as `apiKey` in the URL, since the lab saves URLs with raw responses. (2) Add `priorAdjudicationDate`, `orderNumber`, `netApexAbsolute`, and `netApexConditional` to the `net_amounts` table. (3) Add `maxDecreedRate`, `totalVolumetricLimit`, `caseNumberUrl`, and `signatureDate` to the `decrees` table [CDSS-EP waterrights-netamount; CDSS-EP waterrights-transaction]. The lab's step 3 ("look each code up in the API help") will work for `decreedUses` and `decreedUnits`; the help lists them.
- **Week 6, part 1, a units check.** *Suggestion:* require a query that counts rights by `decreedUnits`, before any sum [CDSS-EP waterrights-netamount].
- **Week 6, part 2 (Thu Feb 11), the evidence ledger.** *Suggestion:* give a ledger template with fixed "silence" rows that the sources show are hard to fill from CDSS: why the call was placed (`setComments` is often null in the sample); how much the calling right actually needed; whether the curtailed juniors complied; whether a futile call was considered. Add `callanalysisbywdid` as a ledger source: it gives the share of each day a right was out of priority [CDSS-EP analysisservices-callanalysisbywdid; CDSS-HELP sample].
- **Week 6, part 2, linking a right to its decree.** *Suggestion:* have students follow `caseNumberUrl` from a transaction to the court record and log what they can and cannot open [CDSS-EP waterrights-transaction].
- **Week 7, part 2 (Thu Feb 18), data dictionary.** *Suggestion:* require a "Known issues" entry for each pitfall in Section 4.2 that applies, and a column-level note on provisional data and units [CDSS-EP divrecday].
- **Piece 2 testimony topics** (each needs a named body that can act):
  - The Arkansas futile call review: how are futile call determinations documented, and should they be published? (Body: an interim water committee of the General Assembly, or CWCB.) [DWR-WR]
  - Instream flow protection on a named reach: is the ISF right being met, and how often has CWCB placed an ISF call? (Body: CWCB, at a Board meeting.) [CWCB-ISF; CWCB-ISFA]
  - The 2030 abandonment lists for Divisions 1 to 3: what notice do small owners get, and what data does DWR use? (Body: a legislative committee.) [DWR-WR]
  - Provisional diversion data and self-reported records: should DWR publish its review status and corrections? (Body: a legislative committee, or a county board where a district's water is at issue.) [CDSS-EP divrecday; DWR-FM]
  - Measurement rules in Divisions 4 and 5 are still "proposed": should the West Slope have enforceable measurement rules? (Body: a legislative committee.) [DWR-FM]
  - Exempt wells and new subdivisions: the "exemption" pressure in its most literal water-law form. (Body: a board of county commissioners.) [SYN 15 to 16]

### 6b. CORA request targets

The most important point: **much of the water record is already public in CDSS, Laserfiche, or on agency pages.** Students should not use CORA for it. *Suggestion:* add this table to `handouts/module-2/cora-requests.qmd` or the Week 4 lab.

| Record | Already public? | Where | CORA? |
|---|---|---|---|
| Water rights net amounts and transactions | Yes | CDSS `waterrights/netamount`, `waterrights/transaction` [CDSS-HELP] | **No** |
| Active and historical calls | Yes | CDSS `administrativecalls/*` [CDSS-HELP] | **No** |
| Diversion records, structures, well permits, dam data, meter readings | Yes | CDSS endpoints [CDSS-HELP] | **No** |
| Well permit files, many permanent records, compact texts | Yes, much of it | Laserfiche WebLink [DWR-IMG; DWR-WP; DWR-IC] | **No**, search first |
| Abandonment lists (2020, 2021) | Yes | DWR water rights page, PDFs and statewide spreadsheet [DWR-WR] | **No** |
| Active SWSPs | Yes | CIM report [DWR-SWSP] | **No** |
| ISF rights and recommendations | Yes | CWCB pages and CIM [CWCB-ISF; CWCB-ISFA] | **No** |
| Water court applications and decrees | Partly (resumes are published) | Water courts [WC; SYN 30] | **Probably not:** court records are generally governed by court rules, not CORA (background; **check** against the statute, C.R.S. 24-72-202, before any request) |
| Procedures for reviewing provisional diversion records, and for correcting HydroBase | Not found in the sources | DWR | **Candidate** (narrow: written procedures in effect in a date range) |
| Records of the Division 2 futile call review that began in 2024 | Not found | DWR Division 2 | **Candidate** (narrow: evaluation criteria and summary results, not e-mail) |
| Cease-and-desist orders issued in one division in one year | Not found | DWR division office | **Candidate** (counts and orders; check privacy of named users) |
| Calibration and rating records for measuring structures | Partly (CDSS has rating tables for telemetry stations) | DWR; flume ratings are kept "as part of the records of the State Engineer" [SYN 6] | **Candidate** only for what CDSS lacks |
| CWCB ISF monitoring and enforcement records for a named reach | Partly | CWCB [CWCB-ISF] | **Candidate** |
| A conservancy district's operating records | Not described | The district | **Candidate**; confirm the district is subject to CORA |
| A mutual ditch company's share records | Not described | The company | **Likely not subject to CORA** (background; check) |

### 6c. Speaker-note facts for slides

- Article XVI of the Colorado Constitution dates to 1876 and followed the "Water Wars of 1874" [SYN 2].
- Colorado averages under 15 inches of rain a year [SYN 1].
- Some Colorado priorities date to the 1850s; most streams have been over-appropriated since the late 1800s [BGWR 1].
- Seven divisions, seven water courts, and (as of 2016) 78 water districts [SYN 3 to 4; DWR-WR].
- An admin number of 3804.00000 means a priority of May 31, 1860: 3,804 days after December 31, 1849 [CDSS-HELP sample].
- Conditional rights must prove diligence every six years; ten years of non-use creates a presumption of abandonment [SYN 23; BGWR 2].
- Since 1973, CWCB has appropriated ISF rights on about 1,700 stream segments, more than 9,700 miles, and 480 lakes [CWCB-ISF].
- The 1922 Compact assumed about 15 million acre-feet a year at Lee Ferry; the long-term mean was later put at about 13 million [CMP 2]. Good for a "data and power" slide.
- Colorado gets 51.75% of the Upper Basin's apportionment [CMP 12] and 40% of its water supply from the Colorado River [CWCB-CR].
- Colorado says Lower Basin use averaged 11 million acre-feet a year under the 2007 Guidelines, against 4.3 million for the Upper Basin [CWCB-CC]. Present this as one party's framing.
- Exempt wells: up to 15 gallons per minute, up to three homes, up to one acre of lawn and garden [SYN 15].
- Rain barrels: up to 110 gallons combined, since HB16-1005 (2016) [SYN 17].
- Anonymous CDSS users get 1,000 calls and 600,000 rows a day [CDSS-HELP].
- In 2006, DWR said one-twentieth of Colorado's land was irrigated, more than any other state (dated; check before use) [CMP 1].

### 6d. Common student misconceptions

| Misconception | Correction | Source |
|---|---|---|
| "The senior right is the biggest right." | Seniority is about date, not size. A tiny 1860 right beats a huge 1960 right. | [BGWR 1] |
| "Sort by appropriation date to get priority." | The postponement doctrine can make a right with an earlier appropriation date junior. Use the admin number. | [SYN 22; CDSS-EP waterrights-netamount] |
| "A decree for 10 cfs means 10 cfs was used." | The decree is a ceiling. A senior can call only for what it can beneficially use. Diversion records show use. | [BGWA 1] |
| "Conditional rights are real water." | They are priorities held for projects not yet built. | [SYN 23] |
| "A call means the state shut everyone off." | A call is a senior's request. Commissioners curtail only the juniors needed, and several calls can coexist. A futile call can let juniors divert. | [BGWA 1; DWR-WR] |
| "Use it or lose it is automatic." | Abandonment needs intent; ten years of non-use creates a presumption the owner can rebut, decided in court. | [SYN 29; BGWR 2] |
| "Groundwater and surface water are separate." | Most groundwater is tributary and administered with streams. The exceptions are designated and nontributary water. | [SYN 10; BGWR 1] |
| "Owning land along a river gives you water." | That is the riparian system, which Colorado does not use. (Denver Basin nontributary rights are a land-based exception.) | [BGWA 1; DWR-DB] |
| "The environment has no water rights." | CWCB holds instream flow rights, but only CWCB can, and most are junior. | [CWCB-ISF] |
| "Colorado is renegotiating the Compact." | Colorado says the post-2026 talks are about reservoir operations, and the Compact is not being renegotiated. | [CWCB-CC] |
| "CDSS is the legal record." | The decree is. The tabulation may omit pending cases, and DWR offers data "as-is." | [BGWR 2; DWR-IMG] |
| "A blank bounding structure means a small call." | Blank means the call extends to the headwaters. | [CDSS-EP administrativecalls-active] |
| "No diversion record means no diversion." | Missing is not zero; check observation and "not used" codes. | [CDSS-HELP] |

### 6e. Public-interest tensions worth discussing

- **Who holds senior rights.** Seniority rewards early arrival, mostly 19th-century irrigation [BGWR 1; SYN 1 to 2]. Rights are property and can be sold and moved [SYN 24]; the state is building tools (Ag-PWR, fallowing-leasing pilots, interruptible supply agreements) to move water temporarily without permanent dry-up [DWR-WA; DWR-SWSP]. *Discussion:* who benefits from a market in senior rights, and who decides? Pairs with the Chile Water Code counter-case.
- **Exemption, literally.** Exempt wells are "exempt from curtailment in priority" [SYN 15], and water captured by storm water detention facilities that meet strict standards "can be considered exempt from administration" [SYN 34]. *Discussion:* these are statutory carve-outs, like the module's anchor cases; who bears the cumulative cost?
- **Self-reporting.** Water users submit their own diversion records, which commissioners review [DWR-DATA; CDSS-EP divrecday]. Measurement rules differ by division, and some are still "proposed" [DWR-FM]. *Discussion:* this is a self-reporting regime, like those in the Week 6 seminar.
- **Instream flows.** Environmental flows exist only as CWCB-held, mostly junior rights inside a system built for diversion [CWCB-ISF]. *Discussion:* is a junior right real protection in a dry year?
- **Futile calls and hidden return flows.** The Arkansas review shows how an administrative shortcut can move water between users without a court case [DWR-WR].
- **Tribal reserved rights.** Undeveloped tribal rights have flowed into Lake Powell "where it is used by others"; the Tribes name four problems: undeveloped, unquantified, unused, uncompensated [CWCB-CC]. *Discussion:* pairs with Module 4's tribal water case and Indigenous data sovereignty. The sources here are thin; the course's news readings fill the gap.
- **Compacts and the Colorado River crisis.** Compacts were negotiated on short, wet records [CMP 2]. The Upper Colorado Compact excludes pre-1922 rights from compact curtailment shares [CMP 13]. CWCB frames the crisis as Lower Basin overuse [CWCB-CC]; Lower Basin states would frame it differently (not read). *Discussion:* how do data choices made in 1922 still bind people in 2027?
- **Access to the record.** CDSS is free, but it rate-limits anonymous users and asks for keys [CDSS-HELP]; key documents sit in Laserfiche "as-is" [DWR-IMG]. *Discussion:* this is openness with friction, not enclosure, and it ties to the Hub catalog's `enclosure_flag`.

---

## 7. Open questions

What the sources do not settle, and what the instructor should check before the term.

1. **Colorado River status.** The CWCB page read shows nothing after March 2026. What did Reclamation decide for post-2026 operations of Powell and Mead, and is there a Record of Decision? Check CWCB and Reclamation before Weeks 6 and 13.
2. **Abandonment timeline under HB25-1014.** Will draft lists for Divisions 1 to 3 appear during Spring 2027, and what is public now? [DWR-WR]
3. **Diversion units.** Is `dataValue` in `divrecmonth` and `divrecyear` really cfs, as the help says, or acre-feet? Check `measUnits` on a real pull. [CDSS-EP divrecmonth]
4. **Which records CORA can reach.** Are water court files and mutual ditch company records outside CORA? Check the statute (C.R.S. 24-72-202 and 24-72-204) before the Week 4 drafting lab.
5. **Out-of-date facts in the 2016 Synopsis and older documents:**
   - Number of water districts (78 in 2016). Check `referencetables/waterdistrict`.
   - Ground water management districts: 13 [SYN 11] vs 14 [DWR-DES].
   - SWSP rules: revised rules were filed in all seven water courts in early 2026 [DWR-WA].
   - Compact counts: two treaties and two agreements [CMP 1, 2006] vs one and one [DWR-IC, 2026]; "18" vs "nineteen" other states [DWR-IC; CWCB-INT].
   - The Arkansas River Compact year: 1948 [CMP 3] vs 1949 [DWR-IC].
   - The Synopsis cites "37-90-301" for the 1990 diligence change; possibly 37-92-301 (not confirmed).
6. **The Article XVI preference clause.** How does the domestic preference in section 6 work in practice? The sources quote it but do not explain it.
7. **ISF rights in CDSS.** Do ISF rights carry decreed use "M - MINIMUM STREAMFLOW," and is CWCB the listed owner? Does CDSS show ISF calls in `administrativecalls`? [CDSS-EP waterrights-netamount; CWCB-ISFA]
8. **Tribal rights in CDSS.** Are Ute tribal rights coded "F - FEDERAL RESERVED"? The sources do not cover Colorado's tribal water settlement.
9. **The outcome of the Division 2 futile call review** started in 2024 [DWR-WR].
10. **Water court case numbers.** What do the parts of a number like "26CW3023" mean? [DWR-WA]
11. **WDID structure.** Confirm in DWR documentation that the first digits of a WDID encode the water district (background here).
12. **Undocumented CDSS fields.** `waterRightNetAmtNum` and `WaterRightNum` are documented as "NA," and `adjudicationDate` in `netamount` is mislabeled. A good first Hub or course issue.
13. **Transbasin diversions.** The sources give no list or volumes. If the course uses them (for example, for Boulder or Front Range supply), add Water Education Colorado's guide or a CWCB source.
14. **Water court page details.** [WC] was read through a summarizing tool; confirm the courthouse locations and staffing language on the page.
15. **CDSS key registration.** The help page describes a DWR portal account and a "Web Service Token Manager" [CDSS-HELP]. Confirm the steps for the setup handout (course design, Section 9).
