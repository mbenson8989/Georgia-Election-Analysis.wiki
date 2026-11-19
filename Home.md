# Georgia 2022 vs 2026 Governor Race: Democratic Vote-Share Method

> **\*2026 figures are UNOFFICIAL.** The Georgia Secretary of State results site marks the November 3, 2026 statewide results as not yet official (state page published 11/19/2026 7:52 AM CST; 111 of 159 county pages marked official by the SOS). 2022 figures are the SOS OFFICIAL/certified results. Governor race. **Georgia has no party registration, so there is no Democratic registration share here.** S is the Democratic share of total ballots cast; ΔS is its change from 2022. Neither is Nebraska's G or ΔG. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson. It began with the **Cedar County audit in Nebraska** ([Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)): a small county where the Democratic governor vote rose while Democratic registration fell. That audit is the origin of this method. This wiki applies the same county-by-county approach to all 159 Georgia counties using Georgia Secretary of State numbers only.

## What is different in Georgia

Georgia voters do not register by party. The Secretary of State counts registered voters by county with no party field (active, inactive and total on the SOS results site; county, status, age, gender and race on the SOS Election Data Hub). **There is no Democratic registration share to subtract.**

That makes Nebraska's reverse-factoring step **unnecessary in Georgia**. The base metric works on its own: **Democratic governor votes ÷ total ballots cast**. Without a registration share, that number is the Democratic vote share (S), not a gap. These pages compare each county's 2026\* share against its own 2022 SOS-certified share (ΔS). The reverse solve adds nothing without a registration baseline to compare against. So no residual, no "implied extra votes" figure and **no Georgia reverse-factoring constant** are computed. The constant is **not computable (no party registration)**, and no stand-in has been used. See [Reverse Math](Reverse-Math).

## Contents

1. [Reverse Math](Reverse-Math): statewide, then all 159 counties (largest to smallest), and why the reverse step is not needed here
2. [Locked Georgia Formula](Locked-Georgia-Formula): the equation, with a blank fill-in template
3. [Floor and Ceiling](Floor-and-Ceiling): baseline floor and ceiling (2022 share), change floor and ceiling (ΔS), the ballot-count check and the Texas-style over-ballot check
4. [Graphs](Graphs): slope chart, stacked bars, ΔS by population order, ΔS vs population, share-vs-change bars, ceiling/floor bars, ballot check, over-ballot check

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic governor votes | 1,813,673 | 2,273,914\* | +460,241\* (+25.4%) |
| Republican governor votes | 2,111,572 | 1,910,925\* | -200,647\* (-9.5%) |
| Governor-race total (all candidates) | 3,953,408 | 4,184,839\* | +231,431\* |
| Total ballots cast | 3,964,926 | 4,218,112\* | +253,186\* (+6.4%) |
| **S** = Dem votes ÷ total ballots cast | **45.74%** | **53.91%\*** | **ΔS = +8.17 points\*** |
| Democratic registration share | none (no party registration) | none | not computable |
| Georgia reverse-factoring constant | **not computable (no party registration)** | | |

## Key findings (2026 unofficial\*)

- **ΔS is positive in all 159 counties.** It ranges from +0.74 (Hancock) to +16.39 (Whitfield); the median county is +5.71.
- **Ceiling (highest ΔS):** Whitfield +16.39\*. **Floor (lowest ΔS):** Hancock +0.74\*.
- **Baseline floor (most Republican 2022 share):** Brantley (6.68%). **Baseline ceiling (most Democratic 2022 share):** Clayton (85.78%).
- **Texas-style over-ballot check:** counties where Dem + Rep governor votes exceed total ballots cast: **2022: 0, 2026\*: 0.** The highest ratio anywhere is 99.71% (Jeff Davis, 2026*).
- **Ballot-count check:** ballots with no governor vote counted range from 0.12% to 1.10% in 2022 and 0.29% to 1.36%\* in 2026. No county is far out of line, so none is flagged (Michigan had three).

## Verification (two independent passes)

Nothing was pushed until both passes were clean.

- **Pass 1 (build pipeline, `scripts/build_data.py`):** read the SOS export JSON files for votes, the SOS 2022 ENR detail.xml (XML parser) and the 2026 `/localities` endpoint for ballots cast. All 159 county names matched across every source. County sums equal the SOS statewide totals for 2022 Democratic, Republican and ballots cast, and 2026 Democratic and Republican (5/5 statewide checks).
- **Pass 2 (independent re-parse, `scripts/verify_pass2.py`):** different files and a different parser. Votes came from the SOS "Total Votes" Excel reports, not the JSON exports. 2022 ballots were read from the raw detail.xml text with a regex, not an XML parser. 2026 ballots came from the separate `/data` endpoint, matched to counties through the `/vr` file. That endpoint serves the same SOS dataset as `/localities`, so this checks the parsing, not a second count. Every figure was recomputed and compared with pass 1: **159 counties × 13 fields = 2,067 checks, 0 mismatches.** Fields: Dem, Rep, governor total and ballots cast for each year, S 2022, S 2026, ΔS, and the over-ballot flag for each year. **Statewide checks: 11/11 matched** the SOS statewide totals.
- **Cross-source check:** the 2022 ENR file's own governor counts match the SOS certified results for Democratic and Republican votes in **159/159 counties**.
- **Note on 2026 ballots:** the SOS Excel report also has a governor-contest "Ballots Cast" row. It is lower than the county's total ballots cast in 60 counties, by 1,056 ballots statewide (most in one county: 368, DeKalb). It is never higher. These are ballots that did not include the governor contest. The pages use the county total ballots cast, as in Michigan.


---
**Related:** [Home](Home) · [Reverse Math](Reverse-Math) · [Locked Georgia Formula](Locked-Georgia-Formula) · [Floor and Ceiling](Floor-and-Ceiling) · [Graphs](Graphs)

## Sources

All Georgia election numbers come from the Georgia Secretary of State. Retrieved 19 Nov 2026, 11:34–11:37 AM CST. Population (used only for sort order) is from the U.S. Census Bureau.

| Data | Status | URL |
|---|---|---|
| 2022 general, county governor results (Kemp R, Abrams D, Hazel L) | **OFFICIAL** (SOS page: "OFFICIAL RESULTS") | https://results.sos.ga.gov/cdn/results/Georgia/export-2022NovGen.json (page: https://results.sos.ga.gov/results/public/Georgia/elections/2022NovGen) |
| 2022 general, SOS "Total Votes" report (county governor rows; used by verification pass 2) | **OFFICIAL** | https://results.sos.ga.gov/cdn/results/09378a07-e6cf-4f66-be7c-ca4aa534f99a/Total%20Votes%20Results_7ceee513-d4c4-4b68-9397-68a73d22dc4f.xlsx |
| 2022 general, **total ballots cast by county** | GA SOS 2022 election-night/certification results site (Clarity ENR, election 115465, version 314082, file timestamp 11/21/2022 3:03:27 PM EST; statewide 3,964,926). That site is now offline (403), so the file was retrieved from the Internet Archive copy taken 12/4/2022. Its governor counts match the SOS's certified results above in all 159 counties. | Original: https://results.enr.clarityelections.com/GA/115465/314082/reports/detailxml.zip · Archive copy: https://web.archive.org/web/20221204024257/https://results.enr.clarityelections.com//GA//115465/314082/reports/detailxml.zip |
| 2026 general, county governor results (Bottoms D, Jackson R) | **UNOFFICIAL\*** | https://results.sos.ga.gov/cdn/results/Georgia/export-11032026GeneralAndSpecialElection.json (page: https://results.sos.ga.gov/results/public/Georgia/elections/11032026GeneralAndSpecialElection) |
| 2026 general, **total ballots cast by county** (county `ballotsCast`, the figure behind the SOS turnout percentage) | **UNOFFICIAL\*** (statewide = sum of 159 counties, 4,218,112; the SOS state page itself shows no statewide ballots-cast number) | https://results.sos.ga.gov/results/public/api/elections/Georgia/11032026GeneralAndSpecialElection/localities and .../data |
| 2026 general, SOS "Total Votes" report (county governor rows; used by verification pass 2) | **UNOFFICIAL\*** | https://results.sos.ga.gov/cdn/results/09378a07-e6cf-4f66-be7c-ca4aa534f99a/Total%20Votes%20Results_964aeef1-df14-4802-90cd-b1bbd3077096.xlsx |
| Registration: SOS registered-voter counts by county (fields: active, inactive, total; **no party field**) | SOS results site | https://results.sos.ga.gov/results/public/api/elections/Georgia/11032026GeneralAndSpecialElection/vr |
| Registration: SOS Election Data Hub (registration statistics by county, status, age, gender and race; **no party**) | SOS (blocks automated access, so it was not downloaded for this build) | https://sos.ga.gov/election-data-hub |
| County population, July 1, 2025 (sort order only) | U.S. Census Bureau Vintage 2025 estimates (not SOS) | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |
