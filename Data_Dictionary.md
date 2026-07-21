# 📖 Data Dictionary

## Overview

This document describes each field available in the Netflix Customer Churn dataset. It serves as a reference for understanding the data used throughout the analysis, SQL queries, Python exploration, and Power BI dashboard.

---

## Dataset Information

| Attribute | Details |
|------------|---------|
| Dataset Name | Netflix Customer Churn Dataset |
| Records | 5,000 |
| Features | 26 |
| File Format | Microsoft Excel (.xlsx) |
| Domain | Subscription Streaming Service |
| Purpose | Customer Churn Analysis |

---

## Column Definitions

| Column Name | Data Type | Description | Possible Values |
|--------------|-----------|-------------|-----------------|
| Customer_ID | Text | Unique customer identifier | NFX100001... |
| Age | Integer | Customer age | 18–65 |
| Gender | Text | Customer gender | Male, Female, Other |
| Country | Text | Customer's country | India, USA, UK, Canada, Australia, Germany, Brazil, Japan |
| Subscription_Plan | Text | Netflix subscription plan | Basic, Standard, Premium |
| Monthly_Fee | Decimal | Monthly subscription fee | Varies by plan |
| Payment_Method | Text | Customer payment method | Credit Card, Debit Card, UPI, PayPal |
| Auto_Renew | Text | Auto-renewal enabled | Yes, No |
| Join_Date | Date | Date customer joined Netflix | YYYY-MM-DD |
| Last_Login | Date | Customer's most recent login | YYYY-MM-DD |
| Account_Age_Months | Integer | Account age in months | 1+ |
| Monthly_Hours_Watched | Integer | Hours watched in one month | Numeric |
| Movies_Watched | Integer | Number of movies watched | Numeric |
| Shows_Watched | Integer | Number of TV shows watched | Numeric |
| Preferred_Genre | Text | Favorite content genre | Action, Comedy, Drama, Thriller, Sci-Fi, Romance, Documentary, Animation |
| Device_Type | Text | Primary streaming device | Smart TV, Mobile, Laptop, Tablet |
| Profiles | Integer | Number of user profiles | 1–5 |
| Customer_Satisfaction | Integer | Satisfaction rating | 1–5 |
| Support_Tickets | Integer | Support requests raised | 0–6 |
| Discount_Received_% | Integer | Discount percentage applied | 0, 5, 10, 15, 20 |
| Renewal_Count | Integer | Number of subscription renewals | Numeric |
| Monthly_Revenue | Decimal | Monthly revenue after discount | Currency |
| Customer_Lifetime_Value | Decimal | Estimated customer lifetime value | Currency |
| Churn_Risk | Integer | Predicted churn risk score | 0–100 |
| Churn_Reason | Text | Reason for cancellation | High Price, Low Usage, Technical Issues, Better Competitor, Content Availability, Other, N/A |
| Churn | Text | Customer churn status | Yes, No |
