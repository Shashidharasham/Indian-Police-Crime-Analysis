# Indian-Police-Crime-Analysis
Interactive Power BI project analysing 30,000 FIR records across 14 states/UTs, 28 districts and 16 crime categories using DAX, Power Query, geographical visualization and dynamic dashboards.

power-bi data-analytics crime-analysis indian-police data-visualization business-intelligence dax power-query interactive-dashboard data-cleaning exploratory-data-analysis geospatial-analysis portfolio-project data-analyst

# 🛡️ Indian Police Crime Analysis | Power BI

## 📌 Project Overview

Indian Police Crime Analysis is a comprehensive data analytics and business intelligence project developed using Microsoft Power BI to analyse crime patterns, geographical crime distribution, FIR registration trends, crime categories, legal classifications and case investigation performance. The project focuses on transforming raw crime records into meaningful and interactive visual insights through professional dashboards, data modelling, DAX calculations and dynamic filtering techniques. It provides a structured analytical approach to understanding crime-related information and demonstrates how business intelligence tools can support evidence-based decision-making.

## 🎯 Project Objectives

The primary objective of this project is to analyse registered First Information Reports (FIRs) across different Indian states, union territories and districts to understand geographical crime patterns, identify frequently reported crime categories, evaluate case investigation statuses and examine case ageing. The project also aims to monitor crime trends over time, compare regional crime volumes, understand legal classifications and provide an interactive platform for exploring detailed FIR records.

## 📊 Dataset Overview

The project uses a dataset containing approximately 30,000 FIR records covering 14 states and union territories, 28 districts and 16 crime categories. The dataset consists of 10 columns, including FIR Number, FIR Date, Incident Time, State/UT, District, Law Type, Crime Head, Section Code, Case Status and Case Age Days. These attributes provide the foundation for geographical, temporal, categorical and investigation-related analysis. The dataset is used for educational and portfolio development purposes.

## 🛠️ Tools and Technologies

This project was developed using Microsoft Power BI Desktop, Power Query, DAX (Data Analysis Expressions), Microsoft Excel/CSV, Data Modelling, Data Cleaning, Exploratory Data Analysis, Data Visualization and Business Intelligence techniques. Power BI was used to develop interactive dashboards, Power Query supported data preparation, and DAX was used to calculate key performance indicators and analytical measures.

## 🔄 Data Preparation and Transformation

The data preparation stage focused on reviewing dataset quality, checking missing values, identifying duplicate records, validating data types, standardising categorical information and examining inconsistent values. Date fields were prepared for time-based analysis, numerical fields were configured for calculations, and categorical columns were organised for accurate filtering and visualization. Calculated columns and measures were introduced to support case age analysis and interactive reporting.

## 📈 Dashboard Architecture

The project consists of five professionally designed Power BI dashboard pages. Each page focuses on a specific analytical area and provides a structured visualization experience. The dashboards follow a consistent dark navy and cyan police-themed design with customised backgrounds, KPI cards, charts, maps, slicers and detailed data tables.

## 01 — National Crime Overview

The National Crime Overview dashboard provides a high-level summary of the crime dataset through key performance indicators such as Total FIRs, Total States/UTs, Total Districts and Total Crime Categories. It includes state-wise FIR comparisons, crime category distribution, case status overview, monthly FIR trends and district-wise analysis. Interactive slicers allow users to filter information by year, state, district, crime category and case status, enabling a comprehensive understanding of the overall crime records.

## 02 — State & District Analysis

The State & District Analysis dashboard focuses on geographical crime distribution and regional comparisons. It includes an interactive geographical bubble map, Top 10 Districts by FIRs, State-wise Crime Breakdown and Regional Case Status Analysis. This dashboard enables users to compare registered FIR volumes across different locations and understand the geographical distribution of crime records. Dynamic slicers support detailed regional exploration and comparisons.

## 03 — Crime Category Analysis

The Crime Category Analysis dashboard provides detailed insights into different crime classifications and legal categories. It includes Crime Category Comparison, Law Type Distribution and Crime Trends Over Time. Horizontal bar charts, donut charts and multi-series line charts help users compare reported crime categories, examine legal classifications and identify variations in crime registration over different periods. The dashboard focuses on analytical clarity by providing larger visualization areas without unnecessary repetition of KPI cards.

## 04 — Case Status & Investigation

The Case Status & Investigation dashboard focuses on case monitoring, investigation-related information and case ageing. It includes KPI cards representing Total FIRs, Chargesheeted Cases, Average Case Age and Maximum Case Age. Additional visualizations include Case Status Distribution, Investigation Status by State, Average Case Age by Crime Category and Case Age Distribution. This dashboard helps users examine case status availability, compare average case age across crime categories and understand the distribution of cases across different age ranges.

## 05 — Dataset Explorer

The Dataset Explorer dashboard provides access to detailed FIR-level records through an interactive table visual. Users can explore individual records using State/UT, District, Crime Category, Case Status and FIR Date filters. A dynamic Total Records KPI displays the number of records available under the selected filtering conditions. The page includes all 10 dataset attributes, allowing users to examine detailed information behind the analytical dashboards and perform record-level exploration.

## 🧮 DAX Measures and Calculated Columns

DAX was used to develop analytical measures including Total FIRs, Total Records, Total States, Total Districts, Total Crime Categories, Chargesheeted Cases, Average Case Age and Maximum Case Age. A calculated Case Age Group column was created to classify records into different age ranges, including 0–30 days, 31–60 days, 61–90 days, 91–180 days and above 180 days. These calculations support dynamic aggregation, interactive filtering and meaningful comparisons across dashboard pages.

## 🎨 Dashboard Design and User Experience

The dashboards were designed using a customised Indian police-inspired visual theme with dark navy backgrounds, neon cyan accents, professional typography, structured chart containers and consistent visual formatting. The design focuses on readability, alignment, colour consistency and effective data communication. Interactive slicers, chart interactions, tooltips and detailed visualizations provide an engaging and user-friendly analytical experience.

## 🔍 Analytical Insights

The project enables the identification of geographical concentrations of registered FIRs, comparisons between states and districts, analysis of frequently reported crime categories, examination of monthly FIR registration patterns and evaluation of case ageing. It also supports the exploration of relationships between crime classifications, geographical locations and available case statuses. These analytical capabilities demonstrate how structured dashboards can transform large datasets into accessible and meaningful information.

## 💡 Practical Applications

This analytical approach can support crime reporting, regional monitoring, investigation workload assessment, administrative planning, resource allocation discussions and research-oriented analysis. Similar business intelligence solutions can help organisations consolidate large volumes of information into interactive reports for efficient monitoring and decision-making. Actual operational decisions would require verified official data and appropriate contextual information.

## ✨ Key Project Features

The project includes five interactive Power BI dashboard pages, approximately 30,000 FIR records, geographical crime mapping, state-wise and district-wise comparisons, crime category analysis, monthly trend visualization, case age analysis, dynamic KPI calculations, DAX measures, calculated columns, interactive slicers, customised dashboard backgrounds, professional chart formatting and a detailed dataset explorer.

## 📂 Repository Contents

This GitHub repository is intended to contain the Power BI project file in PBIX format, the crime analysis dataset in CSV format, dashboard screenshots, project presentation in PPTX format and comprehensive project documentation. These resources allow users to understand the project structure, explore the analytical methodology and review the completed dashboard designs.

## 🚀 How to View the Project

Download or clone this GitHub repository and ensure that Microsoft Power BI Desktop is installed on your computer. Open the provided PBIX file using Power BI Desktop. If the dataset connection requires updating, open Data Source Settings and select the downloaded CSV dataset. Refresh the report to load the available records. Navigate through the five dashboard pages and use the interactive filters to explore different crime categories, geographical locations, case statuses and date ranges.

## ⚠️ Project Limitations

The analysis is limited to the records and geographical locations included in the available dataset. FIR counts represent registered records rather than the actual prevalence of crime in a population. Case status and case age calculations depend on the completeness and accuracy of the underlying dataset. Chargesheeted cases should not be interpreted as closed or convicted cases. The project is designed for educational and analytical demonstration purposes and should not be treated as an official Indian Police crime report.

## 🔮 Future Enhancements

Future improvements could include integration with verified public crime datasets, population-adjusted crime rate calculations, additional geographical coverage, year-over-year crime comparisons, advanced investigation performance metrics, automated data refresh, predictive analytics, drill-through reports and enhanced dashboard navigation. Additional case status information could support more detailed investigation and case resolution analysis.

## 🎓 Technical Skills Demonstrated

This project demonstrates practical knowledge of Data Analysis, Microsoft Power BI, Power Query, DAX, Data Cleaning, Data Transformation, Data Modelling, KPI Development, Calculated Columns, Exploratory Data Analysis, Geospatial Visualization, Time Series Analysis, Interactive Dashboard Development, Business Intelligence, Data Storytelling and Analytical Reporting.

## 📝 Conclusion

The Indian Police Crime Analysis project demonstrates the effective application of data analytics and business intelligence techniques to transform structured crime records into meaningful visual insights. Through five professionally designed and interactive Power BI dashboards, the project provides a comprehensive analytical experience covering crime overview, geographical distribution, crime categories, investigation status, case ageing and detailed record exploration. This project highlights the importance of data-driven analysis, accurate reporting and effective visualization in understanding complex datasets and supporting informed decision-making.

## 🤝 Connect and Collaborate

This project is part of my Data Analytics portfolio and demonstrates my practical skills in Power BI, data visualization, analytical problem-solving and business intelligence. Suggestions, feedback and opportunities for collaboration are welcome.

## ⭐ Support This Project

If you find this project informative or useful, consider giving this repository a star on GitHub.

---

**Project Domain:** Crime Analytics & Public Safety Analytics

**Project Type:** Data Analytics and Business Intelligence

**Primary Tool:** Microsoft Power BI

**Total Records:** Approximately 30,000

**Dashboard Pages:** 5

**Dataset Columns:** 10

**Project Status:** Completed

---

### Thank You for Visiting My Repository!
