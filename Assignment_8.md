**Name:** Soniya Chand  
**Roll No.:** 231341  

# Hypothesis Testing: P-value, T-value, and Chi-Square (χ²) Test

## 1. Brief Theory & Core Formulas

### Hypothesis Testing Basics
- **Null Hypothesis (H_0):** Assumes no significant difference, effect, or relationship exists.
- **Alternative Hypothesis (H_1):** Assumes a significant difference, effect, or relationship exists.
- **Significance Level (α):** The probability threshold for rejecting `H_0` (commonly `α = 0.05`).

### P-value
- The probability of obtaining test results at least as extreme as the observed data, assuming `H_0` is true.
- **Decision Rule:**
  - If `p-value ≤ α`: Reject `H_0` (statistically significant).
  - If `p-value > α`: Fail to reject `H_0` (not statistically significant).

### T-value (Student's t-Test)
Used to compare sample means when the population standard deviation (`σ`) is unknown and sample sizes are small.
- **One-Sample t-Test:**
  `t = (x̄ - μ_0) / (s / sqrt(n))`,   with `df = n - 1`
- **Two-Sample t-Test (Equal Variances):**
  - Pooled Variance: `s_p² = ((n_1 - 1)s_1² + (n_2 - 1)s_2²) / (n_1 + n_2 - 2)`
  - Test Statistic: `t = (x̄_1 - x̄_2) / sqrt(s_p² * (1/n_1 + 1/n_2))`,   with `df = n_1 + n_2 - 2`

### Z-Test for Proportions
Used to compare a sample proportion (`p̂`) against a hypothesized population proportion (`p_0`) for large samples:
- `z = (p̂ - p_0) / sqrt((p_0 * (1 - p_0)) / n)`

### Chi-Square (χ²) Test
Used for categorical data to test whether observed frequencies (`O_i`) differ significantly from expected frequencies (`E_i`).
- **Formula:** `χ² = Σ((O_i - E_i)² / E_i)`
- **Goodness-of-Fit Test:** Tests if sample data fits a claimed distribution (`df = k - 1`, where `k` = number of categories).
- **Test of Independence:** Tests if two categorical variables in a contingency table are independent:
  - Expected Cell Frequency: `E = (Row Total × Column Total) / Grand Total`
  - Degrees of Freedom: `df = (r - 1)(c - 1)`

---

## 2. Solved Numericals

### P-value Problems

#### Problem 1: One-Sample t-Test
**Question:** Given sample data `[3.2, 3.5, 3.7, 3.9, 4.0]` and population mean `μ_0 = 3.0`, calculate the t-statistic and two-tailed p-value (`α = 0.05`).

**Solution:**
1. **Sample mean (`x̄`):**
   `x̄ = (3.2 + 3.5 + 3.7 + 3.9 + 4.0) / 5 = 19.3 / 5 = 3.86`
2. **Sample standard deviation (`s`):**
   `s = sqrt( ((3.2 - 3.86)² + (3.5 - 3.86)² + (3.7 - 3.86)² + (3.9 - 3.86)² + (4.0 - 3.86)²) / (5 - 1) )`
   `s = sqrt( (0.4356 + 0.1296 + 0.0256 + 0.0016 + 0.0196) / 4 ) = sqrt(0.612 / 4) = sqrt(0.153) ≈ 0.391`
3. **t-statistic:**
   `t = (3.86 - 3.0) / (0.391 / sqrt(5)) = 0.86 / 0.1749 ≈ 4.914`
4. **Degrees of freedom:**
   `df = n - 1 = 5 - 1 = 4`
5. **Two-tailed p-value:**
   `p-value = 2 × P(T > 4.914) ≈ 0.008`

**Interpretation:** Since `p < 0.05`, we reject `H_0` at `α = 0.05`.

---

#### Problem 2: Two-Sample t-Test
**Question:** Given Sample 1 `[10, 12, 14, 15, 16]` and Sample 2 `[11, 12, 13, 14, 15]`, calculate the t-statistic and two-tailed p-value assuming equal variances (`α = 0.05`).

**Solution:**
1. **Sample means:**
   `x̄_1 = (10 + 12 + 14 + 15 + 16) / 5 = 13.4`
   `x̄_2 = (11 + 12 + 13 + 14 + 15) / 5 = 13.0`
2. **Sample variances:**
   `s_1² = ((10 - 13.4)² + ... + (16 - 13.4)²) / 4 = 23.0 / 4 = 5.75`
   `s_2² = ((11 - 13.0)² + ... + (15 - 13.0)²) / 4 = 10.0 / 4 = 2.5`
3. **Pooled variance (`s_p²`):**
   `s_p² = ((4 × 5.75) + (4 × 2.5)) / (5 + 5 - 2) = 33 / 8 = 4.125`
4. **t-statistic:**
   `t = (13.4 - 13.0) / sqrt(4.125 × (1/5 + 1/5)) = 0.4 / sqrt(1.65) ≈ 0.312`
5. **Degrees of freedom:**
   `df = n_1 + n_2 - 2 = 8`
6. **Two-tailed p-value:**
   `p-value ≈ 0.76`

**Interpretation:** Since `p > 0.05`, we fail to reject `H_0` at `α = 0.05`.

---

#### Problem 3: z-Test for Proportions
**Question:** A coin flipped 100 times shows 58 heads. Test fairness (`H_0 : p = 0.5`). Calculate z-statistic and two-tailed p-value (`α = 0.05`).

**Solution:**
1. **Sample proportion:**
   `p̂ = 58 / 100 = 0.58`
2. **z-statistic:**
   `z = (0.58 - 0.5) / sqrt((0.5 × 0.5) / 100) = 0.08 / 0.05 = 1.6`
3. **Two-tailed p-value:**
   `p-value = 2 × P(Z > 1.6) = 2 × 0.0548 = 0.1096`

**Interpretation:** Since `p > 0.05`, we fail to reject `H_0` at `α = 0.05`.

---

### T-value Problems

#### Problem 4: One-Sample t-Test
**Question:** Given `n = 25`, `x̄ = 8`, `s = 5`, and `μ_0 = 10`, calculate the t-statistic.

**Solution:**
`t = (x̄ - μ_0) / (s / sqrt(n)) = (8 - 10) / (5 / sqrt(25)) = -2 / 1 = -2`

---

#### Problem 5: Two-Sample t-Test
**Question:** Given Sample 1 (`n_1 = 10`, `x̄_1 = 50`, `s_1 = 5`) and Sample 2 (`n_2 = 12`, `x̄_2 = 55`, `s_2 = 6`), calculate the t-statistic assuming equal variances.

**Solution:**
1. **Pooled variance:**
   `s_p² = ((9 × 25) + (11 × 36)) / (10 + 12 - 2) = (225 + 396) / 20 = 31.05`
2. **t-statistic:**
   `t = (50 - 55) / sqrt(31.05 × (1/10 + 1/12)) = -5 / sqrt(5.692) ≈ -2.095`

---

### Chi-Square (χ²) Test Problems

#### Problem 6: Goodness-of-Fit Test
**Question:** A die rolled 60 times shows frequencies `[10, 8, 12, 15, 7, 8]`. Test fairness (expected `E_i = 10` for all faces). Calculate `χ²` statistic.

**Solution:**
`χ² = (10 - 10)²/10 + (8 - 10)²/10 + (12 - 10)²/10 + (15 - 10)²/10 + (7 - 10)²/10 + (8 - 10)²/10`
`χ² = 0 + 0.4 + 0.4 + 2.5 + 0.9 + 0.4 = 4.6`

---

#### Problem 7: Test of Independence
**Question:** Calculate `χ²` statistic for the contingency table below (`n = 100`):

| Group | Yes | No |
| :---: | :---: | :---: |
| A | 20 | 30 |
| B | 25 | 25 |

**Solution:**
1. **Expected frequencies:**
   - `E_(A,Yes) = (50 × 45) / 100 = 22.5`
   - `E_(A,No) = (50 × 55) / 100 = 27.5`
   - `E_(B,Yes) = (50 × 45) / 100 = 22.5`
   - `E_(B,No) = (50 × 55) / 100 = 27.5`
2. **Calculate `χ²`:**
   `χ² = (20 - 22.5)²/22.5 + (30 - 27.5)²/27.5 + (25 - 22.5)²/22.5 + (25 - 27.5)²/27.5`
   `χ² = 0.2778 + 0.2273 + 0.2778 + 0.2273 = 1.0102`

---

#### Problem 8: Goodness-of-Fit Test (Ratio)
**Question:** Given observed counts `[90, 30, 40, 10]` and expected ratio `9 : 3 : 3 : 1` (`n = 170`), calculate `χ²` statistic.

**Solution:**
1. **Expected frequencies (`9 + 3 + 3 + 1 = 16` parts):**
   - `E_1 = (9 / 16) × 170 = 95.625`
   - `E_2 = (3 / 16) × 170 = 31.875`
   - `E_3 = (3 / 16) × 170 = 31.875`
   - `E_4 = (1 / 16) × 170 = 10.625`
2. **Calculate `χ²`:**
   `χ² = (90 - 95.625)²/95.625 + (30 - 31.875)²/31.875 + (40 - 31.875)²/31.875 + (10 - 10.625)²/10.625`
   `χ² = 0.331 + 0.110 + 2.071 + 0.037 = 2.549`
````[cite: 4, 5, 6, 7, 8, 9, 10]