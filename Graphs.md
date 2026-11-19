# Graphs

> **\*2026 figures are UNOFFICIAL.** The Georgia Secretary of State results site marks the November 3, 2026 statewide results as not yet official (state page published 11/19/2026 7:52 AM CST; 111 of 159 county pages marked official by the SOS). 2022 figures are the SOS OFFICIAL/certified results. Governor race. **Georgia has no party registration, so there is no Democratic registration share here.** S is the Democratic share of total ballots cast; ΔS is its change from 2022. Neither is Nebraska's G or ΔG. These pages measure a pattern; they make no claim about intent, fraud or cause.

All chart images are committed to the repo root and linked by full raw URL.

## 1. County slope chart

![County slope chart, S 2022 to S 2026](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_Slope_S2022_to_S2026_County_Slope_Chart.png)

*Each line is one county, S 2022 to S 2026\*. Red = five highest ΔS, blue = five lowest.*

## 2. Stacked share bars (population order)

![Stacked Democratic share bars by population](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_governor_stacked_share_by_population.png)

*2022 Democratic share with the 2026\* gain (orange), all 159 counties, largest county on the left.*

## 3. ΔS by population order

![Delta-S for all counties in population order](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_deltaS_by_county_population_order_floor_ceiling.png)

*All 159 counties in population order. Ceiling: Whitfield (+16.39\*). Floor: Hancock (+0.74\*).*

## 4. ΔS vs population

![Delta-S versus population scatter](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_deltaS_vs_population_scatter.png)

*ΔS\* against population (log scale), 159 counties. A pattern, not a conclusion.*

## 5. Vote-share change sorted by 2022 Democratic share

![2022 Democratic share and 2026 change, sorted by 2022 share](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_governor_2022_Dem_share_vs_change_bar_chart.png)

*All 159 counties sorted by 2022 share: baseline floor (Brantley) at left, baseline ceiling (Clayton) at right. Blue is 2022; orange is the 2026\* gain.*

## 6. Ceiling and floor counties

![Ceiling and floor counties delta-S](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_Ceiling_and_Floor_Counties_deltaS_by_population.png)

*Five highest (red) and five lowest (blue) ΔS\* counties, population order.*

## 7. Ballot-count check

![Ballots minus governor votes check](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_ballots_minus_governor_votes_rolloff_check.png)

*Share of ballots with no governor vote counted, both years. All county-years fall between 0.12% and 1.36%.*

## 8. Texas-style over-ballot check

![Dem plus Rep votes versus ballots cast](https://raw.githubusercontent.com/mbenson8989/Georgia-Election-Analysis/main/GA_over_ballot_check_dem_plus_rep_vs_ballots.png)

*(Dem + Rep) ÷ total ballots cast, both years. The dashed line is 100%. Counties over it: 2022 = 0, 2026\* = 0.*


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
