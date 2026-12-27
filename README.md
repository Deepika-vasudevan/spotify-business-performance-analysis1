# STREAMSCOPE 360 -- Spotify Global Music Intelligence

> An interactive Power BI analytics project combining Spotify global
> music chart data with financial, subscriber, and market intelligence.

## Project Overview

**STREAMSCOPE 360 -- Spotify Global Music Intelligence** is a data
analytics project developed using SQL, Microsoft Power BI, Power Query
Editor, and DAX. The project brings together weekly Spotify Top Songs
chart data from six markets and Spotify financial and business datasets
to create an interactive, four-page dashboard.

The dashboard is designed to explore financial performance, subscriber
and market indicators, and music chart and streaming trends across the
selected reporting period.

## Author & Training Details

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  **Project Name**                    STREAMSCOPE 360 - Spotify Global
                                      Music Intelligence

  **Student Name**                    Deepika v

  **Student Code**                    AF05361670

  **Training Organization**           Anudip foundation

  **Course**                          data business analysis with AI
  -----------------------------------------------------------------------

## Objectives

-   Combine Spotify weekly chart data across multiple markets into a
    consolidated analytical view.
-   Clean and transform financial, subscriber, and chart datasets using
    Power Query.
-   Organize reporting periods and applicable source tables through a
    Power BI data model.
-   Create DAX measures for financial performance, streaming activity,
    and chart movement.
-   Present the results through an interactive dashboard with clear page
    navigation.

## Tools & Technologies

  -----------------------------------------------------------------------
  Tool / Technology                   Purpose
  ----------------------------------- -----------------------------------
  **Spotify Charts**                  Source of weekly Top Songs chart
                                      data.

  **SQL**                             Database setup and source-table
                                      inspection.

  **Microsoft Power BI**              Data modeling, DAX calculations,
                                      visuals, and dashboard development.

  **Power Query Editor**              Data cleaning, transformation,
                                      unpivoting, and query appending.

  **DAX**                             Financial, streaming, and
                                      chart-performance calculations.
  -----------------------------------------------------------------------

## Data Sources & Scope

### 1. Weekly Spotify Charts

Weekly Top Songs chart files were downloaded for the following markets:

-   Global
-   India
-   South Korea
-   United States
-   France
-   Canada

The chart files cover **September, October, and November**, organized as
**Week 1 through Week 12** for each market and the Global chart.

For each market's chart query, the following metadata columns were
added:

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  `Market`                            Identifies the chart market:
                                      Global, India, US, Korea, France,
                                      or Canada.

  `Week`                              Identifies the weekly chart period,
                                      from Week 1 to Week 12.

  `Month`                             Identifies September, October, or
                                      November.
  -----------------------------------------------------------------------

### 2. Spotify Financial & Business Datasets

The project uses downloaded Spotify financial and business datasets,
including:

-   Ad Revenue
-   Balance Sheet
-   Cash Flow
-   Country Revenue
-   Expenses
-   Income Statement
-   Premium Revenue
-   Profit and Loss
-   Spotify Charts & Subscribers
-   MAUs (Monthly Active Users)

## Data Preparation Workflow

The project workflow was carried out in the following sequence:

1.  **Raw data collection:** Downloaded weekly Spotify Top Songs chart
    files for the six selected markets and the Spotify
    financial/business datasets.
2.  **SQL setup:** Created and used the SQL database file as the
    database setup and table-inspection starting point.
3.  **Data loading:** Used the SQL data in Power BI and loaded the
    required tables.
4.  **Data cleaning:** Opened the loaded datasets in Power Query Editor
    and performed the required cleaning and transformations.
5.  **Unpivoting:** Applied unpivot transformations to the applicable
    financial and business datasets. The Spotify chart data was handled
    separately and was not included in the unpivot operation.
6.  **Chart metadata:** Added `Market`, `Week`, and `Month` columns to
    each market's chart query.
7.  **Appending queries:** Appended the prepared chart queries to create
    the consolidated Spotify chart dataset. This was the final
    chart-preparation step in Power Query.
8.  **Measure tables:** Created dedicated `All Measures` and
    `Music Measures` tables to organize the DAX measures.
9.  **Data modeling:** Created the `Dim Period` table and connected the
    applicable source tables to it in Model view.
10. **Dashboard development:** Built the four report pages using charts,
    cards, insights, and navigation controls.

## Data Model

The model includes the `Dim Period` table, prepared source tables, a
consolidated `spotify_chart` table, and two dedicated measure tables.

### Main model tables

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `Dim Period`                        Period dimension connected to
                                      applicable source tables.

  `All Measures`                      Dedicated container for financial
                                      DAX measures.

  `Music Measures`                    Dedicated container for music and
                                      chart DAX measures.

  `spotify_chart`                     Consolidated weekly chart dataset,
                                      including the added market and
                                      period attributes.
  -----------------------------------------------------------------------

**Relationship note:** As configured in the project, the applicable
source tables are connected to `Dim Period`. The `spotify_chart`,
`All Measures`, and `Music Measures` tables are exceptions and are not
connected to `Dim Period`. The measure tables are used to organize
calculations.

## DAX Measures

The project contains **20 DAX measures**: 15 financial measures and 5
music/chart measures.

### Financial Measures -- `All Measures`

  -------------------------------------------------------------------------------
                            \# Measure                      Purpose
  ---------------------------- ---------------------------- ---------------------
                             1 `Advertising Revenue 2026`   Calculates
                                                            advertising revenue
                                                            for the 2026
                                                            attribute.

                             2 `Country Revenue 2026`       Sums 2026 country
                                                            revenue, excluding
                                                            the `Total Revenue`
                                                            row.

                             3 `Country Revenue Check`      Sums the `Value`
                                                            column in
                                                            `Country_Revenue` for
                                                            checking.

                             4 `Free Cash Flow 2026`        Returns the 2026 Free
                                                            Cash Flow value.

                             5 `Gross Profit 2026`          Returns 2026 Gross
                                                            Profit from the
                                                            income statement.

                             6 `Gross Profit Margin %`      Divides Gross Profit
                                                            2026 by Total Revenue
                                                            2026.

                             7 `Net Income 2026`            Returns 2026 Net
                                                            Income from the
                                                            income statement.

                             8 `Net Profit Margin %`        Divides Net Income
                                                            2026 by Total Revenue
                                                            2026.

                             9 `Operating Cash Flow 2026`   Returns 2026
                                                            Operating Cash Flow.

                            10 `Operating Income 2026`      Returns 2026
                                                            Operating Income.

                            11 `Operating Margin %`         Divides Operating
                                                            Income 2026 by Total
                                                            Revenue 2026.

                            12 `Premium Revenue 2026`       Returns 2026 Premium
                                                            Revenue.

                            13 `Revenue 2025 9M`            Returns Revenue for
                                                            the `2025(9 months)`
                                                            attribute.

                            14 `Revenue Growth %`           Compares Total
                                                            Revenue 2026 with
                                                            Revenue 2025 9M using
                                                            the supplied
                                                            calculation.

                            15 `Total Revenue 2026`         Returns 2026 Revenue
                                                            from the income
                                                            statement.
  -------------------------------------------------------------------------------

### Music & Chart Measures -- `Music Measures`

  --------------------------------------------------------------------------------
                            \# Measure                       Purpose
  ---------------------------- ----------------------------- ---------------------
                            16 `Average Rank Improvement`    Averages previous
                                                             rank minus current
                                                             rank for rows where
                                                             `previous_rank` is
                                                             greater than zero.

                            17 `Average Streams per Track`   Calculates the
                                                             average `streams`
                                                             value in
                                                             `spotify_chart`.

                            18 `Distinct Tracks`             Counts distinct track
                                                             URIs in
                                                             `spotify_chart`.

                            19 `New Chart Entries`           Counts chart rows
                                                             where `previous_rank`
                                                             equals `-1`.

                            20 `Total Streams`               Sums the `streams`
                                                             column in
                                                             `spotify_chart`.
  --------------------------------------------------------------------------------

### DAX Expressions

The expressions below are transcribed from the project's supplied DAX
measures text file.

#### Financial Measures

``` dax
Advertising Revenue 2026 =
CALCULATE(
    SUM('Ad_Revenue'[Value]),
    'Ad_Revenue'[Particulars] = "Advertising Revenue",
    'Ad_Revenue'[Attribute] = "2026"
)

Country Revenue 2026 =
CALCULATE(
    SUM('Country_Revenue'[Value]),
    'Country_Revenue'[Attribute] = "2026",
    'Country_Revenue'[Country] <> "Total Revenue"
)

Country Revenue Check =
SUM(Country_Revenue[Value])

Free Cash Flow 2026 =
CALCULATE(
    SUM('Cash_flow'[Value]),
    'Cash_flow'[Particulars] = "Free Cash Flow",
    'Cash_flow'[Attribute] = "2026"
)

Gross Profit 2026 =
CALCULATE(
    SUM('Income_statement'[Value]),
    'Income_statement'[Particulars] = "Gross Profit",
    'Income_statement'[Attribute] = "2026"
)

Gross Profit Margin % =
DIVIDE(
    [Gross Profit 2026],
    [Total Revenue 2026]
)

Net Income 2026 =
CALCULATE(
    SUM('Income_statement'[Value]),
    'Income_statement'[Particulars] = "Net Income",
    'Income_statement'[Attribute] = "2026"
)

Net Profit Margin % =
DIVIDE(
    [Net Income 2026],
    [Total Revenue 2026]
)

Operating Cash Flow 2026 =
CALCULATE(
    SUM('Cash_flow'[Value]),
    'Cash_flow'[Particulars] = "Operating Cash Flow",
    'Cash_flow'[Attribute] = "2026"
)

Operating Income 2026 =
CALCULATE(
    SUM('Income_statement'[Value]),
    'Income_statement'[Particulars] = "Operating Income",
    'Income_statement'[Attribute] = "2026"
)

Operating Margin % =
DIVIDE(
    [Operating Income 2026],
    [Total Revenue 2026]
)

Premium Revenue 2026 =
CALCULATE(
    SUM('Premium_Revenue'[Value]),
    'Premium_Revenue'[Particulars] = "Premium Revenue",
    'Premium_Revenue'[Attribute] = "2026"
)

Revenue 2025 9M =
CALCULATE(
    SUM('Income_statement'[Value]),
    'Income_statement'[Particulars] = "Revenue",
    'Income_statement'[Attribute] = "2025(9 months)"
)

Revenue Growth % =
DIVIDE(
    [Total Revenue 2026] - [Revenue 2025 9M],
    [Revenue 2025 9M]
)

Total Revenue 2026 =
CALCULATE(
    SUM('Income_statement'[Value]),
    'Income_statement'[Particulars] = "Revenue",
    'Income_statement'[Attribute] = "2026"
)
```

#### Music & Chart Measures

``` dax
Average Rank Improvement =
AVERAGEX(
    FILTER(
        'spotify_chart',
        'spotify_chart'[previous_rank] > 0
    ),
    'spotify_chart'[previous_rank] - 'spotify_chart'[Rank]
)

Average Streams per Track =
AVERAGE('spotify_chart'[streams])

Distinct Tracks =
DISTINCTCOUNT('spotify_chart'[uri])

New Chart Entries =
CALCULATE(
    COUNTROWS('spotify_chart'),
    'spotify_chart'[previous_rank] = -1
)

Total Streams =
SUM('spotify_chart'[streams])
```

## Power BI Dashboard – STREAMSCOPE 360

The main deliverable of this project is an interactive **four-page Power BI
dashboard** named **STREAMSCOPE 360 – Spotify Global Music Intelligence**.
The dashboard combines Spotify business and financial information with
subscriber/market data and weekly music-chart information. The four pages
are designed to provide focused views of the business and music performance.

### Dashboard Page 1 – Executive Overview

<img width="1325" height="739" alt="spotify page1" src="https://github.com/user-attachments/assets/e890388a-ee79-4a60-bcc6-2d8efefaf20f" />

**Purpose:** Present a high-level snapshot of Spotify's business performance
through key financial indicators and revenue comparisons.

**KPI cards included:**
- Net Income 2026
- Total Revenue 2026
- Advertising Revenue 2026
- Gross Profit Margin %
- Revenue Growth %
- Premium Revenue 2026

**Charts included:**
- **Revenue Comparison:** A clustered column chart using the income statement
  data to compare revenue values across the available reporting attributes.
- **Country by Revenue:** A clustered bar chart showing revenue by country
  using the country revenue data and the Country Revenue Check measure.

**What this page helps users understand:**
- The overall revenue position represented in the report.
- The contribution represented by premium and advertising revenue.
- Profitability at a glance through net income and gross profit margin.
- How country-level revenue values compare.
- The revenue comparison represented by the supplied 2026 and 2025 nine-month
  measures. The periods should be checked for comparability before interpreting
  the Revenue Growth % as a like-for-like growth rate.

### Dashboard Page 2 – Financial Performance

<img width="1327" height="738" alt="spotify page2" src="https://github.com/user-attachments/assets/915f0b08-7ed3-42f2-98e4-a9cd366c85d8" />

**Purpose:** Focus on profitability, operating performance, cash flow and
expense analysis.

**KPI cards included:**
- Gross Profit 2026
- Operating Margin %
- Operating Income 2026
- Operating Cash Flow 2026
- Net Profit Margin %
- Free Cash Flow 2026

**Charts and filters included:**
- **Profit Comparison:** A clustered column chart based on income statement
  particulars, reporting attributes and values.
- **Expense by Category:** A clustered bar chart showing expense values by
  expense category.
- **Expense by Category Period:** A slicer that allows the expense view to be
  filtered by the available reporting period.
- **Profit Comparison filter:** A slicer associated with the income statement
  comparison, allowing users to interact with the available particulars,
  attributes and values.

**What this page helps users understand:**
- Gross profit and operating income.
- Operating and net profit margins.
- Operating cash flow and free cash flow.
- How expenses are distributed across the available expense categories.
- How profit and expense information changes across the available reporting
  attributes.

### Dashboard Page 3 – Subscribers and Market Intelligence

<img width="1332" height="741" alt="spotify page3" src="https://github.com/user-attachments/assets/2897f9e1-8104-4176-96b1-d783c4f5e8fe" />

**Purpose:** Bring together country revenue, premium revenue, advertising
revenue and subscriber/MAU information for a business and market-oriented view.

**KPI cards included:**
- Country Revenue 2026
- Premium Revenue 2026
- Advertising Revenue 2026
- Total Revenue 2026

**Charts and table included:**
- **Country Revenue:** A clustered bar chart showing country-level revenue
  using the Country Revenue Check measure.
- **Premium Revenue:** A clustered bar chart based on premium revenue
  particulars, reporting attributes and values.
- **Advertising Revenue:** A 100% stacked bar chart based on advertising
  revenue particulars, reporting attributes and values.
- **Subscriber information:** A table using the Subscribers_And_Maus source
  data, including particulars, reporting attributes and values.

**What this page helps users understand:**
- The country revenue information available in the prepared dataset.
- Premium and advertising revenue as separate revenue categories.
- Subscriber and Monthly Active User (MAU) information recorded in the
  subscriber source table.
- How the available subscriber and revenue information can be reviewed
  together for market intelligence.

The page uses the subscriber and MAU source data supplied with the project.
The README does not assume subscriber growth rates or market rankings that
are not explicitly defined by the supplied measures.

### Dashboard Page 4 – Music Charts and Streaming Intelligence

<img width="1333" height="735" alt="spotify page4" src="https://github.com/user-attachments/assets/fdc9d931-c815-4d22-b012-823e898b827c" />

**Purpose:** Explore weekly Spotify chart performance, streaming activity,
track and artist performance, and rank movement across the selected markets.

**KPI cards included:**
- Total Streams
- Average Streams per Track
- Distinct Tracks
- New Chart Entries

**Charts and table included:**
- **Top 10 Tracks:** A 100% stacked bar chart using track names and Total
  Streams.
- **Weekly Streams:** A line chart showing Total Streams by Week, with Market
  available as a chart category/series.
- **Top Artists:** A 100% stacked bar chart using artist names and Total
  Streams.
- **Rank vs Streams:** A scatter chart comparing track Rank with streams.
- **Track Details:** A table containing Rank, track name, artist names,
  streams, previous rank, peak rank, weeks on chart and Market.

**Interactive filters included:**
- Month slicer
- Market slicer
- Week dropdown slicer

**What this page helps users understand:**
- Which tracks and artists have the highest streaming totals in the selected
  chart data.
- How weekly streams vary across the selected markets.
- How track rank relates to streaming volume.
- Current rank, previous rank, peak rank and weeks on chart for individual
  tracks.
- The number of distinct tracks, new chart entries and average streams
  represented by the chart data.

The chart dataset combines weekly Spotify Top Songs files for Global, India,
South Korea, United States, France and Canada across September–November
(Week 1–Week 12).

### Common Dashboard Design & Navigation

The four report pages share a consistent navigation structure:
- Spotify branding in the report header.
- The current page name displayed as the page subtitle.
- A Home button.
- Left and right arrow buttons for moving between pages.
- A Page Navigator button for accessing the report pages.
- KPI cards, charts, tables and slicers where relevant to each page.

The dashboard pages use distinct visual themes while retaining the same
overall navigation approach.

## Key Analytical Capabilities

-   **Financial performance:** Analyze advertising and premium revenue,
    country revenue, total revenue, profit, margins, and cash flow.
-   **Subscriber and market intelligence:** Explore subscriber and
    MAU-related information available in the prepared source datasets.
-   **Music streaming:** Review total streams, average streams per chart
    row, and distinct track counts.
-   **Chart movement:** Examine average rank improvement and new chart
    entries.
-   **Market and period comparisons:** Organize chart analysis by
    market, week, and month.

## Validation & Interpretation Notes

-   **Revenue period comparison:** `Revenue Growth %` compares a 2026
    measure with a 2025 nine-month measure. Confirm that the periods are
    comparable before interpreting it as a like-for-like growth rate.
-   **Country revenue:** `Country Revenue 2026` excludes the
    `Total Revenue` row. `Country Revenue Check` is an unfiltered sum
    and may include that row, depending on the source data.
-   **Rank improvement:** The supplied measure calculates
    `previous_rank - Rank` for rows where `previous_rank > 0`. Positive
    values represent improvement under this calculation.
-   **New chart entries:** `New Chart Entries` uses `previous_rank = -1`
    as the new-entry condition.
-   **Average streams:** `Average Streams per Track` uses `AVERAGE` over
    chart rows. It is not necessarily an average over unique tracks when
    a track appears in multiple weekly markets.
-   **Financial units:** Confirm currency, scale, and units in the
    source data and visual formatting before sharing results externally.
-   **Model relationships:** Validate period keys, data types,
    relationship directions, and filter behavior in Power BI Model view.

## Project Files

A suggested GitHub repository structure:

``` text
STREAMSCOPE-360/
│
├── README.md
├── data/
│   ├── spotify_chart_files/
│   └── spotify_financial_datasets/
│
├── sql/
│   └── spotify_db.sql
│
├── powerbi/
│   └── spotify_analysis.pbix
│
├── dax/
│   └── new-measures-and-music-measures.txt
│
└── presentation/
    └── STREAMSCOPE_360_Spotify_Project_Presentation.pptx
```

*The structure above is a suggested repository layout. Add the
corresponding files and folders when preparing your GitHub repository.
Check data-source licensing and usage permissions before publishing raw
datasets.*

## Conclusion

STREAMSCOPE 360 -- Spotify Global Music Intelligence demonstrates an
end-to-end data analytics workflow using SQL, Power Query, Power BI data
modeling, and DAX. By combining Spotify weekly chart data with financial
and business datasets, the project provides an interactive reporting
experience across executive overview, financial performance, subscriber
and market intelligence, and music chart and streaming analysis.

------------------------------------------------------------------------

**Developed by:** Deepika v\
**Training Organization:** Anudip foundation\
**Course:** data business analysis with AI
