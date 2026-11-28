# Capital Bikeshare & Weather Analysis(Done By Jenish Patel) 

I live in Fairfax, VA, and I wanted to work with data from my own area. Capital Bikeshare publishes every trip taken in DC and Northern Virginia, so I used that to answer a simple question:

**Does the weather change how many people ride bikeshare in DC?**

I looked at 3 months of trips (April to June 2026), about 1.85 million rides, and matched each day with that day's weather.

Tools I used: Python (pandas), Jupyter Notebook, and Power BI.

## What I found

**Heavy rain makes a big difference.** On days with more than 10 mm of rain, there were about 12,600 rides on average. On dry days it was about 21,200. That's around 41% fewer rides.
**Light rain doesn't matter as much.** Days with 1 to 10 mm of rain had about 18,800 rides, only 11% fewer than dry days.
**Warmer days have more riders.** Temperature and ridership go up together (correlation of 0.41), but it's not a perfect match, so other things matter too.
**Members use bikes to commute.** Member rides peak at 8 am and 5 pm. At 8 am there are about 4.5 member rides for every casual ride.
**Casual riders ride later in the day.** Their share of rides goes from 18% at 8 am to 34% at noon.
**Union Station is the busiest station** with 17,295 trips starting there. 4 of the top 10 stations are along 14th and 15th St NW.

If I were working at Capital Bikeshare, I'd suggest sending out fewer rebalancing trucks on heavy-rain days, since demand drops by almost half, and focusing morning rebalancing on the stations members use to commute.

## Dashboard

I built a 3-page dashboard in Power BI.

**Overview:** total rides, daily average, and rides vs. temperature over time
![Overview](dashboard/1_overview.png)

**Weather Impact:** average rides by rain level, and temperature vs. rides
![Weather Impact](dashboard/2_weather_impact.png)

**Riders & Stations:** when members and casual riders ride, and the top 10 stations
![Riders & Stations](dashboard/3_riders_stations.png)

## Data

- Trip data: [Capital Bikeshare System Data](https://capitalbikeshare.com/system-data). They post a file for every month.
- Weather data: [Open-Meteo](https://open-meteo.com/), a free weather API that doesn't need a key. I pulled the daily average temperature and total rainfall for DC.

## Cleaning the data

Before doing any analysis I looked through the April file (604,565 rides) to see what problems it had. Here's what I found:

| Problem | Rows | What I did |
|---|---|---|
| Rides shorter than 1 minute | 16,885 (2.8%) | Removed. These are people taking a bike out and putting it right back. |
| Rides longer than 24 hours | 400 | Removed. These are most likely lost or unreturned bikes. |
| No end location | 398 | Removed. I checked, and 390 of them were also the 24+ hour rides. |
| No start station | 88,788 (14.7%) | Kept. I checked, and every one of them was an electric bike. E-bikes can be parked anywhere, not just at a station, so these are real rides. |
| No end station | 93,890 (15.5%) | Kept, same reason as above. |
| Duplicate rides | 0 | Nothing to fix. |

I didn't delete the rides without a station because that would have thrown away 15% of real trips. I only left them out when counting the top stations.

After applying the same rules to all 3 months, I went from 1,852,864 rides to 1,801,633. That's 51,231 rows removed (2.76%).

One thing I had to be careful about: when comparing rain levels, I used the **average** rides per day, not the total. There were 56 dry days but only 7 heavy-rain days, so totals would make dry days look bigger just because there were more of them.

## How I did it

1. Loaded one month in pandas and explored it: column names, missing values, how long rides were.
2. Wrote down every data problem and decided how to handle each one.
3. Combined all 3 months and cleaned them.
4. Counted rides per day, per hour (members vs. casual), and per station.
5. Pulled the weather for the same dates and joined it to the daily ride counts.
6. Compared rainy vs. dry days and checked the temperature relationship.
7. Saved the results as CSV files and built the dashboard in Power BI.

## Files

- `analysis.ipynb`: all my Python code, step by step
- `bikeshare_dashboard.pbix`: the Power BI file
- `daily_rides_weather.csv`, `rides_by_hour.csv`, `top_stations.csv`: the summary tables the dashboard uses
- `dashboard/`: screenshots of each page

I didn't upload the raw trip files because they're too big for GitHub. You can download them from the Capital Bikeshare link above.

## Running it yourself

1. Download the April, May, and June 2026 trip files and unzip them into a folder called `trips`.
2. Install the libraries: `pip install pandas requests matplotlib`
3. Open `analysis.ipynb` and run all cells. This creates the 3 CSV files.
4. Open the `.pbix` file in Power BI Desktop.

## Limitations

- It's only 3 months, so I don't know how winter compares.
- There were only 7 heavy-rain days, so the 41% number is a rough estimate.
- The weather comes from one point in central DC. It could be different in Arlington or Fairfax.
- I didn't separate weekdays and weekends. If more rainy days happened to fall on weekdays, that could affect the results.

## What I'd do next

- Compare weekdays and weekends separately to get a cleaner weather effect.
- Use hourly weather instead of daily, so a ride at 9 am isn't counted as "rainy" because it rained at 10 pm.
- Look more closely at Northern Virginia stations (Arlington, Alexandria, Fairfax).
- Move the data into a database and automate the monthly updates.
