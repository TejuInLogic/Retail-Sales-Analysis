# Retail-Sales-Analysis-PowerBI

## Problem Statement

This dashboard helps **ElectroHub** — a multi-category retail store — understand their sales performance better. It enables the business to identify top and bottom performing products across categories like Electronics, Footwear, Clothing, Home Appliances, Accessories, Kitchenware, Bags, and Personal Care. Through sales trends over time (daily, monthly, quarterly, annually), the store can pinpoint periods of high and low performance and plan accordingly.

The dashboard also allows users to compare sales, profit, and quantity sold between any two custom time periods, helping the management make data-driven decisions. With insights into discount categories and promotions (Summer Sale, Festive Diwali, New Year Special, Weekend Flash Sale, Clearance Sale), the store can evaluate the effectiveness of their promotional strategies.

Since the dataset covers orders from **2020 to 2024** with a total of **3,510 orders**, tracking trends across this period will help identify growth opportunities and areas requiring improvement.


### Steps followed

- **Step 1** : Load data into Power BI Desktop. The dataset is an Excel file (`Store_Data.xlsx`) containing four sheets — `Dim Customers`, `Dim Product`, `Dim Promotion`, and `Sheet3` (Fact/Orders table).

- **Step 2** : Open Power Query Editor and under the View tab, enable **"Column Distribution"**, **"Column Quality"**, and **"Column Profile"** options under the Data Preview section.

- **Step 3** : Since by default, column profiling is limited to 1000 rows, change it to **"Column profiling based on entire dataset"** to get accurate quality checks.

- **Step 4** : It was observed that columns like `Discount Value` and `Net Sales` had null values in the raw data. These were computed using DAX measures and calculated columns rather than relying on pre-filled data.

- **Step 5** : Relationships were established in the data model:
  - `Sheet3[CustomerID]` → `Dim Customers[Customer ID]`
  - `Sheet3[Product ID]` → `Dim Product[ProductID]`
  - `Sheet3[PromotionID]` → `Dim Promotion[PromotionID]`

- **Step 6** : In the report view, under the View tab, a suitable **theme** was selected to maintain a consistent visual style.

- **Step 7** : **Visual Filters (Slicers)** were added for the following fields:
  - Product
  - Date
  - Customer ID
  - Promotion Categories

- **Step 8** : A **bar/column chart** was added to show **Top/Bottom 5 Products by Sales, Profit, and Quantity Sold**, using a What-If parameter or ranking measure with `RANKX` DAX function.

- **Step 9** : A **line chart** was created to show **Sales Trends over Time** — with drill-down capability across Daily → Monthly → Quarterly → Annually views.

- **Step 10** : A **scatter chart** was added to represent the **relationship between Sales and Profit**, with each data point representing a product, allowing visual correlation analysis.

- **Step 11** : A **Period Comparison** visual was implemented allowing users to select any two date ranges and compare Sales / Profit / Quantity Sold side by side. This was achieved using two date slicers bound to separate measure groups.

- **Step 12** : A **card visual** was added to display the **Total Number of Orders**.

- **Step 13** : A **table/matrix visual** was created to show **order-level details** (Sales, Profit, Discount, Net Sales, and all fields) with filter capability by Product, Date, Customer ID, and Promotion Category.

- **Step 14** : A **map visual** was added to display **Sales by City**, leveraging the `City` and `State` fields from the `Dim Customers` table.

- **Step 15** : A **bar chart or card visual** was used to show the **Average Discount offered in each Discount/Promotion Category** (Summer Sale: 20% off, Festive Diwali: 10% off, New Year Special: Buy 1 Get 1 Free, Weekend Flash Sale: 50% off, Clearance Sale: 70% off).

- **Step 16** : The following **DAX Calculated Columns** were created:

  For **Discount Value**:
  ```
  Discount Value = Sheet3[Total Sales] * Sheet3[Discount Percentage] / 100
  ```

  For **Net Sales**:
  ```
  Net Sales = Sheet3[Total Sales] - Sheet3[Discount Value]
  ```

  For **Profit** (assuming cost-based margin):
  ```
  Profit = Sheet3[Net Sales] - (Sheet3[Units Sold] * RELATED(Dim Product[Price (INR)]) * 0.6)
  ```

- **Step 17** : The following **DAX Measures** were created:

  **Total Orders:**
  ```
  Total Orders = COUNTROWS(Sheet3)
  ```

  **Total Sales:**
  ```
  Total Sales = SUM(Sheet3[Total Sales])
  ```

  **Total Net Sales:**
  ```
  Total Net Sales = SUM(Sheet3[Net Sales])
  ```

  **Average Discount %:**
  ```
  Avg Discount % = AVERAGE(Sheet3[Discount Percentage])
  ```

  **Sales Period A & Sales Period B** (for period comparison):
  ```
  Sales Period A = CALCULATE([Total Sales], 'Period A Filter')
  Sales Period B = CALCULATE([Total Sales], 'Period B Filter')
  ```

- **Step 18** : In the report view, under the Insert tab, **text boxes** were added for the store name **"ElectroHub"** and a tagline. A company **logo** and decorative **shapes** were also added using the Elements group.

- **Step 19** : The report was then published to **Power BI Service**.

---

# Snapshot of Dashboard (Power BI Service)

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/49556e24-79a9-464a-be51-cade03684c8e" />

# Insights

A multi-page report was created on Power BI Desktop and published to Power BI Service.

The following inferences can be drawn from the dashboard:

### [1] Total Number of Orders = 3,510

The dataset spans orders from **January 2020 to January 2024**, covering 50 unique customers across major Indian cities including Mumbai, Delhi, Bangalore, Hyderabad, Chennai, Pune, Kolkata, and more.

### [2] Product Categories

The store carries products across **8 categories**:

| Category | Example Products |
|---|---|
| Electronics | Apple iPhone 14, Samsung Galaxy S21, HP Pavilion Laptop |
| Footwear | Nike Running Shoes, Adidas Sneakers, Puma Sports Shoes |
| Clothing | Levi's Denim Jeans, Raymond Suit, FabIndia Kurta |
| Home Appliances | LG Washing Machine, Philips Air Fryer, Bajaj Mixer Grinder |
| Accessories | Fossil Smartwatch, Titan Wrist Watch |
| Kitchenware | Tupperware Lunch Box, Borosil Glass Set, Milton Thermos Flask |
| Bags | *(filtered via slicers)* |
| Personal Care | *(filtered via slicers)* |

### [3] Promotion Categories & Discounts

| Promotion | Coupon Code | Discount Type |
|---|---|---|
| Summer Sale | SUMMER21 | 20% off |
| Festive Diwali | FESTIVE2022 | 10% off |
| New Year Special | NEWYEAR22 | Buy 1 Get 1 Free |
| Weekend Flash Sale | FLASH50 | 50% off |
| Clearance Sale | CLEARANCE23 | 70% off |

Average discount percentages will vary by promotion category and can be filtered dynamically using the slicer.

### [4] Sales Trends

Sales trends are visualized across four time granularities — **daily, monthly, quarterly, and annually** — with drill-through capability. Users can identify seasonal spikes (e.g., during Festive Diwali or New Year promotions) and troughs to plan inventory and marketing accordingly.

### [5] Top / Bottom Products

Using ranking measures powered by `RANKX`, the dashboard surfaces the **Top 5 and Bottom 5 products** by:
- **Sales** — highlights best and worst revenue generators
- **Profit** — identifies most and least profitable items
- **Quantity Sold** — shows volume leaders and laggards

# Snapshot

<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/43c941fc-7579-4755-b57a-529b41b3a6c4" />


### [6] Sales by City

The map visual shows geographic distribution of sales across Indian cities, helping identify high-value markets and underperforming regions.

### [7] Period Comparison

Users can select **any two custom time periods** using date slicers and compare performance across Sales, Profit, and Quantity Sold simultaneously — enabling quick year-over-year, quarter-over-quarter, or campaign-over-campaign comparisons.

# Snapshot
<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/57a5dd61-3c34-4a3f-b3ed-728f81506635" />


### [8] Order-Level Detail Table

A detailed table allows drill-down into every individual order with filters by Product, Date, Customer ID, and Promotion Category — supporting ad hoc analysis and customer-level investigation.

# Snapshot
<img width="1920" height="1020" alt="Image" src="https://github.com/user-attachments/assets/6c23ef7b-bf5e-4563-8668-e67be230c7eb" />
