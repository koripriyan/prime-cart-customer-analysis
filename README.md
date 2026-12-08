# Prime Cart – Customer Session Analysis

## 1. Project Overview
This project analyzes customer shopping sessions to understand purchasing behavior, conversion rates, cart abandonment, and revenue performance.

The objective is to identify patterns in customer activity and provide useful business insights through SQL analysis and an interactive Power BI dashboard.

## 2. Tools and Technologies
- Microsoft Excel – Dataset inspection and initial cleaning
- SQL Server (SSMS) – Data validation and SQL analysis
- Power BI Desktop – Interactive dashboard development
- DAX – KPI calculations and measures

## 3. Dataset Description
The dataset contains customer shopping session information.

**Original dataset:** 1,000 rows and 10 columns  
**Final cleaned dataset:** 985 rows

Key columns include:
- Session_Date
- Prime_Member_Status
- Device_Type
- Traffic_Source
- Session_Duration_Mins
- Items_in_Cart
- Total_Cart_Value
- Drop_off_Stage

## 4. Data Cleaning
- Identified and removed 15 duplicate records.
- Validated missing and unusual cart values.
- Checked negative cart values and unusually high values.
- Created a cleaned dataset for analysis.

## 5. Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Sessions | 985 |
| Successful Purchases | 332 |
| Total Revenue | 74,307.90 |
| Conversion Rate | 33.71% |
| Abandonment Rate | 66.29% |
| Average Cart Value | 230.06 |

## 6. Power BI Dashboard
The interactive dashboard includes:
- KPI cards for overall business performance.
- Successful purchases by Prime Membership.
- Revenue by Device Type.
- Sessions by Traffic Source.
- Sessions by Drop-off Stage.
- Interactive slicers for Prime Membership, Device Type, and Traffic Source.

## 7. Business Insights
The dashboard helps analyze:
- Differences in purchasing behavior between Prime and Non-Prime customers.
- Revenue contribution across device types.
- Traffic sources generating customer sessions.
- Stages where customers abandon their shopping sessions.

## 8. Skills Demonstrated
- Data Cleaning
- SQL Queries and Data Validation
- Data Analysis
- DAX Measures
- Power BI Dashboard Development
- Business Intelligence and Reporting

## 9. Project Outcome
Developed an interactive Power BI dashboard to analyze customer shopping sessions, measure conversion performance, and explore purchasing patterns.

## 10. Dashboard Preview
![Prime Cart Dashboard](./Prime_Cart_Dashboard.png)
