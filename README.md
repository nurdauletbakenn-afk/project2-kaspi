# Kaspi.kz: the 5,000 tenge step that cuts seller payouts

ECO 423 Big Data Analysis, Project 2 Task 2. Author: Baken Nurdaulet, SDU University.

**Result in one line:** crossing an order value of 5,000 KZT raises the seller's delivery fee from 6.1% to 14.8% of the order on average, so an order just above the line pays the seller less than one just below it.

| File | What it is |
|---|---|
| `memo.pdf` | One-page memo: problem, bottleneck, H1, H0, result, advice |
| `data_note.pdf` | One-page data note: sources, columns, cleaning, bias |
| `data_raw.csv` | 16,632 official prices, unpacked and not changed |
| `data_clean.csv` | 4,920 model orders, 19 columns |
| `analysis.ipynb` | Cleaning and hypothesis tests, with results |
| `tariffs.csv` | Kaspi delivery fees used, 2025 and 2026 |
| `source/` | The six original stat.gov.kz workbooks |
| `prompts.md` | How AI was used, with the prompts |

## Real or simulated
Prices, fees and commission rates are real and public. Units per order and delivery direction are simulated (seed 423).

## Rebuild
`pip install pandas numpy scipy matplotlib openpyxl jupyter`, then run `analysis.ipynb` from top to bottom.
