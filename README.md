# Telecom Mobile Phone Price Analysis

A Python data analysis project exploring how mobile phone specifications (RAM, battery power and features) relate to price, built with pandas and Matplotlib.

![Telecom dashboard](outputs/Telecom_Dashboard.png)

## Key findings

- **RAM is the strongest driver of price** (correlation 0.72), ahead of battery power (0.55).
- Phones with **12 GB RAM average 107.5K**, against **7.4K for 2 GB**; the three most expensive phones are the only 12 GB models.
- **6 GB phones average less than 4 GB phones** (25.9K vs 30.7K), so RAM alone does not set price.
- **90%** of phones have a touch screen and **84%** Wi-Fi, but only **54%** have Bluetooth.
- The **25K–50K** band is the largest group: **42%** of phones (21 of 50).

## Dataset

50 mobile phones, 17 columns (`data/Telecom_Dataset.csv`):

| Column | Meaning |
| --- | --- |
| PID | Phone ID |
| Blue, Wi_Fi, Tch_Scr, Ext_Mem | Bluetooth, Wi-Fi, touch screen, external memory (yes/no) |
| Px_h, Px_w | Screen resolution height and width (pixels) |
| Scr_h, Scr_w | Screen height and width |
| PC, FC | Primary (rear) and front camera (MP) |
| Int_Mem | Internal memory (GB) |
| Bty_Pwr | Battery power (mAh) |
| RAM | RAM (GB) |
| Depth, Weight | Phone depth and weight |
| Price | Price |

## Dashboard contents

1. **KPI cards:** total phones, average, lowest and highest price
2. **Average price by RAM:** bar chart
3. **Feature availability:** share of phones with each feature
4. **Phones by price band:** pie chart (Under 10K, 10K–25K, 25K–50K, 50K+)
5. **Battery power vs price:** scatter plot with trend line, bubble size showing RAM

## How to run

```bash
git clone https://github.com/<your-username>/telecom-price-analysis.git
cd telecom-price-analysis
pip install -r requirements.txt
python telecom_dashboard.py
```

The script prints the correlations and saves the dashboard to `outputs/` as PNG and PDF.

## Project structure

```
telecom-price-analysis/
├── data/
│   └── Telecom_Dataset.csv
├── outputs/
│   ├── Telecom_Dashboard.png
│   └── Telecom_Dashboard.pdf
├── telecom_dashboard.py
├── requirements.txt
└── README.md
```

## Tools

Python · pandas · NumPy · Matplotlib

Completed as part of the Unified Mentor Data Analyst Fellowship.
