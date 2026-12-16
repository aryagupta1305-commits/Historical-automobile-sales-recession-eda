# Historical Automobile Sales & Recession Analysis

## Overview
Explores historical automobile sales across 528 records and 15 columns (1980-2023) to compare sales fluctuations, vehicle category resilience, price-to-sales behavior, and advertising share across recession (`Recession=1`) and non-recession (`Recession=0`) periods.

## Tech Stack
- Python, Pandas, Matplotlib

## Key Metrics & Findings
- **Dataset Size:** 528 rows x 15 columns covering years 1980 through 2023.
- **Recession vs. Non-Recession Sales:** Total sales drop substantially across vehicle types during `Recession=1` compared to `Recession=0`, with family vehicles (`Mediumfamilycar`, `Smallfamiliycar`) holding higher volume than `Sports` and `Executivecar` during recessions.
- **Price vs. Sales During Recession:** Scatter analysis shows a negative trend where higher average vehicle prices correspond to lower sales volume.
- **Advertising Expenditure Share:** Non-recession periods account for 79.0% of advertising expenditure versus 21.0% during recession periods.

## How to Run
1. Place `historical_automobile_sales.csv` in the project directory.
2. Install dependencies: `pip install pandas matplotlib jupyter`.
3. Open the notebook in Jupyter Notebook and run all cells.
