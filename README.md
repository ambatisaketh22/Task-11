# Task 11: A/B Testing — Hypothesis Testing in Python

## Objective
The objective of this task is to perform an **A/B test** to compare the performance of **control** and **exposed (test)** ad campaigns using **conversion rate** as the primary metric. Statistical hypothesis testing is applied to determine whether the observed difference between the two groups is significant and to provide a final business recommendation.

This task is part of the **Data Analyst Internship – Task 11** assignment.

---

## Tools & Technologies
- **Platform:** Google Colab  
- **Programming Language:** Python  
- **Libraries Used:**
  - pandas
  - numpy
  - scipy
  - matplotlib

---

## Dataset
- Marketing / E-commerce A/B Testing Dataset  

The dataset contains:
- Control group data  
- Exposed (test) group data  
- Conversion rate metric  

---

## Methodology
The analysis was performed using the following steps:

1. Loaded the dataset and identified control and exposed groups  
2. Defined hypotheses:
   - **Null Hypothesis (H₀):** No significant difference in conversion rate between control and exposed groups  
   - **Alternative Hypothesis (H₁):** A significant difference exists between the two groups  
3. Set the significance level at **α = 0.05 (95% confidence level)**  
4. Calculated mean conversion rates for both groups  
5. Performed an **independent t-test** to compare group means  
6. Evaluated the **p-value** to determine statistical significance  
7. Summarized results and derived a final recommendation  

---

## Results
- The exposed group showed a difference in mean conversion rate compared to the control group.
- An independent t-test was conducted at a 95% confidence level.
- The obtained **p-value indicates statistical significance**.

---

## Final Recommendation
Based on the hypothesis testing results, the difference between the control and exposed ad campaigns is statistically significant.  
Therefore, it is **recommended to deploy the exposed ad campaign** to improve overall conversion performance :contentReference[oaicite:0]{index=0}.

---

## Key Concepts Applied
- A/B Testing  
- Hypothesis Testing  
- Independent t-test  
- p-value interpretation  
- Statistical significance  

---

## Conclusion
This project demonstrates the application of **statistical hypothesis testing** to evaluate marketing performance. The analysis supports **data-driven decision-making** by identifying the more effective ad campaign based on conversion rate.
