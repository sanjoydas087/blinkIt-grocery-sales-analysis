# blinkIt-grocery-sales-analysis

**Student:** Sanjoy Das  |  **Tool used:** Python (pandas, NumPy, SciPy, Matplotlib, Seaborn, scikit-learn) in Jupyter Notebook

## 1. Project overview
BlinkIT sells grocery and daily-use products through different types of outlets, and management wants to know which products, categories and outlets drive sales and where sales can improve. This project cleans the sales data, checks how reliable it is, finds what really drives sales, and turns the results into recommendations. It is meant for BlinkIT's management and sales team.

## 2. Dataset
- **Size:** 8,523 rows and 12 columns (raw); 25 columns after cleaning (derived fields and audit flags added). 1,559 products, 16 product categories, 10 outlets. Each row is one product sold in one outlet.
- **Columns:** Item Identifier, Item Type, Item Fat Content, Item Weight, Item Visibility, Sales, Rating, Outlet Identifier, Outlet Type, Outlet Size, Outlet Location Type, Outlet Establishment Year.
- **Date range:** the file has no date column (only the year each outlet opened), so trend and seasonality analysis is not possible.
- **What the brief asked for:**
  - Objective 1 - understand the business and its sales performance
  - Objective 2 - make sure the available information is reliable
  - Objective 3 - find out what is driving better sales performance
  - Objective 4 - help management make better decisions

## 3. Data preparation
- **Checks done:**
  - Missing values: 1,463 Item Weight values (17.2%) were blank, all from two outlets (OUT019 and OUT027).
  - Hidden missing values: 526 Item Visibility values were exactly 0, which is impossible for a product that was sold.
  - Duplicates: none (no repeated rows and no repeated product + outlet pairs). A product appearing in several outlets is normal.
  - Data types and labels: Item Fat Content had 5 spellings (Low Fat, low fat, LF, Regular, reg) for 2 values, and non-consumable items were wrongly labelled "Low Fat".
  - Consistency: 3 outlets (OUT010, OUT017, OUT045) each recorded 3 different sizes, affecting 28% of rows.
  - Outliers: checked Sales, Weight, Rating and Visibility with the IQR rule

## 4. KPI definitions
- **Total Sales** = sum of Sales over all records = 1,201,681
- **Average Sales per Record** = Total Sales / number of records = 141.0
- **Average Rating** = mean of Rating = 3.97 out of 5
- **Total Products** =  sum of unique identifier
- **Total Outlets** = sum of unique Outlet Identifier.
- **Avg Visibility**= mean of item visibillity
  
## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)
## 6. Key findings
1. FDU12 (Baking Goods) is the highest sales-contributing individual product.  
Fruits and Vegetables, Household and Frozen Foods appear multiple times among the top 10 products.  

2. 	OUT035 generates the highest total sales.  
OUT019 generates the lowest total sales.  

3. Supermarket Type1 contributes approximately 65.54% of total sales and is the largest sales contributor.     

4. Tier 3 locations generate the highest total sales.  

5. Medium-sized outlets contribute the highest total sales.

6. •	396 products have both above-median sales and above-median ratings.  
•	384 products have above-median sales but below-median ratings.  
•	385 products have below-median sales but above-median ratings.  
•	394 products have both below-median sales and below-median ratings.    
 
7. OUT035, OUT046 and OUT013 have above-median sales but below-median average ratings.    
OUT018 has both above-median sales and above-median ratings.    
OUT010 and OUT019 have below-median total sales but above-median average ratings.    
OUT027 has below-median sales and below-median average ratings.    


## 7. Recommendations
1. **Protect the availability of leading products** 
2. **Study successful outlets and locations** 
3. **Investigate weaker products and outlets**

## 8. How to use the notebook
1. Install the packages: `pip install -r requirements.txt` (pandas, numpy, scipy, matplotlib, seaborn, openpyxl,).
2. Put `BlinkIT_Grocery_Data.xlsx` in the `data/` folder (or next to the notebook).
3. Open `BlinkIT_Grocery_Sales_Analysis.ipynb` in Jupyter and choose **Run All**. It takes about one minute.
4. The notebook : (1) Step 2- step 4- understanding, quality and cleaning, (2) KPIs, (3) Step 5 - EDA, (4) Step 6-statistical analysis, then  four objectives, 
5. All four objective findings and Recommendations : These are given at the end of this file.


## 9. Limitations
- **No date column:** trend, seasonality and growth analysis are not possible.
- **No quantity or price column:** "Sales" behaves like a product-level value (almost the same for a product in every outlet), so volume cannot be separated from price, and profit cannot be calculated. The exact meaning of "Sales" should be confirmed with Sapphire IQ.
- **Estimated values:** 17.2% of weights, 6.2% of visibility values and the sizes of 3 outlets (28% of rows) were estimated during cleaning. They are flagged in the data, and the size conclusions were re-tested without them.
