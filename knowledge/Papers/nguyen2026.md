---
type: paper
citekey: nguyen2026
authors: [Nam T. Nguyen, Binh Nguyen, Ahmad Amine, Thanh Vo-Duy, Rahul Mangharam, Truong X. Nghiem]
year: 2026
doi: "10.48550/arXiv.2607.00141"
status: unreviewed
methods: [Moving horizon parameter estimation, Differentiable MPCC, Gradient-boosted trees]
topics: [Friction-adaptive control, Autonomous racing, Pacejka parameter identification]
---

# AD-MPCC: Adaptive Differentiable Model Predictive Contouring Control for Autonomous Racing

\cite{nguyen2026} · [Original PDF](../../literature/nguyen2026.pdf). AI-generated, unreviewed. Page numbers refer to the repository preprint.

## Research Objective

Determine whether adapting both the vehicle prediction model and the contouring controller's objective weights improves lap time and track containment when adhesion varies along a circuit. The experiments compare joint adaptation with model-only adaptation, weight-only adaptation and a fixed controller (pp. 1–2, 6–7).

## Methodology

A moving-window estimator fits parameters from recent state increments and commands. The controller uses these parameters in its prediction model and to compute the features for weight adaptation. Offline, the authors differentiate the controller's relaxed optimality conditions and optimise weights over simulated rollouts. An XGBoost regressor (100 trees, maximum depth 6) approximates that calculation online from five inputs: front and rear modelled lateral friction coefficients, track progress, and longitudinal and lateral velocity. Training used 15,992 samples from single-surface laps with $\mu_{\max}=0.6,0.7,\ldots,1.2$ (pp. 3–6).

## Mathematical Formulation

The lateral tyre law and longitudinal force model are (pp. 2–3, Eqs. 2–5)

$$
\mu_j=D_j\sin(C_j\arctan(B_j\alpha_j)),\quad j\in\{f,r\},\qquad
F_x=C_a F_a-C_{r0}-C_{r2}v_x^2 .
$$

Here $\alpha_j$ is axle slip angle, $B_j,C_j,D_j$ are the stiffness, shape and peak factors, $F_a$ is commanded motor driving force, $C_a$ its gain, and $C_{r0},C_{r2}$ are fixed resistance coefficients. The estimated vector $\eta=(D_r,C_r,B_r,D_f,C_f,B_f,C_a)^\top$ includes the longitudinal gain. At step $k$ the estimator solves (p. 3, Eqs. 6 and 9)

$$
\hat\eta_k=\underset{\eta\in\Gamma}{\arg\min}\;
\sum_{\tau=1}^{T}c^\tau
\|\Delta x_{k-\tau}-g(x_{k-\tau},u_{k-\tau};\eta)\|_2^2
+\frac{\sigma}{2}\|\eta-\eta^{gt}\|_2^2 .
$$

$\Delta x_i=x_{i+1}-x_i$ is the observed increment, $g$ predicts it under command $u_i$, $\Gamma$ is the feasible parameter set, $T$ the number of transitions and $c$ the decay factor. The parameter prior $\eta^{gt}$ comes from the regular track surface, and $\sigma$ sets its weight. The MPCC stage cost is $q_c e_c^2+q_l e_l^2-q_v\vartheta+u^\top R u$, where $e_c,e_l$ are contour and lag errors relative to the centreline, $\vartheta$ is virtual progress rate, $R$ penalises control effort and the three positive $q$ weights are adapted (p. 3, §II.B).

## Assumptions

The estimator has access to consecutive vehicle states and controls, and holds one parameter vector over each fitting window. The model fixes rolling and aerodynamic resistance. The controller receives a known centreline. The implicit differentiation step requires local regularity of the optimality system, and the supervised weight map is trained on simulated data (pp. 2–5). For the uniform and mixed surfaces, respectively, the authors set $(T,c,\sigma)=(10,0.8,1.0)$ and $(5,0.6,0.2)$. The controller samples every 50 ms and predicts 20 steps (p. 6).

## Key Findings

F1TENTH-Gym results on a uniform surface ($\mu_{\max}=1.2$, initial $v_x=10$ m/s, ten laps) are reported in Table I (pp. 6–7).

| Controller | Adaptation | Mean lap (s) | Mean lateral offset (m) | Mean computation (ms) |
| --- | --- | ---: | ---: | ---: |
| MPCC | Fixed | 75.57 | 1.953 | 20.45 |
| A-MPCC | Model | 75.62 | 1.815 | 21.21 |
| Diff-MPCC | Weights | 64.08 | 1.040 | 23.56 |
| AD-MPCC | Model and weights | 64.89 | 0.926 | 24.18 |

On the mixed-surface lap ($\mu_{\max}=0.7$–$1.2$, initial $v_x=12$ m/s), AD-MPCC completed the lap in **74.9 s**, with mean offset **1.069 m** and mean computation **14.91 ms**. All three comparison controllers crossed the collision threshold at the first slippery segment ($\mu_{\max}=0.75$). The authors report a decrease in fitted rear peak factor from nominal 1.55 to approximately 1.45 there (pp. 7–8, Table II and Figs. 7–9).

## Limitations

The results describe simulation and a single mixed-surface lap. The reported computation times are averages on a desktop Intel Core i7-14700KF. The experiment neither measures closed-loop performance on a physical race car nor independently validates the estimated tyre parameters. A change in the fitted $D_r$ and the simulator's prescribed $\mu_{\max}$ are different quantities (pp. 6–8).

**Project interpretation.** The ablations separate the benefit of updating the prediction model from the benefit of updating cost weights. On the uniform surface, model adaptation alone reduced mean offset but gave essentially the baseline lap time. On the mixed surface, the evidence for joint adaptation is completion of the tested lap, rather than a lap-time difference against controllers that crashed (pp. 6–7, Tables I–II).

## Evidence and Page References

| Source location | Supporting passage |
| --- | --- |
| [p. 3, §III.A](../../literature/nguyen2026.pdf#page=3) | “exponentially decaying weights into the MHE objective” |
| [p. 6, Table I](../../literature/nguyen2026.pdf#page=6) | Mean lap time for Diff-MPCC and AD-MPCC is 64.08 and 64.89 s, respectively. |
| [p. 7, §IV.C](../../literature/nguyen2026.pdf#page=7) | “only AD-MPCC successfully completes the lap” |

## Related Concepts

- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Model predictive contouring control|Model predictive contouring control]] (pending)
- [[Concepts/Arrival cost|Arrival cost]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]

## Related Papers

- [[Papers/berntorp2020|Berntorp et al. (2020), friction-adaptive tracking NMPC]]
- [[Papers/kebbati2025|Kebbati et al. (2025), learning-based MPC and MHE for racing]]
- [[Books/pacejka2012/04-magic-formula|Pacejka (2006), Magic Formula model description]]
