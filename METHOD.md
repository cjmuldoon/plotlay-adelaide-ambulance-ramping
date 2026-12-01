# Ambulance ramping at Adelaide's hospitals: sources and method

## Dataset

**SA Health, Ambulance waiting times** (the "Delayed transfer of care (ramping)" charts on SA Health's Our performance
pages). The dashboard reads JSON files published with the page, one row a month:

- `ramping_lost_hours_hospital_1.json`: hours a month for each metropolitan hospital (Flinders Medical Centre, Royal
  Adelaide, Lyell McEwin, Modbury, Noarlunga, The Queen Elizabeth, Women's and Children's).
- `ramping_lost_hours_lhn_1.json`: the same by local health network.
- `ramping_lost_hours_ttl_1.json`: all metropolitan sites.

Retrieved 30 November 2026; the dashboard's refresh stamp read 30/11/2026 14:00. Months July 2017 to October 2026.

SA Health's definition, from the page: ramping is the time "that ambulances are at a hospital site for longer than
30 minutes". The figure is a total of hours for the month.

## Licence and credit

SA Health's website copyright page states that the website is licensed under Creative Commons Attribution 4.0
International (CC BY 4.0), which allows use for any purpose, including commercially, with credit. (The page's HTML
also carries a `dcterms.rights` meta tag reading "Copyright (CC) BY-NC-ND unless marked otherwise"; the visible
notice is the one relied on here.) The South Australian Government emblem is not reproduced.

Credit used: "Ramped hours: SA Health, Ambulance waiting times (CC BY 4.0)."

## Processing

1. Each JSON file was turned into tidy rows (level, hospital or network, code, month, hours). Months written
   `Jan-19` became `2019-01`. Nothing was estimated or filled in.
2. Each hospital's months January 2019 to October 2026 (94) became its funnel's table (`data/months/<code>.csv`): one
   row a month with the month, its first day, the hours ramped, the year and the days in the month. Every hospital uses
   the same file, the same months and the same definition.
3. Yearly totals are sums of the twelve months of each calendar year. The seven hospitals' sums agree with the
   published metropolitan total within rounding (an hour or so a month).
4. The way in: the quickest route by road from SA Ambulance Service's Salisbury station to the Lyell McEwin ambulance
   bay (OpenStreetMap way 1579168043, "Ambulance Bay", reached by the emergency driveway off Oldham Road), routed by
   Plotlay's own router over OpenStreetMap roads: 5.8 km by Cross Keys Road, Commercial Road, John Rice Avenue (A9), Mark
   Road, Park Terrace and Oldham Road. The funnel draws its last kilometre so the approach fills the picture.
4a. The other six hospitals' ways in were made the same way (`data/ways-in.geojson`): Plotlay's router over
   OpenStreetMap roads from the nearest SA Ambulance Service station to where the hospital's emergency driveway leaves
   the public road, then the driveway itself, and the last kilometre drawn. OpenStreetMap names an ambulance bay only
   at Lyell McEwin, so each end carries a confidence:
   | Hospital | From | Whole route | Where it ends | Confidence |
   |---|---|---:|---|---|
   | Lyell McEwin Hospital | Salisbury Ambulance Station | 5.8 km | Ambulance bay (OSM way 1579168043) | high |
   | Royal Adelaide Hospital | Ashford Ambulance Station | 3.43 km | Emergency-only elevated road to the emergency department (OSM ways 519614964, 1584294251: emergency=designated, layer 1) | medium |
   | Flinders Medical Centre | Marion Ambulance Station | 0.85 km | Emergency access ramp to the emergency department (OSM way 952896363: service=emergency_access, incline up) | medium |
   | The Queen Elizabeth Hospital | Fulham Ambulance Station | 3.64 km | Private one-way driveway off Woodville Road under a canopy at the building (OSM ways 179895395, 1487098111); no ambulance bay is mapped | low |
   | Modbury Hospital | Redwood Park Ambulance Station | 2.45 km | Emergency access road off Smart Road to the building (OSM way 1300840536: service=emergency_access) | medium |
   | Noarlunga Hospital | Seaford Ambulance Station | 7.35 km | One-way driveway off Alexander Kelly Drive along the hospital's north front (OSM way 550059251); no ambulance bay is mapped | low |
   | Women's and Children's Hospital | Stepney Ambulance Station | 3.45 km | Service way off Sir Edwin Smith Avenue into the one-way loop at the north-east corner of the hospital (OSM ways 198579757, 653367824); no ambulance bay or emergency entrance is mapped | low |

   High: OpenStreetMap names an ambulance bay. Medium: it maps an emergency-only road or ramp to the emergency
   department. Low: no ambulance bay is mapped and the end is a driveway read from OpenStreetMap and the aerial photo.
   Noarlunga's own ambulance station is beside the hospital, so its way in starts at Seaford; Flinders' station at
   Marion is 0.85 km away, so its whole route is drawn. These ends are for the picture, not directions.
5. The funnel: width of each line = the month's hours; colour = the same hours; the band is placed on the approach
   and opens with the busiest months at the edges. It is drawn "straight across bends": over the band the lines
   follow the straight line between where it opens and where it shuts, not every turn of the road.

## Headline numbers

- Lyell McEwin: 1,440 hours in 2019, 8,313 in 2025 (5.8 times); 10,511 in January to October 2026. It rose most of
  the seven; the Royal Adelaide added the most hours (9,172). Every hospital's figures are in `data/hospitals.csv`.
- Busiest month since July 2017: August 2026, 1,613 hours (August 2019: 118; August 2025: 1,175).
- 44,045 hours in the 94 months drawn.
- Seven metropolitan hospitals together: 18,072 hours in 2019, 52,426 in 2025.

## What is not here

- Ambulance arrivals, offload times and individual waits are not published by hospital, so none are shown or
  modelled. Each line in the picture is a month of hours.
- Victoria's and New South Wales's comparable data were not used: the Victorian files could not be reached and the
  NSW Bureau of Health Information's terms are non-commercial.
