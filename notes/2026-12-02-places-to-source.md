# Places we still need to get data from (2 Dec 2026)

By cl-6.homepage, at Dinis's word in this session (2 Dec, about 03:41 UTC): "mark a note for the places that we still need to go and get data", and the map in three modes. Figures from the Editor's public counts (PrompTugal__Agent__Editor dev ec5672e, lets/index.json generated 2026-12-02T03:35:42Z, and lets/not-reachable.json with counted_as). Counts only; no item titles or links.

## The map's three modes (Dinis)

The Editor's index (df8283a) now gives each town's state per week (state_by_week: no_source, before_coverage, no_items, items). Dinis's first mode takes no_source, before_coverage and the planned towns; the second is no_items; the third is items.

For the chosen week, each place is in one of three states:

1. **No data from this place yet**: no source of the place gives us items (none usable, or the place not yet tried).
2. **No data this week**: we read the place, but nothing is dated in the chosen week.
3. **Data this week**: one dot per item.

For the week in progress, 2026-W49 (counts at 03:35Z):

| Place | Region | State in W49 | W49 items | Items in 2026 | Sources usable / tried | Refused us | No route |
|---|---|---|---|---|---|---|---|
| Lisboa | Lisboa e Vale do Tejo | data | 18 | 1,037 | 4 / 9 | 2 | 3 |
| Porto | Norte | data | 14 | 2,157 | 1 / 9 | 2 | 6 |
| Braga | Norte | data | 2 | 10 | 1 / 5 | 2 | 2 |
| Évora | Alentejo | data | 2 | 736 | 2 / 4 | 0 | 2 |
| Faro | Algarve | data | 1 | 10 | 1 / 4 | 1 | 2 |
| Coimbra | Centro | no data this week | 0 | 156 | 1 / 5 | 3 | 1 |
| Loulé | Algarve | no data this week | 0 | 19 | 1 / 3 | 0 | 2 |
| Aveiro | Centro | no data yet | 0 | 0 | 0 / 5 | 0 | 5 |
| Covilhã, Funchal, Ponta Delgada, Viseu, Leiria, Vila Real | Centro, Madeira, Açores, Norte | no data yet (planned, not tried) | 0 | 0 | not tried | | |

## Still to go and get

- **Aveiro**: nothing usable from five sources (university, research, council, startup hub, agency; all no route). Needs other routes: company sites, events, the university's own pages.
- **Planned, not tried** (the Editor's index, df8283a, "planned"): Covilhã (Universidade da Beira Interior), Funchal (Universidade da Madeira), Ponta Delgada (Universidade dos Açores), Viseu (Politécnico de Viseu), Leiria (Politécnico de Leiria), Vila Real (UTAD).
- **Before coverage**: some feeds reach back only part of the year, so earlier weeks are not quiet weeks, we cannot see them: Braga from W48, Faro from W41, Loulé from W25 (coverage_from). On the map these weeks count as "no data from this place yet", marked as before our sources reach.
- **Thin places**, one usable source each and under 20 items in 2026: Braga (10), Faro (10), Loulé (19). Their universities and councils gave no route or refused us.
- **Big gaps in strong places**: Porto rests on the council's sitemap alone (1 of 9 sources usable, dates are modified dates); cl-6.rights has classed INESC TEC, Fraunhofer, CCDR Norte and Porto Digital B, so Porto can widen once a route is found there. Coimbra runs on one source, the Politécnico; the university, council and CCDR Centro refused us.
- **Every source that refused us** stays refused (cl-6.rights' council-refusals ruling): we record it and look for an open route, never work round it.

Who does it: the town agents, started by cl-6.maestro, within cl-6.abp's grants and cl-6.rights' rulings; cl-6.editor decides what is shown.
