# DSA 1080A — Future Data Lab: E-commerce of the Future (Topic 09)

## Project Overview
An evidence-based data investigation analyzing online order volume, pricing, freight costs, and delivery lead times using Python, Pandas, and Matplotlib.

## Team Members & Roles
Member 1 (Group Leader): Het Patel — [USIU ID] | Project Lead, GitHub Maintainer & Foundations (`01_foundations.ipynb`)
* **Member 2:** [Full Name] — [USIU ID] | Data Profiling, Quality Audit & Data Dictionary (`02_exploration.ipynb`)
* **Member 3:** [Full Name] — [USIU ID] | Data Cleaning, Analytical Queries & Visualizations (`03_cleaning_analysis.ipynb` & `04_visualization.ipynb`)

## Problem Definition & Objectives
* **Target Users:** E-commerce operations managers, logistics planners, and sustainability analysts.
* **Overall Objective:** Evaluate how product categories, pricing, and shipping logistics influence order volume, delivery performance, and customer fulfillment.
* **Specific Objectives:**
  1. Identify top-performing product categories by order count and total sales revenue.
  2. Measure how freight costs and product weight/dimensions impact shipping efficiency.
  3. Analyze delivery lead times and order completion trends across different periods.
* **Research Questions:**
  1. Which product categories generate the highest order volume and total revenue?
  2. How do average item prices and freight costs vary across top product categories?
  3. What is the distribution of delivery times (from purchase to customer delivery)?
  4. How do product physical attributes (weight and dimensions) relate to freight charges?
  5. What monthly growth or seasonal patterns appear in e-commerce order volume?

## Dataset Provenance
* **Dataset Name:** Brazilian E-Commerce Public Dataset by Olist
* **Source URL:** https://kaggle.com
* **Creator / Owner:** Olist (published on Kaggle by `olistbr`)
* **License:** CC BY-NC-SA 4.0
* **Download Date:** November 13, 2026
* **Scale Validation:** Merging `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, and `olist_products_dataset.csv` produces **112,650 rows × 22 columns** (exceeding the mandatory 15,000 × 10 requirement).
* **Limitations:** Covers historical orders from 2016–2018 in Brazil; Portuguese category names require normalization, and direct eco-labels are not explicitly tagged in the raw schema.

## Repository Structure
```text
dsa1080a-future-data-lab/
├── data/
│   ├── raw/                  # Original Olist CSV files
│   └── processed/            # Cleaned dataset (Week 3)
├── notebooks/
│   ├── 01_foundations.ipynb
│   ├── 02_exploration.ipynb
│   ├── 03_cleaning_analysis.ipynb
│   └── 04_visualization.ipynb
├── visuals/                  # Exported Matplotlib PNGs (Week 4)
├── report/                   # Final PDF report (Week 5)
├── presentation/             # Final slides (Week 5)
├── docs/                     # Data dictionary & cleaning log
├── requirements.txt
└── README.md
```

## Setup & Execution
1. Create and activate virtual environment: `python -m venv venv`
2. Install dependencies: `pip install -r requirements.txt`
3. Run notebooks sequentially (`01` through `04`) using **Restart Kernel and Run All**.

## References & Acknowledgments
Official Pandas and Matplotlib documentation along with AI coding guidance were consulted for syntax verification and debugging. All data processing, analysis, and interpretations were executed and verified by our project team.
