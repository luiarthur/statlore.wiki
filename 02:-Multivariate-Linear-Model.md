Consider the following multivariate (response) linear model:

$$
\mathbf y_i = \mathbf x_i^T \boldsymbol \beta + \boldsymbol \epsilon_i,
$$

$\mathbf y_i$ is $(1 \times r)$,
$\mathbf x_i$ is $(1 \times p)$,
$\boldsymbol \beta$ is $(p \times r)$,
$\boldsymbol \epsilon_i$ is $(1\times r)$,
$\text{Var}(\boldsymbol\epsilon_i) = \boldsymbol\Sigma$, and
$\text{Cov}(\boldsymbol\epsilon_i, \boldsymbol\epsilon_j) = \mathbf 0$.

For $N$ (independent) data points, we can write this model as:

$$
\begin{aligned}
    \text{vec}\left(\mathbf Y \right) &=
      \text{vec}\left(\matrix X \boldsymbol\beta \right) +
      \text{vec}\left(\mathbf\Xi \right)
\end{aligned}
$$


where $\text{vec}(\cdot)$ denotes column-stacking a matrix, $Y$ ($N\times r$)
is constructed by stacking $N$ rows of $\mathbf y_i$, $\mathbf X~(N\times p)$
is constructed by stacking $N$ rows of $\mathbf x_i$, and $\mathbf\Xi$ is
constructed by stacking $N$ rows of $\boldsymbol\epsilon_i$. Thus, 

$$
\begin{aligned}
    \text{vec}(\mathbf Y) &\sim \text{MvNormal}(
        \text{vec}(\mathbf X \boldsymbol\beta),
        \boldsymbol\Sigma \otimes \mathbf I_N
    ) \\ 
    \Rightarrow
    \text{vec}(\mathbf Y) &\sim \text{MvNormal}(
        (\mathbf I_q \otimes \mathbf X) \cdot \text{vec}(\boldsymbol\beta),
        \boldsymbol\Sigma \otimes \mathbf I_N
    ) \\
\end{aligned}
$$

As noted by [Rencher (2012)][1] (p. 360), the BLUE for
$\text{vec}(\boldsymbol\beta)$ is 

$$
\begin{aligned}
    \text{vec}(\hat{\boldsymbol\beta}) &=
        (\mathbf I_q \otimes (\mathbf X^T \mathbf X)^{-1} \mathbf X^T)
        \cdot \text{vec}(\mathbf Y) \\
    \Rightarrow
    \hat{\mathbf B} &= (\mathbf X^T \mathbf X)^{-1} \mathbf X^T \mathbf Y
\end{aligned}
$$

with the covariance for $\text{vec}(\hat{\boldsymbol\beta})$ being
$\boldsymbol\Sigma \otimes (\mathbf X^T\mathbf X)^{-1}$.
Note (happily) that the BLUE for $\boldsymbol\beta$ is not a 
function of $\boldsymbol \Sigma$.

[1]: https://www.wiley.com/en-us/Methods+of+Multivariate+Analysis,+3rd+Edition-p-9780470178966