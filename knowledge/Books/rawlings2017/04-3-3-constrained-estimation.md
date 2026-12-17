---
type: book-section
citekey: rawlings2017
section: "4.3.3"
status: unreviewed
---

# Constrained Estimation

\cite{rawlings2017} · [[Books/rawlings2017/Overview|Book overview]] · [Original PDF, §4.3.3](../../../literature/rawlings2017.pdf#page=342). AI-generated, unreviewed. Page references use printed pagination.

## MHE formulation

At time $T$, for horizon $N$ and the book's preterminal measurement indexing, constrained MHE solves (p. 295, Eqs. 4.41–4.42)

$$
\begin{aligned}
\min_{\chi(T-N),\,\boldsymbol\omega}\quad&
\Gamma_{T-N}(\chi(T-N))+\sum_{i=T-N}^{T-1}\ell_i(\omega(i),\nu(i))\\
\text{subject to}\quad&
\chi(i+1)=f(\chi(i),\omega(i)),\qquad y(i)=h(\chi(i))+\nu(i),\\
&\chi(i)\in X_i,\quad\omega(i)\in W_i,\quad\nu(i)\in V_i,
\qquad i=T-N,\ldots,T-1 .
\end{aligned}
$$

$\chi(i)$ is the estimated state, $\omega(i)$ is a fitted process disturbance in sequence $\boldsymbol\omega$, $\nu(i)$ is the fitted measurement disturbance, and $y(i)$ is measured. $X_i,W_i,V_i$ are time-indexed constraint sets, $\ell_i$ is the stage cost and $\Gamma_{T-N}$ is the prior weighting. The corresponding constrained full-information formulation sums costs from time zero and penalises initial-state deviation from the prior $\bar x_0$ (pp. 294–295, Eqs. 4.39–4.42).

## Assumptions and limitations

- Assumption 4.26 requires nonempty closed sets. The process and measurement disturbance sets contain the origin. The true state and disturbances satisfy the imposed bounds, and the initial prior belongs to $X_0$ (p. 294).
- Theorem 4.28 establishes RGAS under MHE detectability, convergent constrained disturbances and the specified prior and stage-cost conditions. The true trajectory supplies a feasible candidate under the consistency assumptions (p. 295).
- **Project interpretation.** A friction bound should admit the values that the model is intended to estimate. If the true data cannot be explained within the imposed state and disturbance sets, the feasibility and convergence reasoning of §4.3.3 no longer applies (pp. 294–295).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [p. 294, Assumption 4.26](../../../literature/rawlings2017.pdf#page=342) | The system generating the measurements must satisfy the estimator's assumed constraint sets. |
| [p. 295, Eqs. 4.41–4.42 and Theorem 4.28](../../../literature/rawlings2017.pdf#page=343) | Constrained MHE combines prior and stage costs, with RGAS subject to detectability, disturbance and weighting assumptions. |

## Related material

- [[Books/rawlings2017/04-3-2-prior-weighting|Nonzero prior weighting]]
- [[Papers/rao2000|Constrained nonlinear MHE]]
