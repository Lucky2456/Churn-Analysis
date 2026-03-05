# Churn-Analysis
User Churn Anlaysis of a Music Streaming App.


📊 Churn Analysis Dashboard

A Power BI dashboard built to analyze customer churn patterns, identify retention risks, and support data-driven decisions for subscription-based platforms.

This project visualizes churn trends across demographics, devices, networks, and subscription plans to help businesses understand why users leave and where improvements can be made.

🚀 Project Overview

Customer churn is a critical metric for subscription businesses. High churn directly impacts revenue, customer lifetime value, and growth.

This dashboard provides a comprehensive view of:

Total users and churn rate

User engagement and retention

Demographic churn analysis

Platform and network-based churn patterns

Subscription plan performance

The goal is to identify churn drivers and help organizations improve customer retention strategies.

📊 Key KPIs
Metric	Value
Total Users	4600
Churned Users	1412
Active Users	3188
Churn Rate	30.70%

These KPIs provide a quick overview of overall platform performance and churn health.

📈 Dashboard Features
Payment Method Analysis

Users can filter churn behavior based on payment methods:

Auto Debit

UPI

Card

Wallet

This helps identify whether certain payment methods correlate with higher churn rates.

Auto Renewal Analysis

Users are segmented based on subscription renewal settings:

Auto Renewal Enabled

Auto Renewal Disabled

This allows analysis of how auto-renewal impacts retention.

Churn % by Device

Analyzes churn distribution across platforms:

Android

Web

iOS

This helps detect platform-specific user experience issues.

Churn % by Buffering Time

Measures churn based on streaming performance.

Buffer Time	Churn %
0–1 sec	31.71%
1–2 sec	29.92%
2–3 sec	31.26%
3–4 sec	31.44%
4+ sec	29.01%

Performance metrics like buffering time help evaluate service quality impact on churn.

Gender Based Churn Analysis
Gender	Active Users	Churned Users
Male	  897	2020
Female	515	1168

Provides insight into demographic engagement patterns.

Age Group Churn Analysis
Age Group	Active	Churned
18–25	     389	    841
26–35	     350	    796 
36–45	     315	    726
46+	       358	    825

Helps identify high churn segments across age groups.

User Count and Churn Rate by Genre

Analyzes user engagement across music genres:

Rock

Pop

Hip Hop

Classical

Jazz

EDM

This helps understand content preference vs churn behavior.

Churn % by Network Type

Network types analyzed:

5G

WiFi

4G

Used to evaluate whether connectivity quality affects churn.

Subscription Plan Churn Trends
Plan	Current Churn	Previous Churn	Change
Free	  0.29	0.27	+0.01
Family	0.33	0.32	+0.01
Premium	0.31	0.33	-0.02

Shows plan-level churn movement over time.

🛠 Tools & Technologies

Power BI – Dashboard development and visualization

SQL – Data extraction and transformation

DAX – KPI and calculated measures

Excel / CSV – Dataset storage

📂 Project Structure
Churn-Analysis-Dashboard
│
├── data
│   └── churn_dataset.csv
│
├── dashboard
│   └── churn_dashboard.pbix
│
├── images
│   └── dashboard_preview.png
│
└── README.md
📊 Key Insights

Free and Family subscription plans show higher churn trends

Male users have higher churn counts than female users

Younger users show higher engagement but also churn risk

Device-based churn is relatively evenly distributed

Network connectivity has moderate influence on churn

🚀 Future Improvements

Possible enhancements for this project:

Machine learning churn prediction model

Customer Lifetime Value (CLV) analysis

Cohort retention analysis

Integration with live SQL database

A/B testing experiments for churn reduction

📌 Business Use Cases

This dashboard can help:

Product teams improve platform experience

Marketing teams design retention campaigns

Data teams monitor churn KPIs

Executives track subscription performance

👨‍💻 Author

Laxman Kirti M

Data Analyst
Skills: SQL • Power BI • Python • Tableau • Excel 
