### Binomial Regression ###

The Binomial Regression is a case of GLM and its GLM components are as follow

***The Random Component***

Each $Y_i$ is a independent realization of binomial distribution

$$
\begin{alignat*}{4}
&& Y_i &\stackrel i\sim Binomial(n_i,p_i)&&\\
\end{alignat*}
$$ 

***Systematic Component***

$$
\begin{alignat*}{4}
&& \eta &= \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \cdots + \beta_p x_p&&\\
\end{alignat*}
$$ 