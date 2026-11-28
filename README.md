Banking Analytics: SQL Server + Power BI

An end-to-end analytics project: a deliberately "dirty" banking dataset is built in SQL Server, flattened into one analysis table, cleaned in Power Query, and turned into a two-page Power BI dashboard with DAX measures. The findings are written up in a report and a presentation.

Author: Tanmay · Last updated: November 2026

Table of Contents
Project Overview
Repository Contents
Tech Stack
Data Model
Setup: How to Reproduce
Intentional Data-Quality Issues
Data Cleaning (SQL + Power Query)
KPIs and DAX Measures
Dashboard Pages
Key Findings
Known Limitations
Future Improvements
Project Overview
Item	Detail
Goal	Practise the full BI workflow: generate data, clean it, model it, visualise it, and turn it into recommendations
Database	Power_BI2 (SQL Server / SQL Express)
Source tables	Customers, Accounts, Transactions
Analysis table	CombinedBankingDataset (Transactions LEFT JOIN Accounts LEFT JOIN Customers)
Volume	~10,000 synthetic transactions
Dashboard	2 pages, 10 visuals
Outputs	Power BI template (.pbit), analyst report (.docx), slide deck (.pptx, 18 slides)
Repository Contents
File	Description
Power_BI_Banking_3.sql	Step 1. Creates the Power_BI2 database and the Customers, Accounts, Transactions tables. Date columns are VARCHAR on purpose to allow mixed formats
Power_BI_Banking_2.sql	Step 2. Inserts sample customers and accounts and generates 10,000 synthetic transactions containing dirty data
Power_BI_Banking_1.sql	Step 3. Standardises OpenDate, DateOfBirth and TransactionDate to MM/dd/yyyy using TRY_CONVERT + FORMAT
Power_BI_Banking.sql	Step 4. Builds CombinedBankingDataset by joining the three tables
Power_BI_Banking.pbit	Power BI template: Power Query steps, data model, DAX measures and report pages (no data included)
KPI-Description-Visual-DAXCalculatedColumnExample_Page_1.csv	KPI specs for Page 1: description, visual type, DAX example
KPI-Description-Visual-DAXCalculatedColumnExample_Page_2.csv	KPI specs for Page 2
Power_BI_Banking_all_Visualizations.pdf	Export of both dashboard pages
Banking_PowerBI_Project_Prompt.pdf	Reference blueprint: a fuller star-schema design, KPI set and DAX library (see Future Improvements)
Banking_Analytics_Report.docx	Written analyst report: findings, risks, 90-day roadmap
Banking_Analytics_Presentation.pptx	18-slide presentation of the same analysis

Run order: _3 → _2 → _1 → (base file) → open the .pbit.

Tech Stack
SQL Server 2019+ / SQL Server Express (T-SQL)
SQL Server Management Studio (SSMS)
Power BI Desktop (Power Query / M, DAX)
Data Model
Customers (1) ──< Accounts (1) ──< Transactions
   CustomerID        AccountID

The relationships are intentionally not enforced by foreign keys, so orphan records can be tested. CombinedBankingDataset is a flattened table built with LEFT JOINs, so every transaction is kept even when its account or customer is missing.

Tables

Table	Key columns
Customers	CustomerID, Name, Gender, DateOfBirth, Address, Email, Phone, AccountID
Accounts	AccountID, CustomerID, Type, OpenDate, Balance
Transactions	TransactionID, AccountID, TransactionDate, Type, Amount, Description, Currency
CombinedBankingDataset	All of the above, with Account_* and Transaction_* prefixes where names collide

Power BI model: one fact-style table (CombinedBankingDataset), a Measures Table for DAX, and auto date tables on TransactionDate, OpenDate and DateOfBirth.

Setup: How to Reproduce
Open SSMS and connect to your SQL Server instance.
Run Power_BI_Banking_3.sql to create the database and tables.
Run Power_BI_Banking_2.sql to load customers, accounts and 10,000 transactions.
Run Power_BI_Banking_1.sql to standardise the date columns.
Run Power_BI_Banking.sql to create CombinedBankingDataset.
Open Power_BI_Banking.pbit in Power BI Desktop.
When prompted, point the data source at your server. The template was built against LAPTOP-DG56I4JE\SQLEXPRESS, database Power_BI2. You can also change it later under Transform data → Data source settings.
Click Refresh.

The Transactions generator uses GETDATE(), so transaction dates fall in the 365 days before you run the script. Your charts will differ from the exported PDF.

Intentional Data-Quality Issues
Table	Issue
Customers	Mixed date formats (1980-11-04, 21-07-1975, 1989/02/20); NULL gender and email; empty-string address; inconsistent name casing (priya singh, NAdea KUmar)
Accounts	Inconsistent type casing (SAVINGS, current, Savings, CURRENT); mixed date formats; extreme negative balance (-157,874.40); orphan CustomerID = 99
Transactions	Mixed date formats (yyyy/MM/dd vs dd-MM-yyyy); DEBIT vs Credit casing; usd vs USD; ~5% orphan AccountID = 9999; NULL descriptions (2%); positive and negative outlier amounts; amounts whose sign conflicts with the transaction type; no primary key, so duplicates are possible
Data Cleaning (SQL + Power Query)

In SQL (Power_BI_Banking_1.sql)

Tries TRY_CONVERT with styles 101, 23, 111, 105 and 103 in turn and rewrites each date as MM/dd/yyyy.
Leaves a value unchanged when no style parses it.

In Power Query (inside the .pbit)

Step	Column	Action
Replace null → "Unknown"	Description, Name	Handles missing values
usd → USD	Currency	Standardises currency codes
CURRENT / current → Current	AccountType	Standardises account type
priya singh → Priya Singh	Name	Fixes name casing
Change type (locale en-US)	TransactionDate, DateOfBirth, OpenDate	Text → Date
Change type	Phone	Text → Whole number

Calculated columns: Customer Age (from DateOfBirth) and Customer Age Group (≤25, 26-35, 36-50, 51+).

KPIs and DAX Measures
Page 1: Transactions, Balances and Accounts
KPI	Visual	Measure (summary)
Transactions by Type	Pie chart	Count of Transactions (counts rows by TransactionType)
Monthly Transaction Amount	Area chart	CALCULATE(SUM(Amount), ALLEXCEPT(..., TransactionDate.[Month]))
Top N Customers by Transaction Value	Bar chart	SUM(Amount) by customer name
Total Balance by Account Type	Column chart	SUM(Balance) by AccountType
Inactive Accounts (last 90 days)	Line chart	Inactive Accounts: distinct accounts whose last transaction is before TODAY() - 90
Page 2: Customers and Accounts
KPI	Visual	Measure (summary)
Customer Gender Distribution	Donut chart	Customer Count by Gender = DISTINCTCOUNT(CustomerID)
Customers by Age Group	Treemap / column	Customer Age Group via SWITCH(TRUE(), ...)
Accounts by Account Type	Clustered bar	Account Count by Type
Monthly Transaction Balance	Area chart	CALCULATE(SUM(Balance), ALLEXCEPT(..., TransactionDate.[Month]))
Total Balance by Name	Bar chart	SUM(Balance) by Name

Full DAX examples are in the two KPI CSV files.

Dashboard Pages
Page 1: Inactive Accounts by Year and Month · Sum of Balance by AccountType · Sum of Amount by Name · Monthly Transaction Amount by Month · Count of Transactions by TransactionType
Page 2: Monthly Transaction Balance by Month · Total Balance by Name · Customer Age Group (treemap and column) · Customer Count by Gender

See Power_BI_Banking_all_Visualizations.pdf for the exported pages.

Key Findings

(Figures are read from the dashboard; see the report for derivations.)

Balanced activity: 5K debit and 5K credit transactions (50/50).
Seasonality: August is the peak (3.90M), December the low (0.74M). Q3 is the strongest quarter (about 9.49M), and H2 is about 12.5% above H1.
Persistent negative balance: the monthly transaction balance is negative in all 12 months (about -0.95M to -1.89M).
Concentration risk: one customer (Priya Singh, about -15.79M) accounts for virtually the entire negative Current-account balance.
Rising dormancy: inactive accounts rose from 2 to 5 and have eased only to 4.
Data gaps: blank genders, an "Unknown" customer holding a balance, and mismatched counts across visuals.

The full 90-day action roadmap (Stabilise → Optimise → Scale) is in Banking_Analytics_Report.docx.

Known Limitations

Worth fixing before presenting this as production-ready:

Measure definitions: Total Balance currently sums Amount, not Balance, and Count of Transactions counts Transaction_AccountID rather than TransactionID. Rename or redefine them to avoid confusion.
Repeated balances: because Balance is an account-level value repeated on every transaction row, SUM(Balance) is inflated by the number of transactions. Use the Accounts table (one row per account) or an AVERAGE/MAX per account.
Month-only grouping: monthly measures use ALLEXCEPT on the month, so they combine the same month across years.
TODAY() dependence: Inactive Accounts and Customer Age change with the refresh date.
Unresolved cleaning: duplicates, orphan IDs (9999, 99), outlier amounts and sign-vs-type mismatches are not yet cleaned or flagged in Power Query.
Phone type: converting Phone to Int64 drops leading zeros. Keep it as text.
Small master data: only 5 customers and 5 accounts, so customer-level visuals are thin.
Hard-coded server: the data source points at a local instance.
Future Improvements
Move to a star schema (FactTransactions plus DimCustomer, DimAccount, DimDate, etc.), following the blueprint in Banking_PowerBI_Project_Prompt.pdf.
Add a proper Date table and time-intelligence measures (YTD, MoM, YoY).
Add debit vs credit amount splits and multi-year history.
Flag outliers and orphans with data-quality columns instead of deleting them.
Extend into loan and risk analytics (NPA ratio, approval rate, branch performance).
Parameterise the server name for easy sharing.
