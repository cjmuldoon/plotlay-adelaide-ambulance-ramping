# Ambulance ramping at Lyell McEwin Hospital, 2019 to 2026

SA Health publishes, for each metropolitan public hospital in Adelaide, the hours a month that ambulances spend at the
hospital beyond 30 minutes: its ramping measure. At Lyell McEwin Hospital in Elizabeth Vale those hours went from
1,440 in 2019 to 8,313 in 2025 (5.8 times), and 10,511 in January to October 2026. August 2026 had 1,613 hours, the
most in any month since the series began in July 2017.

![The funnel: a timeline of monthly bars under the map, each thread dropping into a histogram of months by hours, then along the last kilometre of road into a glass at the ambulance bay whose level is the 12-month average](visuals/hero_16x9.jpg)

Made in [Plotlay](https://www.getplotlay.com)'s Analysis as a funnel chart: a bar for each month from January 2019 to
October 2026, as tall as its hours ramped. Each month's thread, coloured by its hours, drops into a histogram of
months by hours ramped, then runs along the last kilometre of road and pours into a glass at the hospital's ambulance
bay. Each month stays in the glass for 12 months, so the glass holds the last 12 months and its level is their
average: 974 hours a month in the year to October 2026, against 120 in 2019 (the dashed mark). A line across the
glass traces the average over the years. Each thread is a month of hours, not an ambulance. The roads are to scale;
the histogram and the glass are schematic.

**Each line is a month of published hours, not an ambulance.** No individual ambulance records are used or implied.

Showcase: https://www.getplotlay.com/showcase/adelaide-ambulance-ramping/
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
22.8 a day in 2025.

## Files

- `data/ramping-hours-monthly.csv`: SA Health's monthly ramped hours, July 2017 to October 2026, for each of the
  seven metropolitan hospitals, each local health network and all metropolitan sites. `Level` (hospital, lhn,
  all_sites), `Hospital or network`, `Code`, `Month` (YYYY-MM), `Hours ramped`.
- `data/lyell-mcewin-months.csv`: the 94 Lyell McEwin months the funnel draws (January 2019 to October 2026).
- `data/hours-by-year.csv`: yearly hours at Lyell McEwin, the Royal Adelaide and Flinders, 2018 to 2025.
- `data/hospitals.csv`: the seven hospitals with their 2019 and 2025 hours and their places (OpenStreetMap).
- `data/way-in-and-hospitals.geojson`: the way in by road (5.8 km, lng-lat) from SA Ambulance Service's Salisbury
  station to the Lyell McEwin ambulance bay, routed by Plotlay over OpenStreetMap roads, and the hospitals as points.
  The picture uses its last kilometre, from Mark Road.
- `data/funnel-records.csv`: the records as the funnel drew them, with each line's colour.
- `notebook/ramping.ipynb`: reads the monthly CSV and works out the yearly totals above with pandas.
- `visuals/`: the funnel at 16:9 (JPEG and SVG) and 1:1, and the column chart of the years.
- `METHOD.md`: where the figures come from, how they were reshaped, and the caveats.

## Read it carefully

- The hours are SA Health's ramping measure: the time "that ambulances are at a hospital site for longer than 30
  minutes". They are hours, not ambulances or patients.
- SA Health does not publish how many ambulances arrived at each hospital or how long each handover took, so these
  hours cannot say how much of the rise is more ambulances and how much is longer waits.
- The series is revised after release. These figures were taken on 30 November 2026.
- The way in is one route by road, for the picture. Ambulances arrive from every direction.

## Sources and licences

Ramped hours: SA Health, Ambulance waiting times (delayed transfer of care, ramping), monthly by hospital, retrieved
30 November 2026 from https://www.sahealth.sa.gov.au/ (Our performance, Ambulance waiting times). © SA Health,
licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) as its website copyright notice states. The
monthly figures were reformatted and added up by year.

Road network, the ambulance bay and hospital sites: © OpenStreetMap contributors, ODbL 1.0. Base map in the pictures:
© OpenStreetMap contributors (ODbL), Protomaps.

This is independent work using open data, not endorsed by SA Health or SA Ambulance Service.

The files here are offered under CC BY 4.0 (credit Plotlay and the sources above), except where the sources' own
terms apply: the way in and the hospital places are derived from OpenStreetMap and stay under ODbL 1.0.
