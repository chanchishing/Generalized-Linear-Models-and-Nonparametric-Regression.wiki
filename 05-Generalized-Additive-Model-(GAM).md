We can think of our response $Y$ is the output of a function taking all the predictors as the input:

$$
\begin{alignat*}{4}
&& Y_i &= f(x_{i,1},\cdots,x_{p,1}) && \\
&& Y_i &= f(\vec{x}_{i}) + \epsilon_i && \text{where $\vec{x}_i$ is the i-th covariate class}\\
\end{alignat*}
$$ 

We can estimate $f(\vec{x})$ as below, which is very similar to the Kenrel estimator of a single variable in Kernel-Smooth

$$
\begin{alignat*}{4}
&& \hat{f}(\vec{x}) &= \sum\limits_{i=1}^{n} \dfrac{K_H(\vec{x}-\vec{x}_i)y_i} { \sum\limits_i^n K_H(\vec{x}-\vec{x}_i) } && \\
&& \text{where} & \text{$K_H(\vec{x}-\vec{x}_i)$ is a multivariate Kernel and $K_H$ is dependent on $H$,} && \\
&&              & \text{$H$ is a positive definite matrix, which means $H^{-1}$ and $H^{\frac{1}{2}}$ exists and $|H|$ is the determinant of $H$} && \\
&&              & \text{$K_H(\vec{u})=|H|^{-\frac{1}{2}} K(\vec{z})$ where $z=H^{-\frac{1}{2}}\vec{u}$} && \\  
&&              & K(\vec{z})>0 \text{ and } \int K(\vec{z})d\vec{z}=1 && \\  
\end{alignat*}
$$ 

Estimation of the above is complicated $\hat{f}(\vec{x})$.

In Generalized Additive Model (GAM), we simplify the above and assume the expectation of response is depend on the sum of individual function applied on each predictors and the function for each predictors can be different and non-linear. 

$$
\begin{alignat*}{4}
&& E(Y_i) &= \beta_0 + f_1(x_{i,1}) + f_2(x_{i,2}) + \cdots + f_p(x_{i,p}) &&\\
\end{alignat*}
$$ 

Note: the above can be easily be modified to adapt to different situation of our study:

$$
\begin{alignat*}{4}
&& E(Y_i) &= \beta_0 + \beta_1 x_{i,1} + f_2(x_{i,2}) + \cdots + f_p(x_{i,p}) &&\text{$x_1$ is categorical or linearly related to the response}\\
&& E(Y_i) &= \beta_0 + \beta_1 x_{i,1} + f_2(x_{i,2}) + f_{1,2}(x_{i,1}x_{i,2}) &&\text{$x_1$ and $x_2$ has interaction}\\
&& log(\lambda_i) &= \beta_0 + \beta_1 x_{i,1} + f_2(x_{i,2}) + \cdots + f_p(x_{i,p}) &&\text{adapt to non-normal response similar to GLM (for example Poisson)}\\
\end{alignat*}
$$ 

