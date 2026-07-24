# Enterprise-Fraud-Analytics
Project Overview
This project analyzes over 5 million banking transactions to identify suspicious financial activities, high-risk entities, payment patterns, and potential money laundering operations using Microsoft Fabric, SQL, and Power BI.

The dashboard enables financial institutions to monitor fraud trends, prioritize investigations, and make data-driven decisions.

Business Problem
Financial institutions process millions of transactions daily.
Without effective monitoring, suspicious transactions can remain undetected, increasing financial crime risks and regulatory penalties.

The objective of this project is to identify:
* High-risk banks
* High-risk customer entities
* Suspicious transaction patterns
* Business Problem

Tools Used
* Microsoft Fabric
* SQL
* Power BI
* DAX
* Data Modeling
* GitHub

Dataset
Enterprise Banking Transactions Dataset
Contains:
* 5 Million Transactions
* 497K Accounts
* 30K Banks

Main Fields
* Transaction Timestamp
* From Account
* To Account
* Amount Paid
* Currency
* Payment Format
* Laundering Flag
* Bank Name.

Executive Dashboard
![Executive Overview](screenshots/executive-overview.png)

KPIs
* Total Transactions
* Fraud Rate
* Total Amount Paid
* Total Laundering Transactions
* Unique Accounts
* Unique Banks

Key Insights
* Fraud rate remained below 1%, indicating suspicious activities are relatively rare but financially significant.
* Several Saudi Arabian banks recorded the highest fraud rates, suggesting concentrated risk.
* USD accounted for the highest number of laundering transactions.
* ACH payment format represented approximately 86% of suspicious transactions.
* A small number of entities accounted for a disproportionately high number of laundering activities.

  Fraud Investigation Dashboard

![Fraud Investigation Dashboard](screenshots/fraud-investigation.png)

KPIs
* Total Suspicious Transactions
* Total Suspicious Transaction Value
* Average Suspicious Transaction Amount
* Largest Suspicious Transaction

Key Insights
* Certain sender accounts repeatedly appeared in suspicious transactions.
* Large-value suspicious transactions were concentrated within a few currencies.
* ACH remained the dominant payment channel used for suspicious activities.
* Transaction-level investigation enables compliance teams to trace suspicious fund movements efficiently.

Business Recommendations
1. Increase Monitoring
Increase monitoring of banks consistently showing high fraud rates.

2. Strengthen AML Controls
Implement enhanced Anti-Money Laundering (AML) checks for ACH transactions due to their significant involvement.

3. Risk-Based Customer Monitoring
Continuously monitor high-risk entities using automated alert systems.

4. Large Transaction Alerts
Introduce real-time alerts for unusually large transactions exceeding predefined thresholds.

5. Currency-Based Monitoring
Increase monitoring of transactions involving currencies with higher laundering activity.

Skills Demonstrated
* Data Cleaning
* SQL View Creation
* Data Modeling
* DAX Measures
* Dashboard Design
* KPI Development
* Fraud Analytics
* Business Intelligence
* Storytelling with Data

Conclusion

This project demonstrates how Microsoft Fabric, SQL, and Power BI can be used to build an end-to-end fraud analytics solution. By combining data modeling, interactive dashboards, and business insights, the solution helps identify suspicious transactions, prioritize investigations, and support anti-money laundering (AML) efforts.
