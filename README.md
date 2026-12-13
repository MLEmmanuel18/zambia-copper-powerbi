# Zambia's copper: what the data says (Power BI)

A five-page Power BI report on Zambia's copper sector: how much it produces, what it is worth, how much the economy depends on it, and whether the government's target of 3 million tonnes a year by 2031 is within reach. Data checked on 13 December 2026. The copper price and World Bank data refresh live.

![Overview page](images/1-overview.png)

## Key findings

- **Price, not volume.** Between January and September 2026, output rose 1.5% on a year earlier while the average copper price rose 40.4%. About 95% of the gain in the value of Zambia's copper came from the higher price.
- **The 3 Mt target.** Reaching 3 million tonnes by 2031 needs about 22.4% growth a year. Output grew 2.7% a year from 2021 to 2025. At that pace, 2031 output would be about 1.04 million tonnes.
- **The neighbour.** DR Congo's output grew 2.9 times from 2014 to 2024. Zambia's grew 16%.
- **Concentration.** First Quantum's Kansanshi and Sentinel mines produced about 42% of Zambia's 2025 output.
- **Dependence.** Ores and metals have averaged about 76% of goods exports since 2006. Mining paid 28.1% of gross tax in 2024.
- **Data quality.** Published 2023 output figures differ by 88,523 tonnes (13%) depending on the source. The report shows each one.

## Pages

| Page | Question |
|---|---|
| 1 Overview | Why is copper worth more this year? |
| 2 Output | Is Zambia growing as fast as DR Congo, and who produces the copper? |
| 3 Why it matters | How much do exports, tax and the kwacha depend on copper? |
| 4 The 3 Mt question | Three paths to 2031: recent pace, needed pace, all known projects |
| 5 Risks and sources | Risks, where sources disagree, and the source and check status of every figure |

| | |
|---|---|
| ![Output](images/2-output.png) | ![Why it matters](images/3-why-it-matters.png) |
| ![The 3 Mt question](images/4-the-3mt-question.png) | ![Risks and sources](images/5-risks-and-sources.png) |

The full report is also in [`Zambia Copper.pdf`](Zambia%20Copper.pdf).

## How it is built

- **Format:** Power BI Project (PBIP). The model is saved as TMDL text files and the report as JSON, so every measure and visual can be read and versioned here.
- **Data:** 10 CSV files in [`data/`](data) (Ministry of Mines, USGS, Zambia Revenue Authority, PwC, Bank of Zambia, company releases) and two live feeds:
  - monthly copper prices (IMF series `PCOPPUSDM`) from FRED
  - three World Bank indicators: metals share of exports, GDP, and the kwacha exchange rate
- **Power Query:** a `DataFolder` parameter, a `fnLoadCsv` function used by every CSV table, and a `fnWorldBank` function for the API.
- **Model:** 15 tables, 63 DAX measures in 8 display folders, and 2 calculated tables (`Paths2031` for the three paths to 2031, `ProducerShares` for mine shares). No relationships: each visual reads one table, and measures filter their own table.
- **Checks:** every key measure was compared with a list of expected values, and every visual's fields were checked against the model.
- **Workflow:** I used Claude Code to generate the project files from a research kit of sourced data, Power Query functions and DAX measures. I then refreshed and reviewed the report in Power BI Desktop, and the layout went through two rounds of fixes before the final export.

## Open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Download or clone this repository and open `Zambia Copper.pbip`.
3. Click **Home > Refresh**. When asked how to connect to `fred.stlouisfed.org`, `api.worldbank.org` and `raw.githubusercontent.com`, choose **Anonymous**.

The CSV files load from this repository on GitHub. To use local copies instead, set the `DataFolder` parameter (**Transform data > Manage parameters**) to your `data` folder path, ending with a backslash.

## Sources

Every figure is listed in [`data/sources.csv`](data/sources.csv) with its publisher, a link and a check status: matches the original, matches a published report quoting the original, or corrected. Figures belong to their publishers.

## Author

Emmanuel Mungungu, Lusaka, Zambia. [LinkedIn](https://www.linkedin.com/in/emmanuel-mungungu) · lulumbimungungu@gmail.com
