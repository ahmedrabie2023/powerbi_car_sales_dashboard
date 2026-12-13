# Car sales dashboard (Power BI)

![Dashboard preview](preview.png)

A two-page Power BI report for a used car dealer, plus a hidden tooltip page. It tracks year-to-date sales, average selling price and units sold, then lets the reader drill from the company level down to individual cars.

**File:** `car_sales.pbix`

## What the project does

The report answers:

- How much have we sold year to date, at what average price, and how many cars?
- How does that compare with the same period last year?
- Which body styles, colours and companies make up the sales?
- Which dealer regions are moving stock?
- Which cars sit behind a company's numbers?

The first page is the executive view. The second page is a detail table with the same KPI header, so a reader can move from a total to the rows behind it and back.

## Data model

| Table | Role | Fields |
| --- | --- | --- |
| `car_data` | Fact table | Car_id, Company, Model, Color, Body Style, Engine, Transmission, Dealer_Name, Dealer_Region, Customer Name, Price ($) |
| `Date` | Date dimension | Full date hierarchy plus a week number column |
| `All measures` | Measure table | All DAX measures kept in one place, not attached to the fact table |

## Measures

| Measure | What it does |
| --- | --- |
| `YTD Total Sales` | Cumulative sales for the year to date |
| `YTD Avg Price` | Year-to-date average selling price |
| `YTD Cars sold` | Year-to-date unit count |
| `YOYG Total Sales`, `YOYG Avg Price`, `YoYG car sold` | Year-over-year growth rates |
| `Diff Total Sales`, `Diff Avg Price`, `Diff car sold` | Absolute change against the previous year |
| `concate1`, `concate2`, `concate3` | Text measures that join the growth rate and the difference into one card line |

The year-to-date logic is the reason the report reacts to the date context: the cards answer "so far this year", not "all time".

## Pages

**Dashboard Car**

- Three KPI groups across the top: YTD Total Sales, YTD Avg Price and YTD Cars Sold, each with a growth card, a difference card and a combined text card beside it
- Area chart of sales by week number, so the shape of the year is visible
- Two donut charts: sales by Body Style and sales by Color
- Map of cars sold by Dealer_Region
- Table by Company with YTD average price, YTD cars sold and each company's share of the total
- Slicers for Engine, Dealer_Name and Transmission
- Page navigation and a back button for moving between pages

**Details**

- The same KPI header, so the reader keeps their bearings
- A table at car level: year, month, Car_id, Color, Company, Model, Customer Name, Dealer_Name, price
- The same three slicers, so a filtered view carries across pages

**Tooltips**

- A hidden page used as a report-page tooltip: a bar chart of sales by company plus a cars-sold card, shown when the reader hovers a company on the main page

## Design

A dark theme with gold accents, a fixed header band across both pages, and navigation buttons rather than the default page tabs. Slicers are grouped on the left so the reading order stays the same on both pages.

## What the report surfaces

- The company table ranks companies by year-to-date average price next to volume, so a high-price low-volume brand sits beside a volume brand instead of being buried in a single total.
- The body style and colour donuts show how narrow the product mix is once the reader picks an engine or transmission type with the slicers.
- The dealer region map shows where sales are concentrated, and the details page lets the reader check whether a region is genuinely quiet or just dominated by one large dealer.
- Every card is date-driven, so changing the slicers re-bases the year-to-date window rather than filtering an all-time total.

## How to open it

1. Install Power BI Desktop (free) on Windows.
2. Open `car_sales.pbix`. The data is stored inside the file, so no connection or refresh is needed.
3. Use the slicers on the left of the first page, then the page buttons at the top to move to `Details`.

## Files

| File | Contents |
| --- | --- |
| `car_sales.pbix` | The report: data model, measures, two pages and a tooltip page |
| `car seles.mp4` | Recorded walkthrough of the report, in the shared Drive folder |

---

Part of the [Ahmed Rabie data analysis portfolio](https://github.com/ahmedrabie2023/ahmed-portfolio).
