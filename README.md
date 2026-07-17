# Regional-Sales-Analysis

<img width="1062" height="595" alt="Screenshot 2026-07-17 093748" src="https://github.com/user-attachments/assets/816122e3-ec4e-4dd9-b50b-29c6fff615ee" />

<img width="1067" height="595" alt="Screenshot 2026-07-17 093817" src="https://github.com/user-attachments/assets/0e224b90-58da-43cf-a82a-b7c84d657555" />

Data analysis project on Acme Co.'s 2014-2018 sales data, identifying key revenue and profit drivers across products, channels, and regions, and uncovering seasonal trends.

## Project Structure
```
├── notebook/
│   └── EDA_Regional_Sales_Analysis.ipynb   # Python EDA - cleaning, feature engineering, visualizations
├── dashboard/
│   └── deshboard.pbix                      # Power BI dashboard
└── README.md
```

## What's Covered
- **Data Wrangling**: Merging sales, customer, product, and region tables; null/duplicate checks; feature engineering (total cost, profit, profit margin %)
- **Exploratory Analysis**: Monthly/seasonal revenue trends, top products by revenue and margin, sales by channel, order value distribution, price vs. margin, regional and state-level sales (including a choropleth map), top customers, customer segmentation, and a correlation heatmap
- **Power BI**: Dashboard visualizing the above metrics

## Key Insights
- Revenue held steady between ~$23M-$26.5M across 2014-2017, with recurring seasonal peaks in late spring/early summer and troughs in January/April
- Wholesale is the dominant sales channel (54% of revenue), followed by distributors (~31%) and exports (~15%)
- The West region led sales (~$360M, ~35% of total), with California the top individual state (~$230M)
- Profit and revenue are strongly correlated (0.87); profit margins showed no clear relationship with unit price

## Tools Used
Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly) · Power BI

## Author
Mayank Ahir
[LinkedIn](https://www.linkedin.com/in/mayank-ahir-4514a537b) · [GitHub](https://github.com/mayankahir1717)
