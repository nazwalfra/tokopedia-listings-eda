# Tokopedia Listings Data Cleaning & Exploratory Data Analysis

An exploratory data analysis project on Tokopedia product listings to understand product performance, pricing patterns, seller distribution, and potential business opportunities.

## Project Overview

This project analyzes Tokopedia product listing data to identify patterns that can help sellers make more informed business decisions.

The analysis focuses on three main questions:

- Which product categories show promising sales performance?
- How are product price, rating, and sales related?
- Does seller location relate to product sales performance?

## Dataset

The dataset contains **29,519 product listings** with 9 original columns:

| Column | Description |
|---|---|
| Nama Produk | Product name |
| Nama Toko | Seller name |
| Lokasi Toko | Seller location |
| Terjual | Number of products sold |
| Jumlah Ulasan | Number of customer reviews |
| Rating | Product rating |
| Harga (IDR) | Product price in Indonesian Rupiah |
| Diskon (%) | Discount percentage |
| Produk URL | Product page URL |

After removing duplicate rows, the dataset contains **29,103 listings**.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning

The data cleaning process included:

- Identifying and removing 416 duplicate rows.
- Checking missing values across all columns.
- Replacing missing seller names with `Unknown` and missing locations with `Not Available`.
- Preserving missing values in sales and review counts instead of assuming they were zero.
- Converting sales and review count formats (such as `1rb+`, `250+`, and `1.1K`) into numeric values.
- Identifying potentially invalid prices below Rp1,000.
- Detecting price outliers using the Interquartile Range (IQR) method.
- Creating additional columns and flags to support further analysis.

## Exploratory Data Analysis

The analysis covers:

- Product price, rating, and sales distributions.
- Product category comparisons based on listing count, total sales, and estimated revenue.
- Price segment analysis (low, middle, and premium).
- Relationships between ratings, reviews, prices, discounts, and sales.
- Seller location distribution and geographic comparisons.

## Key Findings

1. **Seller concentration:** Approximately 69.2% of product listings came from sellers in the Jabodetabek area.

2. **Price and sales:** Lower-priced products generally showed higher sales, although premium beauty products also demonstrated strong demand.

3. **Rating is not everything:** Product ratings had a moderate negative correlation with sales (-0.45), while review counts had a positive correlation with sales (0.61).

4. **Category performance varies:** The automotive category generated the highest estimated revenue, while beauty products showed strong average sales performance.

5. **Location matters:** Seller locations showed differences in sales performance. However, the analysis identifies associations, not proof that location directly causes higher or lower sales.

## Business Recommendations

Based on the findings, three recommendations were developed:

- **Evaluate category opportunities:** Consider beauty and automotive products while assessing competition and listing density.
- **Develop pricing strategies:** Focus on affordable to mid-range products, while considering premium products in categories such as beauty.
- **Consider seller location:** Evaluate Jabodetabek, particularly Jakarta, as a potential distribution or inventory hub. Additional delivery incentives may be worth testing for sellers outside Java.

## Project Files

- `TokopediaListings.ipynb` — Notebook containing the data cleaning process and exploratory analysis.
- `Tokopedia_eda_report.pdf` — Project report.

## Notes

This project is an exploratory analysis based on product listing data. Estimated revenue is calculated using listed price multiplied by reported units sold, and should not be interpreted as verified seller revenue or profit.

The findings are observational and do not establish causal relationships.
