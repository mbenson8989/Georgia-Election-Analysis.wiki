# Locked Georgia Formula

> **\*2026 figures are UNOFFICIAL.** The Georgia Secretary of State results site marks the November 3, 2026 statewide results as not yet official (state page published 11/19/2026 7:52 AM CST; 111 of 159 county pages marked official by the SOS). 2022 figures are the SOS OFFICIAL/certified results. Governor race. **Georgia has no party registration, so there is no Democratic registration share here.** S is the Democratic share of total ballots cast; ΔS is its change from 2022. Neither is Nebraska's G or ΔG. These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast (SOS county ballots cast) × 100
- **ΔS** = S(2026) − S(2022)
- **R** (Democratic registration share): **not available in Georgia.** Georgia has no party registration, so the registration-share lines, the per-county residual and the reverse-factoring constant are left out. They are not needed here: the base metric works on its own. **Georgia constant: not computable (no party registration).**
- **Raw change:** Democratic votes 2026 − Democratic votes 2022, reported as is. There is no registration-scaled "gap in votes" because there is no registered-Democrat count to scale by.
- **Texas-style check:** Dem votes + Rep votes must not exceed total ballots cast.

Without R, S is a vote share, not Nebraska's gap G, and ΔS is not ΔG. ΔS compares a county with its own 2022 certified result.

## Final fitted equation (Georgia)

Georgia has no party registration, so this is **not** a reverse-factoring constant. It is a straight-line fit of each county's 2026 Democratic share on its own 2022 share. That's the year-over-year comparison these pages use in place of registration.

$$S_{2026}^* = 6.40 + 0.992 \times S_{2022}$$

- **Constant:** 6.40 points. **Multiplier:** 0.992.
- **Fit:** ordinary least squares across all 159 counties, each county weighted equally. R² = 0.975, root-mean-square error = 2.54 points.
- **Plain reading:** a county's 2026 share came out at about its 2022 share plus 6.4 points, almost the same shift in every county. The mean ΔS is +6.15 points.
- **Largest departure from the line:** Whitfield, 10.16 points above it, the ceiling county.
- **Inputs:** S values from the verified county table (`ga_gov_2022_2026_by_population.csv`), recomputed from the raw Democratic votes and ballots cast. 2026 is UNOFFICIAL\*, so the constant and multiplier can change at certification.
- This line describes the pattern. It does not estimate "extra" votes, and it makes no claim about cause.

## Blank template

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes (SOS county results) | ______ | ______ |
| 2 | Total ballots cast (SOS county ballots cast) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | ΔS = S 2026 − S 2022 | | ______ |
| 5 | Raw change in Democratic votes = line 1 (2026) − line 1 (2022) | | ______ |
| 6 | Check: governor-race total (all candidates) | ______ | ______ |
| 7 | Check: (line 2 − line 6) ÷ line 2 × 100 (ballots with no governor vote counted) | ______ | ______ |
| 8 | Texas-style check: Republican governor votes | ______ | ______ |
| 9 | Texas-style check: is line 1 + line 8 > line 2? (should be NO) | ______ | ______ |

**Using this template for another state:** if the state *does* publish party registration, add Nebraska's lines: Democratic registration share, G = S − R, ΔG, and the reverse step for counties that lost Democratic registration. Counties without a Democratic registration loss skip the residual step. If the state does not publish party registration, as in Georgia and Michigan, stop at line 9. The reverse step is unnecessary there because there is no registration baseline to compare against.

## Rules for using this formula

1. **Use the Secretary of State's own files.** County results for lines 1, 6 and 8; county ballots cast for line 2. Mark unofficial years.
2. **Compare each state against its own range.** Georgia's starting shares and typical ΔS are its own; do not carry over another state's numbers.
3. **Always pull out the floor and ceiling counties.** See [Floor and Ceiling](Floor-and-Ceiling).
4. **Run lines 7 and 9 before trusting an extreme county.** In Georgia, line 7 falls between 0.12% and 1.36% in all 318 county-years, and line 9 is NO in all 318.

## Worked example: Whitfield County (the ceiling)

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 5,874 | 11,462\* |
| 2 | Total ballots cast | 27,107 | 30,116\* |
| 3 | S | 21.67 | 38.06\* |
| 4 | ΔS | | +16.39\* |
| 5 | Raw change in Democratic votes | | +5,588\* |
| 6 | Governor-race total | 27,014 | 29,894\* |
| 7 | Ballots with no governor vote counted | 0.34% | 0.74%\* |
| 8 | Republican governor votes | 20,919 | 18,432\* |
| 9 | Dem + Rep > ballots? | No (26,793 ≤ 27,107) | No (29,894 ≤ 30,116)\* |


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
