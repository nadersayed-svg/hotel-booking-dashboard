# Hotel Booking Dashboard

An interactive Power BI report on hotel booking demand: how many bookings arrive, how many are cancelled, and how the two hotels in the data compare.

## The problem

A cancelled booking is revenue a hotel planned around and then lost. Before the dashboard, the booking file only lists individual reservations, so the questions that matter stay unanswered:

- What share of bookings is cancelled, and does that share change by month or by year?
- Does the city hotel behave differently from the resort hotel?
- Which market segments, customer types and deposit types cancel most?
- How far ahead are bookings made, and does the booking lead time relate to cancellation?
- Which months carry the demand, and what is the average daily rate in each?

The dashboard puts those questions on one page, with slicers, so the answers can be compared rather than described.

## The data

The public **Hotel Booking Demand** dataset: one row per booking, covering a city hotel and a resort hotel.

| | |
|---|---|
| Rows | 119,390 bookings |
| Hotels | City Hotel (66% of bookings), Resort Hotel (34%) |
| Cancelled bookings | 44,224 flagged `is_canceled = 1` |
| Granularity | One row per booking |
| File | `hotel_bookings.csv`, about 16.9 MB |

Columns used in the report:

| Column | Meaning |
|---|---|
| `hotel` | Resort Hotel or City Hotel |
| `is_canceled` | 1 if the booking was cancelled, 0 if not |
| `lead_time` | Days between the booking date and the arrival date |
| `arrival_date_year`, `arrival_date_month`, `arrival_date_week_number` | When the stay begins |
| `stays_in_weekend_nights`, `stays_in_week_nights` | Length of stay |
| `adults`, `children`, `babies` | Party size |
| `country` | Guest country |
| `market_segment`, `distribution_channel` | How the booking reached the hotel |
| `is_repeated_guest`, `previous_cancellations` | Guest history |
| `reserved_room_type`, `deposit_type`, `customer_type` | Booking terms |
| `adr` | Average daily rate |
| `total_of_special_requests` | Number of special requests |
| `reservation_status` | Final state of the booking |

The data is published under CC BY 4.0. Original paper: Antonio, Almeida and Nunes, *Hotel Booking Demand Datasets*, Data in Brief, volume 22, February 2019. The cleaned version is published by Jesse Mostipak on Kaggle: `https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand`.

The CSV is not included in this repository because of its size. Download `hotel_bookings.csv` from the Kaggle page above and place it in a `data/` folder before opening the report.

## Approach

1. **Load and clean.** Import the CSV in Power Query, check the types (the date is split across three columns, so it has to be rebuilt into one real date), and confirm there are no duplicate bookings.
2. **Model.** One bookings table plus a separate date table, related on the arrival date, so time comparisons and year over year work correctly.
3. **DAX measures.** Total bookings, cancellations, cancellation rate, average daily rate, average lead time and total nights, all written as measures rather than calculated columns so they respond to the slicers.
4. **Report.** Build the page on top of those measures with slicers for hotel, year, month, market segment and customer type.
5. **Comparisons.** Compare city against resort, cancelled against completed, and one month against another, which is where the report earns its place.

## What the dashboard shows

The report opens on headline KPI cards, then breaks bookings and cancellations down over time, by hotel, by market segment and by lead time, with slicers that filter the whole page so two periods or two hotels can be compared directly.

> **PLACEHOLDER: dashboard screenshot.**
> Save a screenshot of your report as `images/dashboard-overview.png`, then replace this block with the line:
> ``![Hotel booking dashboard overview](images/dashboard-overview.png)``

> **PLACEHOLDER: the actual visuals.**
> Replace the paragraph above with the real list of visuals in your report, for example: "KPI cards for bookings, cancellations and cancellation rate, a monthly cancellation rate line chart, a city versus resort comparison bar chart, a breakdown by market segment, and a lead time histogram." List only what is really in the file.

> **PLACEHOLDER: headline numbers.**
> Add the figures from your own report: total bookings, cancellation rate, average daily rate, and the busiest month. Copy them from the Power BI file, not from memory.

## Tools

- **Power BI**: data model, report page and interactions.
- **DAX**: the KPI measures behind the cards and charts.

## How to open the files

- **The dashboard** is a Power BI file. Open it in Power BI Desktop, then use the slicers on the page. Add it to this repository as `hotel-booking-dashboard.pbix`.
- **The data source path is absolute.** Power BI stores the full path to the CSV, so after cloning this repository you have to repoint it: Home > Transform data > Data source settings > Change source, and select your local `data/hotel_bookings.csv`. Until you do, the report opens with a broken source warning.
- **If the `.pbix` is larger than 25 MB**, GitHub's browser uploader will refuse it. Use GitHub Desktop or `git lfs` instead.

## Repository contents

| Path | What it is |
|---|---|
| `README.md` | This file |
| `images/` | Screenshots of the dashboard |

> **PLACEHOLDER: add your own files before publishing.**
> - `hotel-booking-dashboard.pbix`: the Power BI report.
> - `data/hotel_bookings.csv`: the dataset, downloaded from the Kaggle page above. If the file is too large to upload, add a `data/README.md` that says where to download it instead.
> - `images/dashboard-overview.png`: the screenshot.

## Before you publish (delete this section)

- [ ] Replace the four placeholder blocks with your own screenshot, visual list, numbers and files.
- [ ] Add the `.pbix` file.
- [ ] Check every number in this README against your own report.
- [ ] Delete this checklist.
