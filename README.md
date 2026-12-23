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

> Checked Apr 2025 (page 25), Apr 2020 (page 20) and the yearly totals (page 16) against the GSTN report; figures match the dataset.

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
| `GST_Revenue_Reconciliation1.ipynb` | Full analysis notebook |
| `GST_Monthly_Collections_105_Rows_GSTN_Report.csv` | Source dataset (105 rows, 18 columns) |
| `Prompt_Engineering_Log_Final.docx` | Group prompt log |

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
- Created the NotebookLM notebook, added the GSTN nine-year GST report as the source, and asked questions to cross-check figures (for example the FY 2020-21 fall in payments) against the Colab analysis.
- Checked selected figures in the dataset (Apr 2025, Apr 2020 and the yearly totals) against the GSTN report (pages 25, 20 and 16).
- Reviewed the Colab notebook step by step to understand the data checks (missing values, duplicates, IQR outliers) and the Domestic + Import reconciliation.
- Created the public GitHub repository and prepared the README, with the notebook, dataset and Prompt Engineering Log uploaded.

## 10. Skills acquired
- Data cleaning checks in pandas: missing values, duplicates, and the difference between zero and missing.
- Detecting outliers with the IQR method.
- Reading trend, bar, box and histogram charts, and spotting the COVID-19 dip in FY 2020-21.
- Reconciling Domestic + Import against Gross totals.
- Verifying AI output against an official source (the GSTN report) and cross-checking with NotebookLM.
- Using GitHub: creating a public repository, uploading files and writing a README.

## 11. AI-use declaration
See the Prompt Engineering Log. AI helped with drafting code; all outputs were checked against the source report.
