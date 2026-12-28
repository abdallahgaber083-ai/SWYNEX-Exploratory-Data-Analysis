# SWYNEX — Exploratory Data Analysis (Task 2)

Exploratory analysis of the King County house-sales dataset, built for **Task 2 of the SWYNEX Technologies data-analytics internship**. It continues directly from Task 1 (Data Cleaning & Preparation) and uses the same cleaned dataset.

**Author:** Abdallah Gaber
**Dataset:** 21,613 house sales in King County, Washington, between 2 May 2014 and 27 May 2015, 21 columns.

---

## What's in the repo

| File | What it is |
| --- | --- |
| `SWYNEX_Exploratory_Data_Analysis.ipynb` | The full analysis, executed top to bottom with all outputs and charts |
| `charts/` | The ten charts as PNG files, ready to reuse |
| `kc_house_data.xlsx` | The cleaned dataset from Task 1 |
| `key_numbers.json` | Every figure quoted below, exported by the notebook |
| `requirements.txt` | What you need to re-run it |

## How the analysis is organised

1. **Data quality checks** — types, missing values, duplicate records, impossible values.
2. **What moves price** — correlations, then the categorical drivers (grade, view, waterfront, condition).
3. **Size** — living area vs price, and price per square foot by home size.
4. **Time** — monthly sales volume and median price.
5. **Geography** — zip-code spread and a price map of the county.
6. **Anomalies** — price outliers, impossible records, repeat sales.
7. **Renovation and age** — whether they carry a premium once size is held constant.

---

## Five insights

### 1. Grade drives price; the condition score does not

The King County grade (a 1–13 construction-quality score) is the strongest categorical driver in the data. Median sale price by grade:

| Grade | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- |
| Median price | $275,276 | $375,000 | $510,000 | $720,000 | $914,327 | $1,284,000 |

That is roughly **+35% per grade step**. The condition score, which is what sellers and listings usually talk about, has a correlation of just **0.04** with price: median $450,000 at condition 3 against $440,000 at condition 4. Buyers pay for construction quality and location, not for the condition label.

![Price by grade](charts/03_price_by_grade.png)

### 2. Waterfront and view carry the biggest percentage premiums

Only 163 of 21,613 sales (0.8%) are waterfront, and they sell for a median **$1,400,000 against $450,000** inland — **3.1x**. Per square foot the gap is 2.1x: **$519 vs $244**. View rating tells the same story: a view-4 home has a median of **$1,185,000** against **$432,500** for a view-0 home, a **2.7x** difference on 319 sales.

This is why a naive "median $/sqft × size" valuation gets the top of the market badly wrong.

![View and waterfront premiums](charts/05_view_waterfront_premium.png)

### 3. Bigger homes cost more, but less per square foot

Living area correlates **0.70** with price, the strongest numeric relationship in the dataset, and a simple linear fit adds about **$281 of sale price per extra square foot**. Price per square foot, though, is not flat:

| Home size (decile) | Median $/sqft |
| --- | --- |
| Smallest (~940 sqft) | **$322** |
| 1,910–2,400 sqft | **$222** |
| Largest (~3,760 sqft) | **$247** |

Small homes carry a scarcity premium (**-31%** from the smallest decile to the mid ones), mid-size homes are the cheapest per square foot, and the largest homes climb back up on luxury. The relationship is U-shaped, not linear.

![Size vs price](charts/04_size_price_relationship.png)

### 4. Sales are strongly seasonal; prices are not

Monthly volume runs from **978 sales in January to 2,414 in May**, a **2.5x** swing, with April, May, June and July all above 2,100 sales. Median price over the same 13 months stays in a narrow band: **$425,545 in February to $476,500 in April (+12%)**, and the annual median is $450,000 in 2014 against $450,500 in 2015.

Timing the market changes how many transactions happen far more than the price achieved. (May 2015 is a partial month — the data ends on 27 May with 646 sales.)

![Seasonality](charts/06_seasonality.png)

### 5. Location sets an 8x gap inside one county

Zip code 98039 (Medina) has a median sale price of **$1,892,500** on 50 sales; 98002 (Auburn) has **$235,000** on 199 sales — an **8.1x** gap in the same county and the same 13 months. Latitude alone correlates **0.31** with price: sales north of 47.6° have a median of **$550,000** against **$360,000** south of it.

A single county-wide average hides this completely, which is the main reason zip-code and location features matter in any model built on this data.

![Zip code spread](charts/07_zipcode_spread.png)

![Price map](charts/08_price_map.png)

---

## Anomalies and data-quality notes

- **Impossible records:** 13 homes with 0 bedrooms, 10 with 0 bathrooms, and one record with **33 bedrooms** in a 1,620 sqft house — a data-entry error for 3. One sale predates the year the house was built.
- **Missing values:** 2 of 21,613 rows are missing `sqft_above`.
- **Sentinel value:** `yr_renovated = 0` means "never renovated", not the year 0 — 20,699 rows (95.8%). The notebook converts it to a flag plus a real year column.
- **Price outliers:** 1,146 sales (5.3%) sit above Q3 + 1.5 IQR ($1,129,575) and account for **16.4% of total dollar volume**. They are real luxury sales, not errors, so they are kept.
- **Price-per-sqft outliers:** 52 sales above $726/sqft, almost all small homes at luxury prices.
- **Repeat sales:** 175 properties sold twice inside the 13 months, at a median **+55%** price change over a median of 178 days. 71% of those pairs rose more than 30%, which points to flips and renovations rather than market appreciation — worth excluding from any price-trend estimate.
- **Renovation premium is real but size-dependent:** within size quintiles, renovated homes sell 19–31% higher in the four larger quintiles, but not at all in the smallest one (-1%).

![Outliers](charts/09_outliers.png)

![Age and renovation](charts/10_age_renovation.png)

---

## Reproducing it

```bash
pip install -r requirements.txt
jupyter notebook SWYNEX_Exploratory_Data_Analysis.ipynb
```

The notebook writes every chart to `charts/` and the headline numbers to `key_numbers.json`, so the figures above can be re-checked without reading the prose.

**Tools:** Python 3.10, pandas, numpy, matplotlib.
