# Data Visualization Project – Football Leagues Analysis
## Overview

This project focuses on exploratory data analysis and visualization of professional football player performance across three top European leagues. Using a Kaggle dataset, the analysis investigates attacking and defensive effectiveness through carefully selected metrics and visual storytelling.

The notebook demonstrates how data filtering, feature engineering, and visualization techniques can be combined to answer real football analytics questions.

## Dataset

**Source: Kaggle**

Content: Player-level statistics for the current football season

Leagues Analyzed:

English Premier League

La Liga

Bundesliga

## Data Preprocessing

To ensure meaningful comparisons and remove outliers:

Players with ≤ 15 matches played were excluded

Players with ≤ 1000 minutes played were excluded

Dataset reduced from 165 players to a cleaner subset

## Feature Engineering

Several advanced performance metrics were created, including:

Goals per 90 minutes

Assists per 90 minutes

Goal Involvement per 90 minutes

Defensive metrics such as tackles, interceptions, and blocks

These metrics allow fair comparisons independent of playing time.

## Analysis & Visualizations

The project answers multiple football analytics questions, including:

Which league has the most regularly playing players?

Which league performs better offensively?

Which league is strongest defensively?

How effective has Mohamed Salah been this season?

Who is the most effective player based on goal involvements per 90?

Is there a relationship between assists and expected assists (xA)?

## Visualization techniques used:

Scatter plots

Bar charts

Heat Map

Comparative league-level visualizations

## Key Insights

The Premier League shows higher defensive aggression compared to other leagues

Mohamed Salah stands out with elite goal and assist numbers despite fewer matches

Goal involvement per 90 minutes highlights efficiency over raw totals

Assists and expected assists show correlation, but with notable outliers

## Technologies Used

Python

Pandas

Matplotlib

Seaborn

Plotly

Jupyter Notebook / Google Colab

How to Run

Clone the repository

Open the notebook:

Data_Viz_final_GH1026152.ipynb


Run all cells sequentially

You can also open it directly in Google Colab using the badge at the top of the notebook.

Author

Indranil
