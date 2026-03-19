# Customer Segmentation & Statistical Analysis 📊

##  Project Overview
This project aims to analyze customer segments (A, B, C, D) to identify key demographic drivers. Beyond standard Exploratory Data Analysis (EDA), I utilized **statistical hypothesis testing** to validate whether the observed differences between segments are statistically significant.

##  Tech Stack
- Language:Python
- Libraries: Pandas, NumPy, Matplotlib, Seaborn
- Statistical Analysis: SciPy (`scipy.stats`)
- Environment:Google Colab / Jupyter Notebook

## Key Analysis & Methodology

### 1. Exploratory Data Analysis (EDA)
- Visualized Age Distribution across segments using Boxplots and Histograms.
- Analyzed Spending Scores in relation to Family Size.
- Investigated the impact of Marital Status (`Ever_Married`) on segment classification.

### 2. Statistical Hypothesis Testing (The Core)
To move beyond visual intuition, I applied the following tests:
- One-Way ANOVA:To determine if the Mean Age differs significantly across Segments A, B, C, and D.
- Chi-Square Test of Independence:To check the association between categorical variables like Gender and Segmentation.
- Correlation (Pearson):To evaluate the relationship between **Age** and **Work Experience**.

##  Key Insights
- Segment C is characterized by a more mature, predominantly married demographic.
- Segment D consists mainly of younger customers with entry-level work experience.
- Family Size vs. Spending:Smaller households tend to have higher spending scores compared to larger families.
- Statistical Validation: ANOVA confirmed that age differences between segments are statistically significant ($p < 0.05$).

##  How to Run
1. Clone the repository.
2. Open the `.ipynb` file in Google Colab or Jupyter Notebook.
3. Ensure `scipy` and `seaborn` are installed.
