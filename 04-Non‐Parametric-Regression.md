### Non-Parametric Regression ###

A parametric statistical model is a family of probability distribution with a **finite** set of parameters.  For example the normal regression model as written below, it as $p+1$ elements in the $\beta$ vector and $1$ parameter in the variance-covariance matrix.  The total number of parameters to estimate in the model is **finite** (p+2) and fixed.

$$
\begin{alignat*}{4}
&& Y & \sim N(X\beta,\sigma^2I_n)&&\\
&& & &\\
&& &\text{$Y$ is the vector of response is normally distributed, which it}  && \\
&& &\text{has a mean of $X\beta$, $X$ is Design Matrix and $\beta$ is the parameter and intercept vector,}  && \\
&& &\text{$\sigma^2I_n$ is the variance-covariance matrix, with a constant variance $\sigma^2$ along the} && \\
&& &\text{diagonal and $0$'s covariance between the predictors}  && \\
\end{alignat*}
$$ 

A non-parametric statistical model is a family of probability distribution with **infinitely** many parameters. For example:

$$
\begin{alignat*}{4}
&& Y & \sim N(f(x_1),\sigma^2I_n)&&\\
&& & &\\
&& &\text{$Y$ is the vector of response is normally distributed, which has a mean of described by an arbitrary function $f(x_1)$,}  && \\
&& &\text{where $x_1 \in [-1,1]$ as $f(x)$. And in parametric regression we will estimate $f(x_1)$ instead of $\beta$'s} && \\
&& &\text{As $f(x)$ can be of any form, to describe the shape $f(x)$ we will need infinite number of parameters}  && \\
&& &\text{$\sigma^2I_n$ is the variance-covariance matrix, with a constant variance $\sigma^2$ along the} && \\
&& &\text{diagonal and $0$'s covariance between the predictors}  && \\
\end{alignat*}
$$ 