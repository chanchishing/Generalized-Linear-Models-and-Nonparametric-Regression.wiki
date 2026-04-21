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

$$
\begin{alignat*}{4}
&&Var(v) &= Var(P^{-1} \epsilon) && \\
&& &= P^{-1}~Var(\epsilon)~(P^{-1})^T && \\
&& &= P^{-1}~\Omega~(P^{-1})^T && \\
&& &= I && \\
\end{alignat*}
$$ 

> [!NOTE]
> By transforming the model, the new variance-covariance matrix is the **Identity Matrix ($I$)**. This represents a trivial case of **homoscedasticity** where every observation has a constant variance of 1. This "whitened" model can now be estimated using standard OLS to produce the BLUE estimator.


## 8. Transforming the Full Regression Model
Once we have the transformation matrix $P^{-1}$, we apply it to every term in the original OLS equation to create a "whitened" system.

### From Original to Transformed Model
Starting with $y = X\beta + \epsilon$, we pre-multiply the entire equation by $P^{-1}$:

$$P^{-1}y = P^{-1}X\beta + P^{-1}\epsilon$$

We define the transformed variables as follows:
* **Transformed Response:** $\tilde{y} = P^{-1}y$
* **Transformed Regressors:** $\tilde{X} = P^{-1}X$
* **Transformed Error:** $v = P^{-1}\epsilon$

The new regression equation (Equation 2) is:

$$\tilde{y} = \tilde{X}\beta + v$$

> [!IMPORTANT]
> Note that $\beta$ remains unchanged. It is still the same **linear parameter vector** we are trying to estimate; only the data ($y$ and $X$) and the error terms have been scaled.


## 9. Scalar Interpretation (The Weighted Case)
When $\Omega$ is diagonal (heteroscedasticity only), the transformation $P^{-1}$ acts as a weight for each individual observation. 

### Matrix Multiplication View
For the response vector $y$, the transformation looks like this:

$$
\begin{alignat*}{4}
&&\tilde{y} &= P^{-1}y && \\
&& &=  
\begin{bmatrix} 
1/\sigma_1 & 0 & \dots & 0 \\
0 & 1/\sigma_2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & 1/\sigma_n 
\end{bmatrix}
\begin{bmatrix} 
y_1 \\
y_2 \\
\vdots \\
y_n 
\end{bmatrix}
&& \\  
&& &=  
\begin{bmatrix} 
y_1/\sigma_1 \\
y_2/\sigma_2 \\
\vdots \\
y_n/\sigma_n 
\end{bmatrix}
&& \\  
\end{alignat*}
$$

### Resulting Intuition
Each observation is divided by its own standard deviation $\sigma_i$. This ensures that:
1. Observations with **large variance** (high uncertainty) are **down-weighted**.
2. Observations with **small variance** (high precision) are **up-weighted**.
3. In the transformed space, every observation has a standardized variance of $1$.


## 9. Scalar Interpretation: The Weighted Case
When $\Omega$ is diagonal (Heteroscedasticity), the transformation $P^{-1}$ acts as a weight for each individual observation. This is the foundation of **Weighted Least Squares (WLS)**.

### 9.1 Transformed Response Vector ($\tilde{y}$)
Applying $P^{-1}$ to the response vector $y$ scales each observation by its precision (the inverse of its standard deviation):

$$
\begin{alignat*}{4}
&&\tilde{y} &= P^{-1}y && \\
&& &=  
\begin{bmatrix} 
1/\sigma_1 & 0 & \dots & 0 \\
0 & 1/\sigma_2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & 1/\sigma_n 
\end{bmatrix}
\begin{bmatrix} 
y_1 \\
y_2 \\
\vdots \\
y_n 
\end{bmatrix}
&& \\  
&& &=  
\begin{bmatrix} 
y_1/\sigma_1 \\
y_2/\sigma_2 \\
\vdots \\
y_n/\sigma_n 
\end{bmatrix}
&& \\  
\end{alignat*}
$$


$$
\begin{alignat*}{4}
&&\tilde{y} &= P^{-1}y && \\
&& &=  
\begin{bmatrix} 
1/\sigma_1 & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & 1/\sigma_n 
\end{bmatrix}
\begin{bmatrix} 
y_1 \\
\vdots \\
y_n 
\end{bmatrix}
=
\begin{bmatrix} 
y_1/\sigma_1 \\
\vdots \\
y_n/\sigma_n 
\end{bmatrix}
&& \\  
\end{alignat*}
$$

### 9.2 Transformed Regressor Matrix ($\tilde{X}$)
Similarly, each column in the design matrix (the intercept column of ones and all $p$ predictors) is scaled. If $X$ has $k$ columns (where $k = p + 1$):

$$
\begin{alignat*}{4}
&&\tilde{X} &= P^{-1}X && \\
&& &=  
\begin{bmatrix} 
1/\sigma_1 & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & 1/\sigma_n 
\end{bmatrix}
\begin{bmatrix} 
1 & x_{1,1} & \dots & x_{1,p} \\
\vdots & \vdots & \ddots & \vdots \\
1 & x_{n,1} & \dots & x_{n,p} \\
\end{bmatrix}
&& \\  
&& &=  
\begin{bmatrix} 
1/\sigma_1 & x_{1,1}/\sigma_1 & \dots & x_{1,p}/\sigma_1 \\
\vdots & \vdots & \ddots & \vdots \\
1/\sigma_n & x_{n,1}/\sigma_n & \dots & x_{n,p}/\sigma_n 
\end{bmatrix}
&& \\  
\end{alignat*}
$$

> [!TIP]
> Notice that the "Intercept" column is no longer composed of constants ($1$s). It is now $1/\sigma_i$. This is a common point of confusion: in the transformed GLS model, the regression often passes through the origin because the explicit constant has been transformed into a variable.

### Resulting Intuition
Each observation is divided by its own standard deviation $\sigma_i$. This ensures that:
1. Observations with **large variance** (high uncertainty) are **down-weighted**.
2. Observations with **small variance** (high precision) are **up-weighted**.
3. In the transformed space, every observation has a standardized variance of $1$.


---

## 10. The GLS Estimator ($\hat{\beta}_{GLS}$)
By applying OLS to the transformed model $\tilde{y} = \tilde{X}\beta + v$, we derive the **Generalized Least Squares Estimator**.

### 10.1 Derivation via Substitution
Starting with the OLS formula for transformed data:
$$\hat{\beta}_{GLS} = (\tilde{X}^T \tilde{X})^{-1} \tilde{X}^T \tilde{y}$$

Substituting $\tilde{X} = P^{-1}X$ and $\tilde{y} = P^{-1}y$:
$$\hat{\beta}_{GLS} = ((P^{-1}X)^T (P^{-1}X))^{-1} (P^{-1}X)^T (P^{-1}y)$$
$$\hat{\beta}_{GLS} = (X^T (P^T)^{-1} P^{-1} X)^{-1} X^T (P^T)^{-1} P^{-1} y$$

Since $\Omega^{-1} = (P P^T)^{-1} = (P^T)^{-1} P^{-1}$, we arrive at **Equation 3**:
$$\hat{\beta}_{GLS} = (X^T \Omega^{-1} X)^{-1} X^T \Omega^{-1} y$$

### 10.2 Proof of Efficiency (BLUE)
While the OLS estimator is unbiased, the GLS estimator is the **Best** (most efficient) because it minimizes the variance.

**The Variance of GLS:**
$$Var(\hat{\beta}_{GLS}) = (X^T \Omega^{-1} X)^{-1}$$

**The Efficiency Comparison:**
As demonstrated in the lecture, the variance of the GLS estimator is strictly smaller than the "Sandwich" variance of the OLS estimator when $\Omega \neq \sigma^2 I$:
$$(X^T \Omega^{-1} X)^{-1} \leq (X^T X)^{-1} X^T \Omega X (X^T X)^{-1}$$

$$\therefore \text{GLS is BLUE.}$$

> [!CAUTION]
> **Real-world constraint:** In practice, $\Omega$ is rarely known. We usually estimate it using **Feasible Generalized Least Squares (FGLS)** or use **Weighted Least Squares (WLS)** as a proxy.
