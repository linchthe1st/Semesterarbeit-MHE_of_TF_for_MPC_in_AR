---
type: concept
aliases: [MHE, moving-horizon estimation, nonlinear MHE]
tags: [state-estimation, parameter-estimation]
status: unreviewed
---

# Moving horizon estimation

## Definition

Moving horizon estimation (MHE) reconstructs the current state by fitting a model trajectory to a finite window of past inputs and measurements. The window advances as new measurements arrive. A prior weighting can carry information from before the window, and constraints can restrict the admissible states and disturbances. \cite{rao2000,rawlings2017} (Rao and Rawlings, pp. 49–53, P1–P2 and P1′. Rawlings et al., pp. 287–289 and 294–295.)

## Mathematical Background

In the preterminal measurement convention of \cite{rawlings2017} (p. 295, Eqs. 4.41–4.42), write $a=T-N$ for the start of a window with $N$ transitions. The following notation includes known inputs $u_i$ as in the measurement-driven applications.

$$
\begin{aligned}
(\widehat x_{a:T},\widehat w_{a:T-1})\in
\operatorname*{arg\,min}_{x_{a:T},\,w_{a:T-1}}\quad&
\Gamma_a(x_a)+\sum_{i=a}^{T-1}\ell_i(w_i,v_i)\\
\text{subject to}\quad&
x_{i+1}=f(x_i,u_i,w_i),\qquad v_i=y_i-h(x_i),\\
&x_i\in X_i,\quad w_i\in W_i,\quad v_i\in V_i
\quad (i=a,\ldots,T-1).
\end{aligned}
$$

Here $y_i$ is measured, $v_i$ is its fitted residual, $\ell_i$ penalises disturbances, $\Gamma_a$ is the prior weighting and $\widehat x_T$ is the terminal estimate. Rao and Rawlings use $N$ for the terminal time and $M$ for the number of transitions, with state constraints through the terminal index (pp. 50–51, P2). Ha Ngoune et al. include a measurement residual at the terminal sample and penalise corrections to measured inputs. They fit two effective axle force-capacity parameters held constant over the window. \cite{rao2000,ngoune2026} (Ha Ngoune et al., PDF p. 5, Eqs. 17–23.)

## Assumptions

- The model and measurement maps, constraint sets and penalty information determine which trajectories can fit the data. The constrained stability theorem of Rawlings et al. requires MHE detectability, convergent constrained disturbances, consistency of the true trajectory with the constraints and the specified prior and stage costs. Rao and Rawlings prove nominal observer stability under their own assumptions, including incremental observability and a window longer than the observation length. \cite{rawlings2017,rao2000} (Rawlings et al., pp. 294–295, Assumption 4.26 and Theorem 4.28. Rao and Rawlings, pp. 54–55 and 59–60, Proposition 3.9.)
- Joint estimation of state and tyre parameters requires sensitivity of the measured outputs to those parameters over the sampled manoeuvre. Zanon et al. report loss of friction observability in their model during straight driving without steering or applied wheel torque. \cite{zanon2013} (pp. 4133–4134, Fig. 3 and §IV.)

## Advantages

Truncation fixes the number of estimated transitions as more data arrive. State and disturbance bounds enter the trajectory optimisation directly. Haseltine and Rawlings report chemical-reactor examples in which consistent state bounds and a sufficient horizon allowed MHE to recover a trajectory that clipped EKF estimates did not recover. \cite{rao2000,haseltine2005} (Rao and Rawlings, pp. 49–51. Haseltine and Rawlings, pp. 2455–2458, Figs. 2–7 and Tables 1–3.)

## Limitations

Nonlinear trajectory optimisation incurs a recurrent solve cost. In the reactor examples, the authors report larger costs per update for MHE than EKF and show one case where changing the bounds or horizon changes convergence. The comparison is specific to those examples and their implementations. For a tyre parameter held constant across a window, data spanning a surface transition can reflect two grip conditions, while shortening the window can increase noise sensitivity. \cite{haseltine2005,ngoune2026} (Haseltine and Rawlings, pp. 2457–2459, Tables 3–4. Ha Ngoune et al., PDF pp. 4–5 and 7–8.)

## Applications

- **Joint state and grip estimation.** Zanon et al. fit a shared scalar $\mu$ over a spatial window and use the result in simulated obstacle avoidance. Malvezzi et al. combine inertial and radar measurements to estimate vehicle states and lateral tyre parameters in a rolling time window. \cite{zanon2013,malvezzi2026} (Zanon et al., pp. 4132–4134, Eq. 4 and Fig. 3. Malvezzi et al., PDF pp. 2–3 and 7–9, §§III and IX.)
- **State estimation for racing control.** Kebbati et al. use constrained MHE for dynamic states in a simulated learning-based racing controller. Ha Ngoune et al. evaluate reconstruction of lateral velocity on recorded track data and use effective front and rear lateral force capacities to accommodate grip variation. \cite{kebbati2025,ngoune2026} (Kebbati et al., manuscript p. 5, §3.3, PDF p. 6. Ha Ngoune et al., PDF pp. 5–7, §VI.)
- **Rolling parameter identification.** Sui and Johansen estimate friction parameters under simulated braking. Wang et al. use a state-and-friction estimator with compensation for MPC path tracking. Nguyen et al. fit tyre parameters from a rolling dataset of measured-state increments with recency weighting and a nominal parameter penalty. \cite{sui2010,wang2022,nguyen2026} (Sui and Johansen, pp. 1380–1383. Wang et al., pp. 147–151. Nguyen et al., PDF pp. 3–4, Eq. 9.)

## Supporting Literature

- [[Books/rawlings2017/04-3-3-constrained-estimation|Rawlings et al., constrained estimation]], [[Books/rawlings2017/04-3-2-prior-weighting|nonzero prior weighting]] and [[Books/rawlings2017/04-6-combining-mhe-and-mpc|estimator–controller coupling]].
- [[Papers/rao2000]], [[Papers/haseltine2005]], [[Papers/zanon2013]], [[Papers/sui2010]], [[Papers/wang2022]], [[Papers/kebbati2025]], [[Papers/malvezzi2026]], [[Papers/ngoune2026]] and [[Papers/nguyen2026]].
- **Agreement and scope.** The sources exploit a bounded window, but the quantities fitted and information retained differ. In particular, Zanon et al. introduce an arrival cost in their general Eq. 5 following the application-specific Eq. 4. Nguyen et al.'s nominal parameter penalty in Eq. 9 serves a different purpose from an arrival cost on the initial trajectory state. The conditional stability results and the reactor convergence failures are compatible because their assumptions and experimental conditions differ. \cite{zanon2013,nguyen2026,rawlings2017,haseltine2005} (Zanon et al., p. 4133. Nguyen et al., PDF pp. 3–4. Rawlings et al., pp. 294–295. Haseltine and Rawlings, p. 2458, Table 3.)

## Related Concepts

- [[Concepts/Arrival cost|Arrival cost]] carries information across window boundaries.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] explains which grip quantities an augmented estimator can infer and how excitation affects them.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] provides the force–slip map used in several of the estimators.
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]] uses estimated states and model parameters to predict future motion.

## Open Questions

- **Project evidence gap.** The literature examined provides no observability verification, horizon selection or end-to-end timing validation for the seminar project's specific vehicle, sensors and controller. The most relevant source demonstrations use different window definitions and validation settings. \cite{zanon2013,ngoune2026,nguyen2026} (Zanon et al., pp. 4133–4135. Ha Ngoune et al., PDF pp. 5–8. Nguyen et al., PDF pp. 6–8.)
