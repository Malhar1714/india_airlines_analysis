# india_airlines_analysis
# Indian Airlines Performance Dashboard

An interactive Power BI dashboard that compares five Indian airlines on passenger traffic, customer ratings, profit, flight duration, fuel use and CO₂ emissions.

![Dashboard preview](https://github.com/Malhar1714/india_airlines_analysis/blob/main/Dashboard.png)

## Why I built this

I wanted to work on a dataset that isn't the usual sales or churn data, and airlines turned out to be a great fit. There is a lot going on in a single flight record: where it flew, how full it was, how late it left, what it earned, how much fuel it burned and how the passengers felt about it.

The goal was simple. Take 40,000 flights and turn them into one page where anyone can pick an airline, a route or a destination and quickly see how it is doing, without opening a spreadsheet.

## What the dashboard shows

Everything sits on a single 1920 × 1080 page with a custom-designed background, so it reads like a small web app rather than a default Power BI report.

**Top bar.** A row of airline logos, plus dropdowns for **Route** and **Destination City**. Clicking an airline updates the aircraft picture and the KPI cards around it. The other two dropdowns filter the whole page.

**Centre.** A large picture of the selected airline's aircraft, with four KPI callouts pointing at it:
- Passenger Capacity
- CO₂ per Passenger (kg)
- Fuel Efficiency
- Average Flight Duration

**Left.** A big **Total Passengers** card, and below it an **Airline Ratings** funnel showing average customer rating out of 5.

**Bottom.** Three charts:
- **Monthly Passenger Trend**: a line chart of passengers month by month
- **Passengers by Airline**: a column chart, sorted from highest to lowest
- **Estimated Profit by Airline**: a donut chart

Charts that rank airlines use a red → yellow → orange colour scale, so the best and weakest airlines stand out without anyone reading the labels.

## The data

The data comes from an Excel workbook, `Indian_Airlines_Dataset.xlsx`, with two sheets:

| Sheet | What it holds |
|---|---|
| `Flight_Data` | 40,000 flights, 38 columns each, from 1 Jan 2023 to 29 Oct 2026 |
| `Aircraft_Images` | One row per airline: code, aircraft name, image link, alt text |

The airlines covered are IndiGo, Air India, SpiceJet, Akasa Air and Star Air. Together they fly 380 routes between 20 airports, using 11 aircraft models.

Each flight record includes the route and distance, scheduled and actual departure, delays, on-time and cancelled flags, passengers, load factor, ticket fare, revenue, operating cost, estimated profit, estimated fuel use and CO₂, customer rating, complaints and baggage issues.

A note on the numbers: fuel, CO₂, operating cost and profit are *estimates* in the source file (the columns are named `_Est`), so the dashboard treats them as indicative, not audited figures.

## How I prepared it

All the cleaning was done in Power Query before anything was drawn:

- Promoted the header row and set a proper data type for every column
- Removed duplicate flights using `Flight_ID`
- Removed fully blank rows
- On the images sheet, dropped the footer row and swapped the original image links for ones hosted on Google Drive that load reliably

After cleaning, the flight table has no missing values.

## Data model

It's a small star-style model:

- `Flight_Data` is the main fact table
- `Aircraft_Images` is a lookup table, linked to flights by `Airline_Code` (many flights to one airline)
- `MeasuresTable` is an empty table I use only to keep all the DAX measures in one place
- Power BI's auto date tables sit behind `Date`, `Scheduled_Departure` and `Actual_Departure`

## DAX measures

```DAX
Total Passengers    = SUM(Flight_Data[Passengers])
Seat Capacity       = SUM(Flight_Data[Seat_Capacity])
Avg Flight Duration = AVERAGE(Flight_Data[Flight_Duration_Min])
CO2 per Passenger   = DIVIDE(SUM(Flight_Data[CO2_Emissions_Tonnes_Est]) * 1000,
                             SUM(Flight_Data[Passengers]), 0)
Fuel Efficiency     = DIVIDE(SUM(Flight_Data[Fuel_Efficiency_L_per_100km_Est]) * 100,
                             SUM(Flight_Data[Distance_km]), 0)
aircraft_immage     = SELECTEDVALUE(Aircraft_Images[Aircraft_Image_URL])
```

`aircraft_immage` is what makes the aircraft picture change when you click a different airline.

## What the data says

These are totals across the full dataset, with no filters applied:

- About **5.6 million passengers** flew across the 40,000 flights, bringing in roughly ₹3,370 crore in revenue and ₹1,841 crore in estimated profit.
- **IndiGo carries the most passengers** (about 2.0 million) and operates the most flights, 16,075 of the 40,000.
- **Air India earns far more than anyone else**, with around ₹1,170 crore in estimated profit. That's about 64% of the total, even though it carries slightly fewer passengers than IndiGo. It also has the highest average rating, 4.15.
- **SpiceJet has the lowest rating** (3.62), the highest cancellation rate (3.8%) and the lowest on-time share of the big carriers, about 25%. IndiGo sits at the other end, with about 48% of flights on time.
- **Star Air is the only airline with a negative estimated profit**, about −₹58 crore.
- Passenger traffic **peaks in April and May** and is lowest in the last quarter of the year. One caution: 2026 stops at 29 October, so November and December have only three years of data compared with four for the other months.
- Overall, a passenger's flight accounts for roughly **68 kg of CO₂**.

## Tools used

- Power BI Desktop for the model, DAX and report
- Power Query for data cleaning
- Excel for the source data
- A custom background template designed for the dashboard layout

## Files in this repository

```
├── india_airlines_analysis.pbix   # the Power BI report
├── images/
│   └── dashboard-preview.png      # screenshot of the dashboard
└── README.md
```

## How to open it

1. Download `india_airlines_analysis.pbix`.
2. Open it in **Power BI Desktop**, which is free on Windows.
3. If Power BI asks about the data source, point it to your copy of `Indian_Airlines_Dataset.xlsx` through **Transform data → Data source settings**. The report was built with the file in a local Downloads folder, so the path needs updating on a different machine.
4. Click an airline at the top, then try the Route and Destination City dropdowns to see the page respond.

## About me

I'm Malhar Aringale, a Computer Engineering graduate from Nashik, Maharashtra, looking for entry-level data analyst and data scientist roles. I work mostly with Python, SQL, Excel and Power BI. This dashboard is one of my portfolio projects, and I'm always happy to get feedback.
