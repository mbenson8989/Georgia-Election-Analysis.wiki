# Reverse Math

> **\*2026 figures are UNOFFICIAL.** The Georgia Secretary of State results site marks the November 3, 2026 statewide results as not yet official (state page published 11/19/2026 7:52 AM CST; 111 of 159 county pages marked official by the SOS). 2022 figures are the SOS OFFICIAL/certified results. Governor race. **Georgia has no party registration, so there is no Democratic registration share here.** S is the Democratic share of total ballots cast; ΔS is its change from 2022. Neither is Nebraska's G or ΔG. These pages measure a pattern; they make no claim about intent, fraud or cause.

Nebraska's Reverse Math page works from Cedar County up to the whole district. Georgia has no county-level audit starting point on these pages, so this page runs the base metric at two levels: statewide, then all 159 counties from largest to smallest.

## The reverse step is not needed in Georgia

**This is an unnecessary step for Georgia, not a missing one.** In Nebraska, the reverse step subtracts the expected loss from the Democratic registration-share decline and solves backward for a residual (implied extra votes). From those residuals it fits the reverse-factoring constant. Georgia voters do not register by party. The Georgia Secretary of State publishes no Democratic registration share, so there is no registration-share decline to subtract.

The base metric works on its own: **Democratic governor votes ÷ total ballots cast**. Without a registration share, that number is the Democratic vote share (S), not a gap. The comparison baseline on these pages is each county's own **2022 SOS-certified Democratic share of total ballots cast**, so ΔS = S2026\* − S2022. The reverse solve adds nothing without a registration baseline to compare against. So:

- **Per-county residual: not computed.** There is no registration-share decline to subtract.
- **Georgia reverse-factoring constant: not computable (no party registration).** No proxy has been substituted, such as primary ballots, race or another state's constant.

## Step 1: statewide

| Step | Value |
|---|---|
| S 2022 (official) | 1,813,673 ÷ 3,964,926 = 45.74% |
| S 2026\* (unofficial) | 2,273,914 ÷ 4,218,112 = 53.91%\* |
| ΔS = S2026 − S2022 | **+8.17 points\*** |
| Registration-share step | Not applicable (no party registration in Georgia) |
| Residual / Georgia constant | Not computable (no party registration) |

## Step 2: all 159 counties, largest to smallest

Population is the Census Bureau's July 1, 2025 estimate (sort order only). Full data with Republican votes, governor-race totals and check columns: [`ga_gov_2022_2026_by_population.csv`](https://github.com/mbenson8989/Georgia-Election-Analysis/blob/main/ga_gov_2022_2026_by_population.csv).

| Rank | County | Population (2025) | Dem governor votes 2022 → 2026\* | Total ballots cast 2022 → 2026\* | S 2022 | S 2026\* | ΔS\* (pts) |
|---|---|---|---|---|---|---|---|
| 1 | Fulton | 1,098,791 | 289,085 → 337,607 | 421,396 → 461,279 | 68.60% | 73.19% | +4.59 |
| 2 | Gwinnett | 1,018,099 | 164,051 → 228,090 | 300,402 → 347,060 | 54.61% | 65.72% | +11.11 |
| 3 | Cobb | 793,345 | 161,872 → 205,766 | 313,116 → 339,277 | 51.70% | 60.65% | +8.95 |
| 4 | DeKalb | 774,394 | 241,901 → 272,239 | 299,412 → 324,529 | 80.79% | 83.89% | +3.10 |
| 5 | Chatham | 311,855 | 58,978 → 70,252 | 106,679 → 112,536 | 55.29% | 62.43% | +7.14 |
| 6 | Cherokee | 299,273 | 29,893 → 42,690 | 120,624 → 127,942 | 24.78% | 33.37% | +8.58 |
| 7 | Clayton | 297,471 | 72,399 → 85,965 | 84,402 → 96,561 | 85.78% | 89.03% | +3.25 |
| 8 | Forsyth | 282,805 | 27,434 → 39,074 | 102,668 → 108,028 | 26.72% | 36.17% | +9.45 |
| 9 | Henry | 264,922 | 58,643 → 80,304 | 95,780 → 110,382 | 61.23% | 72.75% | +11.52 |
| 10 | Hall | 226,568 | 16,299 → 26,638 | 73,697 → 79,484 | 22.12% | 33.51% | +11.40 |
| 11 | Richmond | 206,559 | 42,130 → 48,358 | 64,335 → 67,090 | 65.49% | 72.08% | +6.59 |
| 12 | Muscogee | 202,171 | 35,149 → 41,471 | 59,632 → 62,672 | 58.94% | 66.17% | +7.23 |
| 13 | Paulding | 190,996 | 22,427 → 33,966 | 67,146 → 75,178 | 33.40% | 45.18% | +11.78 |
| 14 | Houston | 178,214 | 23,928 → 32,731 | 59,321 → 65,310 | 40.34% | 50.12% | +9.78 |
| 15 | Columbia | 169,189 | 20,617 → 27,991 | 64,709 → 68,016 | 31.86% | 41.15% | +9.29 |
| 16 | Coweta | 160,240 | 17,847 → 24,745 | 63,866 → 67,374 | 27.94% | 36.73% | +8.78 |
| 17 | Bibb | 157,556 | 31,514 → 36,199 | 54,355 → 55,787 | 57.98% | 64.89% | +6.91 |
| 18 | Douglas | 154,293 | 32,858 → 43,706 | 53,044 → 59,834 | 61.94% | 73.05% | +11.10 |
| 19 | Carroll | 131,036 | 11,258 → 15,703 | 43,804 → 45,255 | 25.70% | 34.70% | +9.00 |
| 20 | Clarke | 129,921 | 26,901 → 31,479 | 40,457 → 43,076 | 66.49% | 73.08% | +6.58 |
| 21 | Newton | 125,583 | 23,531 → 31,322 | 42,982 → 48,150 | 54.75% | 65.05% | +10.30 |
| 22 | Fayette | 125,156 | 25,769 → 32,246 | 60,488 → 62,770 | 42.60% | 51.37% | +8.77 |
| 23 | Lowndes | 122,867 | 13,275 → 16,640 | 34,838 → 35,860 | 38.10% | 46.40% | +8.30 |
| 24 | Bartow | 120,800 | 8,137 → 12,841 | 40,086 → 42,624 | 20.30% | 30.13% | +9.83 |
| 25 | Walton | 112,696 | 9,573 → 14,138 | 42,542 → 44,999 | 22.50% | 31.42% | +8.92 |
| 26 | Whitfield | 106,212 | 5,874 → 11,462 | 27,107 → 30,116 | 21.67% | 38.06% | +16.39 |
| 27 | Floyd | 101,378 | 7,855 → 11,132 | 32,149 → 32,544 | 24.43% | 34.21% | +9.77 |
| 28 | Barrow | 99,773 | 7,309 → 12,461 | 29,494 → 33,187 | 24.78% | 37.55% | +12.77 |
| 29 | Jackson | 99,265 | 5,420 → 9,847 | 31,954 → 36,239 | 16.96% | 27.17% | +10.21 |
| 30 | Rockdale | 98,416 | 24,756 → 30,921 | 34,982 → 39,087 | 70.77% | 79.11% | +8.34 |
| 31 | Glynn | 87,599 | 10,779 → 13,062 | 33,366 → 33,731 | 32.31% | 38.72% | +6.42 |
| 32 | Bulloch | 86,949 | 7,352 → 9,975 | 23,648 → 24,828 | 31.09% | 40.18% | +9.09 |
| 33 | Dougherty | 82,616 | 18,091 → 20,186 | 26,814 → 27,423 | 67.47% | 73.61% | +6.14 |
| 34 | Effingham | 74,397 | 5,603 → 7,878 | 25,447 → 25,640 | 22.02% | 30.73% | +8.71 |
| 35 | Troup | 72,844 | 8,262 → 10,127 | 23,314 → 23,360 | 35.44% | 43.35% | +7.91 |
| 36 | Spalding | 70,775 | 9,146 → 12,214 | 24,465 → 25,838 | 37.38% | 47.27% | +9.89 |
| 37 | Liberty | 70,313 | 9,235 → 11,239 | 15,467 → 17,050 | 59.71% | 65.92% | +6.21 |
| 38 | Walker | 70,250 | 3,505 → 5,074 | 22,186 → 21,503 | 15.80% | 23.60% | +7.80 |
| 39 | Catoosa | 69,628 | 4,255 → 6,105 | 24,628 → 23,868 | 17.28% | 25.58% | +8.30 |
| 40 | Gordon | 61,701 | 2,743 → 4,584 | 18,959 → 19,053 | 14.47% | 24.06% | +9.59 |
| 41 | Camden | 60,143 | 5,264 → 6,880 | 17,979 → 19,130 | 29.28% | 35.96% | +6.69 |
| 42 | Bryan | 52,062 | 4,676 → 6,784 | 17,039 → 18,145 | 27.44% | 37.39% | +9.94 |
| 43 | Laurens | 51,041 | 5,973 → 6,811 | 18,605 → 18,231 | 32.10% | 37.36% | +5.26 |
| 44 | Habersham | 50,416 | 2,322 → 3,643 | 17,028 → 17,596 | 13.64% | 20.70% | +7.07 |
| 45 | Colquitt | 47,438 | 2,684 → 3,790 | 12,622 → 12,511 | 21.26% | 30.29% | +9.03 |
| 46 | Thomas | 46,368 | 6,138 → 6,891 | 17,332 → 16,995 | 35.41% | 40.55% | +5.13 |
| 47 | Polk | 45,514 | 2,427 → 3,315 | 13,667 → 13,373 | 17.76% | 24.79% | +7.03 |
| 48 | Oconee | 44,893 | 5,783 → 7,213 | 22,525 → 22,908 | 25.67% | 31.49% | +5.81 |
| 49 | Coffee | 44,407 | 3,021 → 4,132 | 11,940 → 11,958 | 25.30% | 34.55% | +9.25 |
| 50 | Baldwin | 44,029 | 6,913 → 7,806 | 15,055 → 15,205 | 45.92% | 51.34% | +5.42 |
| 51 | Tift | 42,254 | 3,546 → 4,837 | 13,075 → 13,403 | 27.12% | 36.09% | +8.97 |
| 52 | Murray | 41,607 | 1,160 → 2,225 | 11,567 → 11,422 | 10.03% | 19.48% | +9.45 |
| 53 | Harris | 37,280 | 4,008 → 5,183 | 17,060 → 17,278 | 23.49% | 30.00% | +6.50 |
| 54 | Pickens | 37,167 | 2,041 → 2,849 | 15,114 → 15,467 | 13.50% | 18.42% | +4.92 |
| 55 | Ware | 36,906 | 2,828 → 3,284 | 10,787 → 10,313 | 26.22% | 31.84% | +5.63 |
| 56 | Lumpkin | 36,178 | 2,070 → 2,732 | 12,765 → 13,048 | 16.22% | 20.94% | +4.72 |
| 57 | Dawson | 35,365 | 1,827 → 2,885 | 14,013 → 14,551 | 13.04% | 19.83% | +6.79 |
| 58 | Lee | 34,179 | 3,413 → 4,486 | 13,612 → 13,358 | 25.07% | 33.58% | +8.51 |
| 59 | Gilmer | 33,894 | 2,010 → 2,936 | 14,122 → 14,134 | 14.23% | 20.77% | +6.54 |
| 60 | Haralson | 33,066 | 1,166 → 1,676 | 11,677 → 11,407 | 9.99% | 14.69% | +4.71 |
| 61 | Madison | 32,919 | 2,500 → 3,353 | 12,592 → 12,590 | 19.85% | 26.63% | +6.78 |
| 62 | Wayne | 32,481 | 1,796 → 2,397 | 10,051 → 9,850 | 17.87% | 24.34% | +6.47 |
| 63 | Monroe | 32,023 | 3,315 → 4,087 | 13,755 → 14,204 | 24.10% | 28.77% | +4.67 |
| 64 | Peach | 29,877 | 4,431 → 5,586 | 10,077 → 10,718 | 43.97% | 52.12% | +8.15 |
| 65 | White | 29,802 | 1,618 → 2,129 | 12,763 → 12,667 | 12.68% | 16.81% | +4.13 |
| 66 | Decatur | 29,432 | 3,191 → 3,591 | 8,912 → 8,552 | 35.81% | 41.99% | +6.18 |
| 67 | Jones | 29,171 | 3,657 → 4,302 | 12,339 → 12,045 | 29.64% | 35.72% | +6.08 |
| 68 | Sumter | 28,801 | 4,650 → 5,192 | 9,629 → 9,698 | 48.29% | 53.54% | +5.25 |
| 69 | Hart | 28,639 | 2,039 → 2,759 | 10,595 → 10,891 | 19.24% | 25.33% | +6.09 |
| 70 | Upson | 28,500 | 2,969 → 3,321 | 10,156 → 9,844 | 29.23% | 33.74% | +4.50 |
| 71 | Union | 27,859 | 2,070 → 2,640 | 14,362 → 14,427 | 14.41% | 18.30% | +3.89 |
| 72 | Stephens | 27,854 | 1,501 → 2,003 | 9,430 → 9,372 | 15.92% | 21.37% | +5.45 |
| 73 | Toombs | 27,545 | 1,920 → 2,297 | 8,512 → 7,812 | 22.56% | 29.40% | +6.85 |
| 74 | Butts | 27,218 | 2,420 → 3,082 | 9,720 → 9,692 | 24.90% | 31.80% | +6.90 |
| 75 | Grady | 26,590 | 2,422 → 2,769 | 8,370 → 8,058 | 28.94% | 34.36% | +5.43 |
| 76 | Fannin | 26,111 | 1,796 → 2,236 | 12,683 → 11,730 | 14.16% | 19.06% | +4.90 |
| 77 | Franklin | 25,948 | 948 → 1,364 | 8,765 → 8,556 | 10.82% | 15.94% | +5.13 |
| 78 | Chattooga | 25,300 | 1,192 → 1,556 | 7,742 → 7,131 | 15.40% | 21.82% | +6.42 |
| 79 | Burke | 24,408 | 3,720 → 4,398 | 8,499 → 8,732 | 43.77% | 50.37% | +6.60 |
| 80 | Tattnall | 24,376 | 1,359 → 1,695 | 6,550 → 6,292 | 20.75% | 26.94% | +6.19 |
| 81 | Putnam | 23,722 | 2,497 → 3,111 | 10,260 → 10,722 | 24.34% | 29.02% | +4.68 |
| 82 | Emanuel | 23,147 | 2,024 → 2,317 | 7,588 → 7,364 | 26.67% | 31.46% | +4.79 |
| 83 | Morgan | 22,095 | 2,473 → 2,989 | 10,358 → 10,613 | 23.88% | 28.16% | +4.29 |
| 84 | McDuffie | 21,640 | 2,978 → 3,469 | 8,342 → 8,334 | 35.70% | 41.62% | +5.93 |
| 85 | Long | 21,557 | 1,443 → 2,273 | 4,438 → 5,011 | 32.51% | 45.36% | +12.85 |
| 86 | Meriwether | 21,516 | 3,160 → 3,603 | 8,945 → 9,074 | 35.33% | 39.71% | +4.38 |
| 87 | Greene | 21,367 | 3,060 → 3,687 | 10,542 → 11,283 | 29.03% | 32.68% | +3.65 |
| 88 | Banks | 21,273 | 607 → 1,002 | 7,352 → 7,336 | 8.26% | 13.66% | +5.40 |
| 89 | Lamar | 20,941 | 1,963 → 2,441 | 7,775 → 7,931 | 25.25% | 30.78% | +5.53 |
| 90 | Pike | 20,932 | 1,075 → 1,390 | 9,448 → 9,175 | 11.38% | 15.15% | +3.77 |
| 91 | Pierce | 20,764 | 674 → 917 | 7,200 → 7,057 | 9.36% | 12.99% | +3.63 |
| 92 | Mitchell | 20,467 | 2,829 → 3,059 | 7,064 → 6,754 | 40.05% | 45.29% | +5.24 |
| 93 | Elbert | 20,072 | 1,916 → 2,340 | 7,344 → 7,119 | 26.09% | 32.87% | +6.78 |
| 94 | Worth | 20,059 | 1,716 → 1,904 | 7,422 → 6,839 | 23.12% | 27.84% | +4.72 |
| 95 | Dodge | 19,663 | 1,518 → 1,776 | 6,649 → 6,299 | 22.83% | 28.20% | +5.36 |
| 96 | Washington | 19,453 | 3,665 → 4,044 | 7,831 → 8,004 | 46.80% | 50.52% | +3.72 |
| 97 | Crisp | 19,237 | 2,013 → 2,434 | 6,356 → 6,360 | 31.67% | 38.27% | +6.60 |
| 98 | Appling | 19,100 | 1,131 → 1,375 | 6,721 → 6,224 | 16.83% | 22.09% | +5.26 |
| 99 | Brantley | 18,936 | 393 → 570 | 5,880 → 5,525 | 6.68% | 10.32% | +3.63 |
| 100 | Berrien | 18,932 | 772 → 1,071 | 6,033 → 5,862 | 12.80% | 18.27% | +5.47 |
| 101 | Cook | 18,232 | 1,387 → 1,744 | 5,585 → 5,502 | 24.83% | 31.70% | +6.86 |
| 102 | Rabun | 17,764 | 1,415 → 1,799 | 8,292 → 7,826 | 17.06% | 22.99% | +5.92 |
| 103 | Jasper | 17,632 | 1,286 → 1,603 | 6,590 → 6,927 | 19.51% | 23.14% | +3.63 |
| 104 | Ben Hill | 17,099 | 1,680 → 1,951 | 5,132 → 4,937 | 32.74% | 39.52% | +6.78 |
| 105 | Oglethorpe | 16,415 | 1,766 → 2,292 | 6,821 → 6,885 | 25.89% | 33.29% | +7.40 |
| 106 | Dade | 16,154 | 807 → 1,086 | 5,871 → 5,446 | 13.75% | 19.94% | +6.20 |
| 107 | Brooks | 16,101 | 1,959 → 2,203 | 5,659 → 5,499 | 34.62% | 40.06% | +5.44 |
| 108 | Jeff Davis | 15,219 | 646 → 869 | 4,558 → 4,180 | 14.17% | 20.79% | +6.62 |
| 109 | Jefferson | 15,011 | 3,089 → 3,138 | 6,302 → 6,035 | 49.02% | 52.00% | +2.98 |
| 110 | Screven | 14,408 | 1,872 → 2,122 | 5,322 → 5,238 | 35.17% | 40.51% | +5.34 |
| 111 | Towns | 13,285 | 1,052 → 1,328 | 7,205 → 7,196 | 14.60% | 18.45% | +3.85 |
| 112 | Charlton | 13,121 | 728 → 804 | 3,421 → 3,239 | 21.28% | 24.82% | +3.54 |
| 113 | Bleckley | 12,866 | 883 → 1,122 | 4,822 → 4,681 | 18.31% | 23.97% | +5.66 |
| 114 | Crawford | 12,206 | 1,171 → 1,328 | 4,847 → 4,701 | 24.16% | 28.25% | +4.09 |
| 115 | Heard | 12,149 | 568 → 738 | 4,474 → 4,450 | 12.70% | 16.58% | +3.89 |
| 116 | McIntosh | 11,989 | 1,923 → 2,163 | 5,539 → 5,757 | 34.72% | 37.57% | +2.85 |
| 117 | Macon | 11,756 | 2,209 → 2,289 | 3,801 → 3,771 | 58.12% | 60.70% | +2.58 |
| 118 | Candler | 11,275 | 885 → 1,061 | 3,571 → 3,420 | 24.78% | 31.02% | +6.24 |
| 119 | Telfair | 11,195 | 960 → 1,055 | 3,429 → 3,187 | 28.00% | 33.10% | +5.11 |
| 120 | Dooly | 11,156 | 1,416 → 1,578 | 3,301 → 3,335 | 42.90% | 47.32% | +4.42 |
| 121 | Bacon | 11,070 | 393 → 554 | 3,739 → 3,546 | 10.51% | 15.62% | +5.11 |
| 122 | Evans | 11,028 | 882 → 980 | 3,372 → 3,143 | 26.16% | 31.18% | +5.02 |
| 123 | Lanier | 10,623 | 691 → 823 | 2,650 → 2,677 | 26.08% | 30.74% | +4.67 |
| 124 | Early | 10,455 | 1,576 → 1,663 | 3,921 → 3,623 | 40.19% | 45.90% | +5.71 |
| 125 | Pulaski | 10,172 | 905 → 1,026 | 3,385 → 3,372 | 26.74% | 30.43% | +3.69 |
| 126 | Wilkes | 9,540 | 1,583 → 1,854 | 4,173 → 4,126 | 37.93% | 44.93% | +7.00 |
| 127 | Johnson | 9,310 | 867 → 880 | 3,390 → 3,072 | 25.58% | 28.65% | +3.07 |
| 128 | Seminole | 9,162 | 773 → 939 | 3,059 → 2,911 | 25.27% | 32.26% | +6.99 |
| 129 | Irwin | 9,020 | 702 → 789 | 3,425 → 3,310 | 20.50% | 23.84% | +3.34 |
| 130 | Turner | 8,983 | 1,083 → 1,208 | 3,114 → 3,001 | 34.78% | 40.25% | +5.47 |
| 131 | Jenkins | 8,843 | 871 → 965 | 2,781 → 2,549 | 31.32% | 37.86% | +6.54 |
| 132 | Wilcox | 8,797 | 613 → 686 | 2,634 → 2,491 | 23.27% | 27.54% | +4.27 |
| 133 | Hancock | 8,682 | 2,313 → 2,348 | 3,416 → 3,430 | 67.71% | 68.45% | +0.74 |
| 134 | Terrell | 8,656 | 1,840 → 1,844 | 3,669 → 3,464 | 50.15% | 53.23% | +3.08 |
| 135 | Wilkinson | 8,650 | 1,673 → 1,690 | 4,078 → 3,732 | 41.02% | 45.28% | +4.26 |
| 136 | Montgomery | 8,635 | 670 → 805 | 3,239 → 2,986 | 20.69% | 26.96% | +6.27 |
| 137 | Chattahoochee | 8,465 | 427 → 533 | 1,025 → 1,095 | 41.66% | 48.68% | +7.02 |
| 138 | Atkinson | 8,454 | 467 → 692 | 2,257 → 2,249 | 20.69% | 30.77% | +10.08 |
| 139 | Lincoln | 8,112 | 992 → 1,138 | 3,994 → 3,897 | 24.84% | 29.20% | +4.36 |
| 140 | Taylor | 7,818 | 1,069 → 1,116 | 3,230 → 3,019 | 33.10% | 36.97% | +3.87 |
| 141 | Marion | 7,676 | 954 → 1,076 | 2,854 → 2,783 | 33.43% | 38.66% | +5.24 |
| 142 | Twiggs | 7,597 | 1,542 → 1,628 | 3,557 → 3,383 | 43.35% | 48.12% | +4.77 |
| 143 | Wheeler | 7,570 | 501 → 534 | 1,829 → 1,817 | 27.39% | 29.39% | +2.00 |
| 144 | Clinch | 6,847 | 433 → 519 | 2,126 → 1,990 | 20.37% | 26.08% | +5.71 |
| 145 | Treutlen | 6,466 | 677 → 720 | 2,458 → 2,254 | 27.54% | 31.94% | +4.40 |
| 146 | Randolph | 6,156 | 1,317 → 1,277 | 2,581 → 2,380 | 51.03% | 53.66% | +2.63 |
| 147 | Miller | 5,812 | 462 → 492 | 2,168 → 1,973 | 21.31% | 24.94% | +3.63 |
| 148 | Talbot | 5,709 | 1,628 → 1,585 | 2,878 → 2,747 | 56.57% | 57.70% | +1.13 |
| 149 | Calhoun | 5,413 | 919 → 957 | 1,719 → 1,642 | 53.46% | 58.28% | +4.82 |
| 150 | Warren | 5,269 | 1,081 → 1,146 | 2,166 → 2,106 | 49.91% | 54.42% | +4.51 |
| 151 | Stewart | 4,631 | 895 → 874 | 1,584 → 1,455 | 56.50% | 60.07% | +3.57 |
| 152 | Schley | 4,593 | 339 → 359 | 1,884 → 1,767 | 17.99% | 20.32% | +2.32 |
| 153 | Echols | 3,685 | 94 → 131 | 1,067 → 950 | 8.81% | 13.79% | +4.98 |
| 154 | Glascock | 3,141 | 89 → 100 | 1,309 → 1,226 | 6.80% | 8.16% | +1.36 |
| 155 | Clay | 2,815 | 553 → 618 | 1,130 → 1,114 | 48.94% | 55.48% | +6.54 |
| 156 | Baker | 2,725 | 500 → 476 | 1,265 → 1,146 | 39.53% | 41.54% | +2.01 |
| 157 | Webster | 2,369 | 425 → 444 | 1,138 → 1,063 | 37.35% | 41.77% | +4.42 |
| 158 | Quitman | 2,254 | 350 → 377 | 909 → 884 | 38.50% | 42.65% | +4.14 |
| 159 | Taliaferro | 1,662 | 477 → 480 | 816 → 807 | 58.46% | 59.48% | +1.02 |

## Notes

- Denominator: SOS total ballots cast by county (turnout figure), not the governor-race total.
- 2022 had a Libertarian governor candidate (Shane Hazel, 28,163 votes); 2026 had only the Democratic and Republican candidates. S uses Democratic votes only, so this does not change S. It does affect the governor-race total used in the ballot check.
- Democratic governor votes fell from 2022 to 2026\* in 4 counties: Randolph (-40), Talbot (-43), Stewart (-21), Baker (-24). Total ballots fell in 88 counties.
- Nebraska is referenced only for the method's origin; no Nebraska numbers are used in Georgia calculations.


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
