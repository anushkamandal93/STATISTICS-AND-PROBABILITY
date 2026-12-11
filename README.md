[README.md](https://github.com/user-attachments/files/36195136/README.1.md)
# 📈 Statistics for Data Science

Notes and hands-on Python practice for the statistics that data science is built on: from reading tables and charts, through descriptive statistics and probability, to hypothesis testing.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-8caae6?logo=scipy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter%20%2F%20Colab-orange?logo=jupyter&logoColor=white)

---

## 📚 Table of Contents

- [What's Inside](#-whats-inside)
- [Repository Structure](#-repository-structure)
- [Topics in the Notes](#-topics-in-the-notes-statisticspdf)
- [Notebooks](#-notebooks)
- [Formula Cheat Sheet](#-formula-cheat-sheet)
- [Getting Started](#-getting-started)
- [Learning Path](#-suggested-learning-path)

---

## 🎯 What's Inside

| File | Type | What it covers |
|---|---|---|
| `Statistics.pdf` | Slides (270) | The full course: data presentation, descriptive statistics, probability, hypothesis testing |
| `Outliers.ipynb` | Notebook | Detecting and removing outliers with a boxplot and the IQR method |
| `Z_Test___P_Test.ipynb` | Notebook | Z-test by formula, p-value calculation, one-sample t-test with SciPy |

---

## 🗂 Repository Structure

```
.
├── Statistics.pdf              # 270-slide course notes
├── Outliers.ipynb              # IQR outlier detection
├── Z_Test___P_Test.ipynb       # Z-test, p-values and t-test
└── README.md
```

---

## 📖 Topics in the Notes (`Statistics.pdf`)

The deck moves from describing data, to quantifying it, to drawing conclusions from it.

### 1. Presenting data
| Topic | Slides |
|---|---|
| One-way table | 2–10 |
| Bar graph | 12–20 |
| Pie chart | 21–26 |
| Line graph | 27–34 |
| Ogives | 35 |
| Two-way table | 37–47 |
| Relative frequency table | 49–53 |
| Joint distribution | 54–56 |
| Histograms | 58–65 |

### 2. Descriptive statistics
| Topic | Slides |
|---|---|
| Measures of central tendency (mean, median, mode) | 68–77 |
| Measures of spread | 79–91 |
| Outliers | 93–105 |
| 5-number summary | 107–112 |
| Mean, variance and standard deviation | 118–127 |
| Density curve | 129–142 |
| Z-score | 144–157 |
| Covariance | 159–164 |
| Correlation | 165–168 |

### 3. Probability
| Topic | Slides |
|---|---|
| Probability basics | 170–177 |
| Addition rule | 179–188 |
| Independent events | 190–192 |
| Conditional probability | 193–200 |
| Dependent events | 201 |
| Practice questions | 202–203 |
| Bayes' theorem | 204–214 |

### 4. Inferential statistics
| Topic | Slides |
|---|---|
| Descriptive vs inferential statistics | 215–217 |
| Hypothesis testing | 218–228 |
| Type 1 and Type 2 errors | 229–233 |
| One-tailed and two-tailed tests | 234–237 |
| Z-test | 239–248 |
| T-test | 249–254 |
| Two-sample tests | 255–261 |
| Chi-square test | 262–270 |

---

## 📓 Notebooks

### `Outliers.ipynb`: Finding Outliers with the IQR Method

An outlier is a value far from the rest of the data. This notebook finds them in a small dataset and removes them.

**Steps**
1. Create a dataset (21 values, including `-120` and `210`).
2. Draw a **boxplot** with Seaborn to spot outliers visually.
3. Compute **Q1** and **Q3** with `np.percentile`, then `IQR = Q3 − Q1`.
4. Set the **fences**: lower = Q1 − 1.5 × IQR, upper = Q3 + 1.5 × IQR.
5. Keep only values inside the fences.

**Result**

| Q1 | Q3 | IQR | Lower fence | Upper fence |
|---|---|---|---|---|
| 18 | 47 | 29 | −25.5 | 90.5 |

The values **−120** and **210** fall outside the fences and are removed, leaving 19 clean values.

### `Z_Test___P_Test.ipynb`: Z-Test, P-Value and T-Test

**1. Z-test by formula.** Known population mean (μ = 50) and standard deviation (σ = 5), sample of 9 values.

| Step | Value |
|---|---|
| Sample mean | 50.78 |
| Z-score | 0.467 |
| Two-tailed p-value | 0.641 |
| Decision | **Fail to reject the null hypothesis** |

The p-value comes from the normal distribution: `p = 2 × (1 − norm.cdf(|z|))`.

**2. Manual z-score practice.** Worked examples such as sample mean 72 vs population mean 75 (σ = 10, n = 40), compared against the critical value 1.64 for a one-tailed test.

**3. One-sample t-test with SciPy.** Uses `ttest_1samp` when the population standard deviation is unknown.
- Sample: 10 values, hypothesised mean 150
- Decision rule: reject the null hypothesis if `p < 0.05`

---

## 🧾 Formula Cheat Sheet

| Concept | Formula |
|---|---|
| Mean | x̄ = Σx / n |
| Variance (sample) | s² = Σ(x − x̄)² / (n − 1) |
| Standard deviation | s = √variance |
| Z-score (single value) | z = (x − μ) / σ |
| IQR | IQR = Q3 − Q1 |
| Outlier fences | Q1 − 1.5·IQR  and  Q3 + 1.5·IQR |
| Z-test statistic | z = (x̄ − μ) / (σ / √n) |
| T-test statistic | t = (x̄ − μ) / (s / √n) |
| Conditional probability | P(A∣B) = P(A ∩ B) / P(B) |
| Bayes' theorem | P(A∣B) = P(B∣A) · P(A) / P(B) |
| Addition rule | P(A ∪ B) = P(A) + P(B) − P(A ∩ B) |

**Choosing a test**

| Situation | Test |
|---|---|
| Population σ known, large sample | Z-test |
| Population σ unknown, small sample | T-test |
| Comparing two groups | Two-sample test |
| Relationship between categorical variables | Chi-square test |

**Decision rule:** if the p-value is less than the significance level α (usually 0.05), reject the null hypothesis. Otherwise, fail to reject it.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook / JupyterLab, or a Google account for Google Colab

### Run locally

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

pip install numpy scipy seaborn matplotlib notebook
jupyter notebook
```

### Run on Google Colab

1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Choose **File → Upload notebook** and select a notebook
3. Choose **Runtime → Run all**

---

## 🧭 Suggested Learning Path

1. Read slides 1–66 for tables, charts and histograms
2. Slides 67–142 for central tendency, spread, outliers and density curves, then run `Outliers.ipynb`
3. Slides 144–168 for z-score, covariance and correlation
4. Slides 170–214 for probability and Bayes' theorem
5. Slides 215–270 for hypothesis testing, then run `Z_Test___P_Test.ipynb`

---

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 📄 License

This project is for educational purposes. Add a license of your choice (for example MIT) if you plan to share it publicly.

---

⭐ If you found this helpful, consider giving the repository a star!
