---
type: concept
aliases: [Constrained state estimation, Hard state bounds, State constraints in MHE]
tags: [state-estimation, moving-horizon-estimation]
status: unreviewed
---

# State constraints

## Definition

A state constraint is a hard restriction on the admissible states of the estimator. In moving horizon estimation (MHE), it can be imposed on the whole candidate trajectory. Bounds on an unknown parameter have the same role when the parameter is an augmented state. The estimator can also limit process or measurement disturbances through separate sets. Within the optimisation, a hard bound restricts feasibility. A residual or prior penalty changes the cost of feasible candidates. \cite{rao2000} [pp. 49–51, P1–P2](../../literature/rao2000.pdf#page=5). \cite{rawlings2017} [pp. 294–295, §4.3.3](../../literature/rawlings2017.pdf#page=342). \cite{sui2010} [pp. 1381–1382, §§III–IV](../../literature/sui2010.pdf#page=3).

## Mathematical Background

In the preterminal measurement convention of Rawlings et al., a constrained MHE at time $T$ minimises

$$
\Gamma_{T-N}(\chi_{T-N})+\sum_{i=T-N}^{T-1}\ell_i(\omega_i,\nu_i)
$$

over the initial state and process-disturbance sequence, with the restrictions

$$
\chi_{i+1}=f(\chi_i,\omega_i),\qquad y_i=h(\chi_i)+\nu_i,\qquad
\chi_i\in X_i,\quad\omega_i\in W_i,\quad\nu_i\in V_i
\quad (i=T-N,\ldots,T-1).
$$

$\Gamma$ supplies the prior weighting and $\ell_i$ penalises disturbances. The estimated trajectory must satisfy the dynamic model and the sets jointly. Rao and Rawlings explicitly index the state set through the final state $x_N$ in P2. These are source-specific indexing choices. \cite{rawlings2017} [p. 295, Eqs. 4.41–4.42](../../literature/rawlings2017.pdf#page=343). \cite{rao2000} [pp. 50–51, P2](../../literature/rao2000.pdf#page=6).

## Assumptions

- Rawlings et al. require nonempty closed sets, admissible true states and disturbances, a prior starting in $X_0$, and disturbance sets containing the origin. Their robust global asymptotic stability result additionally assumes MHE detectability, convergent disturbances and the specified prior and stage costs. Rao and Rawlings use incremental observability and further assumptions for their nominal stability result. \cite{rawlings2017} [pp. 294–295, Assumption 4.26 and Theorem 4.28](../../literature/rawlings2017.pdf#page=342). \cite{rao2000} [pp. 54–55 and 60, Proposition 3.9](../../literature/rao2000.pdf#page=16).

## Advantages

Physically supported bounds eliminate impossible trajectories from the fit. In one simulated chemical reaction example, applying concentration bounds inside MHE enabled convergence from an initial guess for which a clipped extended Kalman filter remained on the boundary. This comparison concerns the tested clipping scheme and example. \cite{haseltine2005} [p. 2458, §3.3, Eqs. 43–44 and Table 3](../../literature/haseltine2005.pdf#page=8).

## Limitations

If imposed sets exclude the true state or disturbances, the true trajectory may cease to provide a feasible candidate and the stated stability argument no longer applies. Haseltine and Rawlings also show that a constrained estimate can remain pinned to a bound at a short horizon. With bounds of 0 to 5.5 and their reported poor initial guess, MHE converged with 41 measurements, while it stayed on a constraint with 11 or 21. The result is consistent with the theory's conditional guarantees and illustrates a separate issue of horizon length, prior influence and local optimisation. \cite{rawlings2017} [pp. 294–295](../../literature/rawlings2017.pdf#page=342). \cite{haseltine2005} [p. 2458, Table 3](../../literature/haseltine2005.pdf#page=8).

## Applications

Sui and Johansen bound vehicle speed, braking slip and augmented tyre parameters in their ABS estimator. Wang et al. bound their estimator's friction parameter $\varsigma$ in $[0,1]$ in the reported path-tracking study. Ha Ngoune et al. combine bounds with regularisation of the lateral axle amplitudes when excitation is weak. These bounds refer to the respective model variables and test programmes. \cite{sui2010} [pp. 1381–1383, §§III–IV](../../literature/sui2010.pdf#page=3). \cite{wang2022} [p. 148, Eq. 11 and Table II](../../literature/wang2022.pdf#page=3). \cite{ngoune2026} [PDF pp. 4–5, §§IV.E–V](../../literature/ngoune2026.pdf#page=4).

**Project interpretation.** Record estimator bound activity alongside the measured slip and residuals. Persistent activity may reflect insufficient excitation, a narrow prior or a mismatch between the admitted model trajectories and the data. A controller's force or track feasibility constraints serve a distinct purpose and act on predicted trajectories. \cite{haseltine2005} [p. 2458](../../literature/haseltine2005.pdf#page=8). \cite{rawlings2017} [pp. 294–295 and 318–322, §§4.3.3 and 4.6](../../literature/rawlings2017.pdf#page=342).

## Supporting Literature

- [[Books/rawlings2017/04-3-3-constrained-estimation|Constrained Estimation]], [[Books/rawlings2017/04-3-2-prior-weighting|Nonzero Prior Weighting]], [[Books/rawlings2017/04-6-combining-mhe-and-mpc|On Combining MHE and MPC]], [[Papers/rao2000]] and [[Papers/haseltine2005]].
- Vehicle applications and parameter bounds: [[Papers/sui2010]], [[Papers/wang2022]], [[Papers/ngoune2026]] and [[Papers/malvezzi2026]].

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]] embeds the constraints in the estimation problem.
- [[Concepts/Arrival cost|Arrival cost]] can influence whether an estimate remains near a bound when recent data are weak.
- [[Concepts/Observability and identifiability|Observability and identifiability]] determines which distinctions the measured trajectory supports.
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]] applies an estimate as feedback and imposes its own prediction constraints.

## Open Questions

- Which state, disturbance and tyre-parameter bounds are physically defensible over the project's expected loads and grip conditions?
- How often do candidate bounds become active in low-excitation or model-mismatch cases, and how does that affect the parameter passed to the controller?
