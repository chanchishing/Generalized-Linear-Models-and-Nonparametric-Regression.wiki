### Poisson Regression ###

The Poisson Regression is a case of GLM and its GLM components are as follow

***The Random Component***

Each $Y_i$ is a independent realization of poisson distribution of getting $y_i$ observation with rate parameter $\lambda_i$.

$$
\begin{alignat*}{4}
&& Y_i &\stackrel i\sim Poisson(\lambda_i)&&\\
\end{alignat*}
$$ 

***Systematic Component***


$$
\begin{alignat*}{4}
&& \eta_i &= \beta_0 + \beta_1 x_{i,1} + \beta_2 x_{i,2} + \cdots + \beta_p x_{i,p}&& \\
\end{alignat*}
$$ 

***The Link Function***

In the context of Poisson Distribution, $E(Y)$ means the expected no. occurrence and it is equal to $\lambda$, (i.e. $E(Y)=\lambda$). And the Canonical Link function for Poisson Regression is the log function $ln(\lambda)$.

$$
\begin{alignat*}{4}
&& g(\lambda_i) &= \eta_i && \\
&& ln(\lambda_i)&= \eta_i && \text{plug in the canonical link function}\\
&&        &= \beta_0 + \beta_1 x_{i,1} + \beta_2 x_{i,2} + \cdots + \beta_p x_{i,p} && \\
&&        & &&\\
&& &\text{The above implies $\Rightarrow \lambda = e^{\eta_i}$} &&\\
&& &\text{$\Rightarrow \lambda = e^{\eta_i}$} &&\\
&& &\text{$\ \ \ \ \ \ \ \ =\exp(\beta_0 + \beta_1 x_{i,1} + \beta_2 x_{i,2} + \cdots + \beta_p x_{i,p})$} &&\\
\end{alignat*}
$$

#### Exposure and the Rate Parameter of Poisson Regression #### 

The rate parameter, $\lambda$, of Poisson Distribution is a count of events divided by some measure of that unit's **exposure** (a particular unit of observation e.g. time period/unit area).  In Poisson Regression, exposure can be handled as an offset parameter.  Think of $\lambda_i$ as $\frac{y_i}{e_i}$ where $y_i$ is the occurrence **count** per unit of exposure $e_i$ for the $i$-th observation.  Then we can express the link function in the following way, where $ln(e_i)$ is called the offset parameter:

$$
\begin{alignat*}{4}
&& g(\lambda_i) &=ln(\frac{y_i}{e_i}) && \\
&&              &= ln(y_i) - ln(e_i) && \\
\end{alignat*}
$$

### Poisson Regression Parameter Estimation ###
We can use [Maximun Likelihood Method (MLE)](https://github.com/chanchishing/Statistics-Class/wiki/Using-Method-of-Maximum-Likelihood-to-estimate-Distribution-Parameters#idea-of-method-of-maximum-likelihood-mle) to estimate the parameter of Poisson Regression.

$$
\begin{alignat*}{4}
&&P(Y=y_i) &= \dfrac {e^{-\lambda_i}\lambda_i^{y_i}} {y_i !},\ \ y_i=0,1,2,\cdots&&  \text{PMF of Poisson Distribution}\\
\end{alignat*}
$$ 

The joint PMF of independent Poisson Distribution is the product of all individual Poisson PMF.

$$
\begin{alignat*}{4}
&&P(\overrightarrow{y}) &= \prod\limits_{i=1}^n \left[ \dfrac {e^{-\lambda_i}\lambda_i^{y_i}} {y_i !} \right] && \text{Joint PMF of Poisson Distribution}\\
\end{alignat*}
$$ 

Recall $\eta_i= \beta_0 + \beta_1 x_{i,1} + \beta_2 x_{i,2} + \cdots + \beta_p x_{i,p}$, the joint PMF (which is also the Likelihood function $L$) is a function of $\overrightarrow{\beta}$

$$
\begin{alignat*}{4}
&&L(\overrightarrow{\beta}) &= \prod\limits_{i=1}^n \left[ \dfrac {e^{-\lambda_i}\ \eta_i^{y_i}} {y_i !} \right] && \\
&& &= \prod\limits_{i=1}^n \left[ \dfrac {\exp\\{-e^{\eta_i}\\}\ \exp\\{ y_i \eta_i  \\}} {y_i !} \right] && \text{Using $ln(\lambda)$ as the link function $\Rightarrow \lambda_i=e^\eta_i$  }\\
&& &= \prod\limits_{i=1}^n \left[ \dfrac {\exp\\{y_i \eta_i -e^{\eta_i}\\}} {y_i !} \right] && \\
&&ln\ L(\overrightarrow{\beta}) &= ln \left( \prod\limits_{i=1}^n \left[ \dfrac {\exp\\{y_i \eta_i -e^{\eta_i}\\}} {y_i !} \right] \right) && \text{Taking log on $L$ to get the log-likelihood function $ln\ L$}\\
&& & &&\\
&& &=\cdots \ \cdots &&\text{Simplifications not shown}\\
&& & &&\\
&& & &&\\
&& &=\sum\\limits_{i=1}^n \left[ y_i\ \eta_i - e^{\eta_i} - ln(y_i !) \right] && \text{Note the log-likelhood function $ln\ L$ is a} \\
&& &                                                                                               && \text{function of $\beta$'s as $\eta_i$ is a function of $\beta$'s } \\
\end{alignat*}
$$ 

The log-likelihood function of Poisson Regression cannot be optimised (maximised) for $\hat{\vec{\beta}}$ by using analytic (Calculus) method but it can be solved (approximated) by other numerical methods.

### Interpretation of Poisson Regression Parameters ###

We formulated the Poission Regression using the $ln(\lambda)$ as the link function: 

$$
\begin{alignat*}{4}
&& \eta   &= \beta_0 + \beta_1 x_1 + \beta_2 x_{2} + \cdots + \beta_p x_{p} && \\
&&        &= \ln(\lambda) && \\ 
&& \lambda &= \exp(\beta_0 + \beta_1 x_1 + \beta_2 x_{2} + \cdots + \beta_p x_{p}) && \\ 
\end{alignat*}
$$

Therefore the regression parameters (the $\beta$ s) can be interpreted as follow:

1. For the intercept, $\beta_0$: $e^{\beta_0}$ is the mean of the response when all the predictors are set to zeros.

2. For other parameters, $\beta_j$'s: $e^{\beta_j}$, is the multiplicative increase in the means of the response for a one unit increase in $x_j$ holding all other predictors constant.


$$
\begin{alignat*}{4}
&& &\text{For a 1 unit increase in $x_j$, $\eta$, becomes: } &&\\
&&=&e^{\beta_0 + \beta_1 x_1 + \beta_2 x_{2} + \cdots +\beta_j(x_{j}+1) + \cdots + \beta_p x_{p}} && \\
&&=&e^{\beta_0 + \beta_1 x_1 + \beta_2 x_{2} + \cdots +\beta_j x_{j} + \beta_j + \cdots + \beta_p x_{p}}  && \\ 
&&=&e^{\beta_0 + \beta_1 x_1 + \beta_2 x_{2} + \cdots +\beta_j x_{j} + ~~~~~~~~ \cdots + \beta_p x_{p}} \cdot e^{\beta_j}   && \\ 
&&=&e^\eta \cdot\ e^\{\beta_j}  && \text{note $e^\eta$ is $\lambda$} \\
\end{alignat*}
$$


### GLM Deviance ###

GLM Deviance measures the goodness of fit of a GLM model — it's a generalization of the residual sum of squares used in linear regression, but adapted for the likelihood-based framework of GLMs.  Specifically, **GLM Residue Deviance** compares the log-likelihood of the fitted model to that of a saturated model, which perfectly fits the data by using one parameter per observation. A smaller deviance implies a better fit., if we have a small difference then we have a good fit.  

The factor of $-2$ is included so that, under large-sample conditions, the deviance approximately follows a chi-squared distribution, enabling hypothesis testing on model fit.

The deviance is defined as:

$$
\begin{alignat*}{4}
&& D_{resid}&= -2 \left[ ln\ L(fitted) -  ln\ L(saturated)\right]&&\\
\end{alignat*}
$$

The **GLM null model** is a baseline model that includes only the intercept term and no predictors. It assumes that the response variable has the same expected value for all observations, typically estimating this value using the overall mean (for Gaussian models) or overall proportion (for binomial models). The null model is used to compute the **null deviance**, which quantifies how well this simple model fits the data:

$$
\begin{alignat*}{4}
D_{null} = - 2 \left[ln\ L(null) - ln\ L(saturated) \right]
\end{alignat*}
$$

Comparing the null deviance to the deviance of a fitted model helps assess the explanatory power added by the predictors.  And this comparison is analogous to the Sum of Squares of the Standard Linear Regression, the similarity is summarized as the table below.

| Concept            | Linear Regression (Meaning)             | Formula                              | GLM (Meaning)                         | Formula                                                                      |
|--------------------|------------------------------------------|---------------------------------------|----------------------------------------|-------------------------------------------------------------------------------|
| **Total variation**| Total variation in $y_i$ vs. mean        | $\text{TSS} = \sum (y_i - \bar{y})^2$ | Fit of intercept-only model            | $D_{\text{null}} = -2 \left[ ln\ L(\text{null}) - ln\ L(\text{saturated}) \right]$ |
| **Model error**    | Unexplained variance                     | $\text{RSS} = \sum (y_i - \hat{y}_i)^2$ | Lack of fit of full model              | $D_{\text{resid}} = -2 \left[ ln\ L(\text{fitted}) - ln\ L(\text{saturated}) \right]$ |
| **Model gain**     | Improvement due to predictors            | $\text{ESS} = \text{TSS} - \text{RSS}$ | Deviance reduction                     | $D_{\text{null}} - D_{\text{resid}}$                                           |
| **Proportion fit** | Proportion of variance explained         | $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}}$ | Proportion of deviance explained       | $R^2_{\text{pseudo}} = 1 - \frac{D_{\text{resid}}}{D_{\text{null}}}$          |


### Deviance of Poisson Regression ###

The Deviance of GLM models is expressed in terms of the loglikelihood function

$$
\begin{alignat*}{4}
&& D&= -2ln(\hat{\beta}) && \\ 
&&  &= -2\sum\\limits_{i=1}^n \left[ y_i\ \hat{\eta_i} - e^{\hat{\eta_i}} - ln(y_i !) \right] &&\text{for Poisson Regression, plug in the loglikelhood of Posisson Regression} \\
\end{alignat*}
$$

We plug-in different values of $\beta$'s into the Deviance formula on of Poisson Regression to calculate the respective deviances.

- For the Deviance Fitted model, we plug in the fitted result of $\hat{\eta_i}$, which is equal to $ln(\hat{\lambda_i})$ into the Deviance formula

$$
\begin{alignat*}{4}
&& D_{p}&= -2\sum\\limits_{i=1}^n \left[ y_i\ ln(\hat{\lambda_i}) - \hat{\lambda_i} - ln(y_i !) \right] && \\
\end{alignat*}
$$

- For the Deviance of the Null model, there is only one intercept and no predictor variable, therefore we could only estimate the rate $\hat{\lambda}$ as the average of all $y_i$, therefore  $\hat{\lambda}=\overline{y}$.

$$
\begin{alignat*}{4}
&& ln(\lambda) &= \eta && \text{the Poisson link function}\\ 
&& ln(\overline{y}) &= \hat{\eta} && \text{$\hat{\lambda}=\overline{y}$ under Null model}\\
\end{alignat*}
$$

$$
\begin{alignat*}{4}
&& D_{null}&= -2\sum\\limits_{i=1}^n \left[ y_i\ ln(\overline{y}) - \overline{y} - ln(y_i !) \right] &&\text{plug-in $\hat{\eta}=ln(\overline{y})$ for Null model} \\
\end{alignat*}
$$

- The Deviance  of the Saturated model is a conceptual tool used as a benchmark to compare your actual model against. It uses the maximum number of parameters possible — one for each observation — so that it is over-fitted to give the reproduces the exactly the observed data.  Its log-likelihood is  theoretically maximum possible for the data sampled. Since in the saturated model, each individual data is its own estimator, we have $\hat{\eta_i}= y_i$ for each $i$. 

$$
\begin{alignat*}{4}
&& D_{sat}&= -2\sum\\limits_{i=1}^n \left[ y_i\ ln(y_i) - y_i - ln(y_i !) \right] && \\
\end{alignat*}
$$

- The Residual Deviance measure.... it is the difference of Deviance of the Fitted Model and the Deviance of the Saturated Model.  It can be shown that the  Residual Deviance of a GLM is a $\chi^2$ distribution with degrees of freedom $n-(p+1)$ 

$$
\begin{alignat*}{4}
&& D_{reaid} &= D_{p} - D_{sat} && \\
&&           &= \left \\{ -2\sum\\limits_{i=1}^n \left[ y_i\ ln(\hat{\lambda_i}) - \hat{\lambda_i} - ln(y_i !) \right] \right \\} -  \left \\{-2\sum\\limits_{i=1}^n \left[ y_i\ ln(y_i) - y_i - ln(y_i !) \right] \right \\}&& \\
&&           &= \left \\{ -2\sum\\limits_{i=1}^n \left[ y_i\ ln(\hat{\lambda_i}) - \hat{\lambda_i} - ln(y_i !) \right] \right \\} +  \left \\{2\sum\\limits_{i=1}^n \left[ y_i\ ln(y_i) - y_i - ln(y_i !) \right] \right \\}&& \\
&& & && \\
&& &= \cdots \text{log simplification not shown} \cdots && \\
&& & && \\
&& &= 2\sum\\limits_{i=1}^n \left[ y_i\ ln(\dfrac{y_i}{\hat{\lambda_i}})-(y_i-\hat{\lambda_i})    \right]&&  \\
&& & && \\
&& &\sim \chi^2\left(n-(p+1)\right)
\end{alignat*}
$$




### GLM Goodness of Fit Test ###

This is a goodness-of-fit test for the a single GLM fitted model, it tests whether the GLM fitted model fits well enough overall.

We have a GLM model with $p$ predictors, then the total number of parameters is $(p+1)$ (including the intercept).

It can be shown that the Residue Deviance of a GLM is a $chi^2$-distribution with degrees of freedom $n-(p+1)$, if n is large ($n>5$) and  other GLM assumptions are met:

$$
\begin{alignat*}{4}
&& D_{resid} & \sim \chi_{n-(p+1)}^{2} && \\
\end{alignat*}
$$ 

The null hypothesis is the model fit well (i.e. the Residue Deviance is small), if the Residue Deviance is too large (above critical value), then we have statistical evidence that the model does not fit well.