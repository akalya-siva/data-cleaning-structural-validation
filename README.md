# Data Cleaning & Structural Validation

A reproducible data cleaning, format standardization, and structural validation project built with **Python** and **Pandas** on an e-commerce retail orders dataset (`retail_orders_raw.csv`).

---

## Project Structure

```text
Data-Cleaning-Project/
├── retail_orders_raw.csv    # Original raw dataset (read-only, never modified)
├── data_cleaning.ipynb      # Executed Jupyter Notebook with full profiling, cleaning & validation
├── retail_orders_clean.csv  # Final cleaned and validated dataset
├── cleaning_log.csv         # Programmatically generated audit log of every cleaning rule
├── validation_report.txt    # Before-and-after metrics and automated validation report
└── README.md                # Project documentation
```

---

## Dataset Source

- **File:** `retail_orders_raw.csv`
- **Size:** 128,975 rows × 24 columns (~65.7 MB)
- **Domain:** Indian e-commerce apparel retail orders (March 31, 2022 – June 29, 2022), containing order IDs, order dates, fulfillment/courier statuses, SKU/style/category/size product attributes, quantities, INR order amounts, shipping destinations, promotions, and B2B indicators.

---

## Tools & Environment

- **Python** 3.13
- **Pandas** (`pandas`) for data profiling, transformation, and validation
- **Jupyter Notebook / nbconvert** (`jupyter`, `nbconvert`, `nbformat`, `ipykernel`) for reproducible execution

---

## Summary of Data Profiling & Cleaning Steps

1. **Raw File Verification & Profiling (`data_cleaning.ipynb` Sections 1–2):**
   - Verified `retail_orders_raw.csv` exists with 128,975 rows (>= 500 required) and 24 columns.
   - Profiled column data types, 210,495 missing cells, 6 exact duplicate order records (masked by the `index` column), unique value counts, and summary statistics.

2. **Structural Cleanup & Deduplication (`data_cleaning.ipynb` Section 4):**
   - Dropped export artifact column `Unnamed: 22` (contained only `False` and `NaN`).
   - Dropped redundant row counter `index`.
   - Fixed trailing whitespace in `'Sales Channel '` and standardized all 22 headers to `snake_case`.
   - Removed **6** exact duplicate order-line records.

3. **Column-by-Column Missing Value Handling (`data_cleaning.ipynb` Section 5):**
   - **`ship_city`, `ship_state`, `ship_postal_code`, `ship_country` (33 rows):** **Dropped** rows missing all four address fields simultaneously (~0.03% of data).
   - **`fulfilled_by` (89,672 rows):** **Filled** with `'Amazon Fulfilled'` (100% of nulls correspond to `fulfilment == 'Amazon'`, whereas `Merchant` uses `'Easy Ship'`).
   - **`promotion_ids` (49,142 rows):** **Flagged** with `has_promotion` and **filled** with `'No Promotion'`.
   - **`courier_status` (6,869 rows):** **Flagged** with `is_courier_status_missing` and **filled** `'Not Applicable'` for `Cancelled` orders and `'Unknown'` for remaining unrecorded entries.
   - **`currency` (7,790 rows):** **Filled** with `'INR'` (all orders are domestic Indian orders in INR).
   - **`amount` (7,790 rows):** **Flagged** with `is_amount_missing` and **filled** with `0.0` so unpriced cancelled/Non-Amazon rows remain identifiable without leaving nulls.

4. **Format Standardization (`data_cleaning.ipynb` Section 6):**
   - **Dates:** Parsed `MM-DD-YY` strings into `datetime64` (exported as ISO `YYYY-MM-DD`).
   - **Text Case & Whitespace:** Trimmed extra spaces and applied Title Case to `category` (`'kurta'` -> `'Kurta'`), `ship_city`, and `ship_state`.
   - **Spelling Variations:** Standardized state abbreviations, typos, and historical names (e.g., `RJ`/`Rajshthan`/`Rajsthan` -> `Rajasthan`, `PB`/`Punjab/Mohali/Zirakpur` -> `Punjab`, `NL` -> `Nagaland`, `AR` -> `Arunachal Pradesh`, `Orissa` -> `Odisha`, `Pondicherry` -> `Puducherry`, `New Delhi` -> `Delhi`), reducing `ship_state` from 69 raw values to 37 clean values. Unified major city aliases (`Bangalore` -> `Bengaluru`, `Gurgaon` -> `Gurugram`, `Calcutta` -> `Kolkata`, `Trivandrum` -> `Thiruvananthapuram`, etc.).
   - **Units:** Standardized garment size `'XXL'` to `'2XL'` to align with `'3XL'`–`'6XL'`.
   - **Numeric Formats:** Formatted `ship_postal_code` as 6-digit zero-padded strings (removing `.0`), rounded `amount` to 2 decimals (`float64`), and enforced `qty` (`int64`) and `b2b` (`bool`).

5. **Before vs. After Validation Results (`validation_report.txt`):**
   - **Rows:** `128,975` -> `128,936`
   - **Columns:** `24` -> `25` (22 cleaned columns + 3 boolean audit flags)
   - **Exact Duplicates:** `6` -> `0`
   - **Missing Cells:** `210,495` -> `0`
   - **All 5 Structural Validation Checks:** Passed (no duplicates, no unexplained nulls, valid dtypes, valid numeric ranges, valid dates from `2022-03-31` to `2022-06-29`).

---

## How to Run the Notebook

1. Ensure Python 3 and required packages are installed:
   ```bash
   pip install pandas jupyter nbconvert ipykernel
   ```
2. Open the project folder and launch Jupyter, or run the notebook headlessly from the terminal:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace data_cleaning.ipynb
   ```
3. Executing the notebook reads `retail_orders_raw.csv` (without modifying it) and regenerates `retail_orders_clean.csv`, `cleaning_log.csv`, and `validation_report.txt`.

---

## Dataset Download

The original retail orders dataset (65.7 MB) is stored in Google Drive.

**Raw Dataset:**

[Download retail_orders_raw.csv](https://drive.google.com/file/d/1OjNSIDMVnSWpNsBB_56fLIZ1-luAPlXQ/view?usp=sharing)

This dataset is used for data profiling, cleaning, and structural validation.
**Cleaned Dataset:**

[Download retail_orders_clean.csv](https://drive.google.com/file/d/1uZPenjeJnP788KVzyM2UV7z4HUjfaza6/view?usp=sharing)

**Validation Report:**

[View validation_report.txt](https://drive.google.com/file/d/1O1Y2apP986aukrqwrI4pQWlLoKx05s6q/view?usp=sharing)

