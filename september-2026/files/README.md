# HRPL September 2026 (31 Aug - 30 Sep): re-optimised on the rate card

Each night and each centre, the trips HRPL ran (RKFL) set against an optimised plan for exactly the same stores and cases, both priced on HRPL's December 2026 rate card. In Mumbai and Bengaluru every planned small truck (1109) carries at most 330 cases and every large truck (2515) at most 630; in the whole month at most two small and two large trucks per centre go above that, and none past 345 / 638. In Hyderabad and Ahmedabad a 1109 carries 330 (331-345 only where it saves a whole trip) and a 2515 at most 638 (three Ahmedabad nights keep the earlier plan, see below). Every truck keeps to one delivery corridor. Spot and additional vehicles, and the one trip HRPL marked 'Postponed', are left out of both sides.

## Start here

- **`HRPL_September2026_Daily_Summary.xlsx`**: the day-level summary in HRPL's format - `Summary` (month, centres, local / outstation, rate card, truck capacity), `Day-wise Summary` (one row per day, all centres), `Day-wise by Centre`, `Local-OS Day-wise`, `Truck capacity` (every truck above 330 / 630, both sides, day by day), `Basis of figures` and `Points for HRPL`.
- **`HRPL_September2026_Route_Optimisation.xlsx`**: `Overview`; `Changes vs earlier plan` (which nights changed from the September plan shared earlier, and why); HRPL's `Day-wise Summary Sep` and `Local-OS Sep`; `Capacity check` (truck loads in the plan, and HRPL's own trips above 330/345 and 630/638); the full working in `Centre-night` and `Trip-wise` (every trip on both sides, its cost a formula on the `Rate card`).
- **`HRPL_September2026_Route_Optimisation_Deck.pdf`** and **`HRPL_September2026_Route_Optimisation_Deck.pptx`**: the summary deck - what changed from the plan shared earlier, truck loads on both sides, which nights changed, and the points for HRPL to confirm.
- **Online:** https://alok-kentrix.github.io/HRPL_network_optimization/september-2026/ - the same files, the deck and every night page.
- **`September 2026/Network_Plan_Dashboard.html`**: every centre and night on one map.
- **`September 2026/<date>/`**: each centre's plan dashboard and loading sheet for that night.

## Result

| Centre | Nights | RKFL trips | Plan trips | Km reduced | RKFL cost | Plan cost | Saving | % | Earlier saving |
|---|---|---|---|---|---|---|---|---|---|
| KLM (Mumbai) | 27 | 510 | 494 | 1,606 | Rs 79,69,357 | Rs 76,52,449 | Rs 3,16,908 | 3.98% | Rs 2,55,835 |
| BLR (Bengaluru) | 26 | 247 | 234 | 345 | Rs 64,58,916 | Rs 63,56,772 | Rs 1,02,144 | 1.58% | Rs 82,887 |
| HYD (Hyderabad) | 20 | 86 | 85 | 1,497 | Rs 28,33,435 | Rs 27,75,917 | Rs 57,518 | 2.03% | Rs 88,362 |
| AHM (Ahmedabad) | 26 | 77 | 74 | 2,296 | Rs 25,86,271 | Rs 24,15,821 | Rs 1,70,450 | 6.59% | Rs 1,65,869 |
| **All centres** | 99 | 920 | 887 | 5,743 | Rs 1,98,47,979 | Rs 1,92,00,959 | **Rs 6,47,020** | 3.26% | Rs 5,92,953 |

Earlier saving = the September plan shared before, re-priced on the same rate card with HRPL's trucks on their proved class (Rs 5,92,953; as shared, Rs 6,33,297). It counted the 7 Sep Mumbai trip marked 'Postponed' (Rs 16,976 on HRPL's side), now left out.

## Where the saving comes from: local trips and outstation kilometres

A city (local) trip bills a flat fee whatever distance it drives, so the city saving comes only from taking trips off the road. An outstation (OS) trip bills its kilometres, so its saving is the kilometres taken out (a trip removed outstation saves exactly the kilometres it would have driven). The two add up to the saving.

| Centre | Local trips reduced | Local saving (trips reduced) | OS km reduced | OS saving (km reduced) | Total saving |
|---|---|---|---|---|---|
| KLM (Mumbai) | 16 | Rs 1,70,512 | 2,358 | Rs 1,46,396 | Rs 3,16,908 |
| BLR (Bengaluru) | 15 | Rs 1,54,230 | -954 | Rs -52,086 | Rs 1,02,144 |
| HYD (Hyderabad) | 1 | Rs 10,151 | 705 | Rs 47,367 | Rs 57,518 |
| AHM (Ahmedabad) | 1 | Rs 13,834 | 2,209 | Rs 1,56,616 | Rs 1,70,450 |
| **All centres** | 33 | Rs 3,48,727 | 4,318 | Rs 2,98,293 | **Rs 6,47,020** |

Month: local 617 → 584 trips, outstation 303 → 303 trips and 2,06,228 → 2,01,910 km. A store can ride a local trip on one side and an outstation trip on the other, so the two halves can move in opposite directions; day by day in the workbook's `Local-OS Sep`.

## What changed from the plan shared earlier: 56 centre-nights

| Date | Centre | Status | Earlier saving | New saving | Why |
|---|---|---|---|---|---|
| 31 Aug | KLM | Re-optimised | Rs 15,584 | Rs 21,864 | The earlier plan mixed two corridors on 3 trucks (Mumbai Central + Navi Mumbai; Mumbai West + Navi Mumbai); the new plan is Rs 6,280 cheaper |
| 31 Aug | BLR | Re-optimised | Rs 10,463 | Rs -29,288 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 01 Sep | KLM | Re-optimised | Rs 15,195 | Rs 8,305 | The earlier plan had 1 small truck above 330 and 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630); the earlier plan mixed two corridors on 3 trucks (Navi Mumbai + Pune; Igatpuri-Nashik + Kalyan) |
| 01 Sep | AHM | Re-optimised | Rs 46,014 | Rs 48,374 | Re-planned on the rate card: Rs 2,360 cheaper than the earlier plan |
| 02 Sep | KLM | Re-optimised | Rs 1,422 | Rs 12,577 | The earlier plan had 3 large trucks above 630 (Mumbai and Bengaluru now 330 / 630); the earlier plan loaded a 2515 with 639 cases (limit now 638); the new plan is Rs 11,155 cheaper |
| 02 Sep | BLR | Re-optimised | Rs 7,677 | Rs 24,739 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 02 Sep | AHM | Re-optimised | Rs 5,977 | Rs 7,412 | Re-planned on the rate card: Rs 1,435 cheaper than the earlier plan |
| 03 Sep | KLM | Re-optimised | Rs 1,326 | Rs 12,325 | Re-planned on the rate card: Rs 10,999 cheaper than the earlier plan |
| 04 Sep | KLM | Re-optimised | Rs 2,035 | Rs 22,282 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 04 Sep | BLR | Re-optimised | Rs 7,589 | Rs 11,992 | The earlier plan mixed two corridors on one truck (Bangalore + Madurai); the new plan is Rs 4,403 cheaper |
| 05 Sep | KLM | Re-optimised | Rs 12,275 | Rs 2,462 | The earlier plan mixed two corridors on one truck (Kalyan + Valsad + Vapi) |
| 07 Sep | KLM | Re-optimised | Rs 17,020 | Rs 4,196 | HRPL's trip marked 'Postponed' (332 cases) did not run, so it is left out of both sides |
| 07 Sep | BLR | Re-optimised | Rs 4,978 | Rs 21,068 | Re-planned on the rate card: Rs 16,090 cheaper than the earlier plan |
| 07 Sep | HYD | Re-optimised | Rs 29,553 | Rs 10,158 | B606 (Visakhapatnam) now planned (the earlier plan could not route it) |
| 07 Sep | AHM | Re-optimised | Rs 3,925 | Rs 5,247 | Re-planned on the rate card: Rs 1,322 cheaper than the earlier plan |
| 08 Sep | KLM | Re-optimised | Rs 37,224 | Rs 40,750 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 08 Sep | BLR | Re-optimised | Rs 8,356 | Rs 9,774 | Re-planned on the rate card: Rs 1,418 cheaper than the earlier plan |
| 08 Sep | HYD | Re-optimised | Rs 1,443 | Rs 2,809 | B596 (Raipur) now planned (the earlier plan could not route it) |
| 08 Sep | AHM | Re-optimised | Rs 644 | Rs 443 | The earlier plan loaded a 2515 with 680 cases (limit now 638) |
| 09 Sep | KLM | Re-optimised | Rs 32,462 | Rs 44,194 | Re-planned on the rate card: Rs 11,732 cheaper than the earlier plan |
| 09 Sep | BLR | Re-optimised | Rs 10,325 | Rs 43 | The earlier plan had 3 small trucks above 330 (Mumbai and Bengaluru now 330 / 630) |
| 10 Sep | BLR | Re-optimised | Rs 25,981 | Rs 15,699 | The earlier plan had 4 small trucks above 330 (Mumbai and Bengaluru now 330 / 630) |
| 11 Sep | KLM | Re-optimised | Rs 11,700 | Rs 18,643 | The earlier plan mixed two corridors on one truck (Kalyan + Valsad + Vapi); the new plan is Rs 6,943 cheaper |
| 12 Sep | BLR | Re-optimised | Rs 7,183 | Rs 9,598 | Re-planned on the rate card: Rs 2,415 cheaper than the earlier plan |
| 12 Sep | HYD | Re-optimised | Rs 22,231 | Rs 3,966 | B606 (Visakhapatnam) now planned (the earlier plan could not route it); the earlier plan mixed two corridors on one truck (Kakinada + Rajmundry + Vijayawada) |
| 15 Sep | KLM | Re-optimised | Rs 13,116 | Rs 14,701 | The earlier plan had 2 large trucks above 630 (Mumbai and Bengaluru now 330 / 630) |
| 16 Sep | KLM | Re-optimised | Rs 1,336 | Rs 3,400 | The earlier plan had 2 large trucks above 630 (Mumbai and Bengaluru now 330 / 630) |
| 16 Sep | BLR | Re-optimised | Rs 10,282 | Rs 10,282 | The earlier plan had 2 small trucks above 330 (Mumbai and Bengaluru now 330 / 630) |
| 17 Sep | KLM | Re-optimised | Rs 2,803 | Rs 4,214 | The earlier plan mixed two corridors on one truck (Kalyan + Valsad + Vapi); the new plan is Rs 1,411 cheaper |
| 17 Sep | BLR | Re-optimised | Rs 10,052 | Rs 20,334 | Re-planned on the rate card: Rs 10,282 cheaper than the earlier plan |
| 17 Sep | HYD | Re-optimised | Rs 0 | Rs 10,151 | Re-planned on the rate card: Rs 10,151 cheaper than the earlier plan |
| 17 Sep | AHM | Re-optimised | Rs 10,558 | Rs 7,649 | The earlier plan loaded a 2515 with 677 cases (limit now 638) |
| 18 Sep | KLM | Re-optimised | Rs 294 | Rs -574 | The earlier plan had 3 large trucks above 630 (Mumbai and Bengaluru now 330 / 630) |
| 18 Sep | BLR | Re-optimised | Rs -37,906 | Rs -47,189 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630); the earlier plan mixed two corridors on one truck (Bangalore + Puducherry) |
| 19 Sep | KLM | Re-optimised | Rs 13,280 | Rs 14,350 | Re-planned on the rate card: Rs 1,070 cheaper than the earlier plan |
| 19 Sep | BLR | Re-optimised | Rs 7,128 | Rs 10,282 | Re-planned on the rate card: Rs 3,154 cheaper than the earlier plan |
| 21 Sep | KLM | Re-optimised | Rs 12,982 | Rs 15,468 | Re-planned on the rate card: Rs 2,486 cheaper than the earlier plan |
| 21 Sep | BLR | Re-optimised | Rs -4,309 | Rs -18 | The earlier plan had 1 small truck above 330 (Mumbai and Bengaluru now 330 / 630) |
| 21 Sep | HYD | Re-optimised | Rs 21,594 | Rs 25,254 | Re-planned on the rate card: Rs 3,660 cheaper than the earlier plan |
| 22 Sep | KLM | Re-optimised | Rs 1,794 | Rs 3,251 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 23 Sep | KLM | Re-optimised | Rs -143 | Rs 2,213 | The earlier plan had 1 small truck above 330 and 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 25 Sep | KLM | Re-optimised | Rs -227 | Rs 3,347 | Re-planned on the rate card: Rs 3,574 cheaper than the earlier plan |
| 25 Sep | BLR | Re-optimised | Rs 0 | Rs 5,235 | The earlier plan had 1 small truck above 330 (Mumbai and Bengaluru now 330 / 630) |
| 26 Sep | BLR | Re-optimised | Rs -2,362 | Rs 9,338 | Re-planned on the rate card: Rs 11,700 cheaper than the earlier plan |
| 26 Sep | AHM | Re-optimised | Rs 8,340 | Rs 9,763 | Re-planned on the rate card: Rs 1,423 cheaper than the earlier plan |
| 28 Sep | BLR | Re-optimised | Rs 3,941 | Rs 4,103 | The earlier plan had 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 28 Sep | AHM | Re-optimised | Rs -298 | Rs 853 | Re-planned on the rate card: Rs 1,151 cheaper than the earlier plan |
| 29 Sep | KLM | Re-optimised | Rs 1,878 | Rs 4,166 | Re-planned on the rate card: Rs 2,288 cheaper than the earlier plan |
| 30 Sep | KLM | Re-optimised | Rs 1,117 | Rs 3,412 | Re-planned on the rate card: Rs 2,295 cheaper than the earlier plan |
| 30 Sep | BLR | Re-optimised | Rs 0 | Rs 649 | The earlier plan had 5 small trucks above 330 and 1 large truck above 630 (Mumbai and Bengaluru now 330 / 630) |
| 03 Sep | BLR | HRPL's own routing | Rs -6,902 | Rs 0 | The earlier plan had 1 small truck above 330 (Mumbai and Bengaluru now 330 / 630); the earlier plan mixed two corridors on one truck (Bangalore + Channapatna); no plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |
| 11 Sep | HYD | HRPL's own routing | Rs 4,177 | Rs 0 | B596 (Raipur) now planned (the earlier plan could not route it); no plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |
| 15 Sep | BLR | HRPL's own routing | Rs -2,657 | Rs 0 | The earlier plan had 2 large trucks above 630 (Mumbai and Bengaluru now 330 / 630); no plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |
| 15 Sep | HYD | HRPL's own routing | Rs 4,177 | Rs 0 | B596 (Raipur) now planned (the earlier plan could not route it); no plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |
| 18 Sep | HYD | HRPL's own routing | Rs 7 | Rs 0 | B596 (Raipur) now planned (the earlier plan could not route it); no plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |
| 29 Sep | BLR | HRPL's own routing | Rs -2,435 | Rs 0 | No plan within the rules is cheaper than HRPL's own routing, so HRPL's trips are kept |

The other **43 centre-nights are unchanged**: the same trips as the plan shared earlier, priced on the rate card. (Six of them are nights HRPL asked to keep on its own routing.)

## HRPL's truck class

HRPL's sheets do not say which truck ran a trip, so the class is read from the load. A large truck on a light load used to be read, and priced, as a small truck. A vehicle number that carried more than 405 cases on any September night (more than any small truck holds) is a large truck (2515) on every night, and is now priced so: 74 of HRPL's trips are read again, 27 of them leave the city and are billed per km at the 2515 rate instead of the 1109 rate (HRPL's cost changes by Rs -46,652). City trips bill the same flat fee for either truck. Where the plan is HRPL's own routing, its copy is priced the same way, so those nights still save nothing. Loads on 31 Aug and 1 Sep are not taken as proof (those sheets have no trip totals). Every trip is listed in the workbook's `HRPL truck class` sheet.

## Points for HRPL: assumptions, data doubts and open questions

| # | Area | What was assumed / found | Effect on the figures | What we need from HRPL |
|---|---|---|---|---|
| 1 | Local trip fee | HRPL's mail gives Rs 10,656 for a local trip. Each centre's own city fee is used (Mumbai 10,657, Bengaluru 10,282, Hyderabad 10,151, Ahmedabad 13,834), for HRPL's trips and the plan alike. | At Rs 10,656 everywhere the saving would be Rs 6,49,941 (+Rs 2,921). | Confirm which local fee applies at each centre |
| 2 | Truck limits used | HRPL's table: 1109 max 330, 2515 max 630. Mumbai and Bengaluru: every truck at most 330 / 630, with at most two small and two big trucks per centre in the month above that, never past 345 / 638. Hyderabad and Ahmedabad: 1109 at 330, up to 345 only where it removes a whole trip; 2515 up to 638. | Above 330 / 630 in the plan: Mumbai 2 Sep small 333, 4 Sep small 334, 21 Sep big 632, 29 Sep big 632; Bengaluru 17 Sep big 635, 30 Sep big 638; small trucks Hyderabad 17 Sep 333; big trucks 631-638 Ahmedabad 17 Sep 631, Ahmedabad 19 Sep 633, Ahmedabad 29 Sep 637. | Confirm the 345 / 638 allowance |
| 3 | Ahmedabad: earlier plan kept | On 5 Sep, 11 Sep, 24 Sep Ahmedabad keeps the plan shared earlier (big truck at 647, 653 and 640 cases, within the limit then in force: 682 to 19 Sep, 640 after). A plan within 638 needs an extra truck on a long lane and costs more than HRPL's own dispatch. | Saving on these nights: 5 Sep Rs 2,079; 11 Sep Rs 1,560; 24 Sep Rs 0. HRPL's own truck carried a similar load on each. | Confirm these loads are acceptable |
| 4 | HRPL's truck class | HRPL's sheets do not record which truck ran a trip. A vehicle number that carried more than 405 cases on any September night is a big truck on every night (74 of HRPL's trips read so; 27 of them leave the city and are priced at the 2515 rate). Loads on 31 Aug and 1 Sep are not used as proof. | HRPL's cost changes by -Rs 46,652 (Mumbai and Bengaluru lower, Hyderabad and Ahmedabad higher). | Share the truck class per trip, if recorded |
| 5 | Trips read as big trucks by load | 8 HRPL trips carried 331-405 cases on a vehicle never seen above 405 and are read as big trucks from their load: Mumbai 8 Sep MH46DC7892 354; Mumbai 9 Sep MH46DC7892 368; Mumbai 13 Sep MH46DC7892 361; Mumbai 15 Sep MH46AF3866 345; Mumbai 17 Sep MH46AF3866 341; Bengaluru 22 Sep 4949 352; Ahmedabad 26 Sep GJ27TJ6318 Dry 402; Ahmedabad 29 Sep Dry 382. They may be small trucks loaded over their limit. | If they were small trucks, HRPL's cost would change by Rs 2,576. | Confirm the truck on these trips |
| 6 | Loads beyond the limit | HRPL trucks above 638 cases: Bengaluru 18 Sep 7431 729; Bengaluru 21 Sep 7431 723; Bengaluru 31 Aug 2021 679; Mumbai 26 Sep MH46BF0322 662; Ahmedabad 11 Sep MH46BM4553 653; Mumbai 18 Sep MH46BF8331 648; Ahmedabad 5 Sep MH46BF7743 647; Mumbai 26 Sep MH46BF0775 641; Ahmedabad 24 Sep MH46BM0275 640. 729 and 723 are beyond any truck in the fleet. | The plan cannot copy them, so it may need a truck more than HRPL used on those nights. | Confirm these were single trucks |
| 7 | Nights where the plan costs more | Bengaluru 18 Sep -Rs 47,189; Bengaluru 31 Aug -Rs 29,288; Mumbai 26 Sep -Rs 12,617; Mumbai 18 Sep -Rs 574; Bengaluru 21 Sep -Rs 18. On each, HRPL's own trucks break a rule the plan keeps (a load above the limit or two corridors on one truck). | Counted against the saving in full (-Rs 89,686). | For information |
| 8 | Trips left out | Night not in the comparison: 14 trips, 4,508 cases; Not run (no cases): 1 trip, 0 cases; Not run (postponed): 1 trip, 332 cases; Special delivery: 3 trips, 112 cases; Spot / additional vehicle: 5 trips, 233 cases. Listed trip by trip in the sheet 'Left out'. | Left out of both sides, so they do not affect the saving. | Confirm the list |
| 9 | Trips marked 'Will confirm' | Mumbai 8 Sep 249 cases; Mumbai 30 Sep 219 cases: the sheet names no vehicle. | Kept as regular trips on both sides. | Confirm they ran |
| 10 | 31 Aug Ahmedabad sheet | The sheet lists loads (AH-1, AH-2, BA) under three vehicles; they are read as part of the vehicle above them: 3 trips, not 6. 31 Aug and 1 Sep sheets have no trip-total column, so trips are split where the vehicle changes. | The lower trip count keeps HRPL's cost, and the saving, lower. | Confirm |
| 11 | Nights not compared | Hyderabad 2 Sep, Hyderabad 3 Sep, Hyderabad 4 Sep, Hyderabad 5 Sep are in the dispatch book (14 trips, 4,508 cases) but not in this comparison, as in the plan shared earlier. | Not in the saving either way. | Say if these should be added |
| 12 | Fleet mix | The plan never uses more trucks in total than HRPL ran that night. On Bengaluru 2 Sep (4 big vs 3; 8 trucks vs 10); Bengaluru 8 Sep (4 big vs 3; 9 trucks vs 10) it uses one more big truck than HRPL ran that night (Bengaluru ran up to 6 big trucks on other nights). | Assumes that big truck is free that night. | Confirm availability |
| 13 | Vehicle exceptions | A store the deployment sheet maps to the 1109 takes a 2515 only where HRPL itself ran it on a load only a 2515 can carry. Stores the plan puts on a 2515 this way: Bengaluru 10 (B094, B103, B114, B117, B124, B139, B442, B443, B457, B462); Mumbai 3 (B290, B538, B550). New sites missing from the sheet: B593, B596, B601, B604, B606, B607, B614. | Same exceptions as the plan shared earlier. | Add the new sites to the deployment sheet |
| 14 | Stops per trip | Ceiling: Mumbai 8, Bengaluru 6, Hyderabad 9, Ahmedabad 16. Hyderabad's 9 is its own highest in the data; it was never agreed. | None of HRPL's trips or the plan's exceeds it. | Confirm Hyderabad's ceiling |
| 15 | Kilometres | Road distance from the road network, centre - every stop in order - centre, for HRPL's trips and the plan alike. Not odometer or billed kilometres. | The same basis on both sides. | For information |
| 16 | Day-wise 'Vendor' column | The sheets do not name the transport vendor, so the column shows the distribution centre. | None. | Share vendor per trip if needed |
| 17 | Local / OS split | A city trip bills a flat fee, so kilometres saved inside the city save nothing on the bill: the local saving is trips taken off the road. An outstation trip bills its kilometres, so an outstation trip removed saves its kilometres. A store can move between a local round and an outstation truck, so the halves can go opposite ways (Bengaluru). | The two halves add up to the saving. | For information |

**Kept as planned earlier, above 638:** 05 Sep AHM; 11 Sep AHM; 24 Sep AHM. On these Ahmedabad nights a plan within 638 cases needs an extra truck on a long lane and costs more than HRPL's own dispatch, so the earlier plan stays exactly as planned (to the Ahmedabad limit then in force: 682 cases to 19 Sep, 640 after) and is only re-priced. HRPL's own truck carried a similar load on each of these nights.


## How it is priced

| | Mumbai | Bengaluru | Hyderabad | Ahmedabad |
|---|---|---|---|---|
| City trip, flat (either truck) | Rs 10,657 | Rs 10,282 | Rs 10,151 | Rs 13,834 |
| Leaving the city, 1109, per km | 65.77 | 65.77 | 65.77 | 65.77 |
| Leaving the city, 2515, per km | 62.16 | 62.16 | 69.34 | 69.34 |

A trip with any stop outside the city bills the whole trip per km, never below that centre's city fee. HRPL's trips are priced exactly the same way. Utilisation is read against HRPL's average capacity (300 and 600).

All figures in the workbook and on the dashboards come from the same plan files and agree to the rupee.
