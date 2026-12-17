---
type: book-section
citekey: rawlings2017
section: "4.3.2"
status: unreviewed
---

# Nonzero Prior Weighting

\cite{rawlings2017} · [[Books/rawlings2017/Overview|Book overview]] · [Original PDF, §4.3.2](../../../literature/rawlings2017.pdf#page=335). AI-generated, unreviewed. Page references use printed pagination.

## Definition and formulation

The full-information arrival cost at time $T$ is the minimum past estimation cost with the estimated terminal state fixed at $p$ (p. 287, Eq. 4.29).

$$
Z_T(p)=\min_{\chi(0),\,\boldsymbol\omega}V_T(\chi(0),\boldsymbol\omega)
\quad\text{subject to}\quad
\chi^+=f(\chi,\omega),\quad y=h(\chi)+\nu,\quad
\chi(T;\chi(0),\boldsymbol\omega)=p .
$$

$\chi$ is the estimated trajectory, $y$ is the measured output, $\omega$ and $\nu$ are fitted process and measurement disturbances, $\boldsymbol\omega$ is the process disturbance sequence, and $V_T$ is the full-information objective for the available history. The superscript $+$ denotes one time step forward. If the prior weighting $\Gamma_k$ at window start $k=T-N$ equals $Z_k$, the finite-window problem is equivalent to full-information estimation by forward dynamic programming. Computing the exact $Z_k$ generally carries the complexity of the full-information problem (pp. 287–288, Lemma 4.20).

For a fixed horizon $N$, the MHE arrival cost $\widehat Z_k(p)$ instead fixes the terminal state of the earlier MHE problem to $p$. Assumption 4.22 bounds the continuous prior weighting by (pp. 288–289, Eqs. 4.30–4.32)

$$
\widehat V_k^0+\alpha_p\!\left(\lVert p-\widehat x(k)\rVert\right)
\le \Gamma_k(p)\le\widehat Z_k(p),\qquad k>N.
$$

$\widehat V_k^0$ is the earlier MHE optimal value, $\widehat x(k)$ is its terminal state estimate and $\alpha_p$ is a class-$\mathcal K_\infty$ function. Under these assumptions the MHE arrival cost is bounded above by the full-information arrival cost (p. 289, Proposition 4.23).

## Stability and limitations

- MHE detectability requires incremental input/output-to-state stability for the system with an additional additive state disturbance. Theorem 4.25 establishes robust global asymptotic stability (RGAS) with MHE detectability, the disturbance assumptions of §4.2, the prior bounds above and the prescribed stage-cost assumptions (p. 290, Definition 4.24 and Theorem 4.25).
- Satisfying the prior upper bound without solving an earlier optimisation is a computational challenge. The text discusses updates in §4.3.4, which is outside this extraction (pp. 293–294).
- **Project interpretation.** A generic quadratic penalty on a previous friction estimate acts as a regulariser. Its use alone does not establish the bounds of Assumption 4.22 or verify detectability of an augmented tyre-friction model (pp. 288–290).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [pp. 287–288, Eq. 4.29 and Lemma 4.20](../../../literature/rawlings2017.pdf#page=335) | Exact arrival cost preserves the full-information optimum and has comparable evaluation complexity. |
| [pp. 288–289, Eqs. 4.31–4.32 and Fig. 4.1](../../../literature/rawlings2017.pdf#page=336) | The prior lies below the MHE arrival cost and is bounded below by the earlier optimum plus a state-deviation term. |
| [p. 290, Theorem 4.25](../../../literature/rawlings2017.pdf#page=338) | RGAS is conditional on MHE detectability and the disturbance, prior-weight and stage-cost assumptions. |

## Related papers

- [[Papers/rao2000|Constrained nonlinear MHE and arrival cost]]
- [[Papers/haseltine2005|A critical evaluation of EKF and MHE]]
