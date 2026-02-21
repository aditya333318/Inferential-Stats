# 📊 Inferential Statistics – Normality Testing using Python

## 📌 Project Overview
This project demonstrates how to perform **Inferential Statistical Analysis** in Python, focusing on testing whether a dataset follows a normal distribution using the **Shapiro–Wilk Test**.

The notebook contains step-by-step implementation, interpretation of results, and visualization of data distribution.

<img width="641" height="450" alt="Screenshot 2026-02-21 224252" src="https://github.com/user-attachments/assets/8507927d-3e09-457c-9046-1ee84db1763e" />

## 🎯 Objectives
- Understand the concept of hypothesis testing
- Perform Shapiro–Wilk normality test
- Interpret p-values correctly
- Visualize distribution of numerical data
- Make statistical decisions based on significance level (α = 0.05)

---

## 📂 Dataset Description
The datasets used in this project are manually created numerical samples (exam-score type data and measurement data).  

Characteristics:
- 1D numerical data
- Continuous values
- Sample size between 40–70 observations
- Used for demonstrating inferential statistical testing

No external dataset is required.

---

## 🛠️ Technologies Used
- Python
- Pandas
- SciPy
- Seaborn
- Matplotlib

---

## 📊 Statistical Test Used

### Shapiro–Wilk Test
- **Null Hypothesis (H₀):** Data is normally distributed  
- **Alternative Hypothesis (H₁):** Data is not normally distributed  
- Significance Level (α) = 0.05
<img width="1005" height="676" alt="Screenshot 2026-02-21 223750" src="https://github.com/user-attachments/assets/bea1d367-10d6-43c8-9a6b-147bbc37b025" />

Decision Rule:
- If p-value > 0.05 → Fail to reject H₀ (Data is normal)
- If p-value ≤ 0.05 → Reject H₀ (Data is not normal)

---

## 📈 Key Learning Outcomes
- Understanding distribution assumptions
- Practical implementation of statistical testing
- Interpreting statistical output
- Applying inferential statistics in real-world scenarios

---

## 🚀 How to Run
1. Clone the repository
2. Install required libraries:
   ```bash
   pip install pandas scipy seaborn matplotlib
   ```
3. Open the notebook:
   ```bash
   jupyter notebook Inferential_stats.ipynb
   ```

---

## 📌 Conclusion
This project provides a practical understanding of normality testing using Python. It demonstrates how statistical tests help in validating assumptions before applying advanced analytical models.


---

⭐ If you found this project helpful, consider giving it a star!
