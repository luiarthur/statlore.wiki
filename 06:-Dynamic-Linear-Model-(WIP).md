Consider the following Normal Dynamic Linear Model (model):

$$
\begin{aligned}
    \mathbf y_t \mid \boldsymbol\theta_t &\sim
        \text{MvNormal}(\mathbf F_t^T \boldsymbol\theta_t, \mathbf V_t) \\
    \boldsymbol \theta_t \mid \boldsymbol\theta_{t-1} &\sim
        \text{MvNormal}(\mathbf G_t \boldsymbol\theta_{t-1}, \mathbf W_t)
\end{aligned}
$$

for $t\in \\{1, \dots, T\\}$, with $\boldsymbol\theta_0 \sim \text{MvNormal}(\mathbf m_0, \mathbf C_0)$.

Let $\mathbf D_t = \\{y_1, \dots, y_T\\}$. Then at each time $t$, we desire the
distribution $\boldsymbol\theta_t \mid \mathbf D_t$, which can be obtained analytically
due to all distributions being Normal.

So, at each time point, we have 

$$
\begin{aligned}
    \mathbf y_t \mid \boldsymbol\theta_t &\sim
        \text{MvNormal}(\mathbf F_t^T \boldsymbol\theta_t, \mathbf V_t) \\
    \boldsymbol \theta_t \mid \boldsymbol\theta_{t-1} &\sim
        \text{MvNormal}(\mathbf G_t \boldsymbol\theta_{t-1}, \mathbf W_t) \\
    \boldsymbol \theta_{t-1} \mid \mathbf D_{t-1} &\sim
        \text{MvNormal}(\mathbf m_{t-1}, \mathbf C_{t-1}),
\end{aligned}
$$

where, for convenience, $(\boldsymbol \theta_{0} \mid \mathbf D_{0}) = \boldsymbol\theta_0$.

We can marginalize over $\boldsymbol\theta_{t-1}$ to obtain

$$
\begin{aligned}
    \mathbf y_t \mid \boldsymbol\theta_t &\sim
        \text{MvNormal}(\mathbf F_t^T \boldsymbol\theta_t, \mathbf V_t) \\
    \boldsymbol \theta_t \mid \mathbf D_{t-1} &\sim
        \text{MvNormal}(
            \mathbf G_t \mathbf m_{t-1},
            ~\mathbf G_t \mathbf C_{t-1} \mathbf G_t ^ T + \mathbf W_t
        ) \\
\end{aligned}
$$

Thus, by applying the content from
[Bayesian Linear Model][2], we can obtain

$$
(\boldsymbol \theta_t \mid \mathbf y_t, \mathbf D_{t-1}) = 
(\boldsymbol \theta_t \mid \mathbf D_{t}) \sim
\text{MvNormal}(\mathbf m_t, \mathbf C_t),
$$

where

$$
\begin{aligned}
    \mathbf C_t &= \left(
        \mathbf F_t \mathbf V_t^{-1} \mathbf F_t^T +
        (\mathbf G_t \mathbf C_{t-1} \mathbf G_t^T + \mathbf W_t)^{-1}
    \right)^{-1} \\
    \mathbf m_t &= \mathbf C_t \left(
        \mathbf F_t \mathbf V_t^{-1} \mathbf y_t +
        (\mathbf G_t \mathbf C_{t-1} \mathbf G_t^T + \mathbf W_t)^{-1}
        \mathbf G_t \mathbf m_{t-1}
    \right).
\end{aligned}
$$

Note that the outer inversion for computing $\mathbf C_t$ can be done using the
[Sherman-Morrison-Woodbury formula][1] if the dimensions of $\mathbf y_t$ is much
larger than that of $\boldsymbol\theta_t$.

### TODO
- discount factor
    - When $\mathbf W_t$ is unknown, one can alternatively specify it using a
      "discount factor" $\delta \in (0, 1\]$. Recall that
      the variance of $\boldsymbol\theta_t \mid \mathbf D_{t-1}$ is 
      $\mathbf G_t \mathbf C_{t-1} \mathbf G_t^T + \mathbf W_t$. Let
      $\mathbf P_t = \mathbf G_t \mathbf C_{t-1} \mathbf G_t^T$.
      If we now let
      $\mathbf P_t + \mathbf W_t = \mathbf P_t / \delta$,
      then $W_t = \mathbf P_t (1 - \delta) / \delta$. Thus,
      $W_t$ is obtained by inflating $P_t$ via the discount factor. The
      discount factor is usually specified using maximum likelihood estimation.
- Unknown but non-time-varying $\mathbf V_t$.
    - Can place Inverse Gamma prior on $V_t$ and marginalize it out.
    - Or, can compute ratio between theoretical variance and estimated 
      variance from forecasts.

[1]: https://en.wikipedia.org/wiki/Woodbury_matrix_identity
[2]: https://github.com/luiarthur/statlore/wiki/01:-Bayesian-Linear-Model