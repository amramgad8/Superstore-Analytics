<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/header-dark.svg">
  <img src=".github/readme/header-light.svg" width="100%" alt="Project header">
</picture>

<sub><a href="#overview">Overview</a> · <a href="#dataset">Dataset</a> · <a href="#workflow">Workflow</a> · <a href="#dashboards">Dashboards</a> · <a href="#tools">Tools</a> · <a href="#team">Team</a></sub>

</div>

## Overview

Final project of the **Digital Egypt Pioneers Initiative (DEPI)**: a Power BI analysis of a retail company's sales data. The project turns raw Superstore data into an interactive analytical model that shows sales performance, product effectiveness and customer behavior, and ends with data-backed recommendations.

**Objectives**

- Understand sales trends and regional performance.
- Identify customer segments and buying behavior.
- Detect high- and low-performing products.
- Provide strategic recommendations.

## Dataset

Retail sales from **March 1, 2015 to December 30, 2018**: transactions, products, customers, and location and shipping details.

<img src="images/data.png" width="100%" alt="Dataset preview">

## Workflow

<img src="images/workflow.png" width="100%" alt="Project workflow">

1. **Data import.** Sales, customer and product data loaded into Power BI from multiple sources.
2. **Data cleaning.** Duplicates removed, errors fixed and missing values handled.
3. **Preprocessing.** Columns transformed, calculated fields added and data types set.
4. **Data modeling.** Star schema with the fact table `Fact_Sales` and the dimensions `Dim_Date`, `Dim_Product`, `Dim_Customer` and `Dim_Location`.
5. **Analysis and visualization.** Interactive dashboards with KPIs and filters.

<table>
<tr>
<td width="50%"><b>Preprocessing</b><br><img src="images/preprocessing.png" alt="Data preprocessing in Power Query"></td>
<td width="50%"><b>Data model</b><br><img src="images/model.png" alt="Star schema model"></td>
</tr>
</table>

## Dashboards

<table>
<tr>
<td width="50%"><img src="images/dashboard-1.png" alt="Dashboard 1"></td>
<td width="50%"><img src="images/dashboard-2.png" alt="Dashboard 2"></td>
</tr>
<tr>
<td width="50%"><img src="images/dashboard-3.png" alt="Dashboard 3"></td>
<td width="50%"><img src="images/dashboard-4.png" alt="Dashboard 4"></td>
</tr>
</table>

## Tools

Power BI, DAX (Data Analysis Expressions) and star schema modeling.

## Conclusion

The project shows how raw sales data becomes strategic insight through solid modeling and clear visualization, with recommendations to improve decision-making, customer experience and profitability.

## Team

Amr Amgad Mashaly · Ammar Waleed Saad · Zyad Hani Mohamed · Aya Khaled Abd Fattah · Hana SeragEldeen AbdelAziz · Nora Mohamed Abd Elhalm
