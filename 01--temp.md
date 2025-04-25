
A distribution belongs to the exponential family if its PDF (for continuous distribution) or PMF (discrete distribution) can be written in the following form:

$$
\begin{alignat*}{4}
&&f(y; \theta,\phi ) &= \exp \left\\{( \frac{y \cdot \theta - b(\theta)}  {a(\phi)} + c(y, \phi\)\right\\} &&\\
&& &\text{where\} &&\\
&& &\text{$y$ is the response variable \} &&\\
&& &\text{$\theta$ is called the canonical (natural) parameter of the distribution which represent the location of the distribution} &&\\
&& &\text{$\phi$ is called the dispersion parameter which represent the scale of the distribution} &&\\
&& &\text{$a(\phi)$ is some function that do not depend on $\theta$ and $y$} &&\\
&& &\text{$b(\theta)$ is some function that do not depend on $\phi$ and $y$} &&\\
&& &\text{$c(y,\phi)$ is some function that do not depend on $\theta$} &&\\
\end{alignat*}
$$ 


Where:

( y ): the outcome variable
( \theta ): the canonical (natural) parameter of the distribution 
( \phi ): a dispersion parameter (sometimes optional, e.g., variance)
( a(\cdot) ), ( b(\cdot) ), ( c(\cdot, \cdot) ): specific functions that vary depending on the distribution