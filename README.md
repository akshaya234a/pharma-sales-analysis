Analysing Pharmaceutical Sales Data

A data analysis project exploring six years (2014–2019) of daily pharmaceutical sales data, using Python, Pandas, and Matplotlib to uncover trends across drug categories, seasonality, and time periods.

📊 Project Overview

This project analyzes pharmacy point-of-sale data to answer real-world business questions about drug sales patterns — the kind of analysis a pharmacy chain or distributor might use to inform inventory and demand planning.

🗂️ Dataset


Source: Pharma Sales Data on Kaggle by Milan Zdravković
Coverage: Daily sales data from 2014–2019
Categories: 8 drug categories classified by ATC (Anatomical Therapeutic Chemical) code:

M01AB – Anti-inflammatory/antirheumatic (non-steroid, acetic acid derivatives)
M01AE – Anti-inflammatory/antirheumatic (non-steroid, propionic acid derivatives)
N02BA – Analgesics/antipyretics (salicylic acid derivatives)
N02BE – Analgesics/antipyretics (pyrazolones and anilides)
N05B – Anxiolytics
N05C – Hypnotics and sedatives
R03 – Drugs for obstructive airway diseases (respiratory)
R06 – Antihistamines






Note: This dataset reports sales at the ATC drug-category level, not by individual brand name. Analysis questions referring to "drugs" or "brands" are answered using ATC code as the most granular available unit.



🛠️ Tools & Technologies


Python 3
Pandas
Matplotlib
Jupyter Notebook


❓ Questions Answered


What are the total sales quantities for each drug category (ATC code)?
Which individual drug categories have the highest total sales?
Which three drug categories had the highest sales in January 2015, July 2016, and September 2017?
Which drug category sold the most in 2017?
Which drug category has the highest average daily sales?
Are respiratory drugs (R03) sold more during specific months?


🔍 Key Findings


N02BE (analgesics/antipyretics) is the dominant category across every metric examined — highest total sales (~63,000 units, more than 3x the next-highest category), highest average daily sales, and the #1 seller in every sampled period and year.
N05B (anxiolytics) consistently ranks second across total, average, and period-specific sales.
R03 (respiratory drugs) shows a clear seasonal pattern — average daily sales are roughly 2.7x higher in winter months (December: 7.92, October: 7.21) than in summer months (July: 2.96, August: 3.10). This explains why R03 appeared in the top-3 sellers in January and September but dropped out of the top-3 in July, where M01AB took its place instead.
N05C (hypnotics/sedatives) is consistently the lowest-selling category across the dataset.
These patterns suggest pharmacy inventory planning could meaningfully benefit from seasonal adjustment for respiratory medication, while analgesics and anxiolytics maintain stable, high baseline demand year-round.


📁 Project Structure

pharma-sales-analysis/
├── data/
│   ├── salesdaily.csv
│   ├── saleshourly.csv
│   ├── salesmonthly.csv
│   └── salesweekly.csv
├── pharma_sales_analysis.ipynb
├── .gitignore
└── README.md

🚀 How to Run


Clone this repository:


   git clone https://github.com/akshaya234a/pharma-sales-analysis.git


Install dependencies:


   pip install pandas matplotlib jupyter


Launch Jupyter Notebook:


   jupyter notebook


Open pharma_sales_analysis.ipynb and run the cells (Kernel → Restart Kernel and Run All Cells).



Author: Akshaya
