# Retail Data Analysis — Supermarket Sales Insights

*Turning three months of supermarket transactions into branch-level actions on promotion, staffing, loyalty, and payments.*

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

![Retail Data Analysis title slide](https://user-images.githubusercontent.com/50080574/224332129-da6a6ed2-d8b1-4b56-8bb4-73f2a77e9595.JPG)

## 🏪 Overview

Retail is a thin-margin, high-competition business — decisions on staffing, promotions, and loyalty programs should come from the data, not from gut feeling. This project analyses **1,000 supermarket invoices (Jan–Mar 2019)** across three branches (Yangon, Mandalay, Naypyitaw) to answer practical questions a store manager actually faces: where does gross income come from (branch, month, day of week, product line, customer segment), which payment types dominate, and when do customers shop? Every chart ends in a recommendation — promote, restaff, incentivise, or explicitly "no action needed" — first at company level, then repeated per branch because the right move differs by location. The findings are packaged in a stakeholder-ready slide deck.

## 📈 Key Results

- **February sales dip:** gross income falls from ~5,538 (January) to ~4,629 (February) before recovering in March — recommendation: run a Valentine-themed promotion to lift February traffic.
- **Evening lull:** the 18:01–21:00 window has the fewest purchases at company level — recommendation: schedule fewer staff in that window to cut labour cost (with a per-branch check: Mandalay's pattern doesn't justify a 4-hour shift change).
- **Loyalty upsell design:** average spend per invoice is ~US$323, and gross margin is a constant **4.76%** — the notebook proposes a 10% point bonus once a basket reaches US$350 to nudge customers up, and a 3% first-purchase discount to convert Normal customers into Members (Member vs Normal is currently a near-even 501/499 split).
- **Payment economics:** Cash (344) and E-wallet (345) invoices already outnumber Credit card (311); since credit cards carry a 2.5% fee, a 2% cash discount at the branch level still leaves the company ahead.
- **Branch-specific weak spots:** the low-earning product line differs by branch — Health & Beauty in Yangon, Food & Beverages in Mandalay, Home & Lifestyle plus Sports & Travel in Naypyitaw — so each branch gets a differently targeted point-redemption offer rather than one blanket promotion.

## 🧭 Approach

1. **Load & enrich** — read `supermarket_sales.csv`, engineer analysis columns: day name, month name, a combined Gender × Customer-type segment, and a three-slot purchasing-time band (10:00–14:00, 14:01–18:00, 18:01–21:00).
2. **Quality check** — `info()`, `describe()`, and a box plot of invoice totals to inspect outliers.
3. **Company-wide analysis** — compare gross income by branch, month, day of week, product line, and customer segment; compare payment types and purchasing times.
4. **Branch-level deep dive** — repeat the full analysis separately for Yangon (A), Mandalay (B), and Naypyitaw (C), since the right action differs per branch.
5. **Recommend** — attach a concrete business action (or an explicit "no action needed" with reasoning) to each finding.
6. **Present** — summarise everything in `Project Presentation.pdf` for a non-technical audience.

## 📁 What's in this repo

| File | Description |
| --- | --- |
| `Retail Data Analysis.ipynb` | Full analysis: feature engineering, company-wide and per-branch comparisons, recommendations |
| `supermarket_sales.csv` | Raw data — 1,000 invoices, 3 branches, Jan–Mar 2019, 17 columns |
| `Project Presentation.pdf` | Stakeholder slide deck with the visualised findings and recommendations |

## ▶️ How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook "Retail Data Analysis.ipynb"
```

Update the data path in the "Read Data" cell to point at the local `supermarket_sales.csv` (the notebook was originally authored in Google Colab — skip or adapt the `google.colab` drive-mount cell when running locally).

## 🙏 Credits & License

- Raw data courtesy of the **Data Master program**.
- Thanks to the open-source library authors (`pandas`, `numpy`, `matplotlib`, `seaborn`).

**Note:** this project is for **private, non-commercial use only**.

---

*Part of my [Business & Data Analytics Portfolio](https://github.com/MariKoh/Business-and-Data-Analytics-Portfolio). Related projects: [retail-customer-demand-intelligence](https://github.com/MariKoh/retail-customer-demand-intelligence), [market-basket-analysis](https://github.com/MariKoh/market-basket-analysis)*
