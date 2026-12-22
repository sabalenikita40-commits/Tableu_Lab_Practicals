# 📊 Tableau Lab Practicals – Airbnb Data Analysis

## 📌 Project Overview

This repository contains hands-on Tableau lab practicals focused on data preparation, data cleaning, business metrics, data organization, and exploratory data visualization using an Airbnb dataset.

The project focuses on understanding and analyzing Airbnb business data to identify pricing patterns, property distribution, customer engagement, neighbourhood performance, and listing availability.

Using Tableau Public, different data analysis and visualization techniques are implemented to transform raw business data into meaningful insights that support business reporting and decision-making.

These practicals cover the complete process from connecting data sources and preparing datasets to creating advanced visualizations using Tableau.

---

## 🎯 Project Objectives

- Connect and import Airbnb datasets into Tableau.
- Understand dataset structure and business-related fields.
- Identify and organize Dimensions and Measures.
- Clean missing values and standardize business records.
- Create calculated fields for business metrics.
- Use parameters for dynamic analysis.
- Create hierarchies, groups, and sets.
- Apply sorting and filtering techniques.
- Analyze neighbourhood-wise pricing performance.
- Explore geographic listing distribution.
- Create Tree Map and Heatmap visualizations.
- Analyze property categories and customer engagement.
- Prepare business data for interactive dashboards.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Tableau Public | Data visualization and analysis |
| Microsoft Excel | Dataset management |
| CSV Files | Data source connection |
| Git | Version control |
| GitHub | Project repository management |

---

# 📁 Lab 1: Explore and Prepare Airbnb Dataset for Analysis

## Objective

To connect the Airbnb dataset with Tableau, understand its structure, classify business data, and prepare the dataset for further analysis and visualization.

### 1. Tableau Installation and Workspace Overview

- Installed and configured Tableau Public.
- Explored the Tableau Start Page.
- Understood the Tableau workspace and its components.
- Explored Data Pane, Rows Shelf, Columns Shelf, Marks Card, and Show Me Panel.

### 2. Connecting Airbnb Dataset

- Connected the Airbnb dataset using Microsoft Excel.
- Imported the Airbnb worksheet into Tableau.
- Verified column names and loaded records.
- Examined available business fields and their data types.

**Important Dataset Fields:**
- Property Name
- Host Name
- Neighbourhood
- Room Type
- Property Type
- Price
- Number of Reviews
- Availability
- Minimum Nights

### 3. Dimensions and Measures

Identified and organized different types of data fields.

**Dimensions:**
- Host Name
- Neighbourhood
- Room Type
- City
- Property Type

**Measures:**
- Price
- Number of Reviews
- Availability
- Minimum Nights

Also practiced:
- Converting fields into Dimensions.
- Converting fields into Measures.
- Changing incorrect data types.

### 4. Creating Calculated Fields

Created calculated fields to generate additional business metrics.

**Review Performance Score**

```tableau
[Number Of Reviews] * [Review Scores Rating]
```

**Price Category**

```tableau
IF [Price] >= 300 THEN "Luxury"
ELSEIF [Price] >= 150 THEN "Standard"
ELSE "Budget"
END
```

**Review Category**

```tableau
IF [Number Of Reviews] >= 100 THEN "Highly Reviewed"
ELSE "Less Reviewed"
END
```

**Host Status**

```tableau
IF [Host Since] <= TODAY() THEN "Active Host"
ELSE "New Host"
END
```

### 5. Creating Parameters

Created interactive parameters to make business analysis dynamic.

**Price Limit Parameter:**
- Name: Price Limit
- Data Type: Integer
- Current Value: 150
- Minimum: 0
- Maximum: 1000
- Step Size: 50

**Price Filter Category**

```tableau
IF [Price] > [Price Limit]
THEN "Above Limit"
ELSE "Below Limit"
END
```

### Lab 1 Outcome

Successfully connected and explored the Airbnb dataset, identified dimensions and measures, created calculated fields, and implemented parameters for interactive business analysis.

---

# 📁 Lab 2: Create Business Metrics and Data Structures

## Objective

To clean and standardize Airbnb operational records, connect multiple data sources, and organize business information using Tableau data management features.

### 1. Connecting Multiple Data Sources

- Opened the existing Tableau workbook.
- Verified the previously connected Airbnb dataset.
- Connected an additional Airbnb CSV file.
- Compared both data sources.
- Observed matching columns and business categories.
- Reviewed data consistency between sources.

### 2. Data Cleaning and Standardization

Identified missing and inconsistent information in the dataset.

**Data Cleaning Activities:**
- Identified blank cells and null values.
- Checked incorrect entries.
- Reviewed inconsistent text formatting.
- Created calculated fields to replace missing values.
- Hid previous uncleaned columns after creating updated fields.

**Fields Updated:**
- Host Since
- Neighbourhood
- Review Score Rating (bin)
- Beds

Also checked and corrected data types and field classifications.

### 3. Creating Location Hierarchy

Created a location hierarchy to organize geographical information.

**Hierarchy Name:** Location Structure

Fields included:
- Neighbourhood
- Zipcode

This hierarchy helps organize location-related information for detailed analysis.

### 4. Creating Groups

Created groups to organize similar business categories.

**Room Categories:**
- Entire home/apt
- Private room
- Shared room

Grouped related categories to simplify business reporting and analysis.

### 5. Creating Sets

Created a business set to identify selected property categories.

**Selected Property Types:**
- Apartment
- House
- Condominium
- Loft

Used Tableau Sets to organize and analyze selected property categories.

### 6. Sorting and Filtering

Created business visualizations using neighbourhood and pricing information.

**Sorting Activities:**
- Sorted pricing from Highest to Lowest.
- Sorted pricing from Lowest to Highest.
- Organized neighbourhood rankings.

**Applied Filters:**
- Room Type
- Price
- Number of Reviews
- Property Type

### Lab 2 Outcome

Successfully cleaned and standardized operational records, connected multiple data sources, created location hierarchies, groups, and sets, and applied sorting and filtering techniques.

---

# 📁 Lab 3: Exploratory Data Visualization for Location Insights for Airbnb

## Objective

To perform exploratory data analysis using Tableau visualizations and understand regional pricing performance, geographic listing distribution, property inventory, and availability patterns.

### 1. Regional Pricing Analysis

Analyzed Airbnb pricing performance across different neighbourhoods.

**Visualization Fields:**
- Rows: Updated_neighbourhood
- Columns: Price
- Filters: Room Type

**Analysis Performed:**
- Compared neighbourhood-wise pricing.
- Applied Room Type filters.
- Identified high-pricing neighbourhoods.
- Identified low-pricing neighbourhoods.
- Sorted neighbourhoods based on pricing performance.

### 2. Geographic Listing Distribution

Analyzed the geographical distribution of Airbnb listings.

**Geographic Roles:**
- Updated_neighbourhood – City
- Zipcode – Zip Code/Postcode

**Visualization Fields:**
- Updated_neighbourhood – Columns
- Number of Records – Rows
- Price – Color
- Number of Reviews – Size
- Updated Property Type – Detail

**Analysis Performed:**
- Examined listing concentration across neighbourhoods.
- Compared pricing performance using color intensity.
- Analyzed customer activity using marker size.
- Compared property categories across locations.
- Sorted neighbourhoods based on listing concentration.

### 3. Property Inventory Contribution Analysis

Created a Tree Map to analyze property distribution across different categories.

**Visualization Fields:**
- Updated Property Type – Label
- Number of Records – Size
- Price – Color
- Number of Reviews – Detail

**Analysis Performed:**
- Analyzed property category distribution.
- Identified property categories with higher listing concentration.
- Compared pricing across property categories.
- Examined customer engagement through reviews.
- Enabled mark labels for better readability.

### 4. Availability and Demand Analysis

Created a Heatmap to analyze Airbnb property availability and pricing patterns.

**Visualization Fields:**
- Updated_neighbourhood – Rows
- Updated Property Type – Columns
- Price – Color
- Number of Reviews – Size

**Analysis Performed:**
- Compared property categories across neighbourhoods.
- Analyzed pricing concentration using color intensity.
- Examined customer engagement using marker size.
- Changed the Marks type from Automatic to Square.
- Created a Heatmap for better business comparison.

### Lab 3 Outcome

Successfully created exploratory visualizations to analyze regional pricing, geographic listing distribution, property inventory contribution, and availability patterns using Tableau.

---

# 📈 Key Business Analysis Areas

The practicals focus on the following business analysis areas:

| Analysis Area | Business Purpose |
|---|---|
| Pricing Analysis | Understand property pricing patterns |
| Neighbourhood Analysis | Compare regional performance |
| Property Analysis | Understand property distribution |
| Customer Engagement | Analyze customer reviews |
| Availability Analysis | Examine listing availability |
| Geographic Analysis | Understand location-wise distribution |
| Business Segmentation | Organize properties into categories |

---

# 💡 Skills Developed

Through these practicals, I gained hands-on experience in:

- Tableau Data Connection
- Data Cleaning and Preparation
- Data Type Conversion
- Dimensions and Measures
- Calculated Fields
- Parameters
- Data Hierarchies
- Groups and Sets
- Sorting and Filtering
- Geographic Data Analysis
- Business Metrics
- Exploratory Data Analysis
- Tree Map Visualization
- Heatmap Visualization
- Interactive Data Analysis
- Business Intelligence Reporting

---

# 📂 Repository Structure

```text
Tableau_Lab_Practicals/
│
├── Tableau_Lab_1.twb
│
├── Tableau_Lab_2.twb
│
├── Tableau_Lab_3.twb
│
├── Airbnb_listing.csv
│
└── README.md
```

*Note: Update the filenames according to the actual files available in the repository.*

---

# 🎓 Learning Outcomes

After completing these Tableau practicals, I developed an understanding of:

1. Connecting and managing multiple data sources in Tableau.
2. Cleaning and preparing raw business datasets.
3. Creating calculated fields and dynamic parameters.
4. Organizing business data using hierarchies, groups, and sets.
5. Applying sorting and filtering for business analysis.
6. Creating different types of analytical visualizations.
7. Analyzing Airbnb pricing and property distribution.
8. Understanding customer engagement and regional business patterns.

---

# 📝 Conclusion

This Tableau Lab Practicals project provided practical experience in working with Airbnb business data and performing different stages of data analysis using Tableau Public.

Starting from data connection and preparation, the project progressed towards data cleaning, business metric creation, data organization, and exploratory data visualization.

By completing these practicals, I strengthened my understanding of Tableau and developed practical skills in transforming raw datasets into meaningful business insights.

**This project represents my hands-on learning and practical implementation of Tableau concepts for Data Analytics and Business Intelligence.**


📁LAB 04 – Design Executive Airbnb Dashboard with KPIs and Interactivity

Subtitle: Airbnb Market Insights | Tableau Dashboard & Story Development

# Airbnb Market Insights Dashboard | Tableau Project

## Project Overview
The Airbnb Market Insights Dashboard is an interactive Tableau project designed to analyze Airbnb market performance across major Indian cities. It provides insights into pricing trends, occupancy rates, customer preferences, and monthly booking patterns.

The dashboard helps stakeholders understand market performance and make data-driven business decisions.

## Objectives
- Analyze average Airbnb prices across different cities.
- Understand monthly booking trends.
- Identify room type distribution and customer preferences.
- Compare occupancy rates across cities and room types.
- Track key business performance indicators using KPI cards.
- Build an interactive dashboard using filters and parameters.

## Tools & Technologies
- Tableau Public
- Microsoft Excel
- Data Visualization
- Dashboard Design
- Data Analysis

## Key Visualizations

**1. Average Price by City**
- Compares average Airbnb prices across cities.
- Identifies high and low-priced markets.

**2. Monthly Booking Trends**
- Displays monthly booking patterns.
- Helps identify seasonal booking trends.

**3. Room Type Distribution**
- Shows the distribution of Entire Home and Private Room listings.
- Highlights accommodation preferences.

**4. Occupancy Rate by City and Room Type**
- Compares occupancy performance across cities.
- Identifies room types with higher occupancy rates.

## KPI Cards
The dashboard includes the following key performance indicators:
- Total Listings
- Average Occupancy Rate
- Average Price Per Night
- Average Review Rating

## Dashboard Features
- Interactive City Filters
- Room Type Analysis
- Dashboard Action Filters
- Parameter-Based Interactivity
- KPI Cards
- Multiple Visualizations
- Interactive Tableau Story

## Key Business Insights
- Compare Airbnb pricing across major cities.
- Understand room type distribution.
- Analyze occupancy performance across locations.
- Identify monthly booking patterns.
- Support better pricing and business strategies.

## Project Structure
```text
Airbnb-Market-Insights/
│
├── Dataset/
│   └── Airbnb Dataset
│
├── Tableau Workbook/
│   └── Airbnb Market Insights Dashboard.twb
│
└── README.md
```

## Conclusion
This project demonstrates the use of Tableau for exploratory data visualization, KPI development, interactive dashboard creation, and business performance analysis. It provides meaningful insights into Airbnb market trends and supports data-driven decision-making.

## Author
**Nikita Sabale**

GitHub: sabalenikita40-commits
