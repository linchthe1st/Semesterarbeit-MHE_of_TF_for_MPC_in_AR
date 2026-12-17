---
type: book-section
citekey: rawlings2017
section: "4.6"
status: unreviewed
---

# On Combining MHE and MPC

\cite{rawlings2017} · [[Books/rawlings2017/Overview|Book overview]] · [Original PDF, §4.6](../../../literature/rawlings2017.pdf#page=366). AI-generated, unreviewed. Page references use printed pagination.

## Closed-loop model

The MHE estimate $\widehat x$ supplies the state to the MPC feedback policy $\kappa_N$, where $N$ here denotes the control horizon. With estimation error $e=x-\widehat x$, true state $x$, process disturbance $w$, measurement disturbance $v$ and measurement $y$, the controlled system is (pp. 318–319, Eq. 4.57)

$$
x^+=f(x,\kappa_N(x-e),w),\qquad y=h(x)+v .
$$

The proof uses the estimate dynamics $\widehat x^+=f(\widehat x+e,\kappa_N(\widehat x),w)-e^+$, where $+$ denotes one step forward. This places perturbations in the continuous model $f$ while keeping the policy evaluated at $\widehat x$. The estimator bound assumes

$$
\lVert e(k)\rVert\le \beta(\lVert e(0)\rVert,k)+\sigma(\lVert(\boldsymbol w,\boldsymbol v)\rVert),
$$

for sufficiently small disturbance sequences $\boldsymbol w,\boldsymbol v$ and all $k\ge0$. $\beta$ is a class-$\mathcal{KL}$ decay bound and $\sigma$ is a disturbance gain. The text discusses uniform incremental input/output-to-state stability, whose state-difference bound applies uniformly over the common control input sequence (p. 319, Definition 4.42 and Assumption 4.43).

## Stability and limits of application

The candidate input sequence shifts the previous optimum by one step and appends the terminal control. The proof uses the MPC value $V_N^0$ as an input-to-state stability Lyapunov function, bounding its change by

$$
V_N^0(\widehat x^+)\le V_N^0(\widehat x)-\alpha_1(\lVert\widehat x\rVert)
+\widetilde\sigma(\lVert\boldsymbol d\rVert),\qquad d=(e,w,e^+) .
$$

$\alpha_1$ is a positive class-$\mathcal K_\infty$ bound on the stage cost, $\boldsymbol d$ is the sequence of effective disturbances and $\widetilde\sigma$ is a class-$\mathcal K$ gain. Theorem 4.48 gives robust asymptotic stability on a specified MPC sublevel set for sufficiently small effective perturbations. It assumes the standard regulator conditions cited in that theorem, a terminal region defined by a positive sublevel of the terminal cost and the bounded-estimate-error assumption (pp. 320–322, Eq. 4.62 and Theorem 4.48).

**Project interpretation.** Feeding an online friction estimate to an MPC prediction model also changes its dynamics and possibly its constraints. Applying the book's result to that architecture would require a model of the resulting perturbations and verification of the estimator error bound and regulator assumptions for the intended operating region (pp. 318–322).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [pp. 318–319, Eq. 4.57 and Assumption 4.43](../../../literature/rawlings2017.pdf#page=366) | Estimation error enters the closed-loop dynamics, and the analysis assumes a bound on that error. |
| [pp. 320–322, Fig. 4.8, Eq. 4.62 and Theorem 4.48](../../../literature/rawlings2017.pdf#page=368) | A shifted input sequence and a terminal control give an ISS value-function bound for sufficiently small perturbations. |

## Related material

- [[Books/rawlings2017/04-3-3-constrained-estimation|Constrained estimation]]
- [[Papers/vaskov2024|Friction-adaptive stochastic nonlinear MPC]]
- [[Papers/berntorp2020|Friction-adaptive nonlinear MPC]]
