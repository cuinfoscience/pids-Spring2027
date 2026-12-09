# Piece 1 story shortlist: instructor answer key

> **About this file.** These are the tested numbers for the eight stories in the Piece 1 handout (`handouts/piece-1-journalism.qmd`, "The story shortlist"). All pulls ran on December 8, 2026, against the live sources, with the Hub's own pipelines in a scratch copy of the Hub. The site renders only `docs/*.md`, so this file is not on the course site, but the course repository is public, so students can read it. That is accepted: the numbers alone do not do the assignment, because each student must still reproduce a finding with the Hub and explain each divergence. Some outlet pages blocked automated reading (the Colorado Sun returned HTTP 429; CPR blocked fetches). Those claims come from search excerpts or from the source the story cites, and they are marked. Confirm them on the outlet's own page before you post the list.

**Why some numbers do not match.** A mismatch is not a failure. Most of these stories teach one divergence well: a 15-minute reading against a daily mean (1), a cutoff date (2), real survey dates against "April 1" (3), a snapshot taken before a storm (4), the station set and the baseline (5), a definition of "peak" (6), and the capacity used as the denominator (7, 8). A student who explains the divergence precisely has done the assignment.

## Summary

| # | Story | Pipeline | Match? | Difficulty |
|---|---|---|---|---|
| 1 | Sun, Palisade low (Aug 6, 2026) | streamflow | Yes, except one 15-minute reading | Medium (needs Hub PR #73) |
| 2 | Newsline/KUNC, Cameo water-year volume (Aug 23, 2026) | streamflow | Yes | Easy |
| 3 | CPR and CSU, snow-course records (Apr 2026) | snowpack | Close (57/62 vs 60/64); Keystone exact | Medium |
| 4 | Sun and CSU, statewide April 1 SWE (Apr 3, 2026) | snowpack | Matches Mar 31, not Apr 1 | Medium |
| 5 | Sun, "24% on April 8" (Apr 13, 2026) | snowpack | About 2 points low | Easy |
| 6 | CPR, early peak (Mar 20, 2026) | snowpack | Yes, about a month early | Medium |
| 7 | Sun, Lake Powell record low and 25% (Dec 1, 2026) | reservoir-storage | Record low yes; 25% depends on capacity | Medium |
| 8 | Water Desk/KUNC, Paonia under 2% (Oct 25, 2026) | reservoir-storage | Only with total capacity | Hard (not in seed) |

## 1. Palisade low flow

- **Story:** Shannon Mullane, "Colorado River hits 'bleak' new low in Palisade, straining water supplies for fish and farms," *The Colorado Sun*, Aug 6, 2026. https://coloradosun.com/2026/08/06/colorado-river-bleak-low-palisade/ (page read).
- **Claims:** the flow "dropped to 42.9 cubic feet per second in the early morning, then rebounded to around 88 cfs"; "lowest in at least 10 years"; the only similar lows were August 2002 and April 2013; August is "normally around 1,200 cfs" (the Sun's analysis of USGS data, 1991 to 2025). The story links gauge 09106150.
- **Command:** `uv run python -m streamflow.pipeline --mode live --fresh --sites 09106150`. This needs Hub PR #73 (https://github.com/CUPIDS-Lab/co-water-data/pull/73). Before it merges, the command selects nothing.
- **Result:** daily means Aug 4 = 58.8, Aug 5 = 65.6, Aug 6 = 83.2 cfs (provisional). These are the lowest daily means since Apr 27, 2013 (51.1). The lowest from May 2013 through 2025 was 137 (Sep 24, 2018). The 15 lowest daily means on record all fall in April 2013, August to September 2002, or 2026. August 1991 to 2025: mean 1,272 cfs, median 1,020.
- **Divergence:** the 42.9 cfs is a 15-minute reading (00:30 to 08:30 on Aug 5, from the USGS instantaneous-values service). The pipeline pulls daily values only. The gauge record starts Oct 1990, which explains the 1991 start. "Around 1,200" fits the mean, not the median. Data from Aug 4 on is provisional.
- **Teaching points:** why the gauge was missing (never on the hand-picked list); Palisade is below the Grand Valley diversion and Cameo is above it.

## 2. Cameo water-year volume

- **Story:** Chase Woodruff (Colorado Newsline), "As litigation looms and drought takes its toll, state officials defiant over Colorado River's future," KUNC, Aug 23, 2026. https://www.kunc.org/news/2026-08-23/as-litigation-looms-and-drought-takes-its-toll-state-officials-defiant-over-colorado-rivers-future (page read).
- **Claim:** "In nearly a century of record-keeping, total water volumes have never been lower on the Colorado River at Cameo."
- **Command:** `uv run python -m streamflow.pipeline --mode live --fresh --sources usgs_nwis --sites 09095500` (in the seed).
- **Result:** Oct 1 to Aug 20 volume: 2026 = 1,099 thousand acre-feet, the lowest of 93 water years (2002 = 1,159; 2021 = 1,223; median 2,421). The full water year 2026 = 1,211, also the lowest (2002 = 1,268).
- **Divergence:** none, if the student converts correctly (1 cfs for one day = 1.9835 acre-feet) and compares the same window in every year.

## 3. Snow-course records

- **Story:** Sam Brasch, "Why scientists still use a milk scale and antique aluminum tubes to track Colorado's record-low snowpack," CPR News, Apr 6, 2026. https://www.cpr.org/2026/04/06/how-scientists-measure-low-snowpack-colorado/ (CPR blocked reading; byline from a repost). The claim was checked at its source: Russ Schumacher, Colorado Climate Center blog, Apr 2, 2026, https://climate.colostate.edu/blog/?p=1110.
- **Claim:** "at 60 of the 64 sites with at least 50 years of data, the SWE in 2026 was the lowest or tied." Keystone (Gunnison County): median 15.3 in, previous low 4.4 in (2012), 2026 = 0.
- **Command:** `uv run python -m snowpack.pipeline --mode live --fresh` (199 stations, 0 errors, about 25 minutes).
- **Result:** treating any survey from Mar 15 to Apr 15 as the "April 1" survey, 62 courses have at least 50 prior years, and 57 are at or tied with a record low. The 5 that are not: University Camp, Boulder Falls, Berthoud Pass, Ranch Creek, Como. Keystone (07L04) matches exactly: 2026 = 0.0, 2012 = 4.4, 1991 to 2020 median = 15.3.
- **Divergence:** the seed has only the 81 active snow courses. Survey dates are the real dates (for example Mar 30), so students must decide which survey counts as April 1.

## 4. Statewide April 1 snowpack

- **Story:** "Colorado snowpack at shocking, historic lows," *The Colorado Sun*, Apr 3, 2026. https://coloradosun.com/2026/04/03/colorado-snowpack-drought-record-lows/ (HTTP 429; **confirm the wording**). The Sun excerpt gives "3.1 in"; the CSU post above gives 3.3 in across 115 stations, "22% of the 30-year median," and "less than 40%" of 2012, the previous low since 1987. The handout uses the CSU figures.
- **Command:** the same snowpack pull; mean SNOTEL SWE against the 1991 to 2020 same-day median.
- **Result:** Apr 1: 118 stations, mean 4.09 in, 26.1% of median; the same 110 stations against 2012: 3.75 vs 8.46 in, 44%. Mar 31: mean 3.33 in, 21.2% of median, 34% of 2012. 2026 is the lowest since 1987 on both dates (66 stations with full records).
- **Divergence:** the Mar 31 numbers match CSU; the Apr 1 numbers do not. A storm added about 0.8 in from Mar 31 to Apr 1. It is not clear whether the story used a snapshot taken before the storm or AWDB revised its values later. Median against average also matters: Western Water Assessment says 21% "of average." The 3.1 in is not confirmed.

## 5. "24% of norm on April 8"

- **Story:** "Flight data offers another grim view of Colorado's snowpack," *The Colorado Sun*, Apr 13, 2026. https://coloradosun.com/2026/04/13/flight-data-grim-view-colorado-snowpack/ (HTTP 429; byline possibly Shannon Mullane, unconfirmed; **confirm the wording**).
- **Claim (from search excerpts):** SNOTEL statewide "24% of its 30-year norm on April 8."
- **Result:** Apr 8: 21.7% of median (113 stations); Apr 9: 20.7%.
- **Divergence:** the station set and the baseline. The airborne lidar data (ASO) in the story is not in the Hub.

## 6. Early peak

- **Story:** "Colorado's early snowmelt is a preview of a hotter future," CPR News, Mar 20, 2026. https://www.cpr.org/2026/03/20/colorado-early-snowmelt-impact/ (byline unconfirmed; claim from a search summary; **confirm the wording**).
- **Claim:** the record-low snowpack "may have peaked weeks early."
- **Result:** the statewide SNOTEL total (stations with at least 98% of days reporting) peaked Mar 8, 2026, at a mean of 8.44 in. The 1991 to 2020 median peak is around Apr 8 or 9 (day of year 98.5).
- **Divergence:** about a month early, but not a record: the 2012 peak came Mar 5.

## 7. Lake Powell record low and "25% of capacity"

- **Story:** Shannon Mullane, "Antiquated dams are compounding the Colorado River crisis. That needs to change, experts say." *The Colorado Sun*, Dec 1, 2026. https://coloradosun.com/2026/12/01/antiquated-dams-colorado-river-crisis-new-report/, with story 2, which says Lake Powell "had officially fallen to a record low."
- **Claims:** Powell "at 25% of capacity on Nov. 1"; a record low in mid-August.
- **Command:** `uv run python -m reservoir.pipeline --mode live --fresh --sources reclamation_rise`, then filter the output to Lake Powell. The pipeline has no `--sites` option. (In testing, the seed was cut to the RISE rows in scratch only. Students must not edit `data/lookups/`.)
- **Result:** Nov 1, 2026: 5,981,820 acre-feet (elevation 3,532.42 ft). The low before 2026 was 3,519.92 ft / 5,257,060 af (Apr 13, 2023). 2026 first went below it on Aug 15 (3,519.91 ft). The 2026 low was 3,516.62 ft / 5,074,900 af on Sep 15.
- **Divergence:** the record low matches. The 25% depends on capacity: 5.98 MAF is 24.6% of 24.32 MAF or 25.7% of 23.31 MAF, but Reclamation's own page (updated Nov 16) says 5.95 MAF is "22 percent of live capacity." The pipeline has no capacity field. The RISE elevation for Oct 31 (3,531.90) differs from Reclamation's page (3,531.09), a vertical-datum flag. The pipeline's QA audit says this output is not ready to publish. October inflow was 356% of average, which explains the late-October rise.

## 8. Paonia Reservoir "less than 2%"

- **Story:** Ava Garrison (The Water Desk), "Drought is reshaping Colorado's ranches, one herd at a time," KUNC, Oct 25, 2026. https://www.kunc.org/news/2026-10-25/drought-is-reshaping-colorados-ranches-one-herd-at-a-time (page read).
- **Claim:** Paonia Reservoir is "now down to its 'inactive' pool zone at less than 2% capacity."
- **Command:** Paonia is not in the reservoir seed. The test added a scratch row: `reclamation_rise,paonia,...,{"storage_af": 4827, "elevation_ft": 4830, "release_cfs": 4829}` (RISE location 431). For a student, adding Paonia is a Hub pull request through the seed's build script.
- **Result:** Oct 25, 2026: 364.02 af. That is 1.74% of 20,950 (total), 2.01% of 18,150 (active), or 2.33% of 15,600 (after sediment). Paonia falls this low in most years: the 2017 low was 0.04 af, and the 2025 low was 104.71 af.
- **Divergence:** "under 2%" holds only with total capacity, and it is routine for this reservoir. Good material for Module 3's audit questions.

## Extras

- **Bonus source, not a news story:** a USGS alert of Aug 12, 2026, https://water.usgs.gov/alerts/item_2026-08-12_15:58:48.html, reports 1,120 cfs on Aug 5 at the Colorado River near the Colorado-Utah state line (09163500, in the seed), against a long-term average of 4,447 cfs. The pull gives a daily mean of 1,130 for Aug 5, and the Aug 5 average through 2025 is exactly 4,447 (75 years). "Lowest on record" refers to a field measurement: the record daily mean is lower, 960 cfs on Sep 7, 1956.
- **One year later:** the snowpack pipeline's own audit gives statewide SWE at 86% of normal on Dec 7, 2026 (114 stations).
- **USGS legacy API:** on Dec 8, 2026, every daily-values pull from `waterservices.usgs.gov/nwis/dv/` worked, with no deprecation header. The instantaneous-values endpoint now answers with a 301 redirect to `nwis.waterservices.usgs.gov`. The pipeline does not use it. See the Week 3 fallback in `handouts/labs/lab-week-03.qmd`.

## Rejected candidates

- **CPR, Jan 20, 2026 (winter drought):** the same headline is on a CPR URL from Jan 19, 2024, so the "50 to 75% of normal" source is unclear. If the 2026 story is confirmed, the pipeline gives 59.8% of median on Jan 14 and 55.8% on Jan 20.
- **CPR, Powell plus Mead lowest since 1957:** Lake Mead is not in the reservoir seed, and the claim needs Mead data from before 1963.
- **CPR and Sun, Powell inflow forecasts:** the Colorado Basin River Forecast Center is not in the Hub.
- **Sun, Denver Water 67% full:** a systemwide utility number. The seed's Gross Reservoir record ends Sep 20, 2021, and Antero is not in the seed.
- **BRL, 32% and 25% of normal:** the basins and memo date are not named. On Apr 20 the pipeline gives South Platte 25% and Colorado 25%; no 32% was found.
- **BRL, city reservoirs 76% vs 88%:** the city's own reservoirs are not in the seed.
- **Water Desk, "15% of normal":** no baseline is defined. **Water Desk, Lees Ferry 10-year volumes:** gauge 09380000 (Arizona) is not in the seed.
- **Climate stories (warmest March, Denver's first snow, Boulder's latest first snow):** the 40-station climate seed has no Denver official or Boulder station. Its only NOAA station, GOODLAND (USW00023065), appears to be Goodland, Kansas. This is a candidate Hub issue.
- **NRCS, Yampa near Maybell earliest and lowest peak in 110 years:** not a news story, and the daily means disagree: the 2026 peak was 3,200 cfs on May 18, and 1977 was lower at 3,180.
