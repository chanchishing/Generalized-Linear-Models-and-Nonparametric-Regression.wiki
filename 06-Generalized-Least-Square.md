# Generalized Least Squares (GLS)

## 1. Introduction to GLS
Generalized Least Squares (GLS) is an extension of Ordinary Least Squares (OLS) used when the underlying assumptions of the **Gauss-Markov Theorem** are violated. Specifically, GLS is applied when the error terms are either **heteroscedastic** (non-constant variance) or **correlated**.

### The Linear Model
We define our starting model as:
$$y = X\beta + \epsilon$$

**Dimensions:**
* $y$: $n \times 1$ (Vector of observations)
* $X$: $n \times k$ (Matrix of regressors)
* $\beta$: $k \times 1$ (Parameter vector)
* $\epsilon$: $n \times 1$ (Error term)


## 2. Violation of Gauss-Markov Assumptions
In standard OLS, we assume $Var(\epsilon) = \sigma^2 I$. In the GLS framework, we acknowledge that the variance-covariance matrix of the errors is more complex.

### Formal Definitions
* **Expectation:** $E[\epsilon] = 0$
* **Variance/Covariance Matrix:** $Var[\epsilon] = \Omega$
* **The Condition:** $\Omega \neq \sigma^2 I$

> [!IMPORTANT]
> When $\Omega \neq \sigma^2 I$, we have **Heteroscedasticity**. In this state, the OLS estimator remains **unbiased** but is **no longer efficient** (it does not have the minimum variance). Therefore, OLS is **NOT BLUE** (Best Linear Unbiased Estimator).


## 3. The Efficiency Problem
If we persist with OLS despite the complex error structure, the OLS estimator is:
$$\hat{\beta}_{OLS} = (X^T X)^{-1} X^T y$$

The resulting variance of this estimator becomes the "Sandwich" matrix:
$$Var(\hat{\beta}_{OLS}) = (X^T X)^{-1} X^T \Omega X (X^T X)^{-1}$$

Because this variance is larger than the optimized GLS variance, we need a transformation to restore efficiency.


## 4. The Transformation Strategy
To regain **BLUE** status, we must transform the model so the new error term satisfies the classical assumptions.

1. **Objective:** Retain $\beta$ as a linear parameter vector.
2. **Method:** Create a new error term $v$ via a transformation matrix $P$.
3. **Requirement:** The new error $v$ must retain Gauss-Markov properties ($Var(v) = \sigma^2 I$).

**Tutor Insight:** This process is colloquially known as "Whitening" the noise. By multiplying the entire equation by a transformation matrix derived from $\Omega^{-1}$, we "decorrelate" the errors and equalize their scales.


```mermaid
graph TD
    A[Original Model: y = Xβ + ε] --> B{Check Error Structure}
    B -- "Var(ε) = σ²I" --> C[Apply OLS]
    B -- "Var(ε) = Ω" --> D[Problem: Not Efficient / Not BLUE]
    D --> E[Find Transformation Matrix P]
    E --> F[Transform Model: Py = PXβ + Pε]
    F --> G[New Model: y* = X*β + v]
    G --> H{Var(v) = σ²I?}
    H -- Yes --> I[Apply OLS to Transformed Data]
    I --> J[Result: GLS Estimator / BLUE]
```