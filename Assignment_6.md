# ANOVA (Analysis of Variance)

## Introduction

ANOVA stands for **Analysis of Variance**.

ANOVA is a statistical technique used to compare the means (averages) of three or more groups to determine whether there is a significant difference between them.

In simple words, ANOVA helps us find out whether different groups have significantly different averages or not.

### Example

Suppose a teacher wants to compare the marks of students taught using three different teaching methods:

- **Group A:** Students taught using Method 1.
- **Group B:** Students taught using Method 2.
- **Group C:** Students taught using Method 3.

ANOVA helps determine whether the average marks of these three groups are significantly different.

---

# Three Types of ANOVA

## 1. One-Way ANOVA

One-Way ANOVA is used when we compare the means of three or more groups based on **one independent variable (factor)**.

**Example:** Comparing students' marks based on three different teaching methods.

### Formula

$$F = \frac{MSB}{MSW}$$

Where:

- $F$ = F-statistic
- $MSB$ = Mean Square Between Groups
- $MSW$ = Mean Square Within Groups

The component formulas are:

$$MSB = \frac{SSB}{k - 1}$$

$$MSW = \frac{SSW}{N - k}$$

Where:

- $SSB$ = Sum of Squares Between Groups
- $SSW$ = Sum of Squares Within Groups
- $k$ = Number of groups
- $N$ = Total number of observations

---

## 2. Two-Way ANOVA

Two-Way ANOVA is used when we study the effect of **two independent variables (factors)** on one dependent variable.

**Example:** Studying students' marks based on:

- **Factor 1:** Teaching method (Online and Offline).
- **Factor 2:** Gender (Male and Female).

It helps us understand the individual effects of both factors and their interaction.

### Formula

$$F_A = \frac{MS_A}{MS_E}$$

$$F_B = \frac{MS_B}{MS_E}$$

$$F_{AB} = \frac{MS_{AB}}{MS_E}$$

Where:

- $MS_A$ = Mean Square of Factor A
- $MS_B$ = Mean Square of Factor B
- $MS_{AB}$ = Mean Square of Interaction between Factor A and Factor B
- $MS_E$ = Mean Square Error

---

## 3. Repeated Measures ANOVA

Repeated Measures ANOVA is used when the **same group of people or subjects is tested multiple times under different conditions or at different time periods**.

**Example:** Measuring students' marks:

- Before training.
- After one month of training.
- After three months of training.

It determines whether the mean scores change significantly over time.

### Formula

$$F = \frac{MS_{\text{Condition}}}{MS_{\text{Error}}}$$

Where:

- $MS_{\text{Condition}}$ = Mean Square between conditions
- $MS_{\text{Error}}$ = Mean Square Error



