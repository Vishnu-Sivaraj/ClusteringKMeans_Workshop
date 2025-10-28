
# K-Means Clustering on Retail Store Inventory

## Project Overview
This project applies the K-Means clustering algorithm to segment products based on their price from a retail store inventory dataset. The goal is to support pricing strategy and marketing decisions by identifying distinct pricing segments.

## Dataset Description
The dataset contains 73,100 rows and 15 columns, including features such as Date, Store ID, Product ID, Category, Region, Inventory Level, Units Sold, Units Ordered, Demand Forecast, Price, Discount, Weather Condition, Holiday/Promotion, Competitor Pricing, and Seasonality.

## Steps in the Notebook
1. **Data Cleaning**: Removed rows with missing values in the 'Price' column.
2. **Exploratory Data Analysis (EDA)**: Visualized the distribution and boxplot of prices.
3. **Descriptive Statistics**: Used `describe()` to summarize price data.
4. **Standardization**: Applied `StandardScaler` to normalize the 'Price' column.
5. **K-Means Clustering**: Clustered standardized prices into 3 segments.
6. **Visualizations**:
   - Histogram of price clusters
   - Scatter plot of data points with cluster assignments
   
7. **Interpretations**:
   - Identified low, mid, and high-priced product segments
   - Explained business implications of each cluster

## Business Use Case
Clustering helps group products into pricing segments:
- Low-priced products: High volume sales
- Mid-range products: Steady revenue
- High-priced products: Premium offerings with high margins

This segmentation supports targeted marketing and optimized pricing strategies.

## How to Run the Notebook
1. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the notebook:
   ```bash
   jupyter notebook kmeans_notebook.ipynb
   ```

## Requirements and Installation
Required Python packages are listed in `requirements.txt`:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- nbformat

## Key Insights and Questions Answered
- **Best value of K**: Can be determined using the Elbow Method.
- **Algorithm stopping criteria**: Stops when cluster assignments stabilize or max iterations are reached.
- **Dimensionality**: K-Means works with multi-dimensional data; visualization becomes complex beyond 3D.

## File Structure
- `retail_store_inventory.csv`: Dataset file
- `kmeans_notebook.ipynb`: Main analysis notebook
- `requirements.txt`: Python dependencies
- `README.md`: Project overview and instructions
