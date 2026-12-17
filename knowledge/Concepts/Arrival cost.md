---
type: concept
aliases: [MHE arrival cost, initial penalty, prior weighting]
tags: [state-estimation, moving-horizon-estimation]
status: unreviewed
---

# Arrival cost

## Definition

The full-information arrival cost is the minimum estimation cost of the history preceding the current window, conditional on reaching a specified window-start state. An MHE prior weighting is the function inserted at the window boundary to represent that history. Rawlings et al. also define an MHE arrival cost by minimising an earlier, already truncated MHE problem conditional on its terminal state. These three quantities have different roles. \cite{rao2000,rawlings2017} (Rao and Rawlings, pp. 51–53, P1′. Rawlings et al., pp. 287–289, Eqs. 4.29–4.32.)

## Mathematical Background

Let $a=T-N$ be the window-start time, $p$ a candidate state at that time, $\Gamma_0$ the initial penalty and $\ell_i$ the cost of fitted process and measurement disturbances $(w_i,v_i)$. Using the sources' preterminal measurement indexing, the full-information arrival cost has the form

$$
Z_a(p)=
\min_{\substack{x_0,\,w_{0:a-1}\\x_a=p}}
\left[\Gamma_0(x_0)+\sum_{i=0}^{a-1}\ell_i(w_i,v_i)\right],
$$

subject to the same past dynamics, measurement equations and applicable constraints as the corresponding full-information problem. Using $\Gamma_a=Z_a$ in the window problem recovers the full-information optimum by forward dynamic programming. \cite{rao2000,rawlings2017} (Rao and Rawlings, pp. 52–53, P1′. Rawlings et al., pp. 287–288, Eq. 4.29 and Lemma 4.20.)

One approximation is $\Gamma_a(p)=\tfrac12(p-\bar x_a)^\top P_a^{-1}(p-\bar x_a)+c_a$, where $\bar x_a$ is a prior mean, $P_a$ is a positive-definite covariance and $c_a$ is independent of $p$. With matching Gaussian cost normalisation in the unconstrained linear Gaussian case, Kalman propagation gives the corresponding quadratic arrival penalty up to an additive constant. In linear quadratic constrained estimation, the unconstrained solution provides a lower bound when the cost normalisation is consistent. \cite{rao2000,haseltine2005} (Rao and Rawlings, pp. 53–54 and 64–67. Haseltine and Rawlings, p. 2453, §2.2.)

## Assumptions

Rawlings et al. assume a continuous prior weighting $\Gamma_k$ satisfying, for $k>N$,

$$
\widehat V_k^0+\underline\gamma_p(\lVert p-\widehat x(k)\rVert)
\le \Gamma_k(p)\le \widehat Z_k(p).
$$

Here $\widehat V_k^0$ is the earlier MHE optimal value, $\widehat x(k)$ is its terminal estimate, $\widehat Z_k(p)$ is the earlier MHE arrival cost and $\underline\gamma_p$ is a class-$\mathcal K_\infty$ function. This is a sufficient prior condition used with detectability, disturbance and stage-cost hypotheses. Rao and Rawlings give separate nominal conditions and construct a scaled candidate initial penalty when an explicit global bound is unavailable. \cite{rawlings2017,rao2000} (Rawlings et al., pp. 288–290, Assumption 4.22 and Theorem 4.25. Rao and Rawlings, pp. 60–64, Propositions 3.9 and 3.11–3.12.)

## Advantages

Boundary weighting lets a finite-window estimator retain information gathered during earlier informative manoeuvres. The quadratic form offers a compact representation when a single prior mean and covariance are adequate. Sui and Johansen propagate a previous estimate into the new window and modify the weighting of the information vector using singular-value thresholding. \cite{rao2000,haseltine2005,sui2010} (Rao and Rawlings, pp. 50–54. Haseltine and Rawlings, p. 2453. Sui and Johansen, pp. 1381–1382, Eqs. 11–17.)

## Limitations

The exact nonlinear cost can require solving an optimisation with the full history. A local Gaussian approximation can bias later estimates when different trajectories explain earlier observations. In Haseltine and Rawlings' reactor example, a short horizon left some MHE estimates on the state constraint. The authors identify bias from the smoothing-based arrival approximation as a possible explanation. \cite{rawlings2017,haseltine2005} (Rawlings et al., pp. 287–288. Haseltine and Rawlings, pp. 2453 and 2457–2459, Table 3.)

## Applications

- **Vehicle-state MHE.** Ha Ngoune et al. penalise deviation of the initial state from a prior and give axle capacities a separate regularisation term. Malvezzi et al. update the state and parameter priors from the preceding solution and weight the two residuals separately. Zanon et al. present the initial-state prior in their general spatial MHE formulation. \cite{ngoune2026,malvezzi2026,zanon2013} (Ha Ngoune et al., PDF p. 5, Eqs. 17–23. Malvezzi et al., PDF pp. 3–4, Eqs. 7–8. Zanon et al., p. 4133, Eqs. 4–5.)
- **Project interpretation.** After a grip change, a concentrated prior derived from the previous surface may compete with the new residuals. The arrival-state prior, tyre-parameter regularisation and weighting of measurements still inside the window represent different sources of information. Nguyen et al.'s recency weighting and nominal-parameter penalty illustrate the latter two choices. \cite{ngoune2026,nguyen2026} (Ha Ngoune et al., PDF pp. 4–5. Nguyen et al., PDF pp. 3–4, Eq. 9.)

## Supporting Literature

- [[Books/rawlings2017/04-3-2-prior-weighting|Rawlings et al., nonzero prior weighting]] and [[Books/rawlings2017/04-3-3-constrained-estimation|constrained estimation]].
- [[Papers/rao2000]], [[Papers/haseltine2005]], [[Papers/sui2010]], [[Papers/zanon2013]], [[Papers/malvezzi2026]], [[Papers/ngoune2026]] and [[Papers/nguyen2026]].
- **Agreement and scope.** Rao and Rawlings and Rawlings et al. agree on the exact dynamic-programming decomposition. Haseltine and Rawlings discuss a uniform prior with a sufficiently long window as a practical alternative when an approximate Gaussian prior can select the wrong mode. Rawlings et al. analyse zero and nonzero prior weighting under different hypotheses. The engineering comparison therefore concerns assumption and approximation quality. \cite{rao2000,rawlings2017,haseltine2005} (Rao and Rawlings, pp. 52–53. Rawlings et al., pp. 285–290, §§4.3.1–4.3.2. Haseltine and Rawlings, pp. 2453 and 2457–2459.)

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]] uses the prior at its earliest estimated state.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] can benefit from previous informative observations, while a grip transition changes the relevance of those observations.
- **Pending** Extended Kalman filtering supplies one candidate covariance propagation for linearised arrival approximations (Rao and Rawlings, pp. 64–67).

## Open Questions

- **Project evidence gap.** The sources provide no comparative arrival-weight tuning or hypothesis checks for this project's augmented vehicle model. The sensitivity of the estimate to a surface transition, the weighting bias in weakly excited windows and conformity with the sufficient prior bounds remain to be established. \cite{rawlings2017,ngoune2026} (Rawlings et al., pp. 288–290. Ha Ngoune et al., PDF pp. 4–5 and 7–8.)
