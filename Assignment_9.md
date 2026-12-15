**Name:** Soniya Chand  
**Roll No.:** 231341  

# Linear Regression

## 1. Definition
**Linear Regression** is a statistical method and supervised machine learning algorithm used to model the relationship between a **dependent (target) variable (Y)** and one or more **independent (predictor) variables (X)** by fitting a straight line (or hyperplane) to observed data. It is primarily used to **predict continuous numerical values**.

- **Example:** Predicting monthly sales (Y) based on advertising expenditure (X).

---

## 2. Types of Linear Regression

### (a) Simple Linear Regression
Models the relationship between **one independent variable (X)** and **one dependent variable (Y)** using a straight line:

Y = β_0 + β_1 * X + ε

Where:
- **Y** = dependent variable (predicted/target value)
- **X** = independent variable (feature/input)
- **β_0** = y-intercept (predicted value of Y when `X = 0`)
- **β_1** = slope (change in Y for a 1-unit increase in X)
- **ε** = random error term (residual)

### (b) Multiple Linear Regression
Models the relationship between **two or more independent variables (`X_1, X_2, ..., X_k`)** and **one dependent variable (Y)**:

Y = β_0 + β_1 * X_1 + β_2 * X_2 + ... + β_k * X_k + ε

---

## 3. Ordinary Least Squares (OLS) Formulas
OLS finds the best-fitting line by minimizing the **Sum of Squared Residuals (SSR)**:

SSR = Σ(Y_i - Ŷ_i)²

### Slope (β_1)
β_1 = Σ((X_i - X̄)(Y_i - Ȳ)) / Σ(X_i - X̄)²

*(Alternative form using correlation `r` and standard deviations `s_x, s_y`)*:  
β_1 = r * (s_y / s_x)

### Intercept (β_0)
β_0 = Ȳ - β_1 * X̄

### Prediction Equation
Ŷ = β_0 + β_1 * X

---

## 4. Key Assumptions (LINE)
1. **Linearity:** The relationship between X and the mean of Y is linear.
2. **Independence:** Observations and residuals are independent of each other.
3. **Normality:** Residuals (`ε = Y - Ŷ`) are approximately normally distributed.
4. **Equal Variance (Homoscedasticity):** Residuals have constant variance across all levels of X.

---

## 5. Model Evaluation Metrics
- **Mean Squared Error (MSE):**
  `MSE = (1 / n) * Σ(Y_i - Ŷ_i)²`
- **Root Mean Squared Error (RMSE):**
  `RMSE = sqrt(MSE)`
- **Mean Absolute Error (MAE):**
  `MAE = (1 / n) * Σ|Y_i - Ŷ_i|`
- **Coefficient of Determination (R²):**
  `R² = 1 - (SS_res / SS_tot) = 1 - ( Σ(Y_i - Ŷ_i)² / Σ(Y_i - Ȳ)² )`  
  *(Represents the proportion of variance in Y explained by X; ranges from `0` to `1`.)*

---

## 6. Numerical Example
Suppose we want to predict exam score (Y) from hours studied (X) for `n = 4` students:

| Student | Hours Studied (X) | Exam Score (Y) |
| :---: | :---: | :---: |
| 1 | 2 | 65 |
| 2 | 3 | 70 |
| 3 | 5 | 80 |
| 4 | 6 | 85 |

### Step 1: Compute Means
- `X̄ = (2 + 3 + 5 + 6) / 4 = 16 / 4 = 4.0`
- `Ȳ = (65 + 70 + 80 + 85) / 4 = 300 / 4 = 75.0`

### Step 2: Compute Slope (β_1)
- `Σ(X_i - X̄)(Y_i - Ȳ) = (-2)(-10) + (-1)(-5) + (1)(5) + (2)(10) = 20 + 5 + 5 + 20 = 50`
- `Σ(X_i - X̄)² = (-2)² + (-1)² + (1)² + (2)² = 4 + 1 + 1 + 4 = 10`
- `β_1 = 50 / 10 = 5.0`

### Step 3: Compute Intercept (β_0)
- `β_0 = 75.0 - (5.0 * 4.0) = 75.0 - 20.0 = 55.0`

### Step 4: Regression Line & Prediction
`Ŷ = 55 + 5X`

- **Interpretation:** Each additional hour of study increases the predicted score by **5 points**, starting from a baseline of **55 points** at 0 hours.
- **Prediction for `X = 4` hours:** `Ŷ = 55 + 5(4) = 75`