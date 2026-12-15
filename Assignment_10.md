**Name:** Soniya Chand  
**Roll No.:** 231341  

# Multivariate Linear Regression

## 1. Theory & Mathematical Model

### Definition
**Multivariate (Multiple) Linear Regression** is an extension of simple linear regression that models the relationship between **two or more independent variables (predictors)** and a **single dependent variable (response)** using a linear equation. It is used to predict a continuous output based on multiple input features.

### Mathematical Equation
`Y = β_0 + β_1*X_1 + β_2*X_2 + ... + β_p*X_p + ε`

Where:
- **Y** = Dependent variable (target/output)
- **X_1, X_2, ..., X_p** = Independent variables (predictor features)
- **β_0** = Intercept
- **β_1, β_2, ..., β_p** = Regression coefficients for each independent variable
- **ε** = Error term (residual)

### Key Assumptions
1. **Linearity:** The relationship between independent and dependent variables is linear.
2. **Independence:** Observations are independent of each other.
3. **Homoscedasticity:** Constant variance of residuals across all observations.
4. **Normality:** Residuals are normally distributed.
5. **No Multicollinearity:** Independent variables should not be highly correlated with one another.

### Use Cases
- Predicting house prices based on size, location, and number of bedrooms.
- Forecasting sales based on advertising spend, season, and region.
- Estimating student performance based on study time, attendance, and prior grades.

### Steps to Perform Multivariate Linear Regression
1. Collect data
2. Preprocess data (handle missing values, encode categorical variables, scale features)
3. Split dataset into training and testing sets
4. Fit the model to the training data
5. Evaluate the model using metrics (e.g., `R²`, `RMSE`)
6. Interpret coefficients

---

## 2. Matrix Formulation & Normal Equation

For `n` observations and `p` predictors, the model in matrix form is written as:

`y = Xβ + ε`

Where:
- **y** (`n × 1`): Response vector `[y_1, y_2, ..., y_n]^T`
- **X** (`n × (p + 1)`): Design matrix (first column contains `1`s for the intercept `β_0`, followed by predictor columns)
- **β** (`(p + 1) × 1`): Coefficient vector `[β_0, β_1, ..., β_p]^T`
- **ε** (`n × 1`): Error vector `[ε_1, ε_2, ..., ε_n]^T`

### Normal Equation (Least Squares Estimation)
The estimated regression coefficients (`β̂`) are computed using:

`β̂ = (X^T X)^(-1) X^T y`

### Evaluation Metrics
- **Total Sum of Squares (SST):** `Σ(Y_i - Ȳ)²`
- **Residual Sum of Squares (SSE):** `Σ(Y_i - Ŷ_i)²`
- **Regression Sum of Squares (SSR):** `SST - SSE`
- **Coefficient of Determination (R²):** `R² = 1 - (SSE / SST)`
- **Adjusted R²:** `R²_adj = 1 - [ ((n - 1) / (n - p - 1)) * (1 - R²) ]`

---

## 3. Solved Numerical Example

**Problem:** Predict a student's final exam score (`Y`) based on:
- Hours studied (`X_1`)
- Number of practice exams taken (`X_2`)

### Sample Data (`n = 5`, `p = 2`)

| Student | Hours (`X_1`) | Practice Exams (`X_2`) | Final Score (`Y`) |
| :---: | :---: | :---: | :---: |
| 1 | 2 | 1 | 60 |
| 2 | 3 | 2 | 75 |
| 3 | 4 | 2 | 85 |
| 4 | 5 | 3 | 95 |
| 5 | 6 | 4 | 100 |

### Step 1: Matrix Setup
Design matrix `X` and response vector `Y`:

```text
      [ 1  2  1 ]           [  60 ]
      [ 1  3  2 ]           [  75 ]
X  =  [ 1  4  2 ] ,     Y = [  85 ]
      [ 1  5  3 ]           [  95 ]
      [ 1  6  4 ]           [ 100 ]
```

### Step 2: Compute `X^T X`
```text
         [  5  20  12 ]
X^T X  = [ 20  90  53 ]
         [ 12  53  34 ]
```

### Step 3: Compute `X^T Y`
```text
         [  415 ]
X^T Y  = [ 1690 ]
         [ 1025 ]
```

### Step 4: Calculate Regression Coefficients (`β̂`)
Using `β̂ = (X^T X)^(-1) X^T Y`:

```text
     [ 35 ]
β̂  = [ 10 ]
     [  5 ]
```

**Final Regression Equation:**  
`Ŷ = 35 + 10*X_1 + 5*X_2`

### Step 5: Model Evaluation
- **Mean of `Y` (`Ȳ`):** `83`
- **Total Sum of Squares (`SST`):** `1030`
- **Residual Sum of Squares (`SSE`):** `250`
- **Regression Sum of Squares (`SSR`):** `780`

### Step 6: Calculate `R²` and Adjusted `R²`
- **R²:**  
  `R² = 1 - (SSE / SST) = 1 - (250 / 1030) ≈ 0.7573` *(75.73%)*
- **Adjusted R² (`n = 5`, `p = 2`):**  
  `R²_adj = 1 - ((5 - 1) / (5 - 2 - 1)) * (1 - 0.7573) = 1 - (4 / 2) * (0.2427) ≈ 0.5146` *(51.46%)*

### Step 7: Predictions and Residuals

| Student | Actual `Y` | Predicted `Ŷ` | Residual (`Y - Ŷ`) |
| :---: | :---: | :---: | :---: |
| 1 | 60 | `35 + 10(2) + 5(1) = 60` | 0 |
| 2 | 75 | `35 + 10(3) + 5(2) = 75` | 0 |
| 3 | 85 | `35 + 10(4) + 5(2) = 85` | 0 |
| 4 | 95 | `35 + 10(5) + 5(3) = 100` | -5 |
| 5 | 100 | `35 + 10(6) + 5(4) = 115` | -15 |

### Interpretation
- Both hours studied (`X_1`) and practice exams (`X_2`) positively impact final exam scores.
- The model explains **75.73%** of the variance in exam scores (`R² = 0.7573`).
- Accounting for the small sample size, **Adjusted R²** shows **51.46%** explanatory power.
- The model fits the first 3 observations exactly (`residual = 0`) and slightly overpredicts the last 2 observations.
````[cite: 11, 12, 13, 14, 15, 16]