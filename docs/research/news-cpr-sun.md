# Candidate news readings: CPR News and The Colorado Sun (environment coverage)

> **About this file.** This is a December 8, 2026 review of two Colorado outlets' environment coverage, made to find candidate readings, extension ideas, and guest-speaker leads for the course (see `docs/environmental-materials.md`). It was made with automated web reading. Some sites blocked direct reading, so some dates come from article URLs and some bylines are marked "unconfirmed." Check each item on the outlet's own site before assigning it. People are named only in their published professional roles, as leads; nobody was contacted. Headlines are quoted as published, except that em-dashes are replaced with commas.

Prepared 2026-12-08 for INFO 4871/5871 "Public Interest Data Science" (Spring 2027), environmental theme and Colorado Environmental Data Hub (CUPIDS-Lab/co-water-data).

## How this list was built, and how far to trust each field

- **CPR (cpr.org):** WebFetch got HTTP 403 for every cpr.org page: the category page, its `/page/2/`, the RSS feed, individual articles, and the `pod.cpr.org` mirror, which redirects to www. All CPR items therefore come from **web search results**, which gave the headline, URL and summary text. **Dates come from the date path in each CPR URL** (`/YYYY/MM/DD/`). Bylines were confirmed only where a republished copy could be read (KUNC or Coyote Gulch); the source is noted for each. Every other CPR byline is marked **unconfirmed**.
- **Colorado Sun (coloradosun.com):** The environment category page 1 loaded once (10 most recent stories, Nov 24 to Dec 8, 2026, with bylines and dates). Later requests, including pages 2 and 3 and most single articles, got **HTTP 429 (rate limited)**. Two Sun articles were fetched in full (Palisade low flows; antiquated dams). The other Sun items come from web search, with **dates taken from the URL path**. Some bylines were confirmed through KUNC republication (Colorado Capitol News Alliance) or a Sun tag-page listing returned in search.
- **Partnership note:** Shannon Mullane's and Michael Booth's water stories are often co-published by the Sun and **Fresh Water News** (Water Education Colorado). Many CPR Colorado River stories are **Mountain West News Bureau / KJZZ** pieces by Alex Hager, republished on CPR and KUNC.
- **Experts and officials** are listed only where a fetched page or a search-result excerpt named them. Each one says where the name came from. These are leads only: nobody was contacted and no contact information was looked up.
- **Pipeline reproducibility key:**
  - Hub pipelines: **RES** = reservoir storage (CO DWR/CDSS, USBR RISE); **SF** = streamflow (USGS NWIS, CO DWR/CDSS); **SNOW** = snowpack (NRCS SNOTEL and snow courses); **CLIM** = daily climate stations (CO DWR/CDSS).
  - Modules: Opening = data infrastructuring and rescue; M1 Journalism = collect, enclosure to openness, op-ed; M2 Law = document, exemption to oversight, testimony, water rights and CORA; M3 Assurance = verify, audit-washing to verification; M4 Planning = sustain, erosion to ownership, Indigenous data sovereignty.

---

## Part 1. CPR News (cpr.org/category/environment)

### CPR-1. Why scientists still use a milk scale and antique aluminum tubes to track Colorado's record-low snowpack
- **URL:** https://www.cpr.org/2026/04/06/how-scientists-measure-low-snowpack-colorado/
- **Date:** 2026-04-06
- **Byline:** Sam Brasch. Source: the Coyote Gulch repost of 2026-04-08 credits "Sam Brasch, Colorado Public Radio". Not seen on the CPR page.
- **Summary:** Follows Colorado Snow Survey technicians measuring snow courses by hand with a hollow aluminum tube and a spring-powered milk scale. Of 64 Colorado sites with at least 50 years of data, 60 hit record lows or tied them, which confirmed 2026 as the worst snowpack year on record.
- **Uses:**
  - (a) **Opening / M3 Assurance, week 1-2 or the M3 kickoff.** A concrete look at the labor and instruments behind a "number": manual snow courses versus automated SNOTEL. Good for asking what "verification" means for an agency data product.
  - (b) **Extension:** add the NRCS snow course records (the manual, long-record sites) to the SNOW pipeline next to SNOTEL. Then reproduce the "60 of 64 long-record sites at record low" claim. The story also mentions Airborne Snow Observatory (ASO) data in a photo caption. Possible new Hub source: ASO lidar SWE products.
  - (c) **Guest leads:** Sam Brasch (reporter). Quoted (per repost): Mike Ardison, hydrologic technician, Colorado Snow Survey; Brian Domonkos (title not shown in the excerpt); Russ Schumacher, professor of atmospheric science at Colorado State University and Colorado's state climatologist.
- **Pipeline reproducibility:** **Yes, SNOW.** The record-low count is reproducible if the pipeline covers the long-record snow courses as well as SNOTEL.

### CPR-2. The Colorado River's biggest reservoirs are in 'uncharted territory' after new record low
- **URL:** https://www.cpr.org/2026/07/21/colorado-river-reservoirs-record-low/
- **Date:** 2026-07-21
- **Byline:** Alex Hager (KJZZ / Mountain West News Bureau). Source: the KUNC republication of the same headline, 2026-07-21. Not seen on the CPR page.
- **Summary:** Combined Lake Powell and Lake Mead storage reached its lowest level since May 1957, before Powell existed, according to a new paper by academics and retired water officials. With the states deadlocked, federal rules and possible litigation were expected.
- **Uses:**
  - (a) **M1 Journalism (collect)**, a model of a "headline number" built from public reservoir data. Students can rebuild the combined-storage series.
  - (b) **Extension:** a RES pipeline notebook that sums Powell and Mead live storage from USBR RISE and tests the "lowest since 1957" claim. Data source cited: a paper co-authored by Jack Schmidt; reservoir storage records.
  - (c) **Guest leads:** Alex Hager (reporter). Jack Schmidt, director of the Center for Colorado River Studies, Utah State University (per the KUNC version).
- **Pipeline reproducibility:** **Yes, RES (USBR RISE).** Pre-1963 Mead-only history may need archival Reclamation data.

### CPR-3. 'No good news': Colorado River forecast gets historically bad
- **URL:** https://www.cpr.org/2026/05/08/colorado-river-forecast-historically-bad/
- **Date:** 2026-05-08
- **Byline:** unconfirmed
- **Summary:** The May forecast projected about 800,000 acre-feet of inflow into Lake Powell through July. That would be the lowest summer inflow in the reservoir's history (per the search-result summary).
- **Uses:**
  - (a) **M3 Assurance:** contrasts a forecast product (Colorado Basin River Forecast Center) with observed outcomes. An audit could compare May forecasts to realized inflow.
  - (b) **Extension:** add CBRFC forecast archives as a Hub source, then do a forecast-versus-observed verification using the RES (Powell unregulated inflow in RISE) and SF pipelines.
  - (c) **Guest leads:** reporter unconfirmed; no quoted names were confirmed.
- **Pipeline reproducibility:** **Partly.** RES/RISE gives observed inflow after the fact. The forecast itself comes from CBRFC, which is not a Hub pipeline.

### CPR-4. Should new rules for the Colorado River save some water for the river itself?
- **URL:** https://www.cpr.org/2026/07/16/new-rules-colorado-river-water-for-river/
- **Date:** 2026-07-16 (CPR URL). The KUNC republication is dated 2026-07-19.
- **Byline:** Alex Hager (KJZZ). Source: the KUNC version.
- **Summary:** Environmental advocates argue that post-2026 Colorado River rules should reserve flow for the river ecosystem, for example through an "operationally neutral conservation pool" in the big reservoirs. An analyst said these ideas seemed unlikely to make it into the next rules.
- **Uses:**
  - (a) **M4 Planning (sustain / ownership):** who "owns" water left in the river, and how environmental flows are measured and accounted for.
  - (b) **Extension:** a proposal-style final project that defines an environmental-flow metric from the SF pipeline (USGS gauges below major diversions).
  - (c) **Guest leads (as printed on KUNC):** Christian Fauser, public lands coordinator, Arizona Wildlife Federation; Sara Porterfield, Colorado River program director, Trout Unlimited; John Berggren, water policy manager, Western Resource Advocates; Mike Connor, former Bureau of Reclamation commissioner (Obama administration).
- **Pipeline reproducibility:** **No** (policy story). The SF pipeline gives context only.

### CPR-5. Colorado is spared from mandatory cuts as feds finalize Colorado River rules for next two years
- **URL:** https://www.cpr.org/2026/08/21/colorado-no-mandatory-cuts-colorado-river-rules/
- **Date:** 2026-08-21
- **Byline:** unconfirmed
- **Summary:** Reclamation's final operating plan for the big reservoirs calls for no mandatory cuts to Upper Basin states, though Colorado still faces its own drought-driven shortages. The plan limits how much is released from Lake Powell.
- **Uses:**
  - (a) **M2 Law (document):** reading a federal record of decision and EIS as primary documents.
  - (b) **Extension:** a document-tracking source for Reclamation decision documents and 24-Month Study releases (watch for link rot, M4).
  - (c) **Guest leads:** no names confirmed.
- **Pipeline reproducibility:** **Partly, RES.** Release volumes and Powell elevations are in RISE.

### CPR-6. Facing 'devastatingly low' reservoir levels, Colorado River communities get creative
- **URL:** https://www.cpr.org/2026/08/05/drought-colorado-river-water-shortage-kremmling/
- **Date:** 2026-08-05
- **Byline:** unconfirmed
- **Summary:** Small Colorado towns and farms (the search summary names Cuchara, La Veta, and users on the Florida River) cope with shrinking supplies. Federal plans leave out the local details of who gets cut.
- **Uses:**
  - (a) **M1 Journalism:** local "human" angle that pairs with a data finding, as a model for the op-ed assignment.
  - (b) **Extension:** a small-reservoir watch list from CDSS reservoir telemetry for the communities named.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly, RES (CDSS)**, if the named local reservoirs have CDSS telemetry or diversion records.

### CPR-7. Winter drought continues to deepen across Colorado, threatening spring water supply
- **URL:** https://www.cpr.org/2026/01/20/winter-drought-threatens-spring-water-supply/
- **Date:** 2026-01-20
- **Byline:** unconfirmed. A search on Michael Elizabeth Sakas surfaced this story, but did not show a byline.
- **Summary:** Colorado's snowpack was the lowest on record for mid-January, with major basins at roughly 50% to 75% of normal and a Colorado River flow forecast under 60% of normal.
- **Uses:**
  - (a) **Week 1 (Opening), timed to the course start.** The story is almost exactly one year old when the course begins (Jan 7, 2027). Students can run the SNOW pipeline for "today" and compare it to this story.
  - (b) **Extension:** a "one year later" data brief.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Yes, SNOW** (basin percent of median from SNOTEL).

### CPR-8. Colorado's early snowmelt is a preview of a hotter future
- **URL:** https://www.cpr.org/2026/03/20/colorado-early-snowmelt-impact/
- **Date:** 2026-03-20
- **Byline:** unconfirmed
- **Summary:** An unprecedented March heat wave may have forced the record-low snowpack to peak weeks early (per the search summary).
- **Uses:**
  - (a) **M3 Assurance:** a claim about peak timing that students can test.
  - (b) **Extension:** a peak-SWE date calculation per SNOTEL site, joined to daily max temperature from the CLIM pipeline.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Yes, SNOW + CLIM.**

### CPR-9. Colorado is now in a statewide drought emergency
- **URL:** https://www.cpr.org/2026/06/04/colorado-drought-emergency/
- **Date:** 2026-06-04
- **Byline:** unconfirmed
- **Summary:** Gov. Jared Polis declared a statewide drought emergency in response to record-low snowpack and persistently above-average temperatures.
- **Uses:**
  - (a) **M2 Law:** an emergency declaration as a legal document that triggers state actions. Pair it with the executive order text.
  - (b) **Extension:** a declaration-trigger dashboard combining SNOW, SF and CLIM indicators.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly** (SNOW, SF, CLIM indicators; the declaration is a policy act).

### CPR-10. 'A culture of fear,' outdated equipment and data manipulation. How the Colorado public health lab unraveled
- **URL:** https://www.cpr.org/2025/12/16/colorado-public-health-lab-unravels/
- **Date:** 2025-12-16
- **Byline:** unconfirmed
- **Summary:** CPR obtained a root cause analysis and a heavily redacted investigative report showing how data manipulation at CDPHE's drinking water and food testing lab went undetected. The lab lost federal certifications, and its former director says she had warned for years about underfunding.
- **Uses:**
  - (a) **M3 Assurance (strongest fit). Audit-washing versus verification:** quality-control data was falsified in a lab that certifies drinking water. Also **M2 Law**: CPR's use of obtained records and the redactions in them.
  - (b) **Extension:** a Hub source entry on CDPHE drinking-water compliance data and EPA SDWIS, flagged for "enclosure" (redacted reports). Students could trace which public datasets the lab's results fed into.
  - (c) **Guest leads:** reporter unconfirmed. Named in search excerpts: Emily Travanty, former Colorado state lab director (CDPHE).
- **Pipeline reproducibility:** **No** (not water quantity).

### CPR-11. Colorado approves penalties against oil and gas operators in data falsification scandal
- **URL:** https://www.cpr.org/2026/06/24/colorado-oil-and-gas-companies-fined-for-falsified-data/
- **Date:** 2026-06-24
- **Byline:** Sam Brasch, per a search of CPR results for his author page. Not seen on the article page, so treat it as likely but unconfirmed.
- **Summary:** The Energy and Carbon Management Commission voted 4-1 to approve penalty agreements with six operators, and with Chevron, over roughly 3,500 falsified environmental data points from 404 oil and gas locations (2021-2024). Most immediate cash fines were waived in favor of environmental projects.
- **Uses:**
  - (a) **M3 Assurance:** what happens after falsified self-reported data is found, and whether enforcement verifies anything.
  - (b) **Extension:** add ECMC (formerly COGCC) sample and inspection data as a Hub source, and flag the falsified records. Consultants named: Eagle Environmental Consulting, Tasman Geosciences.
  - (c) **Guest leads:** Sam Brasch (likely reporter).
- **Pipeline reproducibility:** **No.**

### CPR-12. Chemicals used in fracking in Colorado underreported under new state law
- **URL:** https://www.cpr.org/2025/06/02/report-fracking-chemicals-underreported-colorado/
- **Date:** 2025-06-02
- **Byline:** unconfirmed
- **Summary:** An advocacy-group report claims operators have not complied with Colorado's 2022 disclosure law (HB22-1348). Search excerpts cite an estimate that about 60% of chemicals go undeclared, and the regulator says it is working on compliance.
- **Uses:**
  - (a) **M1 Journalism (enclosure to openness)** or **M3**: a disclosure regime that exists on paper but leaks in practice.
  - (b) **Extension:** compare ECMC chemical disclosures with FracFocus. Possible new Hub source flagged "enclosure (incomplete disclosure)".
  - (c) **Guest leads:** none confirmed from CPR.
- **Pipeline reproducibility:** **No.**

### CPR-13. The White House promises to dismantle the National Center for Atmospheric Research
- **URL:** https://www.cpr.org/2025/12/17/trump-wants-to-dismantle-national-center-for-atmospheric-research/
- **Date:** 2025-12-17
- **Related CPR items found:**
  - https://www.cpr.org/2025/12/19/colorado-senators-hold-up-appropriations-package-ncars-future/ (2025-12-19)
  - https://www.cpr.org/2025/12/20/ncar-boulder-trump-dismantle-protest/ (2025-12-20)
  - https://www.cpr.org/2026/01/28/scientists-support-saving-ncar/ (2026-01-28; Sam Brasch per author-page search)
- **Byline:** unconfirmed (for the 12/17 piece)
- **Summary:** The White House said it would break up Boulder's NCAR. Colorado's delegation and scientists pushed back, and the senators held up an appropriations package.
- **Uses:**
  - (a) **Opening (data rescue) / M4 (erosion):** the clearest local case of federal science infrastructure under threat, a few miles from campus.
  - (b) **Extension:** inventory NCAR/UCAR-hosted datasets that Colorado water work depends on (for example reanalysis and climate model output) and add them to the Hub's erosion watch list.
  - (c) **Guest leads:** Sam Brasch (reporter on the 1/28 piece).
- **Pipeline reproducibility:** **No.**

### CPR-14. Proposed NOAA budget would shutter Boulder's world-class climate research laboratories
- **URL:** https://www.cpr.org/2025/07/01/proposed-noaa-budget-would-close-boulder-labs/
- **Date:** 2025-07-01
- **Related:** https://www.cpr.org/2025/06/12/trump-budget-proposal-impact-colorado-climate-weather-research/ (2025-06-12)
- **Byline:** unconfirmed
- **Summary:** The FY2026 proposal would eliminate NOAA's Office of Oceanic and Atmospheric Research and close four labs at Boulder's David Skaggs Research Center.
- **Uses:**
  - (a) **M4 Planning (erosion to ownership).**
  - (b) **Extension:** an erosion entry for NOAA Physical Sciences Lab and Global Monitoring Lab data products used in Colorado (for example the Boulder Atmospheric Observatory and greenhouse gas monitoring).
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **No.**

### CPR-15. Colorado environmental justice groups are struggling to keep their projects alive after federal funding cuts
- **URL:** https://www.cpr.org/2025/05/28/colorado-environmental-justice-groups-struggling-federal-funding-cuts/
- **Date:** 2025-05-28
- **Related:** https://www.cpr.org/2025/04/09/trump-ends-funding-epa-maptcc-rural-tribal-communities/ (2025-04-09; EPA ends funding for the Mountains and Plains Thriving Communities Collaborative, which served rural and tribal communities)
- **Byline:** unconfirmed
- **Summary:** EPA put its environmental justice staff on leave and moved to cancel hundreds of grants. Region 8's grant hub and the MaPTCC center lost funding, leaving community monitoring and EJ projects stranded.
- **Uses:**
  - (a) **M4 Planning:** community-held data and capacity under defunding. Also a sovereignty angle through the tribal technical-assistance center.
  - (b) **Extension:** an erosion entry for EPA EJScreen and related EJ tools. Students could document what community air-monitoring projects lost.
  - (c) **Guest leads (as described in search results):** Cyrus Western, EPA Region 8 administrator, whose statement is quoted in the story.
- **Pipeline reproducibility:** **No.**

### CPR-16. Colorado and Nevada negotiators throw cold water on parts of federal plan to manage Colorado River
- **URL:** https://www.cpr.org/2026/06/05/colorado-river-federal-intervention-over-water-scarcity/
- **Date:** 2026-06-05
- **Byline:** unconfirmed
- **Summary:** State negotiators criticized the federal draft and warned that the impasse could reach the U.S. Supreme Court. A Ute Mountain Ute representative pleaded for tribal water rights to be considered (per the search summary).
- **Uses:**
  - (a) **M4 (Indigenous data sovereignty and tribal water) or M2 (testimony).** Read it as public comment and testimony.
  - (b) **Extension:** a tribal water-rights data gap analysis. Which Hub datasets represent tribal rights and uses (decreed versus delivered), and who governs those data?
  - (c) **Guest leads (per search summary):** Donald Whyte, Ute Mountain Ute Tribe (title not confirmed).
- **Pipeline reproducibility:** **No.**

### CPR-17. Trump administration releases $40 million for Shoshone water rights deal
- **URL:** https://www.cpr.org/2026/05/22/shoshone-water-rights-deal-colorado-river-trump/
- **Date:** 2026-05-22
- **Related:** https://www.cpr.org/2025/11/21/shoshone-water-rights-deal-proposal-xcel/ (2025-11-21; Colorado Water Conservation Board approves the instream-flow proposal)
- **Byline:** unconfirmed
- **Summary:** After about 17 months frozen, the federal money for the Colorado River District's purchase of the senior Shoshone hydropower water rights was released. Water court and utility-regulator approvals are still pending.
- **Uses:**
  - (a) **M2 Law (water rights).** The best local case on the prior-appropriation "call", senior rights, and converting a power right to instream flow.
  - (b) **Extension:** use CDSS water-rights tabulation and call records to show how often the Shoshone call controls the upper Colorado River. A new Hub source would be **CDSS water rights net amounts and administrative calls**.
  - (c) **Guest leads:** none confirmed from CPR.
- **Pipeline reproducibility:** **Partly, SF (CDSS).** Flow at the Shoshone/Dotsero gauges, combined with call records.

### CPR-18. This summer was one of the worst for air quality on the Front Range, ever
- **URL:** https://www.cpr.org/2026/09/01/2026-summer-bad-air-quality-front-range/
- **Date:** 2026-09-01
- **Related:**
  - https://www.cpr.org/2026/06/02/ozone-season-colorados-front-range/ (2026-06-02; Sam Brasch per author-page search)
  - https://www.cpr.org/2026/09/22/colorado-approves-stronger-oil-gas-rules/ (2026-09-22; Regulation 7 methane rules)
- **Byline:** unconfirmed
- **Summary:** Wildfire smoke and ozone produced one of the worst Front Range air-quality summers on record.
- **Uses:**
  - (a) **M3 Assurance:** checking a "worst ever" claim against monitor data.
  - (b) **Extension:** a new Hub pipeline for **CDPHE / EPA AQS ozone and PM2.5 monitors**, which counts exceedance days per monitor.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **No** with the current four pipelines. It would need a new air-quality pipeline.

### CPR-19. State regulators say a massive Aurora data center project may have violated state laws
- **URL:** https://www.cpr.org/2026/11/10/aurora-data-center-air-quality-state-laws/
- **Date:** 2026-11-10
- **Related:**
  - https://www.cpr.org/2026/04/22/coresite-data-center-north-denver-public-meetings/ (2026-04-22; Sam Brasch per author-page search; north Denver EJ neighborhoods and diesel backup generators)
  - https://www.cpr.org/2026/11/30/data-center-regulations-upcoming-legislative-session/ (2026-11-30)
- **Byline:** unconfirmed
- **Summary:** State air regulators issued a notice of violation alleging that a large Aurora data center was built without the necessary air permits.
- **Uses:**
  - (a) **M3 Assurance (enforcement)** and **M2** (the legislature returns Jan. 11, 2027, during the course). Natural material for the testimony assignment.
  - (b) **Extension:** a data-center water and power-demand tracker. Possible Hub source: CDPHE APCD permit and enforcement records. A data-center water-use story could link to the RES pipeline.
  - (c) **Guest leads:** Sam Brasch (on the April piece).
- **Pipeline reproducibility:** **No.**

### CPR-20. A drought-tolerant grain could help Colorado farmers save water. First, they need customers.
- **URL:** https://www.cpr.org/2026/08/18/rye-resurgence-project-drought-farming-san-luis-valley/
- **Date:** 2026-08-18
- **Related:** https://www.cpr.org/2026/10/07/san-luis-valley-legacy-project/ (2026-10-07)
- **Byline:** unconfirmed
- **Summary:** San Luis Valley farmers try rye to cut irrigation demand on an aquifer that is drained faster than it refills. A water district manager warns that the state could eventually shut down wells.
- **Uses:**
  - (a) **M4 Planning (sustain).**
  - (b) **Extension:** a **groundwater** pipeline, a gap in the Hub. CDSS has groundwater level data, and the Rio Grande Decision Support System tracks confined and unconfined aquifer storage.
  - (c) **Guest leads (per search summary):** a manager surnamed Dutton, San Luis Valley Water Conservancy District (full name not confirmed).
- **Pipeline reproducibility:** **No** (groundwater is not among the four pipelines).

### CPR, additional items seen (headline, URL and date only; lower priority)
- 2026 Colorado Wildfire Tracker: https://www.cpr.org/2026-wildfires/ (undated tracker page). Possible wildfire-perimeter Hub source (NIFC).
- "Colorado prepared for a tough fire season. Now it's being put to the test": https://www.cpr.org/2026/07/10/prepared-colorado-wildfire-season/ (2026-07-10)
- "Colorado River emergency actions buy time, not solutions": https://www.cpr.org/2026/04/29/colorado-river-emergency-actions-buy-time-not-solutions/ (2026-04-29)
- "Colorado's anemic water flows could have been worse if not for a vote 6 years ago": https://www.cpr.org/2026/11/09/western-slope-water-infrastucture-improvements/ (2026-11-09). This is a local tax-funded infrastructure story (M4 ownership).
- "Trump administration releases nearly $50 million in Colorado drought funding, more than a year late": https://www.cpr.org/2026/05/14/colorado-gets-50-million-for-drought-from-federal-government/ (2026-05-14)
- "Colorado producers look to cut losses and stay afloat, in extreme drought": https://www.cpr.org/2026/07/15/colorado-drought-farmers-struggle/ (2026-07-15)
- "Do you know where your well water comes from? A look into aquifers in Southern Colorado": https://www.cpr.org/2025/10/01/southern-colorado-groundwater-aquifers-around-region/ (2025-10-01)
- Older CPR background, outside the 18-month window but directly on point for M3 and M2:
  - "Colorado Talks A Mean Game On Methane. Bad Data, No Best Practices Say Otherwise" (2019-12-05): https://www.cpr.org/2019/12/05/colorado-talks-a-mean-game-on-methane-bad-data-no-best-practices-say-otherwise/. CPR used a CORA request to show that the state took over a year to correct public methane data files.
  - "EPA finds Colorado air regulators issued improper pollution permits, confirming whistleblower reports" (2022-07-14): https://www.cpr.org/2022/07/14/epa-colorado-improper-pollution-permits-whistleblower/

---

## Part 2. The Colorado Sun (coloradosun.com/category/news/environment)

### SUN-1. Colorado River hits "bleak" new low in Palisade, straining water supplies for fish and farms
- **URL:** https://coloradosun.com/2026/08/06/colorado-river-bleak-low-palisade/
- **Date:** 2026-08-06 (updated the same day)
- **Byline:** Shannon Mullane, The Colorado Sun. Confirmed on the article page.
- **Summary:** The Colorado River near Palisade briefly fell to about 43 cfs, its lowest in at least a decade, before recovering to about 88 cfs. Drought, an early melt and upstream diversions squeezed farmers, reservoir operators and endangered fish. The Sun's own analysis of USGS data from 1991 to 2025 put normal August flow at about 1,200 cfs.
- **Uses:**
  - (a) **M1 Journalism (collect). Best single "reproduce the newsroom's analysis" exercise:** the article names the exact gauge and the comparison window.
  - (b) **Extension:** a newsroom-replication notebook in the SF pipeline. Data source cited: **USGS gauge 09106150 (Colorado River near Palisade)**, continuous discharge, plus the U.S. Drought Monitor. Students can test the "only August 2002 and April 2013 were similar" claim.
  - (c) **Guest leads:** Shannon Mullane (reporter). Quoted: Dan Crabtree, superintendent, Palisade Irrigation District.
- **Pipeline reproducibility:** **Yes, SF (USGS NWIS 09106150).**

### SUN-2. Antiquated dams are compounding the Colorado River crisis. That needs to change, experts say.
- **URL:** https://coloradosun.com/2026/12/01/antiquated-dams-colorado-river-crisis-new-report/
- **Date:** 2026-12-01 (updated 2026-12-04)
- **Byline:** Shannon Mullane, Colorado River reporter, The Colorado Sun. Confirmed on the article page.
- **Summary:** A new report by six longtime river experts argues that aging dams and reservoirs now worsen shortages, through evaporation and lost hydropower. It calls for an independent study of options, including draining Lake Powell. Powell was at 25% of capacity on Nov. 1.
- **Uses:**
  - (a) **M4 Planning (proposal):** infrastructure that no longer fits its purpose. A useful model for "who decides what to sustain".
  - (b) **Extension:** RES pipeline evaporation and storage accounting for Powell and Mead from USBR RISE. The report the article links is hosted at **colorado.edu/center/gwc** (CU Boulder's Getches-Wilkinson Center), so it is a campus-local source.
  - (c) **Guest leads:**
    - Shannon Mullane (reporter).
    - John Fleck, "a Colorado River scholar and writer in residence at the Utton Transboundary Resources Center at the University of New Mexico School of Law".
    - Jack Schmidt, "a senior research scientist at Utah State University, former chief of the Grand Canyon Monitoring and Research Center" (paraphrased, not quoted).
    - The report's link suggests a CU Getches-Wilkinson Center connection: a natural on-campus lead.
- **Pipeline reproducibility:** **Yes, RES (RISE)** for storage percent; **partly** for evaporation, which would use Reclamation estimates.

### SUN-3. Flight data offers another grim view of Colorado's snowpack
- **URL:** https://coloradosun.com/2026/04/13/flight-data-grim-view-colorado-snowpack/
- **Date:** 2026-04-13
- **Byline:** Shannon Mullane, per a search-result summary that cites the Sun author bio and photo credit. Not confirmed on the page, which returned 429.
- **Summary:** Airborne Snow Observatory lidar flights broadly matched SNOTEL readings: statewide snowpack was about 24% of its 30-year norm on April 8, the usual peak date. The story notes that SNOTEL misses some elevations.
- **Uses:**
  - (a) **M3 Assurance:** two independent measurement systems checking each other. Verification in practice, and the sampling bias of a point network.
  - (b) **Extension:** add **Airborne Snow Observatory (ASO) basin SWE** as a Hub source and cross-validate it against SNOW/SNOTEL. Note that ASO is vendor-mediated (a public-private company), a possible "enclosure" flag.
  - (c) **Guest leads:** reporter (likely Mullane). No quoted names confirmed.
- **Pipeline reproducibility:** **Yes, SNOW** for the 24%-of-norm SNOTEL figure. ASO is not in the Hub.

### SUN-4. Colorado snowpack at shocking, historic lows
- **URL:** https://coloradosun.com/2026/04/03/colorado-snowpack-drought-record-lows/
- **Date:** 2026-04-03
- **Related Sun items:**
  - "Colorado's horrible snowpack season: Why it matters", https://coloradosun.com/2026/02/12/colorado-snowpack-horrible-why-it-matters/ (2026-02-12). A Coyote Gulch repost credits Shannon Mullane (Fresh Water News), with contributions from Olivia Prentzel, Michael Booth, Kevin Simpson and Jason Blevins.
  - "Big storms needed to make up for Colorado's record low snowpack", https://coloradosun.com/2026/01/21/big-storms-needed-huge-snow-supply-gap-colorado-water-experts/ (2026-01-21)
- **Byline:** unconfirmed (for the 4/03 piece)
- **Summary:** Search excerpts say April 1 average snow-water equivalent was 3.1 inches, less than 40% of the previous record-low year (2012). The state climatologist called it the worst snowpack year on record.
- **Uses:**
  - (a) **M1 Journalism:** a set of three stories (Jan, Feb, Apr) shows how a data story develops across a season.
  - (b) **Extension:** reproduce the "April 1 SWE = 3.1 in., less than 40% of 2012" comparison.
  - (c) **Guest leads:** none confirmed beyond the reporters listed above.
- **Pipeline reproducibility:** **Yes, SNOW.**

### SUN-5. How much water did Colorado cities save amid 2026 drought?
- **URL:** https://coloradosun.com/2026/10/15/colorado-front-range-water-drought-restrictions-savings/
- **Date:** 2026-10-15
- **Related:**
  - "Denver metro looks to Western Slope for water to refill reservoirs", https://coloradosun.com/2026/10/12/denver-metro-water-reservoir-storage-western-slope/ (2026-10-12)
  - "Denver Water's 1.5 million customers are falling way short of drought-cutting goals", https://coloradosun.com/2026/07/20/denver-water-drought-shortage-consumers-not-saving/ (2026-07-20)
  - "Denver Water draining, closing Antero Reservoir for drought savings", https://coloradosun.com/2026/04/20/antero-reservoir-closure-denver-water-2026-drought/ (2026-04-20)
- **Byline:** unconfirmed
- **Summary:** Per search excerpts, Denver Water's system was 67% full in mid-October against an average of about 90%, with staff projecting 60% by spring runoff. Customers fell short of the 20% savings target.
- **Uses:**
  - (a) **M3 Assurance:** auditing a utility's self-reported savings and storage figures. This is a "vendor/utility-mediated" data product, since Denver Water publishes its own dashboards.
  - (b) **Extension:** compare Denver Water's reported storage with CDSS/DWR reservoir telemetry for Dillon, Cheesman, Gross and Antero. Possible new Hub source: utility drought dashboards, flagged "vendor-mediated".
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly, RES (CDSS)**, for individual reservoirs that have telemetry. The utility's systemwide percent is its own calculation.

### SUN-6. Oil and gas companies drilled and polluted less in 2025, but emissions from each well are rising, Colorado regulators say
- **URL:** https://coloradosun.com/2026/05/26/oil-and-gas-emissions-water-recycling-colorado-ecmc-report/
- **Date:** 2026-05-26 (KUNC republished 2026-05-28)
- **Byline:** Mark Jaffe, The Colorado Sun. Confirmed via the KUNC republication.
- **Summary:** The ECMC's annual cumulative impacts report says total emissions of widespread pollutants fell 30% as drilling slowed. Projected emissions per new well are rising, and Front Range per-well NOx is up about 23% over three years.
- **Uses:**
  - (a) **M3 Assurance:** an agency's self-assessment report as the object of audit. Students can check the totals against permits and inventories.
  - (b) **Extension:** add the **ECMC 2025 Director's Report on the Evaluation of Cumulative Impacts** and the ECMC SMART Act report as Hub sources, and build a per-well emissions panel.
  - (c) **Guest leads:** Mark Jaffe (reporter). The article quotes no named individuals.
- **Pipeline reproducibility:** **No.**

### SUN-7. EPA orders Colorado to rewrite six oil and gas pollution permits over venting issues
- **URL:** https://coloradosun.com/2026/03/18/colorado-epa-rewrite-oil-and-gas-air-pollution-permits/
- **Date:** 2026-03-18
- **Byline:** unconfirmed
- **Summary:** EPA sent back six Title V permits for Garfield County gas facilities (five operated by Bargath, a Williams subsidiary, and one by Grand River Gathering) because the state failed to require adequate monitoring of venting. The objections came from environmental-group petitions. EPA's orders are dated March 9, 2026.
- **Uses:**
  - (a) **M3 Assurance (strong fit):** monitoring requirements as the hinge of verification. Also **M2 Law**: citizen petitions to EPA as an oversight lever.
  - (b) **Extension:** a Hub source for **EPA Title V petition database and orders** plus CDPHE APCD permits. The EPA order PDFs are public (for example epa.gov files "bargath-order_3-9-26.pdf").
  - (c) **Guest leads:** none confirmed from the article. Petitioners included the Center for Biological Diversity (per EPA documents in search results).
- **Pipeline reproducibility:** **No.**

### SUN-8. Who's testing the tap water in Cañon City? Not the EPA or CDPHE.
- **URL:** https://coloradosun.com/2026/05/18/cotter-superfund-lincoln-park-water-testing/
- **Date:** 2026-05-18
- **Follow-ups:**
  - "Water samples taken in Cañon City show some is unsafe to drink", https://coloradosun.com/2026/06/16/water-testing-canon-city-superfund-uranium-cotter/ (2026-06-16)
  - Cotter bond and cleanup money dispute, https://coloradosun.com/2026/05/27/canon-city-uranium-cleanup-cotter-corp-money-issues/ (2026-05-27; headline not confirmed)
- **Byline:** Sue McMillin, per the Sun's cotter-mine tag-page listing as summarized in search. Not seen on the article page. The June follow-up byline is unconfirmed.
- **Summary:** With the agencies not testing residents' taps near the Lincoln Park/Cotter uranium Superfund site, the nonprofit Colorado Citizens Against Toxic Waste organized free testing. Per search excerpts, 14 of 249 uranium samples exceeded the federal limit. CDPHE said it had received a summary but not the sampling data or locations.
- **Uses:**
  - (a) **M3 Assurance (strongest community-verification case):** citizen science fills an agency monitoring gap, and the agency then questions the data. Also **M1** (enclosure to openness): who holds the sample data.
  - (b) **Extension:** a Hub source on **CDPHE Lincoln Park Superfund / Colorado Legacy Land documents and NRC Cotter decommissioning records**. A final project could design an open data standard for community water testing.
  - (c) **Guest leads:** Sue McMillin (reporter, per tag listing); CCAT (organization, no individual confirmed).
- **Pipeline reproducibility:** **No.**

### SUN-9. Colorado lawmakers step in, again, to urge federal action on stalled tribal water access
- **URL:** https://coloradosun.com/2026/03/24/colorado-lawmakers-federal-action-tribal-water-access/
- **Date:** 2026-03-24 (KUNC republished 2026-03-29)
- **Byline:** Shannon Mullane, confirmed via KUNC (Colorado Capitol News Alliance).
- **Summary:** The Colorado House unanimously passed a nonbinding resolution (HJR26-1017) on Ute Day urging federal agencies to release frozen funds and repair failing water systems. Examples include the Towaoc water line, the Southern Ute irrigation network and access to Lake Nighthorse.
- **Uses:**
  - (a) **M4 Planning (Indigenous data sovereignty and tribal water)** or **M2 Law** (a legislative resolution as a document; testimony at the Capitol).
  - (b) **Extension:** a project on how tribal water rights and infrastructure condition are (or are not) represented in state datasets. Lake Nighthorse storage is in USBR RISE/CDSS, while tribal deliveries are not public. Treat it as a data-sovereignty design question rather than a scraping target.
  - (c) **Guest leads (as printed in the KUNC version):**
    - Shannon Mullane (reporter)
    - Marilynn House, Secretary of the Ute Mountain Ute Tribal Council
    - Marvin Pinnecoose, Vice Chairman of the Southern Ute Tribal Council
    - Cleave Simpson, Senate Minority Leader
- **Pipeline reproducibility:** **Partly, RES** (Lake Nighthorse storage only).

### SUN-10. The Southern Ute tribe has finally tapped into Animas-La Plata water. Why did it take 60 years?
- **URL:** https://coloradosun.com/2025/07/27/southern-ute-tribe-colorado-animas-la-plata-water-rights/
- **Date:** 2025-07-27
- **Byline:** unconfirmed
- **Summary:** In May 2025 the Southern Ute Indian Tribe became the first tribe to use its Animas-La Plata Project water since the project's 1968 authorization. Only about 15% of its 175 miles of canals are in good condition (per search excerpt).
- **Uses:**
  - (a) **M4 Planning:** paper rights versus wet water, and infrastructure as sovereignty.
  - (b) **Extension:** an RES (Lake Nighthorse) and SF (Animas River) case study, paired with a data-sovereignty reading.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly, RES and SF.**

### SUN-11. Federal judge blocks breakup of NCAR in Boulder while blasting Trump for enacting political revenge on Colorado
- **URL:** https://coloradosun.com/2026/06/01/federal-judge-denver-injunction-ncar-breakup/
- **Date:** 2026-06-01
- **Related:** https://coloradosun.com/2025/12/19/michael-bennet-john-hickenlooper-ncar-appropriations-hold/ (2025-12-19)
- **Byline:** unconfirmed. A search summary inferred Michael Booth from a bio snippet; not verified.
- **Summary:** Judge R. Brooke Jackson enjoined the transfer of NCAR's supercomputing center to the University of Wyoming. He found the NSF's moves arbitrary and accepted UCAR's argument that they were political retaliation.
- **Uses:**
  - (a) **Opening / M4 (erosion to ownership)** and **M2** (litigation as an oversight tool). Pair with CPR-13 for the full arc.
  - (b) **Extension:** NCAR data continuity: which NCAR-hosted datasets the Hub relies on, and where mirrors exist (the data-rescue exercise).
  - (c) **Guest leads:** none confirmed from the Sun article. UCAR leadership was quoted in other outlets.
- **Pipeline reproducibility:** **No.**

### SUN-12. Interior Department aims to cut almost 200 Colorado-based jobs, court filings show
- **URL:** https://coloradosun.com/2025/10/21/interior-department-job-cuts-colorado-trump/
- **Date:** 2025-10-21
- **Related:** "Colorado lost more public lands jobs than any other state in 2025", https://coloradosun.com/2026/05/01/colorado-lost-public-lands-jobs/ (2026-05-01)
- **Byline:** unconfirmed
- **Summary:** Per search excerpts, the planned cuts include the USGS Fort Collins Science Center, which would lose 39 of 69 positions.
- **Uses:**
  - (a) **M4 Planning (erosion):** the federal science workforce behind Colorado data.
  - (b) **Extension:** an erosion watch for **USGS data products in Colorado**: check whether the streamgages the SF pipeline relies on show gaps, discontinued sites or reduced QA after 2025.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly, SF.** Students could test for discontinued or provisional-only gauges.

### SUN-13. Western lawmakers make moves to improve snow measurement in the Colorado River Basin
- **URL:** https://coloradosun.com/2025/07/25/western-lawmakers-colorado-river-snow-monitoring/
- **Date:** 2025-07-25
- **Byline:** unconfirmed
- **Summary:** A bill would raise a federal snow-measurement program's budget from $15 million to $32.5 million over five years, against a backdrop of federal science cuts. Colorado has 114 SNOTEL stations (per search excerpt).
- **Uses:**
  - (a) **M4 Planning (sustain):** funding as the precondition of a data stream.
  - (b) **Extension:** a SNOW pipeline station-inventory audit: count active SNOTEL sites over time and flag closures.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Partly, SNOW** (the station count).

### SUN-14. South Adams sues Denver over forever chemicals in water
- **URL:** https://coloradosun.com/2026/01/21/south-adams-county-forever-chemicals-water-lawsuit-denver/
- **Date:** 2026-01-21
- **Byline:** unconfirmed
- **Summary:** South Adams County Water and Sanitation District sued Denver, alleging that PFAS-laden firefighting foam runoff from the city's training center contaminated its raw water for decades. The district spent about $80 million on treatment.
- **Uses:**
  - (a) **M2 Law (document):** a complaint as a data-bearing document.
  - (b) **Extension:** a PFAS Hub source using CDPHE PFAS sampling results and EPA UCMR 5 data. Possible erosion flag given federal rule changes.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **No.**

### SUN-15. 9 Colorado counties keep soaring above federal ozone limits, risking fresh sanctions
- **URL:** https://coloradosun.com/2026/08/05/colorado-high-ozone-violations-sanctions-health-study/
- **Date:** 2026-08-05
- **Related:** "Colorado methane pollution rules won't change, even if federal regulations are rolled back", https://coloradosun.com/2026/11/02/colorado-methane-emissions-rules-trump-epa-rollback/ (2026-11-02)
- **Byline:** unconfirmed
- **Summary:** Monitors in nine counties keep recording ozone above federal limits, which could trigger new federal sanctions.
- **Uses:**
  - (a) **M3 Assurance:** the monitor network as the evidence base for regulatory status.
  - (b) **Extension:** a new **air-quality monitor pipeline** (EPA AQS / CDPHE) computing design values per monitor.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **No** (needs an air pipeline).

### SUN-16. Aurora Water spending $23M to buy up two renowned, century-old farms in Lower Arkansas Valley
- **URL:** https://coloradosun.com/2026/11/24/aurora-water-farm-purchases-lower-arkansas/
- **Date:** 2026-11-24
- **Byline:** Michael Booth. Confirmed on the category page.
- **Summary:** Aurora is buying two historic farms and their water rights in the Lower Arkansas Valley, which feeds "buy and dry" concerns. A related Booth piece (via a Fresh Water News repost) cites a 32% loss of irrigated lands since 1997.
- **Uses:**
  - (a) **M2 Law (water rights):** transfers, change cases and the 2026 revegetation law (HB 1340, per repost).
  - (b) **Extension:** CDSS water-rights transfers and diversion records, plus irrigated-acreage layers. Possible Hub source: **CDSS irrigated lands GIS**.
  - (c) **Guest leads:** Michael Booth (reporter).
- **Pipeline reproducibility:** **Partly, SF/diversions (CDSS).**

### SUN-17. Roan Plateau lease sale threatens rare fish, shows feds don't understand Colorado water protection rules, state says
- **URL:** https://coloradosun.com/2026/12/07/roan-plateau-blm-oil-and-gas-lease-sales-objection-lawsuit/
- **Date:** 2026-12-07
- **Byline:** Mark Jaffe. Confirmed on the category page.
- **Summary:** Colorado objects to a BLM oil and gas lease sale on the Roan Plateau, arguing that it threatens rare fish and ignores state water-protection rules (per headline and category listing).
- **Uses:**
  - (a) **M2 Law (testimony / oversight):** state-federal conflict over the environmental record. Timely for January.
  - (b) **Extension:** BLM lease-sale data (National Fluid Lease Sale System) as a Hub source flagged "vendor-mediated" (EnergyNet).
  - (c) **Guest leads:** Mark Jaffe (reporter).
- **Pipeline reproducibility:** **No.**

### SUN-18. Your No. 2 is the No. 1 indicator of disease. Here's how Colorado is analyzing it.
- **URL:** https://coloradosun.com/2026/12/03/colorado-disease-sewage-surveillance/
- **Date:** 2026-12-03
- **Byline:** Michael Booth. Confirmed on the category page.
- **Summary:** How Colorado uses wastewater surveillance to track disease (per headline and listing). The search summary also associated it with PFAS coverage.
- **Uses:**
  - (a) **Opening (public interest data infrastructuring):** an under-the-radar public data infrastructure.
  - (b) **Extension:** a wastewater surveillance dashboard as a Hub "adjacent" source, and a candidate for erosion watch if CDC funding lapses.
  - (c) **Guest leads:** Michael Booth (reporter).
- **Pipeline reproducibility:** **No.**

### SUN-19. Lake Powell forecast to receive 13% of its usual flows, new report shows
- **URL:** https://coloradosun.com/2026/05/09/lake-powell-forecast-water-flows-record-low/
- **Date:** 2026-05-09
- **Related:**
  - "Colorado River officials support more emergency releases from Wyoming reservoir to prop up Lake Powell", https://coloradosun.com/2026/09/15/colorado-river-emergency-release-flaming-gorge-lake-powell/ (2026-09-15)
  - "Everything you need to know about the new federal report on the Colorado River's future", https://coloradosun.com/2026/07/31/colorado-river-breakdown-management-plan-federal-report/ (2026-07-31)
- **Byline:** unconfirmed
- **Summary:** Lake Powell was forecast to receive 13% of its normal spring runoff, the lowest on record. Flaming Gorge emergency releases (about 450,000 acre-feet since April, per search excerpt) were extended through April 2027.
- **Uses:**
  - (a) **M1 Journalism:** an explainer genre. The 7/31 "everything you need to know" piece models how to translate an EIS.
  - (b) **Extension:** RES pipeline tracking of Flaming Gorge drawdown versus Powell gain in RISE.
  - (c) **Guest leads:** none confirmed.
- **Pipeline reproducibility:** **Yes, RES (RISE)** for the Flaming Gorge releases and Powell storage. **Partly** for the forecast (CBRFC).

### SUN-20. Plug-and-play solar could be coming to a balcony near you under new Colorado law (lower priority)
- **URL:** https://coloradosun.com/2026/12/08/colorado-plug-in-solar-rules-jan-1-booming-market/
- **Date:** 2026-12-08
- **Byline:** Michael Booth. Confirmed on the category page.
- **Summary:** A new Colorado law opens the way for balcony solar starting Jan. 1.
- **Uses:** low fit; listed only because it is on page 1. Skip unless an energy week is added.
- **Pipeline reproducibility:** **No.**

### Sun, other page-1 items seen (Nov 24 to Dec 8, 2026; bylines confirmed on the category page)
- "Southwestern Colorado residents start over with no flood insurance and no federal emergency aid", Shannon Mullane, 2026-12-08: https://coloradosun.com/2026/12/08/southwestern-colorado-flood-insurance-federal-aid/
- "Denver finally records first official snow of season, amid heavy rain", Michael Booth, 2026-12-03: https://coloradosun.com/2026/12/03/denver-first-snow-of-season/. Possible **CLIM** pipeline exercise (first-snow date at Denver).
- "Trump partially denies Colorado's requests for federal aid after historic floods", Shannon Mullane, 2026-12-02: https://coloradosun.com/2026/12/02/trump-colorado-disaster-aid-denial-flood-recovery/
- "Flood-damaged roads open in southern Colorado ahead of Thanksgiving", Shannon Mullane, 2026-11-25: https://coloradosun.com/2026/11/25/flood-damage-roads-southern-colorado-thanksgiving/
- "Colorado throwing less away as recycling and composting programs expand", Michael Booth, 2026-11-25: https://coloradosun.com/2026/11/25/colorado-recycling-diversion-improves-2025/

### Sun, older but directly on point (outside the 18-month window)
- "Colorado sues EPA to stop public access to air pollution records" (2023-08-23): https://coloradosun.com/2023/08/23/colorado-sues-epa-air-pollution-records/
- "EPA lets Colorado off the hook again in air pollution open records, environmentalists say" (2024-09-10): https://coloradosun.com/2024/09/10/air-pollution-colorado-open-records-epa/
  - Use for **M2 Law**: the state litigated *against* easier public access to pollution records. This is the best "exemption to oversight" case found at either outlet.
- "Colorado suspends testing of drinking water at the state chemistry lab following allegations of falsified data" (2024-12-26): https://coloradosun.com/2024/12/26/colorado-water-testing-lab-falsified-data/. Pair with CPR-10.
- "Bogus oil and gas data filed for wells in or near 15 Front Range cities and towns, Colorado regulators say" (2024-12-17): https://coloradosun.com/2024/12/17/bogus-data-oil-and-gas-colorado-weld-county/. Pair with CPR-11.

---

## Cross-site notes for the syllabus
- **Paired readings that work well:**
  - Lab-data integrity: CPR-10 with the 2024 Sun lab story.
  - Oil and gas data falsification: CPR-11 with the 2024 Sun "bogus data" story.
  - Federal science erosion: CPR-13 with SUN-11.
  - Tribal water: CPR-16 with SUN-9 and SUN-10.
  - Snowpack measurement: CPR-1 (manual snow courses) with SUN-3 (ASO versus SNOTEL).
- **Most directly reproducible with the existing Hub pipelines:**
  - SUN-1 (SF, a named USGS gauge)
  - CPR-2 and SUN-2 (RES/RISE)
  - CPR-1, CPR-7, CPR-8 and SUN-4 (SNOW)
  - SUN-19 (RES)
- **New Hub source and pipeline ideas these stories suggest:**
  - Air-quality monitors (EPA AQS / CDPHE)
  - Groundwater levels (CDSS / RGDSS)
  - CDSS water-rights calls and transfers
  - ASO lidar snow
  - ECMC cumulative-impacts and disclosure data
  - EPA Title V petition orders
  - Community water-testing data (Cañon City)
  - CBRFC forecast archives (for forecast verification)
- **Timeliness for Spring 2027:** the Colorado legislature convenes Jan. 11, 2027, and data-center regulation (CPR-19) and water bills are expected; this fits M2 testimony. Snowpack stories from January 2026 (CPR-7, SUN-4) allow a "one year later" exercise in week 1.
