# Snowflake SQL Examples: Healthcare Analytics

Production-grade SQL queries demonstrating data modeling, optimization, and integration with BI platforms. Both queries power live dashboards and automated reporting workflows.

## Overview

Two anonymized Snowflake queries from a healthcare equipment management system:
- **Query 1:** Flexible account-level reporting with optional filtering
- **Query 2:** Complex aggregation pipeline feeding automated dashboards

Together, they demonstrate the full data analytics workflow: SQL → data transformation → BI visualization → automated reporting.

---

## Query 1: Equipment Service Report by Account

**File:** `Query_1_Equipment_Service_Report.sql`

### Purpose
Retrieve service and maintenance records for specific customers or accounts, with flexible filtering options for different analysis needs.

### Key Features
- **Star schema joins:** Demonstrates proper dimensional modeling (customers, equipment, service orders)
- **Optional filters:** Commented WHERE conditions allow quick pivoting to different customer groups, risk levels, or time periods
- **Production-ready:** Excludes demo/test data, handles NULL values gracefully
- **Parameterized:** Placeholders like `[CUSTOMER_ID]`, `[YEAR]`, `[MONTH]` make it easy to adapt

### Sample Output
Columns include customer name, equipment details (manufacturer, model, serial number), service dates, completion status, and mission-critical flags.

### Use Cases
- Monthly customer-specific compliance reports
- Risk level analysis by facility
- Equipment lifecycle tracking
- Service performance trending

---

## Query 2: Maintenance Completion Dashboard

**File:** `Query_2_Maintenance_Completion_Dashboard.sql`

### Purpose
Aggregate preventative maintenance data across multiple equipment sources for real-time dashboard visualization and automated reporting.

### Key Features

**Advanced SQL Techniques:**
- **5-level CTE decomposition:** Breaks complex logic into readable, testable stages
  - `ALL_EQUIPMENT`: Combines validated + staging data sources
  - `MAINTENANCE_DETAIL`: Applies business logic and customer grouping
  - `STATUS_COUNTS`: First-level aggregation
  - `LOCATION_RISK_TOTALS`: Risk-stratified totals
  - `PERCENT_OPEN_ROWS`: Calculates completion percentages

- **UNION ALL:** Merges validated equipment data with staging/unvalidated records, handling NULL keys gracefully
- **Multi-level aggregation:** Raw counts → totals by location/risk → computed percentages
- **Business logic:** CASE statement maps customer names to implementation groups (supports targeted analysis)
- **BI optimization:** Result structure supports pivot tables and burst email distribution

### Sample Output
Columns include:
- Implementation group, customer, site launch date
- Task status and substatus (Open, Closed, etc.)
- Task counts, total tasks, and completion percentage
- Risk level stratification

### Performance Considerations
- Filters by `SITE_LAUNCH` (14-month window) to avoid scanning excess historical data
- Aggregations are intentionally granular (not pre-aggregated) to allow dashboard filters
- UNION ALL avoids expensive joins between validated and staging fact tables

### Use Cases
- Executive dashboards: "% completion by site and risk level"
- Automated reporting: Weekly burst emails with customer-specific scorecards
- Operational analytics: Which sites are behind on preventative maintenance?
- Trend analysis: Completion rates over time by implementation

---

## SQL Skills Demonstrated

| Skill | Example |
|-------|---------|
| **Data Modeling** | Star schema with dimension/fact tables; handling slowly-changing dimensions |
| **CTEs** | Multi-level common table expressions for clarity and reusability |
| **Window/Aggregate Functions** | SUM, COUNT, CASE with GROUP BY across multiple dimensions |
| **Date Handling** | DATE_TRUNC, ADD_MONTHS, LPAD for robust temporal filtering |
| **String Manipulation** | REPLACE to clean carriage returns/line feeds from serial numbers |
| **Data Quality** | Filtering demo/test data, handling NULLs, type casting (NULL::NUMBER) |
| **Set Operations** | UNION ALL to combine multiple sources without duplicates |
| **BI Integration** | Structuring data for pivots, calculated fields, and dashboard filters |

---

## Production Context

**Data Volume:** 100,000+ equipment records across multiple healthcare systems  
**Update Frequency:** Daily  
**Downstream Users:** BI analysts, operations managers, compliance teams  
**Dashboard Tool:** Sigma Analytics with automated burst email reporting  

Both queries run efficiently on Snowflake's pay-per-compute model, with built-in filtering to minimize data scans.

---

## Anonymization Notes

All personally identifiable information (customer names, locations, specific account numbers) has been replaced with placeholders (`[CUSTOMER_ID]`, `[ORG_NAME_1]`, etc.). 

The underlying SQL logic, schema design, and optimization techniques remain intact and representative of production work.

---

**Author:** Melynda Kimmerly  
**Data Platform:** Snowflake  
**BI Tool:** Sigma Analytics  
**Date:** December 2026
