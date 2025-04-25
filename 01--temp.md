### Generalized Linear Model (GLM) ###
A Generalized Linear Model (GLM) is make up of :

- a random response component belongs to the ***Exponential Family Distribution***

- a systematic component consists of a linear combination of discrete or continuous predictors, and fixed parameters.
 
- a link function connects the random response to the linear combination of predictor variables.

<br>
<br>

### Exponential Family of Distribution ###
A random variable $Y$ belongs to the exponential family of distribution if its PDF (for continuous distribution) or PMF (discrete distribution) can be written in the following form:

$$
\begin{alignat*}{4}
&&f(y; \theta,\phi ) &= \exp \left\\{( \frac{y \cdot \theta - b(\theta)}  {a(\phi)} + c(y, \phi\)\right\\} &&\\
&& &\text{where\} &&\\
&& &\text{$y$ is the response variable \} &&\\
&& &\text{$\theta$ is called the canonical (natural) parameter of the distribution which represent the location of the distribution} &&\\
&& &\text{$\phi$ is called the dispersion parameter which represent the scale of the distribution} &&\\
&& &\text{$a(\phi)$ is some function that does not depend on $\theta$ and $y$} &&\\
&& &\text{$b(\theta)$ is some function that does not depend on $\phi$ and $y$} &&\\
&& &\text{$c(y,\phi)$ is some function that does not depend on $\theta$} &&\\
\end{alignat*}
$$ 

