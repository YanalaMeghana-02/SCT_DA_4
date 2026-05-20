# SCT_DA_4
# SkillCraft Technologies Data Analyst Internship
# Task 4: Digital Marketing Campaign Optimization & Funnel Analysis

## Project Overview
This project focuses on a comprehensive **Diagnostic Analysis** of a digital marketing campaign dataset containing 8,000 unique records. The analysis was conducted entirely within **Google Colab** using Python to evaluate historical data, map the customer conversion journey, uncover engagement drivers, and deliver data-driven recommendations to maximize future Return on Investment (ROI).

---

## Deliverables Checklist
1. **`Digital_Marketing_Campaign.ipynb`**: The fully executed Google Colab Notebook containing the data cleaning pipeline, data visualizations, and printed insights.
2. **`cleaned_marketing_data.csv`**: The refined, high-integrity dataset exported directly from the Colab environment.
3. **`Executive Insights Report.pdf`**: A polished, 1-page business report summarizing the final metrics and strategic budget recommendations.

---

## Technical Workflow in Google Colab

### 1. Data Loading & Initial Audit
* Programmatically scanned and loaded the uploaded campaign dataset using `pandas`.
* Audited the dataset shape to confirm a baseline of **8,000 rows** and **20 tracking columns**.

### 2. Data Cleaning Pipeline
* Verified complete data integrity across all feature columns.
* Executed a structural duplicate row check to eliminate potential data skewing.
* Automated the export of the refined dataset using `df.to_csv('cleaned_marketing_data.csv', index=False)` directly into the Colab file explorer sidebar.

### 3. Visualizations & Analytical Insights
Using `matplotlib` and `seaborn`, the script visualizes two critical aspects of the customer journey:
* **Customer Conversion Funnel Analysis**: A horizontal bar chart mapping user volumes from initial touchpoints to ultimate conversions.
* **Behavioral Engagement Evaluation**: A bar chart comparing the platform dwell time (`TimeOnSite`) between converted and non-converted audiences.

---

## Key Performance Metrics Uncovered

* **Total Website Visits**: 198,013
* **Total Email Link Clicks**: 35,739
* **Total Final Conversions**: 7,012
* **Overall Conversion Rate**: 3.54%

### Core Findings
1. **The Middle-Funnel Bottleneck**: The sharpest user drop-off occurs immediately following the initial website visit, where only ~18% of traffic advances to interact with email marketing material. 
2. **The Engagement Factor**: The diagnostic charts prove that user dwell time heavily influences conversion status. Successful customers spend significantly more time on the platform (averaging **over 8 minutes**) compared to non-converting users (averaging **~6.5 minutes**).

---

## Strategic ROI Recommendations
* **Prioritize High-Engagement Content**: Allocate future marketing spend toward building deeper, interactive onsite content resources to extend user dwell time, as platform engagement directly correlates with higher conversion volumes.
* **Optimize Middle-Funnel Lead Capture**: Redirect budget to execute A/B testing on website email capture forms and email subject lines to minimize the 82% traffic loss observed right after the initial visit.
* **Efficiency-Driven Scaling**: Focusing budget on maximizing the value of current on-site traffic—rather than buying more raw, top-of-funnel traffic—will drastically lower acquisition costs and organically scale up **Return on Investment (ROI)**.

---

## Environment & Instructions
* **Platform**: Google Colab
* **Libraries Used**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `os`
* **Execution**: To replicate this analysis, open the `.ipynb` file in Google Colab, upload the raw marketing dataset to the sidebar file explorer, and select **Runtime > Run All**.

---
**Prepared by:** Yanala Meghana  
**Role:** Data Analyst Intern | SkillCraft Technologies 
