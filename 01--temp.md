
A distribution belongs to the exponential family if it can be written in the following form:

$$
f(y; \theta,\phi ) = \exp \left( \frac{y \cdot \theta - b(\theta)}  {a(\phi)} + c(y, \phi\)\right)
$$

$$
\begin{alignat*}{4}
&&F &= \dfrac{\dfrac{SS_{treat}}{(J-1)}}{\dfrac{SS_{resid}}{(n-J)}} \sim F_{(J-1,n-J)} &&\\
&&f(y; \theta,\phi ) &= \exp \left( \frac{y \cdot \theta - b(\theta)}  {a(\phi)} + c(y, \phi\)\right) &&\\
&& &\text{where $J$ is the number of groups and $n$} &&\\
&& &\text{is the total number of observations of all groups} &&\\
\end{alignat*}
$$ 


Where:

( y ): the outcome variable
( \theta ): the canonical (natural) parameter of the distribution
( \phi ): a dispersion parameter (sometimes optional, e.g., variance)
( a(\cdot) ), ( b(\cdot) ), ( c(\cdot, \cdot) ): specific functions that vary depending on the distribution