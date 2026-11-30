# Ambulance ramping at Lyell McEwin Hospital: sources and method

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
2. Lyell McEwin months January 2019 to October 2026 (94) became the funnel's table: one row a month with the month,
   its first day, the hours ramped, the year and the days in the month.
3. Yearly totals are sums of the twelve months of each calendar year. The seven hospitals' sums agree with the
   published metropolitan total within rounding (an hour or so a month).
4. The way in: the quickest route by road from SA Ambulance Service's Salisbury station to the Lyell McEwin ambulance
   bay (OpenStreetMap way 1579168043, "Ambulance Bay", reached by the emergency driveway off Oldham Road), routed by
   Plotlay's own router over OpenStreetMap roads: 5.8 km by Cross Keys Road, Commercial Road, John Rice Avenue (A9), Mark
   Road, Park Terrace and Oldham Road. The funnel draws its last kilometre so the approach fills the picture.
5. The funnel: width of each line = the month's hours; colour = the same hours; the band is placed on the approach
   and opens with the busiest months at the edges. It is drawn "straight across bends": over the band the lines
   follow the straight line between where it opens and where it shuts, not every turn of the road.

## Headline numbers

- Lyell McEwin: 1,440 hours in 2019, 8,313 in 2025 (5.8 times); 10,511 in January to October 2026.
- Busiest month since July 2017: August 2026, 1,613 hours (August 2019: 118; August 2025: 1,175).
- 44,045 hours in the 94 months drawn.
- Seven metropolitan hospitals together: 18,072 hours in 2019, 52,426 in 2025.

## What is not here

- Ambulance arrivals, offload times and individual waits are not published by hospital, so none are shown or
  modelled. Each line in the picture is a month of hours.
- Victoria's and New South Wales's comparable data were not used: the Victorian files could not be reached and the
  NSW Bureau of Health Information's terms are non-commercial.
