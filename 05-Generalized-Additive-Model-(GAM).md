In Generalized Additive Model (GAM), we assume the response is depend on the sum of individual function applied on each predictors and the function for each predictors can be different and non-linear. 

$$
\begin{alignat*}{4}
&& Y_i &= f_1(x_{i,1}) + f_2(x_{i,2}) + \cdots + f_p(x_{i,p}) + \epsilon_i &&\\
\end{alignat*}
$$ 

It can be shown that if we have a model

$$
\begin{alignat*}{4}
&& Y_i &= f(\vec{x}_{i}) + \epsilon_i && \text{where $\vec{x}_i$ is the i-th covariate class}\\
\end{alignat*}
$$ 

We can estimate $f(\vec{x}$ as

$$
\begin{alignat*}{4}
&& \hat{f}(\vec{x}) &= \sum\limits_{i=1}^{n} \dfrac{K_H(\vec{x}-{x}_i)y_i} {{\sum_{i=1}^n}K_H(\vec{x}-\vec{x}_i)} && \\
\end{alignat*}
$$ 

${\sum_{i=1}^n}K_H(\vec{x}-\vec{x}_i)$

<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

