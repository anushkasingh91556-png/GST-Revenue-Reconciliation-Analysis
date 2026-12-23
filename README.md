# GST Revenue Reconciliation Analysis (July 2017 – March 2026)

MBA Applied Finance 2026 | Generative AI & Data Analytics | Final Capstone

## 1. Project overview
This project studies 105 months of Indian GST collections (July 2017 to March 2026). It shows how collections have grown, how much comes from domestic supply versus imports, and whether the reported figures reconcile.

**Decision owner:** Finance Manager.

## 2. Objectives
1. Describe how monthly gross GST collection has moved over nine years.
2. Compare financial years (note: 2017-18 has only 9 months).
3. Compare the domestic and import components.
4. Check data quality (missing values, duplicates, zeros, outliers).
5. Reconcile Domestic + Import against the reported Gross total.

## 3. Verified data source
- GSTN, *9 Years of GST: A Statistical Report on the Completion of Nine Years of GST (2017-2026)*
- https://tutorial.gst.gov.in/offlineutilities/gst_statistics/9YearsReport.pdf
- Figures are in Rs crore. Monthly values were taken from the report's payment tables (pages 17-25).

> TODO (you): open the PDF, check 3-4 numbers by hand (e.g. FY 2025-26 total) and note the page numbers here.

## 4. NotebookLM
Link (Anyone with the link, Viewer): https://notebook.google.com/notebook/4addab27-10c2-4911-bb4d-2c93f70aa421

## 5. Tools used
- Google Colab, Python (pandas, numpy, matplotlib, seaborn)
- NotebookLM for source-grounded research
- AI assistant for code drafting and explanation (see Prompt Engineering Log)
- GitHub for version control

## 6. Repository contents
| File | Purpose |
|---|---|
| `GST_Revenue_Reconciliation.ipynb` | Full analysis notebook |
| `GST_Monthly_Collections_105_Rows_GSTN_Report.csv` | Source dataset (105 rows, 18 columns) |
| `GST_Analysis_Prepared.csv` | Cleaned dataset used for analysis |
| `GST_Financial_Year_Summary.csv` | Financial-year totals |
| `GST_Revenue_Dashboard.png` | Four-panel dashboard |
| `Prompt_Engineering_Log` | Group prompt log |

## 7. Key findings
- Dataset is clean: 105 rows, 0 missing values, 0 duplicates; one genuine zero in `Cess_Domestic`.
- Total gross collection: Rs 14,131,771 crore (Domestic 10,584,015; Import 3,547,756).
- Average month Rs 134,588 crore; median Rs 131,526 crore.
- Annual gross rose from Rs 1,177,370 crore (2018-19) to Rs 2,331,818 crore (2025-26), almost double.
- FY 2020-21 dipped to Rs 1,136,800 crore (below 2019-20), the COVID-19 year.
- Highest month: April 2025 (Rs 236,716 crore). Lowest: July 2017 (Rs 21,572 crore, first partial month).
- No month crosses the IQR outlier boundary (Rs 285,392 crore).
- Domestic + Import matches Gross within Rs 4 crore in every month (rounding).

## 8. Recommendations
- Use full-year, 12-month years for comparison; treat 2017-18 separately.
- Plan monthly collection targets using the recent upward trend, with a cushion for March/April seasonality.
- Review the domestic share regularly, since it carries about three quarters of collections.
- Keep a reconciliation check (Domestic + Import vs Gross) in every future refresh.

## 9. Individual contribution
> TODO (you): write 3-4 lines in your own words: which steps you ran, what you checked, what you wrote.

## 10. Skills acquired
> TODO (you): in your own words, e.g. data cleaning in pandas, IQR outlier check, reading charts, using AI with verification, GitHub basics.

## 11. AI-use declaration
See the Prompt Engineering Log. AI helped with drafting code; all outputs were checked against the source report.
