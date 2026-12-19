# BlinkIT Grocery Sales Dashboard
**Name:** V Priya

**Tool Used:** Microsoft Excel  
**Project Type:** Data Analytics Dashboard

## 1. Project Overview

The BlinkIT Grocery Sales Dashboard is an Excel-based data analysis project designed to analyse grocery sales and outlet performance. It helps understand product categories, fat content, outlet types, outlet locations and customer ratings through interactive charts, KPI cards and filters.

## 2. Dataset

The project uses the BlinkIT Grocery Dataset.

- **Total Records:** 8,523
- **Total Columns:** 12
- **Unique Items:** 1,559
- **Total Outlets:** 10

The dataset includes Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales and Rating.

## 3. Data Preparation

The original dataset was inspected before analysis.

- Checked missing values.
- Checked duplicate records.
- Reviewed column names and data types.
- Examined item categories and outlet information.

**Data quality observations:**
- No exact duplicate rows were found.
- Item Weight contains 1,463 missing values.
- Item Fat Content contains inconsistent labels such as LF, Low Fat, reg and Regular.

The original dataset was retained. No missing values or inconsistent labels were changed in the source file.

## 4. KPI Definitions

- **Total Sales:** Sum of all values in the Sales column.
- **Average Sales:** Total Sales divided by the number of records.
- **Total Items:** Count of item records.
- **Average Rating:** Average of all values in the Rating column.

### Main KPI Results

| KPI | Result |
|---|---:|
| Total Sales | 1,201,681.49 |
| Average Sales | 140.99 |
| Total Item Records | 8,523 |
| Average Rating | 3.97 |

## 5. Dashboard Preview

The completed dashboard screenshot will be displayed below.

![BlinkIT Grocery Sales Dashboard](screenshots/dashboard.png)

## 6. Key Findings

1. Total sales reached approximately 1.20 million.
2. Fruits and Vegetables recorded the highest sales among item categories.
3. Snack Foods was the second-highest sales category.
4. Supermarket Type1 generated the highest sales among outlet types.
5. Tier 3 outlets recorded the highest sales among location tiers.

## 7. Recommendations

1. Focus on high-performing categories such as Fruits and Vegetables and Snack Foods.
2. Analyse lower-performing item categories to identify growth opportunities.
3. Study successful Supermarket Type1 outlets to improve other outlet formats.
4. Review missing item-weight values and inconsistent fat-content labels in a separate working copy before further analysis.

## 8. How to Use the Dashboard

The dashboard uses interactive filters to explore sales performance.

Available filters should be used to analyse:
- Item Type
- Item Fat Content
- Outlet Type
- Outlet Size
- Outlet Location Type
- Outlet Establishment Year

Select a filter to view the corresponding sales and outlet performance. Use the clear-filter option to reset selections.

## 9. Limitations

- Item Weight has 1,463 missing values.
- Fat-content labels have inconsistent formats.
- The dataset does not contain order dates or monthly sales information.
- Profit and cost information are not available.
- Payment methods, order status, returns and cancellations are not available.
- The dataset does not provide customer-level information.

## 10. Conclusion

The BlinkIT Grocery Sales Dashboard provides an overview of grocery sales, item categories, outlet types and customer ratings. The analysis identifies the best-performing categories and outlet segments and highlights areas for improvement. These insights can support better inventory planning and outlet-level business decisions.
