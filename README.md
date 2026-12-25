# Global Superstore: Sales and Business Performance Analysis

An analysis of four years of retail transactions (2011–2014) that asks where the business makes money, where it loses it, and what a manager could do about it. The work covers data cleaning, quality checks, exploratory analysis in Python, and recommendations tied to the results.

Sales nearly doubled over the period, but the overall profit margin stayed close to 12%. Order lines discounted by more than 20% recorded a combined loss of about $815,000. Revenue alone does not show where value is being lost, so this analysis examines sales and profit side by side.

## Executive overview

| Measure (2011–2014) | Value |
|---|---|
| Total sales | $12,642,905 |
| Total profit | $1,467,457 |
| Overall profit margin (total profit ÷ total sales) | 11.61% |
| Transaction lines | 51,290 |
| Analytical orders ([definition](#analytical-methodology)) | 25,754 |
| Customer IDs | 4,873 |
| Average order value | $490.91 |
| Average profit per order | $56.98 |
| Units sold | 178,312 |

## Business questions

- How have sales and profit changed over time?
- Which markets, regions and countries contribute most, and which underperform?
- Which product categories, subcategories and products are profitable?
- How are discount levels associated with profitability?
- Which customers contribute most, and how do customer segments differ?
- How do shipping modes differ in delivery time and cost?

## Dataset overview

The data is the Global Superstore retail dataset. The repository does not record where the file was downloaded from or its licence.

| Item | Detail |
|---|---|
| Period | Orders from 1 January 2011 to 31 December 2014 (shipments to 7 January 2015) |
| Raw data | 51,290 rows, 27 columns |
| Cleaned data | 51,290 rows, 27 columns (one removed, one added) |
| Unit of each row | One product line on an order |
| Geography | 7 markets, 13 regions, 147 countries |
| Products | 3 categories, 17 subcategories |
| Customers | 3 segments, 4,873 customer IDs (795 distinct names) |
| Operations | 4 shipping modes, 4 order priority levels |

This is historical data. It does not describe current market performance, and this project is not a live dashboard.

## Tools and technologies

- Python
- pandas and NumPy for cleaning and analysis
- Matplotlib and Seaborn for charts
- Jupyter Notebook

Versions are listed in [`requirements.txt`](requirements.txt).

## Repository structure

```text
.
├── data/
│   ├── raw/superstore.csv
│   └── processed/cleaned_sales_data.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_eda.ipynb
├── outputs/
│   ├── figures/                  # PNG charts
│   └── insights/
│       └── 03_business_insights.ipynb   # older summary, not part of the workflow
├── reports/
│   └── summary_tables/           # CSV summaries
├── .gitignore
├── README.md
└── requirements.txt
```

## Data preparation and cleaning

[`01_data_cleaning.ipynb`](notebooks/01_data_cleaning.ipynb) profiles the raw data before changing it, then validates the result.

| Step | What was done |
|---|---|
| Text encoding | Confirmed the raw file reads cleanly as UTF-8, preserving international names |
| Redundant column | Removed `记录数` ("number of records"), which held the value 1 on every row |
| Headers | Standardised to lowercase `snake_case` |
| Data types | Parsed order and ship dates, stored money fields as decimals and identifiers as text |
| Missing values | None found in the raw data |
| Duplicates | No fully duplicated rows. 38 repeated order ID and product ID pairs (76 rows) were reviewed and kept |
| Date logic | No unreadable dates and no shipment dated before its order |
| Derived field | Added `profit_margin` (profit ÷ sales) for each row |
| Export | Saved the cleaned CSV, reloaded it and checked its shape and columns |

**No rows were removed.** The cleaned data has one missing value: the margin for the single row with zero sales, where a margin cannot be calculated.

## Analytical methodology

[`02_eda.ipynb`](notebooks/02_eda.ipynb) works at three levels:

- **Transaction lines** for sales, profit, products and discounts.
- **Analytical orders** for average order value and delivery performance.
- **Customer IDs** for concentration and repeat purchasing.

It covers annual and monthly trends, market, region and country comparisons, category and product profitability, discount bands, customer and segment analysis (including recency, frequency and spend measures), and shipping performance. Margins for any group are calculated as total profit ÷ total sales, not as an average of row margins.

### Counting orders correctly

The original order ID is not unique to one order: 659 IDs are shared by more than one customer and order date. Counting IDs alone would merge separate purchases.

| Level | Definition | Count |
|---|---|---|
| Transaction line | One row in the data | 51,290 |
| Original order ID | Distinct values of `order_id` as supplied | 25,035 |
| Analytical order | Order ID + customer ID + order date (`order_key`) | 25,754 |

Within each analytical order, ship date, shipping mode, priority, segment and market are consistent. `order_key` is used for the headline order count, average order value, average profit per order and shipping analysis. All order counts in this README and the exported tables use it. Counts by year, market, segment and shipping mode each add up to 25,754.

Repeat purchasing: 91.3% of customer IDs placed more than one analytical order.

## Key business insights

### 1. Growth was strong, with a fairly steady margin

Sales rose from $2.26 million in 2011 to $4.30 million in 2014 (+90%), and profit from $249,000 to $504,000 (+103%). Annual margin was 11.0%, 11.5%, 11.9% and 11.7% from 2011 to 2014. Growth added profit mainly through volume rather than a large change in margin.

![Annual sales, profit and margin](outputs/figures/annual_sales_trend.png)

### 2. Discounts above 20% coincide with losses

| Discount band | Order lines | Sales | Profit | Margin |
|---|---|---|---|---|
| No discount | 29,009 | $6,992,734 | $1,770,695 | 25.3% |
| Above 0% to 20% | 10,953 | $3,719,929 | $511,444 | 13.7% |
| Above 20% to 40% | 4,367 | $1,083,907 | -$187,271 | -17.3% |
| Above 40% | 6,961 | $846,335 | -$627,411 | -74.1% |

The two highest bands hold 22% of order lines and 15% of sales, and lost about $815,000 between them. This is an association: product mix and market may also contribute.

![Profit and margin by discount band](outputs/figures/discount_profitability.png)

### 3. Tables is the only loss-making subcategory

Tables generated $757,034 in sales and lost $64,083 (-8.5% margin). Its loss-making lines carried an average discount of 43%. Furniture as a whole earned a 6.9% margin, about half that of Technology (14.0%) and Office Supplies (13.7%). At product level, 3,033 of 10,768 product ID and name combinations had a net loss over the period.

![Profit by subcategory](outputs/figures/subcategory_profitability.png)

### 4. EMEA converts sales to profit poorly

APAC led with $3.59 million in sales and $436,000 in profit. EMEA earned a 5.4% margin on $806,184 of sales, under half the 11.6% overall figure. Canada had the highest margin (26.6%) on a small base of $66,932.

![Sales and profit by market](outputs/figures/market_profitability.png)

### 5. Some countries lose substantial amounts

| Country | Sales | Profit |
|---|---|---|
| Turkey | $108,524 | -$98,447 |
| Netherlands | $77,520 | -$41,070 |
| Honduras | $90,137 | -$29,482 |
| Philippines | $183,433 | -$16,128 |

In Turkey the loss was close to the value of sales. These country results are not visible from market totals alone.

### 6. Sales peak late in the year

Across the four years combined, November and December produced about 25% of sales. September was the next strongest month, and February was the weakest. This pattern matters for stock, staffing and cash-flow planning.

### 7. Faster shipping costs far more relative to sales

| Shipping mode | Orders | Average delivery days | Shipping cost as share of sales |
|---|---|---|---|
| Standard Class | 15,412 | 5.0 | 8.1% |
| Second Class | 5,146 | 3.2 | 12.2% |
| First Class | 3,847 | 2.2 | 16.8% |
| Same Day | 1,349 | 0.04 | 17.4% |

Recorded profit margins were similar across modes (11.4% to 11.8%). The data does not show how shipping cost is charged or whether it is already deducted from profit.

![Delivery time and shipping cost by mode](outputs/figures/shipping_analysis.png)

### 8. High sales do not guarantee a profitable customer

The top 10% of customer IDs produced 31.3% of sales. The highest-selling ID, with $25,042 in sales, made a net loss of $1,981. By contrast, the three segments behaved alike: margins of 11.5% to 12.0% and average order values of $489 to $495.

## Business recommendations

| Recommendation | Evidence | How to judge it |
|---|---|---|
| Require approval for discounts above 20%, after trialling the rule in selected categories or markets | Both bands above 20% lost money | Compare profit, margin and sales volume with a similar group that keeps current pricing |
| Review Tables pricing and discounting line by line before further promotions | $64,083 net loss; 43% average discount on loss lines | Tables margin returns above zero without an unacceptable fall in sales |
| Investigate Turkey, the Netherlands and Honduras first: pricing, discounts and cost to serve | Combined loss of about $169,000 | Set a country-level margin target and a date to decide whether to reprice, restrict or withdraw |
| Diagnose EMEA before investing in its growth | 5.4% margin against 11.6% overall | Identify the countries and products behind the gap |
| Plan inventory and capacity ahead of September and November–December | Late-year sales peak | Track stock availability and delivery times in peak months |
| Confirm how shipping charges are recovered, then review pricing of First Class and Same Day | Cost is about 17% of sales, against 8% for Standard Class | Shipping cost net of any customer charge, by mode |
| Manage large accounts by profit as well as sales | The top-selling customer ID made a loss | Add profit and discount level to account reviews |

## Project deliverables

### Notebooks

- [Data cleaning](notebooks/01_data_cleaning.ipynb)
- [Exploratory data analysis](notebooks/02_eda.ipynb)

### Summary tables

| File in `reports/summary_tables/` | Purpose |
|---|---|
| [`annual_performance_summary.csv`](reports/summary_tables/annual_performance_summary.csv) | Yearly sales, profit, margin and growth |
| [`market_performance_summary.csv`](reports/summary_tables/market_performance_summary.csv) | Sales, profit and margin by market |
| [`discount_band_summary.csv`](reports/summary_tables/discount_band_summary.csv) | Performance by discount level |
| [`subcategory_performance.csv`](reports/summary_tables/subcategory_performance.csv) | Sales, profit and margin by product subcategory |
| [`segment_performance_summary.csv`](reports/summary_tables/segment_performance_summary.csv) | Segment comparison, including average order value |
| [`shipping_performance_summary.csv`](reports/summary_tables/shipping_performance_summary.csv) | Delivery time and shipping cost by mode |

Order counts and average order value in these tables use [analytical orders](#counting-orders-correctly).

### Charts

Charts generated by the current analysis:

- [Annual trend](outputs/figures/annual_sales_trend.png)
- [Monthly trend](outputs/figures/monthly_sales_trend.png)
- [Category performance](outputs/figures/category_performance.png)
- [Subcategory profitability](outputs/figures/subcategory_profitability.png)
- [Discount profitability](outputs/figures/discount_profitability.png)
- [Market profitability](outputs/figures/market_profitability.png)
- [Top customers](outputs/figures/top_customers.png)
- [Shipping analysis](outputs/figures/shipping_analysis.png)

### Older files

[`03_business_insights.ipynb`](outputs/insights/03_business_insights.ipynb) is a text-only summary from an earlier version of the project. It has no code, and some of its statements, such as recurring January dips as the main seasonal weakness, are not borne out by the current analysis. The charts `profit_by_category.png`, `profit_by_region.png`, `sales_by_region.png`, `sales_vs_profit.png` and `top_losses.png` are also from earlier work and are not generated by the current notebooks. Refer to Notebook 02 and this README for current results.

## How to run the project

You need Git and Python. Both notebooks were run from a fresh clone on Linux with Python 3.12 and the versions in [`requirements.txt`](requirements.txt). The raw data is included in the repository.

**1. Clone the repository**

```bash
git clone https://github.com/AnundaTheScientist/Sales-Business-Analysis-Global-Superstore-dataset-.git
cd Sales-Business-Analysis-Global-Superstore-dataset-
```

**2. Create and activate a virtual environment**

Linux or macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run Notebook 01, then Notebook 02**

```bash
jupyter nbconvert --to notebook --execute notebooks/01_data_cleaning.ipynb --output-dir executed
jupyter nbconvert --to notebook --execute notebooks/02_eda.ipynb --output-dir executed
```

The executed copies are saved in `executed/`. Notebook 01 rewrites the cleaned CSV, and Notebook 02 rewrites the current charts and summary tables. To work interactively instead, start `jupyter notebook` and use "Run All" in the same order.

## Limitations

- **Historical data.** Results cover 2011–2014 only.
- **Unverified source and licence.** The repository does not establish where the data came from or whether it may be redistributed.
- **Unverified currency.** The dollar sign follows the notebooks' display convention. The data has no currency field.
- **No causal proof.** Discount, market and shipping comparisons are observational.
- **Limited cost detail.** There is no product cost breakdown or definition of how profit is calculated.
- **No returns data.** Returns and their effect on profit are not analysed.
- **Rounded sales.** Sales values in the raw file are whole numbers, which affects margins on very small transactions.
- **Customer identity.** The 4,873 customer IDs correspond to only 795 distinct customer names. One name often has several IDs, so customer-level results describe IDs, not necessarily people.

## Conclusion

The analysis shows a growing business whose profit is held back by identifiable areas: heavily discounted lines, Tables, and a set of loss-making countries. It demonstrates data quality auditing, correction of an order-counting problem, business performance analysis, and the translation of results into actions that can be tested.
