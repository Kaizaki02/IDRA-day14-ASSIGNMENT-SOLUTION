# Food Delivery Business Performance — Visualization Portfolio

**Day 14 Assignment — Data Visualization with Matplotlib & Seaborn**

## Overview
This repository contains a Jupyter notebook that explores a Food Delivery Business
Performance dataset (360 daily order-batch records across 8 cities, 6 cuisines, 3 order
channels, and 4 weather conditions in 2025) using Matplotlib and Seaborn.

## Contents
- `Food_Delivery_Visualization_Portfolio.ipynb` — full visualization portfolio with
  interpretations and a final summary of findings.
- `food_delivery_data.csv` — source dataset used by the notebook.

## Visualizations included
- Dual-axis line plot: monthly orders vs. revenue trend
- Bar chart: total revenue by city
- Box plot: customer rating distribution by city
- Bar chart: total orders by cuisine
- Violin plot: delivery time distribution by cuisine
- Regression scatter plot: marketing spend vs. revenue
- Scatter plot: delivery time vs. customer rating (colored by weather)
- Box plot: order volume by weather condition
- Bar chart: average delivery time by weather condition
- Count plot: order batches by order channel
- Bar chart: average order value by order channel
- Histograms: delivery time and customer rating distributions
- Correlation heatmap of key business metrics

## How to run
1. Clone this repository.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open `Food_Delivery_Visualization_Portfolio.ipynb` in Jupyter or upload it to
   [Google Colab](https://colab.research.google.com/) along with `food_delivery_data.csv`.
4. Run all cells.

## Key findings
See the **Summary of Key Findings** section at the end of the notebook for the full
write-up. In brief: revenue growth is volume-driven, delivery speed is a meaningful driver
of customer ratings (especially in bad weather), marketing spend has only a moderate
relationship with revenue, and customer retention tracks service quality more than
discounting.
