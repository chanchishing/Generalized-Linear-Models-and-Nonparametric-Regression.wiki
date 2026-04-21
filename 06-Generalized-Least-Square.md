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


## 5. The Covariance Structure (Heteroscedasticity Case)
When we assume **heteroscedasticity** without autocorrelation, the variance-covariance matrix $\Omega$ is a diagonal matrix where the off-diagonal elements are zero.

### The SPD Matrix $\Omega$
For $\Omega$ to be a valid variance-covariance matrix, it must be a **Symmetric Positive Definite (SPD)** matrix. In the diagonal case:

$$
\Omega = \begin{bmatrix} 
\sigma_1^2 & 0 & \dots & 0 \\
0 & \sigma_2^2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \sigma_n^2 
\end{bmatrix}
$$

* **Diagonals:** Represent the unique variance for each observation $i$.
* **Off-diagonals:** Zero, implying no correlation between different error terms.

## 6. The "Square Root" Matrix Transformation
For every SPD matrix $\Omega$, there exists a matrix $P$ such that:

$$\Omega = P P^T$$

In the context of GLS, $P$ acts as the "square root" of the covariance matrix. For the diagonal case shown above, $P$ is simply the matrix of standard deviations:

$$
P = \begin{bmatrix} 
\sigma_1 & 0 & \dots & 0 \\
0 & \sigma_2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \sigma_n 
\end{bmatrix}
$$

### The Whitening Identity
By pre- and post-multiplying by the inverse, we derive the identity that allows us to "clean" our data:

$$P^{-1} \Omega (P^T)^{-1} = I$$

$$
\begin{alignat*}{4}
&& P^{-1} \Omega (P^T)^{-1} &= P^{-1}~P~~P^T~(P^T)^{-1} &&\\
&& &= I~~I && \\
&& &= I && \\
\end{alignat*}
$$ 

## 7. Constructing the New Error Term ($v$)
To satisfy the Gauss-Markov assumptions, we define a transformed error term $v$ using the inverse of our square root matrix:
$$v = P^{-1} \epsilon$$

### Proof of Gauss-Markov Compliance
1. **Expectation:**

$$
\begin{alignat*}{4}
&&E[v] &= E[P^{-1} \epsilon] && \\
&&     &= P^{-1} E[\epsilon] && \\
&&     &= P^{-1} \cdot 0 && \because E[\epsilon]=0 && \\ 
&&     &= 0 && \\
\end{alignat*}
$$ 

2. **Variance (The Identity Result):**
   Using the property $Var(Az) = A Var(z) A^T$:
   
$$Var(v) = Var(P^{-1} \epsilon) = P^{-1} Var(\epsilon) (P^{-1})^T$$

$$Var(v) = P^{-1} \Omega (P^T)^{-1} = I$$

$$
\begin{alignat*}{4}
&&Var(v) &= Var(P^{-1} \epsilon) &&
&& &= P^{-1} Var(\epsilon) (P^{-1})^T &&
&& &= P^{-1} \Omega (P^{-1})^T &&
&& &= I &&
\end{alignat*}
$$ 

> [!NOTE]
> By transforming the model, the new variance-covariance matrix is the **Identity Matrix ($I$)**. This represents a trivial case of **homoscedasticity** where every observation has a constant variance of 1. This "whitened" model can now be estimated using standard OLS to produce the BLUE estimator.