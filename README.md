# Ambulance ramping at Adelaide's hospitals, 2019 to 2026

SA Health publishes, for each metropolitan public hospital in Adelaide, the hours a month that ambulances spend at the
hospital beyond 30 minutes: its ramping measure. Every one of the seven ramped more hours in 2025 than in 2019. Lyell
McEwin Hospital in Elizabeth Vale rose most: 1,440 hours in 2019 to 8,313 in 2025 (5.8 times), and 10,511 in January to
October 2026. The Royal Adelaide added the most hours: 9,172 more in 2025 than in 2019.

![The Lyell McEwin funnel: a timeline of monthly bars under the map, each thread dropping into the column for its year in a card over the map, then along the last kilometre of road to the ambulance bay](visuals/hero_16x9.jpg)

Made in [Plotlay](https://www.getplotlay.com)'s Analysis as a funnel chart for each hospital: a bar for each month from
January 2019 to October 2026, as tall as its hours ramped. Each month's thread, coloured by its hours, drops into the
column for its year as a block as tall as its hours, then runs on along the last kilometre of road to the hospital.
In the example the seven funnels are a chart group: a row of tabs switches between them in one tap.

**Each line is a month of published hours, not an ambulance.** No individual ambulance records are used or implied.

Showcase: https://www.getplotlay.com/showcase/adelaide-ambulance-ramping/ (a tab for each hospital)
Open the example: https://app.plotlay.io/?example=adelaide-ambulance-ramping

## Numbers

| | 2019 | 2025 | Times 2019 |
|---|---:|---:|---:|
| Lyell McEwin Hospital | 1,440 | 8,313 | 5.8 |
| Royal Adelaide Hospital | 7,574 | 16,746 | 2.2 |
| Flinders Medical Centre | 5,955 | 13,923 | 2.3 |
| The Queen Elizabeth Hospital | 1,818 | 8,870 | 4.9 |
| Modbury Hospital | 896 | 2,797 | 3.1 |
| Noarlunga Hospital | 290 | 1,492 | 5.1 |
| Women's and Children's Hospital | 99 | 285 | 2.9 |
| Seven hospitals together | 18,072 | 52,426 | 2.9 |

Hours ramped a year, added up from SA Health's monthly figures. Lyell McEwin averaged 3.9 hours a day in 2019 and
22.8 a day in 2025. `data/hospitals.csv` adds each hospital's January to October 2026 hours, its busiest month and the
hours in the 94 months drawn.

## Files

- `data/ramping-hours-monthly.csv`: SA Health's monthly ramped hours, July 2017 to October 2026, for each of the
  seven metropolitan hospitals, each local health network and all metropolitan sites. `Level` (hospital, lhn,
  all_sites), `Hospital or network`, `Code`, `Month` (YYYY-MM), `Hours ramped`.
- `data/months/<code>.csv`: the 94 months each hospital's funnel draws (January 2019 to October 2026): `lmh` Lyell
  McEwin, `rah` Royal Adelaide, `fmc` Flinders Medical Centre, `qeh` The Queen Elizabeth, `mph` Modbury, `nhs`
  Noarlunga, `wch` Women's and Children's. `data/lyell-mcewin-months.csv` is the same as `data/months/lmh.csv`.
- `data/hours-by-year.csv`: yearly hours at Lyell McEwin, the Royal Adelaide and Flinders, 2018 to 2025.
- `data/hospitals.csv`: the seven hospitals with their yearly figures and their places (OpenStreetMap).
- `data/ways-in.geojson`: each hospital's way in by road (lng-lat), routed by Plotlay over OpenStreetMap roads from
  the nearest SA Ambulance Service station: `part` is `whole` (from the station) or `drawn` (the last kilometre the
  funnel draws); `end` says where it ends and `confidence` how sure that end is (see METHOD.md).
- `data/way-in-and-hospitals.geojson`: Lyell McEwin's way in and the hospitals as points (as first published).
- `data/funnel-records.csv`: the records as the funnel drew them, with each line's colour.
- `notebook/ramping.ipynb`: works out the yearly totals above with pandas, and draws any hospital's months and way in
  (set `CODE` at the top).
- `visuals/`: Lyell McEwin's funnel at 16:9 (JPEG and SVG) and 1:1, each hospital's funnel at 16:9
  (`funnel-<code>-16x9.jpg`), and the column chart of the years.
- `METHOD.md`: where the figures come from, how they were reshaped, and the caveats.

## Read it carefully

- The hours are SA Health's ramping measure: the time "that ambulances are at a hospital site for longer than 30
  minutes". They are hours, not ambulances or patients.
- SA Health does not publish how many ambulances arrived at each hospital or how long each handover took, so these
  hours cannot say how much of the rise is more ambulances and how much is longer waits.
- The series is revised after release. These figures were taken on 30 November 2026.
- A bigger hospital ramping more hours is not by itself a worse one: the hours are not divided by arrivals.
- Each way in is one route by road, for the picture. Ambulances arrive from every direction. OpenStreetMap names an
  ambulance bay only at Lyell McEwin; elsewhere the end is an emergency-only road or ramp, or a driveway read from
  the aerial photo (METHOD.md).

## Sources and licences

Ramped hours: SA Health, Ambulance waiting times (delayed transfer of care, ramping), monthly by hospital, retrieved
30 November 2026 from https://www.sahealth.sa.gov.au/ (Our performance, Ambulance waiting times). © SA Health,
licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) as its website copyright notice states. The
monthly figures were reformatted and added up by year.

Road network, the ambulance bay, the ambulance stations and hospital sites: © OpenStreetMap contributors, ODbL 1.0. Base map in the pictures:
© OpenStreetMap contributors (ODbL), Protomaps.

This is independent work using open data, not endorsed by SA Health or SA Ambulance Service.

The files here are offered under CC BY 4.0 (credit Plotlay and the sources above), except where the sources' own
terms apply: the ways in and the hospital places are derived from OpenStreetMap and stay under ODbL 1.0.
