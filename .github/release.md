**[Download CapMetrics 2.0 · HTML](https://github.com/VelTraher/CapMetrics/releases/download/v2.0/CapMetrics-v2.0.html)** · [Full QHD gallery](https://github.com/VelTraher/CapMetrics/blob/v2.0/images/2.0/Gallery.md) · [Changelog](https://github.com/VelTraher/CapMetrics/blob/main/CHANGELOG.md)

CapMetrics 2.0 turns your Capitalism Lab Insight exports into a local dashboard with 13 modules. See why a profitable company is short on cash, where customers can’t find a product or how your portfolio would have performed with dividends reinvested. Open one HTML file in your browser. No installation or account is required.

[![Market capitalization and monthly performance of 65 companies](https://raw.githubusercontent.com/VelTraher/CapMetrics/v2.0/images/2.0/features/01-market-map.png)](https://github.com/VelTraher/CapMetrics/blob/v2.0/images/2.0/features/01-market-map.png)

### Set up your game

1. In [Capitalism Lab 13.0.13 or later](https://capitalism2.com/forum/viewtopic.php?t=10838), open **Insight**, choose your export settings and click **Export Now**.
2. Open **CapMetrics-v2.0.html** in desktop Chrome or Edge. Click **Select EXPORT**, choose the entire `EXPORT` folder and pick a game.
3. Choose **Standard** for the current export or **Extended** to build a longer history. Check the company and date, then click **Start analysis**.

> **Tested setup**
>
> I test with all DLC enabled. In Insight, I set **Automatic export** to **Every Month**, select **All Companies** and check all seven groups under **What to export**. Other settings can change which reports are available.

For company logos, portraits and product images, click **Open Insight** once in the game. CapMetrics can find the artwork in `EXPORT/Insight Tool/img`. You can skip this step and connect the folder later.

### What changed since 1.26

- **Game library and file management.** Select the CapMetrics logo to open **My games**. Search and sort exports, mark favorites, preview results and see which months are available. Reopen cached reports or remove old games and their cache while keeping the files on disk.
- **Menus and charts.** Use the grid to open any module and the pencil to customize the top bar. Collapse either sidebar, expand charts and change the comparison date independently of the reporting period. Follow prices in the ticker as you browse. English and Russian are available in both light and dark themes.
- **Company, Compare and Market.** Follow earnings through to cash flow, investigate debt and profitability, compare rival product ranges and see which companies are moving up the market rankings.
- **Firms, Products and Logistics.** Trace a shortage from city demand to suppliers and individual firms. Compare industries, review closed firms and discontinued products, and find freight routes that lose money.
- **Technology and People.** Track rival research projects, compare advertising channels and explore the executives and shareholders behind a company.
- **Investments, Forecasts and Finance.** Test a portfolio against the market, compare saved forecasts with later results and examine banks, insurers and upcoming debt payments.
- **Nation and Politics.** Compare wages, rents and budgets across cities, then follow elections, party finances and mayoral approval.

[![A four-stock portfolio compared with the market, including changes in allocation](https://raw.githubusercontent.com/VelTraher/CapMetrics/v2.0/images/2.0/features/08-portfolio.png)](https://github.com/VelTraher/CapMetrics/blob/v2.0/images/2.0/features/08-portfolio.png)

### History, synchronization and Audit

**Extended** saves closed months, stock prices, balance sheets and cash flow snapshots in a writable folder outside `EXPORT`. Keep monthly game exports enabled. Leave CapMetrics open with **Auto-sync** on, or select **Check now** every **24 in-game months** to reduce the risk of gaps.

Connect older archives from **My games**. If you loaded an earlier save, review the rollback date before merging. **Audit** helps identify missing periods and inconsistent totals. A first export may show only a starting balance. Trends appear as more reports arrive.

### Performance and optimization

- CapMetrics reads large reports in smaller batches to reduce peak memory use. It loads detailed firm and product data as you need it.
- Cached reports speed up repeat visits. The price ticker reuses monthly summaries, and CapMetrics can release unused data from memory.
- Synchronization checks for changes before reloading reports. If a read stalls, CapMetrics names the file and keeps the last confirmed history available for a retry.

Analysis works offline and your reports stay on your computer. Long games in Extended mode can still require more time and memory.

[Getting started](https://github.com/VelTraher/CapMetrics/blob/main/README.md#quick-start) · [Report an issue](https://github.com/VelTraher/CapMetrics/issues) · [Previous release for Capitalism Lab 13.0.10](https://github.com/VelTraher/CapMetrics/releases/tag/v1.26)
