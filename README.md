# CapMetrics

**A local dashboard for Capitalism Lab.** Track your company, compare rivals and see how fast the rest of the market is growing. Open one HTML file in your browser and choose your game's CSV export folder.

## [↓ Download CapMetrics 1.26 · HTML](https://github.com/VelTraher/CapMetrics/releases/download/v1.26/CapMetrics-v1.26.html)

[Latest release](https://github.com/VelTraher/CapMetrics/releases/latest) · [Changelog](CHANGELOG.md) · [Screenshots](#screenshots) · [Capitalism Lab forum](https://capitalism2.com/forum/viewtopic.php?t=10869) · [Инструкция на русском](#по-русски) · [Report an issue](https://github.com/VelTraher/CapMetrics/issues) · [Support the project](https://www.donationalerts.com/r/vitaliivanilla)

[![Hexaturn Rotor market cap and financial metrics from 1980 to 1983](images/overview.png)](images/overview.png)

> **Game compatibility** — Capitalism Lab 13.0.10 is the latest game version supported by CapMetrics 1.26. It cannot calculate metrics from reports exported by 13.0.13 or later. Future CapMetrics releases will support only Capitalism Lab 13.0.13.

## Quick start

1. Download **CapMetrics-v1.26.html** above and open it in a recent desktop version of Chrome or Edge. The first launch defaults to English.
2. Enable report exports in Capitalism Lab. Monthly exports give you monthly, quarterly and annual views. If you already have quarterly or annual reports, you can start with those.
3. Click **Open folder** and select the subfolder for **one game** inside `Documents\My Games\Capitalism Lab\EXPORT`. Allow read access when prompted.
4. Choose your company, date and time range. After the game exports more reports, click **Refresh**.

The folder should include **Corporations** CSV files. For detailed metrics, include **Balance Sheet**, **Income Statement** and **Cash Flow Statement** files. Keep the original file names. An export dated January 1 closes the previous December.

## Explore your game

| Tab | What you can do |
| --- | --- |
| Overview | Check margins, asset growth and cash flow. Open Calendar to spot seasonal changes. |
| Analysis | Trace changes in profit, expenses, assets and cash flow. Compare ratios and open a period to inspect its signals. |
| Compare | Compare up to five companies, track competitors on a watchlist and see who is closing the gap in market cap, profit or assets. |
| Market | Follow operating, net, banking and insurance profit across companies. |
| Indices | Compare the top 5, top 10, the whole market and companies outside the top 10. |
| Rankings | Trace position changes and find the biggest gainers and losers. |
| Investments | Explore the market map, screen stocks, compare returns and dividends, check valuations and test a virtual portfolio against three benchmarks. |
| Forecasts | Explore three scenarios and compare saved projections with actual results. |
| Audit | Locate missing reports and duplicates, reconcile totals and inspect the CSV rows behind a metric. |

## Screenshots

These screenshots show the earlier 1.22 interface. All 11 use reports from the same Capitalism Lab game, covering January 1980 through December 1983. Follow Hexaturn Rotor as it climbs the rankings alongside Blue Spade and Shining Star. Click any image for the full 1920 × 1080 view.

| Company vs. market | Company rankings |
| --- | --- |
| [![Monthly market cap growth of Hexaturn Rotor compared with the rest of the market](images/compare.png)](images/compare.png) | [![Monthly positions of the five leading companies and the top 10 by market cap](images/rankings.png)](images/rankings.png) |

| Profit calendar | Financial results |
| --- | --- |
| [![Profit after tax by month across four years](images/calendar.png)](images/calendar.png) | [![Operating profit, other profit, taxes and margins for Hexaturn Rotor](images/profit.png)](images/profit.png) |

| Asset breakdown | Market overview |
| --- | --- |
| [![Asset mix, changes by item and liquidity](images/assets.png)](images/assets.png) | [![Operating, net, banking and insurance profit and total asset growth across companies](images/market.png)](images/market.png) |

| Quarterly indices | Rank history |
| --- | --- |
| [![Market cap growth for the full market, top 5, top 10 and companies outside the top 10](images/indices.png)](images/indices.png) | [![Monthly ranking changes for Hexaturn Rotor and its competitors](images/history.png)](images/history.png) |

| Six-month forecast | Data audit |
| --- | --- |
| [![Three net profit scenarios for Hexaturn Rotor through June 1984](images/forecasts.png)](images/forecasts.png) | [![Report coverage and statement checks across 48 months](images/audit.png)](images/audit.png) |

## Offline use and updates

Reopen the same HTML in the same browser to restore your last game from the local cache. **Refresh** reads new and changed files and removes deleted reports from the dashboard. **Disconnect folder** clears the cache and leaves the original CSVs untouched.

Your CSVs stay on your device. CapMetrics works offline. By default, it checks GitHub for the latest release on first use and once a day while open. The update button turns green when a newer release is available. Select it to download the new HTML from GitHub or disable automatic checks. Saved portfolios, forecasts and preferences are stored locally in the browser and may not transfer to a new file.

## По-русски

> **Совместимость** — Последняя поддерживаемая версия Capitalism Lab для CapMetrics 1.26 — 13.0.10. По отчётам из версий 13.0.13 и выше показатели не рассчитываются. Следующие версии CapMetrics будут поддерживать только Capitalism Lab 13.0.13.

**CapMetrics** помогает анализировать игровые отчёты Capitalism Lab, сравнивать компании с рынком и проверять, как меняются прибыль, активы и позиции в рейтинге.

1. [Скачай CapMetrics-v1.26.html](https://github.com/VelTraher/CapMetrics/releases/download/v1.26/CapMetrics-v1.26.html) и открой файл в Chrome или Edge на компьютере.
2. Включи экспорт отчётов в Capitalism Lab. Ежемесячный экспорт даёт доступ ко всем трём режимам.
3. Нажми **«Выбрать папку»** и укажи папку одной партии внутри `Documents\My Games\Capitalism Lab\EXPORT`.
4. Выбери компанию и период. После следующей выгрузки нажми **«Обновить»**. Если отчёта не хватает, открой **«Аудит» → «Полнота»**.

В **«Анализе»** нажми на столбец сигналов, чтобы увидеть изменения за период. В **«Сравнении»** добавь конкурентов в избранное и открой «Гонку компаний», чтобы проследить разрыв по капитализации, прибыли или активам.

В **«Инвестициях»** выбери компанию на карте рынка, чтобы посмотреть её доходность. В разделе **«Портфель»** задай дату покупки, капитал и доли акций. Сравни результат с ТОП-5, ТОП-10 и всем рынком. Условные продажи можно проверить в журнале выбывших компаний.

Последняя партия сохраняется в кэше браузера. Нажми «Обновить», чтобы учесть изменения в папке. В разделе «Аудит → Спорные даты» можно исключить или вернуть отчёты после отката игры. «Отключить папку» очищает кэш и сохраняет исходные CSV.

При первом открытии и затем раз в сутки, пока страница открыта, CapMetrics проверяет версию на GitHub. Если есть обновление, кнопка в шапке станет зелёной. Нажми её, чтобы перейти к скачиванию или отключить автопроверку. CSV остаются на устройстве. С отчётами можно работать без интернета.

[Скриншоты из партии 1980–1983 годов](#screenshots) · [Тема CapMetrics на форуме Capitalism Lab](https://capitalism2.com/forum/viewtopic.php?t=10869) · [Журнал изменений (EN)](CHANGELOG.md) · [Все выпуски](https://github.com/VelTraher/CapMetrics/releases)

CapMetrics is an independent fan project for Capitalism Lab.
