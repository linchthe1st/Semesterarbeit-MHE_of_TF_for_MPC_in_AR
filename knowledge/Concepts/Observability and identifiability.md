---
type: concept
aliases: [State observability, Parameter identifiability, Excitation, Observability-identifiability]
tags: [state-estimation, parameter-estimation]
status: unreviewed
---

# Observability and identifiability

## Definition

State observability concerns whether different initial states can be distinguished from their measured outputs over an interval. Parameter identifiability concerns whether different parameter values can be distinguished when fitting the model, potentially alongside unknown states. Structural tests address distinguishability under the assumed model. Practical assessment also depends on which inputs occur in the data window and how strongly the measurements respond compared with their uncertainty. \cite{rawlings2017} [pp. 41–42, §1.4.5](../../literature/rawlings2017.pdf#page=89). \cite{ngoune2026} [PDF pp. 3–4, §IV](../../literature/ngoune2026.pdf#page=3). \cite{sui2010} [pp. 1381–1382, §III](../../literature/sui2010.pdf#page=3).

## Mathematical Background

For the discrete linear time-invariant system $x_{k+1}=Ax_k$, $y_k=Cx_k$, the initial state is observable if $\mathcal O=[C^\top,(CA)^\top,\ldots,(CA^{n-1})^\top]^\top$ has rank $n=\dim x$. For the nominal nonlinear model of Rao and Rawlings, incremental observability instead requires an integer $N_0$ and an increasing comparison function $\varphi\in\mathcal K^+$ such that

$$
\varphi(\|x_1-x_2\|)\le
\sum_{j=0}^{k-1}\|Y(j,x_1)-Y(j,x_2)\|,\qquad k\ge N_0 ,
$$

where $Y(j,x)$ denotes the nominal output at step $j$ starting from $x$. This gives a finite-output separation bound used in the authors' observer analysis. \cite{rawlings2017} [p. 42, Eqs. 1.35–1.37](../../literature/rawlings2017.pdf#page=90). \cite{rao2000} [p. 49, Definition 2.2](../../literature/rao2000.pdf#page=5).

For constant unknown parameters $\theta$, Ha Ngoune et al. augment the state with $\dot\theta=0$. Their local test stacks the gradients of the output and successive Lie derivatives with respect to the augmented state. Full column rank is a sufficient local condition in the stated analytic model. Sui and Johansen evaluate a different object, the Jacobian of the stacked sampled outputs with respect to the augmented initial state at the prior. Small singular values of the scaled Jacobian reveal directions to which the sampled outputs are weakly sensitive. \cite{ngoune2026} [PDF pp. 3–4, §IV.A–B](../../literature/ngoune2026.pdf#page=3). \cite{sui2010} [pp. 1381–1382, §III](../../literature/sui2010.pdf#page=3).

## Assumptions

- Each test applies to a specified model and output set. The local Lie-derivative test and the incremental separation condition have different scopes. A finite-window diagnostic also depends on the realised manoeuvre, parameter scaling and the point at which the Jacobian is evaluated. \cite{rao2000} [p. 49](../../literature/rao2000.pdf#page=5). \cite{sui2010} [pp. 1381–1382](../../literature/sui2010.pdf#page=3). \cite{ngoune2026} [PDF pp. 3–4](../../literature/ngoune2026.pdf#page=3).

## Advantages

Window-level sensitivity can identify parameter directions that should retain prior information. Sui and Johansen use thresholded singular values to weight their regularisation and report improved resistance to drift for weakly observed Magic Formula parameters in simulated braking. \cite{sui2010} [pp. 1382–1384, §III and Figs. 5–6](../../literature/sui2010.pdf#page=4).

## Limitations

Zanon et al. report weaker friction estimates on straights and loss of friction observability in their simulated no-torque, no-steering case. Ha Ngoune et al. derive lateral amplitude sensitivities proportional to $F_{z,i}\sin(B_i\alpha_i)$ in their model. These collapse near zero slip. The two results agree about data informativeness, although the first study fits a shared friction coefficient and the second fits separate axle force amplitudes. Both describe estimation under their chosen models and sensor sets. \cite{zanon2013} [pp. 4134–4135, §§IV–V](../../literature/zanon2013.pdf#page=5). \cite{ngoune2026} [PDF p. 4, Eq. 14 and §IV.E](../../literature/ngoune2026.pdf#page=4).

## Applications

**Project interpretation.** Evaluate whether the estimated peak or force-scale direction is distinguishable from stiffness and state errors in a race-car MHE window. A scaled sensitivity check can guide which parameters to update and which to carry forward when racing data contain long straights or only mild manoeuvres. A suitable threshold and its effect on grip-transition delay require vehicle-specific validation. \cite{sui2010} [pp. 1381–1384](../../literature/sui2010.pdf#page=3). \cite{zanon2013} [pp. 4134–4135](../../literature/zanon2013.pdf#page=5).

## Supporting Literature

- Formal conditions and regularisation: [[Books/rawlings2017/Overview#Chapter structure and extraction status|Rawlings et al., §1.4.5]], [[Books/rawlings2017/04-3-2-prior-weighting|Nonzero Prior Weighting]], [[Papers/rao2000]], [[Papers/sui2010]] and [[Papers/ngoune2026]].
- Friction and force-curve examples: [[Papers/zanon2013]], [[Papers/acosta2017]], [[Papers/berntorp2020]], [[Papers/choi2013]], [[Papers/vaskov2024]], [[Papers/wang2022]] and [[Papers/malvezzi2026]]. These notes cover different sensors, parameterisations and excitation regimes.

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]] fits states and parameters from the available window.
- [[Concepts/Arrival cost|Arrival cost]] carries earlier information into directions that the current window may constrain weakly.
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]] highlights force parameters with different small-slip sensitivities.
- [[Concepts/State constraints|State constraints]] restrict admissible estimates when data support multiple candidates.

## Open Questions

- What scaled singular-value threshold separates usable grip updates from noise-driven estimates with the project's sensors, horizon and vehicle?
- Can lateral and longitudinal manoeuvres distinguish peak friction from stiffness, normal-load errors and inertial biases on the intended platform?
