Data Science Assignment – Trader Behavior vs Market Sentiment

Candidate: Hitisha Soni
Directory: ds_hitisha_soni

This project analyzes how a trader's behavior (PnL, buy/sell patterns, trade volume, and win-rate) aligns or diverges from market sentiment using the Bitcoin Fear & Greed Index.
Both datasets were cleaned, merged, and analyzed to extract actionable trading insights and behavioral signals.

Folder Structure
ds_hitisha_soni/
├── notebook_1.ipynb               # Main notebook with entire analysis
│
├── csv_files/
│   ├── fear_greed_index.csv
│   ├── historical_data.csv
│   ├── processed_fear_greed.csv
│   ├── processed_trader_data.csv
│   └── merged_trader_sentiment.csv
│
├── outputs/
│   ├── pnl_vs_sentiment.png
│   ├── buy_sell_behavior.png
│   ├── volume_vs_sentiment.png
│   ├── fear_greed_timeseries.png
│   └── (additional charts if generated)
│
├── ds_report.pdf                   # Full detailed professional report       
└── README.md

📘 Project Overview

The goal of this assignment is to explore:

How the trader behaves during Fear, Extreme Fear, Greed, and Extreme Greed

Whether sentiment influences:

Profitability (PnL)

Buy/Sell tendencies

Trade volume

Win-rate

Whether actionable trading signals exist based on sentiment shifts

The analysis helps identify whether the trader follows a dip-buying strategy, momentum strategy, or shows no sensitivity to market sentiment.

🔧 Data Processing Summary
✔ Fear & Greed Dataset

UNIX timestamp → converted to datetime

Extracted date

Kept necessary columns (timestamp, value, classification, date)

✔ Trader Dataset

Timestamp format (dd-mm-YYYY HH:MM) → converted using pd.to_datetime

Extracted date

Cleaned numeric fields (PnL, Size USD)

✔ Merging

Performed a left merge on date

Result saved as merged_trader_sentiment.csv

⚠ Note

Provided dataset did not contain leverage, so leverage analysis was skipped as instructed.

📊 Exploratory Data Analysis (EDA)

All charts saved inside outputs/:

PnL vs Sentiment

Buy/Sell Behavior by Sentiment

Trade Volume (Size USD) vs Sentiment

Fear & Greed Time-Series

Additional statistical tables and distributions

📈 Key Statistical Insights
✔ Correlation

Sentiment value vs Closed PnL → ~0.01 correlation
→ No strong linear relationship.

✔ PnL Differences

Average PnL shifts slightly between Fear and Greed.

✔ Win Rate

Win-rate varies between sentiment phases → indicates behavioral pattern.

✔ Buy/Sell Bias

More Buy trades during Fear → dip-buying

More Sell trades during Greed → momentum/profit-taking

✔ Coin-wise Analysis

Different coins responded differently under Fear/Greed → strategy potential.

🔍 Signal Identification
✔ Extreme Fear Trades

None found in dataset → documented in report.

✔ Buy during Fear

Evidence suggests the trader buys dips in Fear conditions.

✔ Sell during Greed

Trader tends to sell during bullish sentiment → profit-taking.

✔ Buy Ratio Comparison

Fear Buy Ratio

Greed Buy Ratio
(Used to identify entry tendencies.)

✔ Win-rate Comparison

Shows which sentiment conditions favor trader performance.

📄 Reports Provided
ds_report.pdf

Full professional report including:

Introduction

Data cleaning

EDA

Statistical analysis

Behavioral signals

Visualization summaries

Conclusion

▶ How to Run

Open notebook_1.ipynb in Google Colab

Ensure /csv_files/ contains all raw CSVs

Run notebook from top to bottom

Generated images will appear in /outputs/

Processed CSVs will be created automatically

Use insights + visuals to understand trader behavior