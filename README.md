#  Swiggy Sales Analysis 

## 📊 Project Overview

A comprehensive data analysis project examining **197,430 food delivery orders** from Swiggy, India's leading food delivery platform, across **28 cities** over an 8-month period (January - August 2025).

This project demonstrates end-to-end data analysis skills including data cleaning, exploratory data analysis (EDA), statistical analysis, and data visualization to derive actionable business insights.

## 🎯 Business Objectives

- 📈 Identify top-performing markets and restaurants
- 💰 Analyze pricing strategies and revenue optimization opportunities
- 👥 Understand customer preferences and ordering patterns
- 📅 Discover temporal trends and seasonality
- 🎯 Provide data-driven recommendations for business growth

## 📁 Dataset Information

| Feature | Description |
|---------|-------------|
| **Records** | 197,430 orders |
| **Time Period** | January - August 2025 |
| **Geographic Coverage** | 28 cities across India |
| **Restaurants** | 993 unique establishments |
| **Dishes** | 59,064 unique items |

### Columns:
- `State` - Indian state
- `City` - City name
- `Order Date` - Date of order
- `Restaurant Name` - Name of restaurant
- `Location` - Specific location within city
- `Category` - Food category
- `Dish Name` - Name of dish ordered
- `Price (INR)` - Order price in Indian Rupees
- `Rating` - Customer rating (1-5)
- `Rating Count` - Number of ratings

## 🛠️ Tools & Technologies

- **Python 3.8+**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib** - Static visualizations
- **Seaborn** - Statistical visualizations
- **Plotly** - Interactive visualizations
- **Jupyter Notebook** - Interactive development environment

## 📊 Key Performance Indicators (KPIs)

| Metric | Value |
|--------|-------|
| **Total Revenue** | ₹53.0M+ |
| **Average Order Value** | ₹268.51 |
| **Average Rating** | 4.34/5.0 |
| **Total Orders** | 197,430 |
| **Total Ratings** | 5.59M+ |

## 🔍 Analysis Highlights

### 1. Geographic Analysis
- **Top Market**: Bengaluru (20,077 orders )
- **Revenue Leaders**: Mumbai, Hyderabad, Jaipur

### 2. Restaurant Performance
- **Top Chains**: McDonald's (13,530 orders), KFC (12,961), Burger King (7,116)
- **Market Concentration**: Top 10 restaurants account for 30%+ of orders

### 3. Temporal Trends
- **Peak Months**:  January, May, August
- **Consistent Performance**: Relatively stable month-over-month
- **Day-of-Week Patterns**: Saturday is the Peak day of sales

### 4. Customer Preferences
- **Popular Categories**: Bold BBQ Veggie Thin n Crispy is the most sold dish
- **Veg vs Non-Veg**: Veg dishes are most sold ones (65.9%)

## 💡 Key Insights

1. **Market Opportunity**: Bengaluru shows highest engagement; opportunity to replicate success in tier-2 cities
2. **Chain Dominance**: Fast-food chains (McDonald's, KFC) dominate; local restaurants need support
3. **Quality Consistency**: High average rating (4.34) indicates strong service quality
4. **Seasonal Stability**: Minimal seasonality suggests consistent demand year-round

## 🎯 Business Recommendations

1. **Geographic Expansion**
   - Replicate Bengaluru's success model in similar tier-1 cities

2. **Restaurant Partnerships**
   - Strengthen relationships with top-performing chains
   - Incentivize local restaurants to improve visibility

3. **Marketing Strategy**
   - Launch campaigns during peak months (August, January)
   - Promote category-specific deals based on regional preferences

4. **Quality Assurance**
   - Maintain high rating standards (4.3+)
   - Address low-rated restaurants proactively

## 📈 Visualizations

The project includes comprehensive visualizations:
- Monthly sales trends
- Daily ordering patterns
- State-wise revenue distribution
- Quarterly performance analysis
- Top cities by sales
- Veg vs Non-Veg analysis
- Price distribution analysis

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.8 or higher
Jupyter Notebook
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/paridhisingh18/swiggy-sales-analysis-python.git
cd swiggy-sales-analysis
```

2. Install required packages
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Launch Jupyter Notebook
```bash
jupyter notebook Swiggy_Sales_Analysis.ipynb
```

## 📦 Requirements

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
plotly>=5.0.0
openpyxl>=3.0.0
jupyter>=1.0.0
```

## 📂 Project Structure

```
swiggy-sales-analysis/
│
├── README.md                          # Project documentation
├── Swiggy_Sales_Analysis.ipynb        # Main analysis notebook
├── swiggy_data.xlsx                   # Dataset
```

## 📝 License

This project is MIT licensed.

## 👤 Author

**Paridhi Singh**
