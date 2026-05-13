# Production Performance Dashboard

## Project Overview
This project is an interactive Excel-based Production Performance Dashboard designed to analyze manufacturing and operational data using Pivot Tables, Pivot Charts, slicers, and Excel data cleaning techniques.

The dashboard provides business insights related to production efficiency, operational costs, manager performance, demographic distribution, and regional trends to support data-driven decision-making.

---

# Business Problem
Raw production and operational datasets often contain inconsistent, duplicate, and incomplete information, making business analysis difficult.

This dashboard helps stakeholders:
- Monitor production performance
- Compare production costs across product types
- Analyze manager-wise task allocation
- Track demographic and regional trends
- Improve operational visibility
- Support strategic business decisions

---

# Tools & Techniques Used
- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- VLOOKUP
- Data Cleaning
- Dashboard Design
- Business Reporting

---

# Data Cleaning & Transformation Performed

The following data preparation steps were performed before dashboard creation:

### Data Cleaning
- Removed duplicate Product IDs
- Checked and handled missing values
- Replaced NULL gender values with `Unknown`
- Validated inconsistent records

### Data Transformation
- Created a `True Age` column using VLOOKUP to retrieve the first valid age for managers with inconsistent age entries
- Created custom `Age Groups`:
  - A1 → Age <= 35
  - A2 → Age <= 45
  - A3 → Age > 45
- Created `Production Cost Per Unit` metric by dividing total production cost by units produced

These transformations improved data consistency and enabled more meaningful business analysis.

---

# Dashboard Features

The dashboard includes:
- Interactive slicers
- Pivot Chart analysis
- Manager-wise task analysis
- Production cost analysis
- Regional performance tracking
- Gender distribution analysis
- Quarter-wise filtering
- Age group segmentation

---

# Slicers Used
- Region
- Gender
- Age Group
- Quarter

These slicers allow dynamic filtering and interactive business exploration.

---

# Analysis Performed

The dashboard includes:
- Number of Tasks by Manager
- Average Production Cost by Product Type
- Regional Production Analysis
- Gender-based Operational Analysis
- Quarter-wise Performance Tracking
- Age Group Distribution Analysis

---

# Business Insights
- Identified managers handling the highest operational workload
- Compared production cost efficiency across product categories
- Analyzed demographic distribution across age groups
- Evaluated regional operational performance
- Improved visibility into production trends and operational efficiency

---

# Business Value
This dashboard helps stakeholders:
- Monitor operational performance
- Identify high-cost production categories
- Improve production efficiency analysis
- Track workforce and demographic trends
- Support business planning and resource allocation

---

# Dashboard Preview

![Dashboard Preview](dashboard_screenshot.png)

---

# Files Included
- `Production Dashboard.xlsx` → Excel dashboard project
- `README.md` → Project documentation
- `dashboard_screenshot.png` → Dashboard preview image

---

# Skills Demonstrated
- Data Cleaning
- Data Transformation
- Excel Analytics
- Dashboard Development
- Pivot Tables & Pivot Charts
- Business Reporting
- Data Visualization
- VLOOKUP
- Analytical Thinking

---

# Author
Vaibhav Zagade