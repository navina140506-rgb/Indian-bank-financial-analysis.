# Comparative Financial Analysis of Indian Banks (FY23-FY25)

Interactive portfolio project based on standalone annual-report financials for **Federal Bank, HDFC Bank, ICICI Bank and State Bank of India (SBI)**.

## Project preview

Open `index.html` locally, or deploy this repository using **GitHub Pages**. The dashboard requires **no installs, API keys or backend**. It includes year and metric selectors, interactive comparisons, an FY23-FY25 trend plot and a table of all 9 ratios.

## Highlights (FY25)

- **ICICI Bank**: highest ROA (2.37%), ROE (17.92%) and NIM (4.25%); lowest cost-to-income ratio (38.64%) and NNPA (0.42%).
- **HDFC Bank**: lowest gross NPA ratio (1.33%) and highest capital adequacy ratio (19.55%).
- **Asset quality**: GNPA declined from FY23 to FY25 for Federal Bank, ICICI Bank and SBI, but increased at HDFC Bank from a low base.
- **Risk context**: all four banks saw lower NIM in FY25 than FY24, while HDFC Bank's FY24 comparison is affected by its HDFC Ltd. merger.

## Repository map

```text
index.html                         Interactive, self-contained GitHub Pages dashboard
data/bank_ratios.csv               Structured values extracted from the Excel Ratios sheet
 data/bank_ratios.json             The same ratio series as JSON
 documents/bank-ratio-comparison.xlsx  Original Excel workbook (formulas, workings and charts)
 documents/full-project-report.pdf     Original 19-page study
 documents/comparison-summary.pdf      Original one-page executive summary
 documents/linkedin-document-post.pdf Original two-page document post
LINKEDIN_CAPTION.md               Suggested LinkedIn caption
README.md                         This guide
```

## Publish as a live website (GitHub Pages)

1. Create a public GitHub repository named `indian-bank-financial-analysis`.
2. Upload **the contents of this folder**, including `index.html`, `data/` and `documents/`, to the repository root. Do not upload only the ZIP.
3. In the repository select **Settings → Pages**. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, then save.
4. After deployment, your live website is typically `https://YOUR-GITHUB-USERNAME.github.io/indian-bank-financial-analysis/`. Replace the username with your GitHub username; the URL does not exist until you publish the repository.
5. In LinkedIn, write a post and link to that live site and the repository. For a swipeable document post, attach `documents/linkedin-document-post.pdf` as a **document** instead.

## Methodology and source provenance

All dataset rows were exported from the **Ratios** worksheet of the supplied `Bank_Ratio_Comparison 1.xlsx`, including its stored calculated percentage values. These are *not live feeds*. Bank, year and metric labels have been preserved, and the original source workbook is retained. Full detailed methodology and annual-report page references are in `documents/full-project-report.pdf` and the workbook `Data` tab (`Notes_Page_No`). Sources are standalone annual reports for FY23, FY24 and FY25 from Federal Bank, HDFC Bank, ICICI Bank and SBI, as cited in the provided report. The dashboard expresses proportions as percentages.

**Limitations:** Derived ratios use simple opening/closing averages, so they may differ from bank-published figures. HDFC Bank merged with HDFC Ltd. on 1 July 2023, affecting FY24 comparability. Private/public-bank cost structures differ. Historical analysis only; not current financial information or investment advice.

**Before sharing:** The original full project report's cover page still has blank student name, register number, guide name and submission date fields. Update it if using for an academic submission. Give attribution to the original authors/data sources, and review the linked documents for any personal content before publishing publicly.
