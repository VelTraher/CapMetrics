# CapMetrics changelog

Changes to the dashboard, report imports and calculations since version 1.10.

## 2.0 · Insight exports and a game library

[Download CapMetrics 2.0](https://github.com/VelTraher/CapMetrics/releases/download/v2.0/CapMetrics-v2.0.html) · [Quick start](README.md#quick-start) · [QHD gallery](images/2.0/Gallery.md)

CapMetrics 2.0 brings 13 modules together in one local dashboard. Start with a change in profit, find the firms behind it, then check whether prices, demand or freight costs changed in the same period.

### Game setup and artwork

- Open the entire `EXPORT` folder from [Capitalism Lab 13.0.13 or later](https://capitalism2.com/forum/viewtopic.php?t=10838). The setup guide helps you choose a game, check which reports it contains and decide how much history to keep.
- I test with all DLC enabled. In Insight, I set **Automatic export** to **Every Month**, select **All Companies** and check all seven groups under **What to export**. Available reports depend on your game and export settings.
- Select **Open Insight** in the game once to create the artwork folder. CapMetrics can find company logos, portraits and product images under `EXPORT/Insight Tool/img`. You can also select `img` separately or add graphics later.

### My games and file management

- Select the CapMetrics logo to return to **My games**. Search by company, folder or date, mark favorites and sort games by name, date or size.
- Preview a company’s results and last export before opening a game. The history view shows which months come from the current export, your journal or an archive, and where gaps remain.
- Reopen a cached report when the original folder is unavailable. Remove a game and its cached data from the library without deleting the original files on disk.

### History, synchronization and Audit

- **Standard** reads the current game export. **Extended** saves closed months, stock prices, balance sheets and cash flow statements in a writable history folder outside `EXPORT`.
- **Auto-sync** checks for new exports while CapMetrics is open. If you prefer manual updates in Extended mode, use **Check now** every 24 in-game months. A new journal can only preserve periods still available in your files.
- Connect older archives to extend a timeline. If you resume from an earlier save, review the rollback date before merging. You can use the save date to separate the old timeline from the new one.
- Open **Audit** to investigate missing periods, compare totals across reports and review dates affected by a rollback.

### Menus, charts and report periods

- Open the module grid to see every section. Use the pencil to rearrange the top bar or hide modules. Collapse either sidebar to give charts more room, or keep both open to switch sections and companies quickly.
- Choose a monthly, quarterly or annual report independently of the chart range and comparison date. A first export can show a starting balance before there is enough history for a trend.
- Select a metric to explore its history. Switch between lines and bars, expand a chart or inspect the values and changes behind a point.
- Pin a company in the header or use Back and Forward to retrace your steps. Choose the price ticker’s source, period and speed. Hover to pause it or select an item to investigate a price change.
- Switch between English and Russian, choose a light or dark theme and adjust the layout for Full HD or QHD.

### Companies, competitors and investments

- **Company** connects the income statement, balance sheet and cash flows. See why profit and cash moved in different directions, break down return on equity and review shareholders and trading partners.
- **Compare** puts rivals side by side, reveals where their product ranges overlap and lets you exclude your own company from a market benchmark.
- **Market** maps changes in company value, tracks ranking shifts and compares the top five and top ten with smaller competitors.
- **Investments** lets you build a virtual portfolio across purchase dates, keep dividends as cash or reinvest them, and compare returns with market indices.
- **Forecasts** lets you save scenarios in the Journal and check your assumptions against actual results as they arrive.

### Firms, products and supply chains

- **Firms** ranks industries, firm types and cities by performance. Move from a sector average to its leading firms, find similar operations in the register or open the archive for monthly results from closed firms.
- **Products** compares city prices, supply, demand and market shares. Trace a production chain and see which brands and retailers compete for sales. Monthly totals include discontinued products, which you can review separately.
- **Logistics** shows which routes lose money, what they carry and how much capacity goes unused. Check where production depends on a single supplier.
- **Technology** tracks research projects and competing technology levels alongside advertising spending, media and digital services.

### Finance, people and public life

- **Finance** compares banks and insurers, follows lending and deposits, and highlights upcoming debt payments.
- **People** connects executives and shareholders to their careers, wealth, ownership stakes and portfolios.
- **Nation** puts national trends in context with city budgets, employment, wages, rents and housing demand.
- **Politics** tracks party funds, election results, the share of cities won and mayoral approval.

### Performance and optimization

- **Opening a game.** CapMetrics loads detailed firm and product data as you need it. Reading large reports in smaller batches reduces peak memory use.
- **Reopening reports.** The browser caches processed data for repeat visits. CapMetrics can release unused data from memory and load it again when you return to a module.
- **Price ticker.** The ticker reuses monthly summaries to prepare price changes without scanning the full sales history each time.
- **Refreshing a long game.** CapMetrics checks for changes before reloading reports. If a file stalls during synchronization, it identifies the file and keeps the last confirmed history available for a retry.

Long games in Extended mode can still take more time and memory to process. Keep your exports and history folder when moving to another browser or computer.

## 1.26 · Investments, date comparisons and faster refreshes

- Capitalism Lab 13.0.10 is the latest game version supported by CapMetrics 1.26. It cannot calculate metrics from reports exported by 13.0.13 or later. Future CapMetrics releases will support only Capitalism Lab 13.0.13.
- Choose a date range and a comparison base. Compare growth and compound annual growth rates across periods and spot unusually low starting values.
- Reopen the last game from the browser cache. Refresh reads new and changed files and removes deleted reports from the dashboard.
- Review dates flagged after loading an earlier save. Exclude or restore individual dates in Audit without selecting the folder again.

### Investments

- Explore a market map, filter stocks by financial ratios and compare up to five companies.
- Compare price and total returns, review dividend payments and estimate share values using P/E, P/B and P/S.
- Save virtual portfolios for each game and compare their performance with the top 5, top 10 and the whole market under the same dividend policy.
- Inspect simulated sales in the company exit log. Review drawdowns, volatility, correlations and portfolio concentration.

## 1.24 · Financial analysis and competitor tracking

- **Analysis** breaks down changes in profit, expenses, assets and cash flow. Compare financial ratios with another company and select a bar in Signals to see what changed during that period.
- **Compare** now includes Competitors, Watchlist, Events and Competitive race. Star companies for each game, filter events by company or date and track gaps in market cap, net profit and assets.
- Explore charts as lines or bars, compare changes across periods and open the underlying values.
- Audit filters are easier to read on narrow screens.

## 1.22.5 · Audit coverage and rounding

- Audit checks net profit against the Lifetime column when an Income Statement has no Year-to-date column. The details show which figures were used.
- Statement and period checks allow rounding differences of up to $2, including exactly $2.
- A separate History start filter identifies checks that need data from before a company’s first report. These checks do not count as passes or mismatches.

## 1.22.4 · Net profit reconciliation

- Audit now checks NET PROFIT against operating profit plus other profit when the Income Statement has no separate tax row. For reports with a Profit Tax row, Audit still subtracts tax.
- The check details show the formula and source rows used for each company and date.

## 1.22.3 · Income Statement imports and error logs

- CapMetrics now reads Income Statements that end with NET PROFIT and have no separate tax breakdown. The tax amount stays blank when the report does not include it.
- The import window lists every skipped report and identifies missing rows, empty cells and unreadable amounts by field.
- Download a text log from the import window or **Audit → Log**. It includes file names and reasons for skipped reports, without folder paths or financial amounts.

## 1.22.2 · Automatic update checks

- CapMetrics checks GitHub for the latest stable release when you first open it, then once a day while it is open. Your CSVs stay on your device.
- The update button turns green when a newer release is available. Select it to open the release page, check again or turn off automatic checks. Downloads stay manual.

## 1.22.1 · CSV import fixes

- Each report can use a semicolon, comma, tab or vertical bar as its delimiter. CapMetrics detects the delimiter for each file.
- Added support for UTF-16 exports. For older files, CapMetrics uses the text to distinguish Windows-1251 from Windows-1252. Names with very few accented or Cyrillic letters can be ambiguous.
- Import errors now appear under the file name without horizontal scrolling. If a Corporations report is present but cannot be imported, its error appears first.

## 1.22 · Data audit and rank history

### Audit

- **Summary** shows the contents of the export folder, company and date counts, report coverage and check results. Select a date in the chart to open its coverage map.
- **Coverage** shows which balance sheets, income statements and cash flow statements are available for each company and date. Search by company, filter by report type or inspect file names. The grid distinguishes a missing report from a company that was absent on that date.
- **Reconciliation** compares eight metrics across reporting periods. It checks each quarter against its three months and each year against four quarters or twelve months. Checks with insufficient data appear separately. Open a result to inspect each component and its source.
- **Discrepancies** checks the balance sheet, net profit, cash flows by activity and closing cash balance for each reporting date. It also compares cash balances across two statements. Differences of up to $1 are allowed for rounding. Each check links to the underlying rows.
- **Sources** shows calculations, CSV file names, rows, columns and values for 85 company metrics. In **Overview → Metrics**, select a current value marked with ↗.
- **Log** lists read and format errors, duplicates, conflicts, gaps and discrepancies. Import errors cover the entire folder. Other entries follow the selected date range. Each successful import rebuilds the log.

### Import and compatibility

- Identical copies of a report count once. On the first import, CapMetrics excludes conflicting versions from calculations. If a refresh encounters a read error, format error or conflict, it keeps the previous dataset.
- The folder summary counts core reports, additional banking and insurance reports, other CSV files and excluded files separately. CapMetrics leaves the original game files unchanged.
- All new sections are available in English and Russian.
- Use **Check for updates** in the header to find the latest release. The version dialog and page footer link to the project. CapMetrics contacts GitHub only when you follow a link.

### Rank history

- Fixed rows disappearing below the table in **Rankings → Rank history**. You can now scroll vertically and horizontally, keep dates and company names in view, see the visible row range and move between pages.

## 1.21 · Monthly and quarterly analysis

### Reporting periods and imports

- The **Month / Quarter / Year** control in the header applies to all six tabs. The header shows both the completed period and the CSV date. For example, an export dated January 1, 1984 closes December 1983, Q4 1983 and the full year 1983.
- CapMetrics accepts reports dated the first day of a month and keeps each export date for a game separate. Monthly reports support quarterly and annual totals. Quarterly reports also support annual totals.
- Available ranges include 3, 6, 12, 24 or 36 months, 2, 4, 8, 12 or 20 quarters, annual ranges up to 30 years and the full history. Comparisons with the start of a range require a baseline export.
- Unavailable reporting modes are disabled. The header lists missing dates. A dash indicates that a calculation lacks sufficient data.

### Calculations and changes since 1.20

- Profit and its components use year-to-date totals from the income statement. January, Q1 and full-year results use the closing total. For other months and quarters, CapMetrics subtracts the opening cumulative total from the closing total. If year-to-date figures are missing, it uses the difference between lifetime totals when both endpoints are available.
- Revenue now comes from operating revenue in the income statement for the selected period. Version 1.20 used trailing 12-month revenue from the Corporations report, so revenue and margins may differ between versions.
- Operating and net margins use profit and revenue from the same period. Operating profit already includes banking and insurance profit.
- Cash flows use cumulative figures from the cash flow statement and account for the start of each year. Cash balances, assets and market capitalization are measured on the reporting date. Asset growth is the difference between two balance sheet totals.
- P/E uses net profit over the trailing 12 months. The ratio is unavailable when history is insufficient or profit is zero or negative.

### Calendar and forecasts

- **Overview → Calendar** adds monthly, quarterly and annual heat maps for eight metrics. These cover net, operating, other, banking and insurance profit, operating revenue, net cash flow and asset growth.
- Cards show month-over-month (MoM), quarter-over-quarter (QoQ) and year-over-year (YoY) changes, along with year-to-date (YTD) and trailing 12-month (TTM) totals.
- The seasonality chart shows the average for each month or quarter over the selected range and marks the highest and lowest values. Select a calendar cell to inspect the calculation and compare metrics.
- Forecast horizons include 1, 3, 6 or 12 months, 1, 2, 4 or 8 quarters, and 1, 3, 5 or 10 years. The browser stores a separate forecast log for each reporting mode.

## 1.20 · Start with your own game

- Open CapMetrics in your browser and select your game's EXPORT folder. The HTML file contains no preloaded game data.

## 1.19 · English interface and project support

- Added an RU / EN switch in the header. The browser remembers the selected language.
- The **Say thanks** button opens the project's DonationAlerts page in a new tab.

## 1.18 · Forecasts

- Added six sections covering the company and scenarios, competition, analysis, market and indices, forecast accuracy and the forecast log.
- Pessimistic, base and optimistic scenarios project company metrics, rankings, the market and indices over 1, 3, 5 or 10 years.
- Four models use the last observed value, a three-year average, a three-year trend or a damped trend. CapMetrics tests their accuracy against historical data.
- Save forecasts in a local log and compare them with actual results after refreshing reports.

## 1.17 · Rankings and rank history

- Compare the ranks of up to five companies on one chart. Select a year to see all rank changes or a company to see its ranks and metric values.
- Filter gainers and losers by change in rank, absolute amount or percentage, either over one year or since the start of the selected range.
- The color-coded history table includes companies that dropped out of the rankings. Search results preserve each company's overall rank.

## 1.16 · Indices and market concentration

- The summary compares the full market, the top 5, the top 10 and companies outside the top 10. Select a metric in the table, toggle chart lines in the legend or open a market cap card to see group members.
- Charts show market cap concentration and how three distinct groups contributed to growth. The groups cover ranks 1–5, ranks 6–10 and all remaining companies.
- Added a history of group membership and highlighted periods when companies outside the top 10 grew faster than the top 10.

## 1.15 · Company and market comparison

- Added charts for growth rates and gaps in percentage points. Compare consecutive years or measure changes from the start date.
- Highlighted periods when the company grew while the market declined. Comparisons support up to five companies.
- The market benchmark can exclude the main company. Market share still uses the entire market. A separate figure compares the company with the rest of the market.
- Added market shares, efficiency comparisons and competitor results.

## 1.14 · Folder selection and refresh

- Moved the date and range controls to the sticky header.
- Select the EXPORT folder for one game and choose **Refresh** to reread its CSV files. The browser may ask for access again.
- Refresh preserves the active tab and applicable settings. If you were viewing the latest export, the view advances to the newest one. A selected historical date stays in view while its reports remain available.

## 1.13 · Market overview

- Five charts track operating, net, banking and insurance profit across companies, plus total asset growth. Hover to compare figures for the same year or select a chart for details.
- Added the five largest changes in balance sheet items and a full breakdown under **All items**.
- The **Company** panel now shows operating margin and its change in percentage points. Shares outstanding remain available under **Shares**.
- Chart tooltips now use the same font size for a value and its change.

## 1.12 · Company overview

- Added equity, return on equity and charts for financial results, assets and cash flows to the overview. Select a chart to explore its details.
- Added annual trends, funding sources, operating and net margins, and estimates of earnings, payouts and book value per share.
- Enlarged the annual change in chart tooltips. It always compares with the previous year, even over long ranges.

## 1.11 · Reporting losses

- Percentage changes in losses use the magnitude of the initial loss as the baseline. Heat map sorting treats a smaller loss as an improvement.
- Breaking even counts as a 100% reduction in loss. A return to profit has a separate label. Hover to see both amounts and the dollar difference.

## 1.10 · Navigation, tables and date ranges

- Added subtabs, a metric group filter and controls for heat map sort order and direction.
- Market and index summaries distinguish gains, declines, unchanged values and cases without two comparable dates. The leaders view supports period, metric and sort controls.
- Charts can show annual changes in dollars or percentages. Hover for exact values.
- Added 15, 20, 25 and 30-year ranges. Each range requires an export for its starting date.
