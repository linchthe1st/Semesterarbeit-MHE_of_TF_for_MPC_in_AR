---
type: concept
aliases: [NMPC, nonlinear MPC]
tags: [predictive-control, autonomous-racing]
status: unreviewed
---

# Nonlinear model predictive control

## Definition

Nonlinear model predictive control (NMPC) repeatedly solves a finite-horizon control problem with a nonlinear prediction model. The first optimised input is applied before the problem is solved again with updated feedback. In friction-adaptive vehicle control, the latest tyre-force model can inform predictions and the constraints that represent available grip. \cite{stano2023,kebbati2023,berntorp2020,vaskov2024} (Stano et al., pp. 195–199. Kebbati et al., manuscript p. 6, §3.1.1. Berntorp et al., pp. 711–713 and 716–718. Vaskov et al., pp. 357–361.)

## Mathematical Background

A nominal tracking formulation in common notation is

$$
\begin{aligned}
U_k^\star\in\operatorname*{arg\,min}_{U_k}\quad&
\sum_{j=0}^{H-1}\ell_j(x_{j\mid k},u_{j\mid k};r_{j\mid k})+V_f(x_{H\mid k})\\
\text{subject to}\quad&
x_{0\mid k}=\widehat x_k,\qquad
x_{j+1\mid k}=f_d(x_{j\mid k},u_{j\mid k};\widehat\theta_k),\\
&(x_{j\mid k},u_{j\mid k})\in\mathcal Z_{j\mid k}(\widehat\theta_k)
\quad (j=0,\ldots,H-1),\qquad u_k=u_{0\mid k}^\star .
\end{aligned}
$$

$H$ is the prediction horizon, $U_k$ the sequence of inputs, $r_{j\mid k}$ the reference, $\ell_j$ and $V_f$ the stage and terminal costs, $\widehat x_k$ the feedback state estimate, $\widehat\theta_k$ the current model parameters, and $\mathcal Z_{j\mid k}$ the admissible state–input set. The control horizon and terminal constraints depend on the specific design. This notation represents the role of updated model parameters without requiring every controller to update its constraints from the same estimate. \cite{stano2023,berntorp2020,wang2022} (Stano et al., p. 199, §2.1. Berntorp et al., pp. 711–713, Eq. 13. Wang et al., p. 150, Eqs. 12–14.)

Vaskov et al. propagate a mean and covariance for the predicted state and enforce individual chance constraints of the form $\Pr[g_j(x_{j\mid k},u_{j\mid k})\le0]\ge1-\varepsilon_j$ for allowable violation probability $\varepsilon_j$. They approximate these constraints with covariance-dependent tightening margins. The paper's tyre-friction function $\mu(\alpha)$ is slip-dependent and represents force-curve uncertainty. \cite{vaskov2024} (pp. 357–361, Eqs. 19–30.)

## Assumptions

- The prediction model must represent the dominant vehicle dynamics over the intended horizon. Different operating regimes may justify different tyre and load-transfer models. The controller also depends on the tracking reference or progress objective, actuator limits, state feedback and repeated completion of the optimisation within the sample period. \cite{stano2023,berntorp2020,bongard2026} (Stano et al., pp. 195–199 and 221–223. Berntorp et al., pp. 711–713 and 722. Bongard et al., pp. 3231–3236.)
- Closed-loop guarantees require explicit estimator and regulator hypotheses. Rawlings et al. write the controlled dynamics as $x^+=f(x,\kappa_H(x-e),w)$ with estimation error $e=x-\widehat x$ and disturbance $w$. They establish robust asymptotic stability on a specified region under bounded estimation error, sufficiently small effective perturbations and their terminal and regulator assumptions. \cite{rawlings2017} (pp. 318–322, Eq. 4.57, Assumption 4.43 and Theorem 4.48.)

## Advantages

The same optimisation can account for steering and braking actions, track limits and force saturation when these enter the prediction and constraint models. Berntorp et al. report more than a 50% reduction in peak lateral tracking error relative to a fixed asphalt model in a preliminary snow test, where the snow model was already in use before the manoeuvre. Vaskov et al. report zero lateral violation score for their full-curve stochastic controller in the 22 m/s Monte Carlo scenario, compared with nonzero violations for the corresponding nominal adaptive controller. \cite{berntorp2020,vaskov2024} (Berntorp et al., pp. 722–724, §6.5 and Fig. 8. Vaskov et al., pp. 364–365, §6.2 and Table 2.)

## Limitations

Vehicle-model mismatch, sensor and actuator latency, and uncertainty during grip transitions can compromise predictions. More complex tyre and track models affect the optimisation burden. The reported execution times and controller comparisons depend on the solver, hardware, sampling period and manoeuvre. Bongard et al. evaluate the 3D controller in simulation and derive tightening using a 2D reference uncertainty model. \cite{stano2023,betz2023,bongard2026,vaskov2024} (Stano et al., pp. 221–223. Betz et al., pp. 797 and 804–805. Bongard et al., pp. 3234–3236. Vaskov et al., pp. 367–369, Tables 3–4.)

## Applications

- **Online force-model updates.** Berntorp et al. select a tyre model using particle-filter stiffness estimates. Vaskov et al. propagate uncertainty from a learned nonlinear friction curve. Zanon et al. supply an MHE estimate of a shared $\mu$ in simulated obstacle avoidance. Wang et al. illustrate a related friction-adaptive MPC interface using separately compensated prediction friction and MHE-dependent stability bounds. \cite{berntorp2020,vaskov2024,zanon2013,wang2022} (Berntorp et al., pp. 711–713 and 716–718. Vaskov et al., pp. 352–361. Zanon et al., pp. 4133–4135. Wang et al., pp. 150–151.)
- **Racing objectives and constraints.** Nguyen et al.'s contouring controller rewards progress and penalises contouring and lag error while updating tyre parameters and cost weights. Kebbati et al. combine state MHE with learning-based racing MPC. Bongard et al. use 3D track geometry and robust constraint tightening. Raji et al. change the objective with driving context and impose friction-ellipse constraints. \cite{nguyen2026,kebbati2025,bongard2026,raji2026} (Nguyen et al., PDF pp. 3–4 and 6–8. Kebbati et al., manuscript pp. 4–8. Bongard et al., pp. 3232–3236. Raji et al., PDF pp. 3–5.)
- **Related racing architectures.** Betz et al.'s point-mass tube MPC and Hoffmann et al.'s spatial grip map show how acceleration envelopes can be used in a layered racing stack. Their envelope parameters carry information about vehicle-level acceleration feasibility. \cite{betz2022,betz2023,hoffmann2026} (Betz et al. 2022, pp. 467–469. Betz et al. 2023, pp. 796–797 and 804–805. Hoffmann et al., PDF pp. 10–13 and 18–19.)

## Supporting Literature

- [[Books/rawlings2017/04-6-combining-mhe-and-mpc|Rawlings et al., on combining MHE and MPC]] and [[Books/pacejka2012/01-planar-vehicle-dynamics|Pacejka, planar vehicle dynamics]].
- [[Papers/stano2023]], [[Papers/kebbati2023]], [[Papers/berntorp2020]], [[Papers/vaskov2024]], [[Papers/zanon2013]], [[Papers/wang2022]], [[Papers/kebbati2025]], [[Papers/nguyen2026]], [[Papers/bongard2026]], [[Papers/raji2026]], [[Papers/betz2022]], [[Papers/betz2023]] and [[Papers/hoffmann2026]].
- **Agreement and scope.** Berntorp et al. and Vaskov et al. report benefits from updating the force model in their respective tests. Vaskov et al.'s comparison of nominal and stochastic variants also shows that benefits can depend on how estimated uncertainty enters the optimisation. The snow test and Monte Carlo transition study concern different manoeuvres and evaluation criteria. \cite{berntorp2020,vaskov2024} (Berntorp et al., pp. 719–724. Vaskov et al., pp. 363–367.)

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]] supplies the current state and, when observable, vehicle-model parameters.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] defines the force or uncertainty information used in prediction and tightening.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] provides a nonlinear tyre-force law for the prediction model.
- **Pending** Model predictive contouring control addresses progress and path-relative error. Tube and stochastic MPC address uncertainty with bounded sets and probabilistic constraints, respectively.

## Open Questions

- **Project evidence gap.** The sources provide no closed-loop guarantee or comparable end-to-end benchmark for a full-scale racing controller with this project's combination of MHE, tyre model, sensors and computation platform. Independent estimator error, constraint satisfaction during grip changes and timing would be needed for such a comparison. \cite{rawlings2017,zanon2013,nguyen2026,vaskov2024} (Rawlings et al., pp. 318–322. Zanon et al., pp. 4133–4135. Nguyen et al., PDF pp. 6–8. Vaskov et al., pp. 362–369.)
