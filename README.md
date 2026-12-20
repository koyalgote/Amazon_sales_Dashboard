# Amazon_sales_Dashboard
# Sales Data Analysis Dashboard

Beginner-level internship mini project based on the uploaded workbook `Amazon 2_Raw.xlsx`. The workbook's worksheet is named **Walmart**, so this project accurately describes the data as Walmart sales records.

## Dataset
- 3,203 rows, 12 original columns
- Date range: 2011-01-07 to 2014-12-31
- 0 missing values; 0 exact duplicate rows
- 1,611 distinct orders

## Key KPIs
- Total Sales: $725,457.82
- Total Profit: $108,418.45
- Total Quantity: 12,264
- Profit Margin: 14.94%

## Project workflow
Data understanding → Cleaning → Analysis → Visualization → Dashboard → Business Insights

## Files
- `Dataset/Original_Dataset_Copy.xlsx`: source data copy
- `Dataset/Walmart_Cleaned.xlsx`: cleaned data with derived date/geography fields
- `Python/Sales_Analysis.ipynb`: reproducible analysis notebook
- `PowerBI/DAX_Measures.txt`: DAX measures
- `PowerBI/Dashboard_Build_Guide.txt`: Power BI construction steps
- `Visualizations/`: exported charts
- `Report/Project_Report.docx`: project report
- `Presentation/Project_Presentation.pptx`: presentation starter

## Run
1. Install dependencies: `pip install pandas numpy matplotlib seaborn openpyxl jupyter`
2. Open `Python/Sales_Analysis.ipynb` in Jupyter.
3. Run the cells from top to bottom.
4. Open the cleaned workbook in Power BI Desktop and follow `PowerBI/Dashboard_Build_Guide.txt`.

## Important data note
The source fields `Total_Sales` and `Total_orders` appear to be precomputed running aggregate fields. They are excluded from KPI calculations. Sales are calculated from `Sales`, and orders from distinct `Order ID`.
