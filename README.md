# Sending money from Saudi Arabia to Egypt: does paying more get you more?

Some companies charge much more than others for the same transfer. In this project I check what the customer gets in return.

**Short answer: no, not in this data.** The 2 banks cost about 3 times more than the 4 transfer companies (10.9% and 3.2%), but they are not faster and they do not have better coverage in Egypt.

**Why this project:** I worked in money transfers in Saudi Arabia, at Bank AlJazira (Fawri). I saw how fees and exchange rates change from one company to another, so I used data to check what customers get when they pay more.

**Tools:** Python (pandas, matplotlib) for cleaning and analysis, Power BI for the dashboard.

![Dashboard page 1: cost, speed and coverage of each company](dashboard_companies.png)

## Key findings

The company results cover the last 8 quarters in the data (2023 Q3 to 2025 Q3). The cost is the fee plus the exchange rate margin, as a % of a 200 dollar transfer (750 SAR).

1. **The expensive option is not the faster one.** Al-Rajhi Bank costs 10.8% (about 81 SAR) and Western Union costs 2.9% (about 22 SAR). Western Union was same day or faster in all 8 quarters, and Al-Rajhi in only 1.
2. **A normal fee can hide a high exchange rate margin.** TeleMoney has almost the same fee as Western Union (2.3%), but 43% of its total cost comes from the exchange rate.
3. **Cash pickup is not much more expensive.** STC Pay is the only company with both options: cash costs 3.2% and bank deposit costs 3.0%.
4. **Online is cheaper than an agent.** With Fawri, sending online costs 2.7% and an agent costs 3.2%.
5. **The cost jumped at the end of 2016.** It went from 6.7% to 17.8% in one quarter, at the same time as the floating of the Egyptian pound (November 2016). It came down to 3.4% in 2021 and was 5.0% in 2025.

![Dashboard page 2: the cost from 2016 to 2025](dashboard_over_the_years.png)

## What I recommend

- **Customers:** compare the total cost, not only the fee.
- **Banks:** a fee of about 75 SAR is very high for a small transfer. A smaller fee for small amounts could bring them closer to the other companies.
- **Transfer companies:** show the exchange rate margin clearly next to the fee.

## Data

- **Source:** World Bank, [Remittance Prices Worldwide](https://datacatalog.worldbank.org/search/dataset/0037898/remittance-prices-worldwide), license CC BY 4.0. I kept only the Saudi Arabia to Egypt rows and cleaned them.
- **Size:** 320 rows and 47 columns, from 2016 Q2 to 2025 Q3. I used 14 columns.
- The data is about the **price** of a transfer. It does not show how many people sent money, or how much.

## Main cleaning decisions

The notebook explains the reason for each one.

- **Dates:** some were text and some were real dates, so I changed all of them to real dates.
- **Exchange rates:** 90 rows are paid in US dollars, not Egyptian pounds. Their full cost is not in the data, so I compared only the rows paid in pounds (229 rows).
- **One strange fee:** I removed 1 Fawri row with a fee of 80.4 SAR. Its usual agent fee is 16 to 18.4 SAR, so this is probably a typing mistake.
- **Company names:** I treated Express Money and Xpress Money as one company. This is my conclusion from the data.
- **Fair comparison:** I compared the companies only in the 8 quarters where all 6 of them are present.

## Limitations

- The speed is the time written for the service, not the real time of each transfer.
- Each company has only 8 to 24 rows in the last 8 quarters. The cash and online results come from one company each.
- The companies in the data change over the years, and 2025 Q2 is missing. The yearly chart shows the general direction only.
- The data shows links, not proven causes. For example, it does not prove that the floating of the pound caused the jump in 2016.
- I worked at Bank AlJazira, which owns Fawri. The results here come only from the World Bank data.

## Files

| File | What it is |
|---|---|
| `Remittance_SA_to_Egypt.ipynb` | The notebook: cleaning, analysis and conclusions |
| `sau_egy_remittance.xlsx` | The original Saudi Arabia to Egypt data |
| `remittance_clean.csv` | The clean table (319 rows), used in Power BI |
| `Remittance_Dashboard_Green.pbix` | The Power BI dashboard (2 pages) |

## How to open it

- **Notebook:** keep it in the same folder as `sau_egy_remittance.xlsx`, then run all the cells.
- **Dashboard:** open the `.pbix` file in Power BI Desktop. To refresh it, first put `remittance_clean.csv` in `C:\Users\Public\Documents\Remittance_Project\`, or change its path in **Transform data > Data source settings**.
