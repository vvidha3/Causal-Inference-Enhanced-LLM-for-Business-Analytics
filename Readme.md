## Causal Inference Enhanced LLM for Business Analytics

This project demonstrates a causal inference pipeline to analyze the effectiveness of a marketing campaign and uses a Large Language Model (LLM) to summarize the findings. The primary goal is to provide robust, causally-informed insights into the impact of a marketing intervention on customer spending.

***

## Project Steps
1. **Data Preprocessing and Feature Engineering**

The initial dataset (marketing_campaign.xlsx) is loaded and cleaned. Several columns are dropped, a new TotalAmountSpent column is created, and item-specific spending columns are renamed (e.g., 'MntWines' to 'Item A'). A new column T/C is created to indicate whether a customer was exposed to any of the five marketing campaigns, serving as the treatment variable (1 for treatment, 0 for control).

***

2. **Exploratory Data Analysis (EDA)**

The preprocessed data is explored through various visualizations, including:

A correlation matrix to identify relationships between variables like Income and TotalAmountSpent.

Histograms and box plots to visualize the distribution of income and spending across the treatment and control groups.

The analysis reveals a strong positive correlation between Income and TotalAmountSpent (~0.75), suggesting that higher-income customers spend more.

***

3. **Causal Inference with Propensity Score Matching (PSM)**

Problem: The project addresses the challenge of confounding variables, which influence both the treatment assignment and the outcome.

Method: Propensity Score Matching (PSM) is used to create a balanced dataset where the treatment and control groups are comparable.

**Steps:**

The Income column's missing values are filled with the median.

Education and Marital_Status are converted to numerical values using Label Encoding.

SMOTE (Synthetic Minority Over-sampling Technique) is applied to balance the number of customers in the treatment and control groups.

A logistic regression model is used to estimate propensity scores based on potential confounders such as Year_Birth, Income, Kidhome, and Teenhome.

Nearest Neighbor Matching is performed to match each treated customer to a similar control customer based on their propensity scores.

***

4. **Estimating and Analyzing the Average Treatment Effect (ATE)**

After matching, the Average Treatment Effect (ATE) is calculated by comparing the average spending of the treated group with the average spending of the matched control group.

The project also includes a sensitivity analysis to check the robustness of the ATE estimate to unobserved biases.

Visualizations like box plots and bar charts are generated to compare the spending of the two groups and illustrate the causal effect.

***

5. **LLM Integration**

A Hugging Face BART model is used to summarize the causal analysis findings. The LLM's output is enhanced with specific causal insights, including effect estimates from different methods (e.g., propensity score matching, linear regression) and results from the sensitivity analysis. This demonstrates how causal inference can add quantitative and qualitative context to an LLM's response, making it more informative and reliable for business decision-making.

***

## Link to dataset
https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign

***