# Online Shopper Purchase Analysis

## Project Overview

This project analyzes online shopping behavior using Python and Power BI. The analysis explores purchase rates, browsing patterns, time spent on the website, bounce rates, and operating system usage.

## Tools Used

- **Python:** Data analysis and visualization
- **Pandas:** Data cleaning and calculations
- **Matplotlib:** Charts and distributions
- **Power BI:** Interactive dashboard
- **Excel:** Original dataset

## Dataset

The dataset contains **12,330 shopping sessions** and **18 original columns**.

Key variables include:

- Administrative pages visited
- Informational pages visited
- Product related pages visited
- Time spent on each page category
- Bounce rates
- Operating systems
- Purchase status (`Revenue`)

The `Revenue` field indicates whether a purchase occurred. It does not represent a monetary amount.

## Key Findings

| Metric | Result |
|---|---:|
| Total sessions | 12,330 |
| Sessions with purchases | 1,908 |
| Purchase rate | 15.47% |
| Average recorded browsing time | 21.83 minutes |
| Average product pages visited | 31.73 |
| Average administrative pages visited | 2.32 |
| Average informational pages visited | 0.50 |
| Bounce rate and purchase correlation | -0.1507 |
| Most common operating system | OS 2 |

### Insights

- Product pages received the most visits on average.
- Higher bounce rates had a weak negative correlation with purchase status.
- OS 2 accounted for approximately 53.5% of sessions.
- Page visit counts were right skewed, with a small number of sessions recording unusually high counts.

## Project Structure

```text
online-shopper-purchase-analysis/
│
├── Datasets/
├── Python/
├── Power BI/
├── Screenshot/
└── README.md
```

## Power BI Dashboard

The dashboard presents:

- Purchase rate
- Average browsing time
- Average pages visited by category
- Purchase rate by bounce rate band
- Session counts by operating system

The dashboard screenshot is available in the `Screenshot` folder.

## How to Run

### Python

1. Open the notebook in the `Python` folder using Jupyter Notebook.
2. Install the required libraries.

```bash
pip install pandas openpyxl matplotlib
```

3. Update the dataset file path in the notebook to match your local folder.
4. Run the notebook cells in order.

### Power BI

1. Open the `.pbix` file in Power BI Desktop.
2. Update the data source path if prompted.
3. Refresh the data and explore the report.

## Analysis Notes

Average browsing time is calculated by adding the administrative, informational, and product related duration fields for each session. This measures recorded time in those categories.

Operating systems are represented by numeric codes. The analysis retains these codes because the dataset does not provide system names.

Correlation describes an association and does not establish causation.

## Author

Varun Sarangi

Built using Python and Power BI.
