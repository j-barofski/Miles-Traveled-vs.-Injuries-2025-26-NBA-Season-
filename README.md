## Miles-Traveled-vs.-Injuries-2025-26-NBA-Season-
I analyzed the number of injuries for teams who travel more compared to others.
This was done using data from the 2025-2026 NBA season only. Two tables were created,
one that showed traveling details for NBA teams and the other provided injury details. 
For the NBA Injuries data, I used Claude AI to help enter the data. It was able to add all of the necessary detail.
I made sure to check that everything was correct and clean up any errors. Specifically, with the dates columns.
- [NBA Travel](csvs/nbatravel2025.csv)
- [NBA Injuries](csvs/nbainjuries2025.csv)
- Data source for NBA travel information (https://bookies.com/news/nba-schedule-2025-26-teams-to-travel-more-than-1-2-million-miles)
- NBA Vs. Division Standings 2025-26 (https://www.espn.com/nba/standings/_/season/2026/group/division/view/vs-division)
- NBA Team Injured List Tracker (https://www.spotrac.com/nba/injured/_/year/2025/scope/cumulative/reserve-type/all/view/summary)
- NBA Injured List Player Tracker (Timeline) (https://www.spotrac.com/nba/injured/_/year/2025/team/atl/scope/cumulative/view/player)
- NBA Injured List Player Tracker (Table) (https://www.spotrac.com/nba/injured/_/year/2025/team/tor/scope/cumulative/view/player)

## So do NBA teams that travel the most have a higher number of injuries than the rest?
Well, based off the 2025/26 NBA season only, there is little to suggest that the number of miles a team travels equals more injuries.
Unfortunately, it seems that providing sure evidence of this would require more data from other NBA seasons that I do not have. 
If you research, you will find that traveling more wears down the body, making it more susceptible to injuries. 
However, in the NBA there are so many other factors that can cause injuries. This makes it difficult to find a relationship between the two. 
By using the Pearson Correlation Coefficient, we get r = -0.07. This is a weak relationship as strong relationships require r to be close
to -1 or 1, the range of the PCC. Here the relationship is actually negative which means that if one variable increases then the other decreases.
![Miles Traveled](tableau-sheets/milestraveled.png)
![PCC](sql-query/totalmilecorr_sql.png)

## What about time zone changes and the number of road trips?
Both of these did not provide enough evidence either. 
![Time Zones](tableau-sheets/timezones.png)
![Road Trips](tableau-sheets/roadtrips.png)
