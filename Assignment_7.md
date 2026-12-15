**Name:** Soniya Chand  
**Roll No.:** 231341  

# Point Biserial Correlation (r_pb)

## 1. Overview
**Point Biserial Correlation** measures the strength and direction of the linear relationship between:
- One **continuous (interval/ratio)** variable (Y), and
- One **genuinely dichotomous (two-category)** variable (X), such as *Pass/Fail*, *Yes/No*, or *Treatment/Control*.

Mathematically, it is equivalent to the **Pearson correlation coefficient (r)** calculated when the dichotomous variable is coded numerically as **0** and **1**.

---

## 2. Key Assumptions
1. One variable is continuous; the other is naturally dichotomous (coded as `0` and `1`).
2. No significant outliers in the continuous variable for either group.
3. Approximately normal distribution of the continuous variable within each group.
4. Roughly equal variances of the continuous variable across the two groups (homogeneity of variance).

---

## 3. Core Formulas

### Standard Formula
r_pb = ((Ȳ_1 - Ȳ_0) / s_y) * sqrt((n_1 * n_0) / (n * (n - 1)))

Where:
- **Ȳ_1** = mean of the continuous variable for group coded as `1`
- **Ȳ_0** = mean of the continuous variable for group coded as `0`
- **s_y** = sample standard deviation of all Y values:
  `s_y = sqrt( (1 / (n - 1)) * Σ(Y_i - Ȳ)² )`
- **n_1** = number of observations in group `1`
- **n_0** = number of observations in group `0`
- **n** = `n_1 + n_0` = total number of observations

### Alternative Formula (Using Proportions)
Let `p = n_1 / n` and `q = n_0 / n = 1 - p`. Then:

r_pb = ((Ȳ_1 - Ȳ_0) / s_y) * sqrt(p * q * (n / (n - 1)))

### Significance Test (t-statistic)
t = r_pb * sqrt((n - 2) / (1 - r_pb²)),   with df = n - 2

---

## 4. Interpretation
- **Range:** `-1 ≤ r_pb ≤ +1`
- **r_pb > 0:** Higher continuous scores tend to align with group `1`.
- **r_pb < 0:** Higher continuous scores tend to align with group `0`.
- **r_pb = 0:** No linear relationship between the two variables.
- **Effect Size / Explained Variance:** `r_pb²` represents the proportion of variance in the continuous variable accounted for by the binary group variable.

---

## 5. Numerical Example
Suppose we examine exam scores (Y) for `n = 6` students based on whether they attended extra tutoring (X: `1 = Yes`, `0 = No`):

| Student | Tutoring (X) | Score (Y) |
| :---: | :---: | :---: |
| 1 | 1 | 88 |
| 2 | 1 | 82 |
| 3 | 1 | 85 |
| 4 | 0 | 70 |
| 5 | 0 | 74 |
| 6 | 0 | 69 |

### Step 1: Group Sizes and Means
- **Group 1 (`X = 1`):** `n_1 = 3`, `Ȳ_1 = (88 + 82 + 85) / 3 = 85.0`
- **Group 0 (`X = 0`):** `n_0 = 3`, `Ȳ_0 = (70 + 74 + 69) / 3 = 71.0`
- **Overall mean:** `Ȳ = (88 + 82 + 85 + 70 + 74 + 69) / 6 = 468 / 6 = 78.0`

### Step 2: Overall Sample Standard Deviation (s_y)
Σ(Y_i - Ȳ)² = (88 - 78)² + (82 - 78)² + (85 - 78)² + (70 - 78)² + (74 - 78)² + (69 - 78)²
             = 100 + 16 + 49 + 64 + 16 + 81 = 326

s_y = sqrt(326 / (6 - 1)) = sqrt(326 / 5) = sqrt(65.2) ≈ 8.0747

### Step 3: Compute r_pb
r_pb = ((85.0 - 71.0) / 8.0747) * sqrt((3 * 3) / (6 * 5))
     = (14.0 / 8.0747) * sqrt(9 / 30)
     = 1.7338 * sqrt(0.3)
     ≈ 1.7338 * 0.5477 ≈ 0.9496

### Conclusion
`r_pb ≈ 0.95` indicates a very strong positive relationship between attending extra tutoring and achieving higher exam scores in this sample.
