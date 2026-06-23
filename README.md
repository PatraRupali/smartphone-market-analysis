# 📱 Smartphone Market Analysis — End-to-End Data Analytics Project

## 📌 Project Overview
Complete end-to-end data analytics project analyzing the smartphone market
across pricing, brand performance, technical specifications, and camera/battery
trends — from raw data cleaning to an interactive 5-page Power BI dashboard.

## 🔧 Tech Stack
| Tool | Purpose |
|------|---------|
| Python | Data Cleaning & EDA |
| Pandas, NumPy | Data Manipulation |
| Matplotlib & Seaborn | Data Visualization |
| Scikit-learn (KNN Imputer) | Missing Value Imputation |
| Power BI | Interactive Dashboard |
| GitHub | Version Control |

## 🔄 Project Workflow

### 1️⃣ Data Assessment
- Loaded raw smartphone dataset: **1,020 records, 11 columns** (model, price, rating, sim, 
  processor, ram, battery, display, camera, card, os)
- Identified quality issues: inconsistent brand naming, currency symbols in price,
  combined/unstructured fields (processor, RAM, battery, display, camera all packed 
  into single text columns), row-level data errors

### 2️⃣ Data Cleaning & Feature Engineering
- Standardized brand names (e.g. "OPPO" vs "Oppo")
- Stripped ₹ symbols and commas from price, converted to numeric
- Parsed and split combined text fields (processor, RAM, battery, display, camera) 
  into separate structured numeric/categorical columns
- Cross-referenced and corrected row-level data issues using manual audit
- Removed unrealistically low-priced rows (<₹3,400) as likely bad data
- **Result: cleaned dataset of 980 records across 26 structured columns**

### 3️⃣ Exploratory Data Analysis
- Missing value analysis (ratings retained as-is to avoid imputation bias)
- Univariate analysis: binary, categorical, and continuous feature distributions
- Skewness and outlier detection across price, battery, and other specs
- Bivariate analysis: price vs rating, 5G, NFC, processor brand, cores, screen size
- Correlation analysis with price

### 4️⃣ KNN Imputation
- Applied KNN Imputer to fill missing numerical values
- Validated by comparing correlation matrices before and after imputation
  to confirm data relationships were preserved

### 5️⃣ Power BI Dashboard
5-page interactive dashboard:
- Executive Overview
- Brand Analysis
- Price Analysis
- Technical Analysis
- Camera & Battery Analysis

## 📊 Dashboard Preview

### Executive Overview
![Executive Overview](screenshots/executive_overview.png)

### Brand Analysis
![Brand Analysis](screenshots/brand_analysis.png)

### Price Analysis
![Price Analysis](screenshots/price_analysis.png)

### Technical Analysis
![Technical Analysis](screenshots/technical_analysis.png)

### Camera & Battery Analysis
![Camera & Battery Analysis](screenshots/camera_battery_analysis.png)

## 💡 Key Insights

### 💰 Pricing
- Budget segment dominates at 51.7% of the market
- Smartphone prices are highly right-skewed; most devices concentrated in lower price bands
- Smartphones with higher ratings generally have higher prices

### 🏷️ Brand
- Xiaomi (134) and Samsung (132) lead by device count
- Apple has the highest average price (~₹96K); Realme, Poco, and Tecno focus on the budget segment

### 📶 Connectivity & Features
- 56% of smartphones support 5G connectivity
- 5G and NFC-enabled phones have significantly higher median prices
- IR blaster support has minimal impact on price

### ⚙️ Technical
- Octa-core processors dominate the mainstream market
- Higher processor speed and internal memory correlate most strongly with price
- 8GB RAM is the most common configuration

### 📷 Camera & Battery
- Average rear camera: 50.3MP; average battery: 4,818 mAh
- 85.4% of smartphones support fast charging

## 💼 Business Recommendations
- 🎯 **Target budget segment growth** — over half the market sits in budget pricing; a volume-driven strategy fits this segment best
- 📶 **Push 5G as a premium differentiator** — strong price correlation suggests 5G adoption marketing should target mid-to-premium buyers
- 🏆 **Leverage Xiaomi/Samsung's scale** — largest portfolios suggest strongest brand recognition opportunities for partnerships
- 🔋 **Highlight fast charging in budget marketing** — high adoption (85.4%) across price segments makes it a strong differentiator even for budget buyers

## 📅 Data Information
| Detail | Info |
|--------|------|
| Raw Records / Columns | 1,020 / 11 |
| Cleaned Records / Columns | 980 / 26 |
| Key Features | Price, Rating, Brand, RAM, Battery, Camera, 5G, Processor |

## 📁 Repository Structure
```
smartphone-market-analysis/
├── cleaned_data/                        # Cleaned dataset after preprocessing
├── screenshots/                         # Dashboard page exports (PNG)
├── Data_cleaning_smarphone_data.ipynb   # Data cleaning notebook
├── EDA.ipynb                            # Exploratory data analysis notebook
├── Smart Phone Power Bi Dashboard.pbix  # Power BI dashboard file
├── smartphones - smartphones.csv        # Raw dataset
└── README.md
```

## 👤 Author
Rupali Patra

🐙 GitHub: https://github.com/PatraRupali
