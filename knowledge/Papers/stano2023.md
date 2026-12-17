---
type: paper
citekey: stano2023
authors: [P. Stano, U. Montanaro, D. Tavernini, M. Tufo, G. Fiengo, L. Novella, A. Sorniotti]
year: 2023
doi: "10.1016/j.arcontrol.2022.11.001"
status: unreviewed
methods: [Literature review, Linear MPC, Nonlinear MPC]
topics: [Vehicle path tracking, Tyre models, Prediction and control horizons]
---

# Model Predictive Path Tracking Control for Automated Road Vehicles: A Review

\cite{stano2023} · [Original PDF](../../literature/stano2023.pdf). AI-generated, unreviewed. Page references use printed journal pagination. PDF page 1 corresponds to printed p. 194.

## Research Objective

Review model predictive path tracking for automated road vehicles from 2015 to 2021, with emphasis on how controller architecture, prediction fidelity, constraints, tuning and computational implementation affect reported performance (pp. 194, 198–199).

## Methodology

The review covers English-language journal and conference papers on non-articulated automated road vehicles. It classifies path-tracking implementations by MPC type, vehicle and tyre model, actuators, costs, constraints, solver and level of validation. Where a study reports multiple validation methods, its most advanced method determines the classification. The review covers lateral-only control and combined longitudinal–lateral control, and groups test cases by speed and proximity to tyre-force saturation (pp. 198–201, 202–209, 210–218).

## Mathematical Formulation

Reindexing the review's finite-horizon problem to a horizon starting at zero gives (p. 199, Eq. 1)

$$
\min_U\ \tfrac12\|z_{N_p}-z_{{\rm ref},N_p}\|_{P_x}^2
+\tfrac12\sum_{k=0}^{N_p-1}\|z_k-z_{{\rm ref},k}\|_{Q_x}^2
+\tfrac12\sum_{k=0}^{N_c-1}\|u_k\|_R^2.
$$

The initial state is fixed by $x_0=x_{\rm in}$. Predictions satisfy $x_{k+1}=f(x_k,u_k,p_k)$ and $z_k=g(x_k,u_k,p_k)$ with state and input bounds and inequalities $h(x_k,u_k)\le0$. Here $x_k$ and $z_k$ are predicted states and outputs, $z_{{\rm ref},k}$ is the output reference, $u_k$ is the input, $U$ is the sequence of optimised inputs, $p_k$ is a parameter or external disturbance vector, and $\|a\|_W^2=a^\top Wa$. $P_x,Q_x,R$ are positive diagonal weights. For a fixed discretisation interval $T_s$, the prediction and control horizons are $H_p=N_pT_s$ and $H_c=N_cT_s$.

At small slip, the review gives $F_x=C_x\sigma$ and $F_y=C_y\alpha$, where $\sigma$ is longitudinal slip ratio, $\alpha$ is tyre slip angle and $C_x,C_y$ are the respective stiffnesses of the tyre or axle. One cited quasi-linear model uses $C_y=k_\alpha(\alpha,\mu)C_{y,0}$ with $0.15\le k_\alpha\le1$, nominal stiffness $C_{y,0}$ and tyre–road friction coefficient $\mu$. In this formulation $C_y$ is an effective force-to-angle ratio. Alternatives include linearised brush or Fiala models, load-dependent look-up tables and nonlinear tyre models (pp. 204–207, Eqs. 30–32 and §3.5).

## Assumptions

The reference path and, for combined control, the reference speed profile are supplied to the path tracker. Prediction model choices vary with the application. Low-slip linear tyre models are used where force saturation is immaterial. Limit-handling studies may require modelled slip saturation, load transfer or both. The review groups manoeuvres below the limit by whether their speed reaches 60 km/h and treats at- and beyond-limit handling as a separate use case (pp. 195–197, 202–207, 218).

## Key Findings

- MPC appears in approximately 50% of the reviewed path-tracking publications from 2019 to 2021. Among the reviewed MPC studies, three-degree-of-freedom single-track models increased from about 15% in 2018 to 50% in 2021. More than half of implementations were assessed by simulation alone, while 32 controllers were tested on vehicle demonstrators over the period described in §6.1 (pp. 228–229, Fig. 33, and p. 231).
- Typical controller sampling periods were 10–50 ms. Fig. 17 includes 74 implementations reporting sampling time and prediction horizon and 42 reporting the horizon ratio. In an LTV-MPC sensitivity study summarised by the review, a double lane change at 30 m/s and $\mu=0.8$ used $T_s=0.01$–0.05 s, $N_c=1$–9 and $N_p=N_c$–45. Longer predictions reduced oscillations in that study, and tracking performance could deteriorate as model mismatch accumulated at long prediction horizons (pp. 221–223, §5.4.1 and Fig. 17, and p. 231).
- The review reports that the learning MPC in Kabzan et al.'s Formula Student experiment used a 15 m/s speed cap. Peak lateral acceleration increased from 1.3 to 2 $g$ compared with nominal MPC, and lap time improved by almost 10% after five laps relative to the first lap. These figures are secondary reporting within the review (pp. 227–229, §5.4.4 and Figs. 31–32).

## Limitations

The review's comparisons span different platforms, manoeuvres, controller objectives and reporting conventions. Only subsets report sufficient horizon details. The study's selection excludes exclusively longitudinal control, and the reviewed racing experiments give examples rather than a common cross-platform benchmark (pp. 198–199, 218–223, 226–229).

**Project interpretation.** The survey supplies design and reporting categories for a friction-adaptive controller. It supports recording force-model fidelity, horizon lengths, track and stability constraints, and timing under comparable conditions when assessing the effect of estimated friction (pp. 204–207, 210–218, 221–223).

## Evidence and Page References

| Source location | Supporting passage or data |
| --- | --- |
| [p. 199, Eq. 1](../../literature/stano2023.pdf#page=6) | The discrete path-tracking objective includes terminal error, stage output error and control effort, under model and inequality constraints. |
| [pp. 204–207, §3.5](../../literature/stano2023.pdf#page=11) | Small-slip forces use stiffness times slip. Limit handling motivates alternative fits and linearisations. |
| [pp. 221–223, §5.4.1 and Fig. 17](../../literature/stano2023.pdf#page=28) | The horizon analysis includes a 30 m/s double lane change at $\mu=0.8$ and gives the reporting denominators for horizon settings. |
| [pp. 227–229, §5.4.4](../../literature/stano2023.pdf#page=34) | The cited Formula Student experiment used a 15 m/s speed cap and reported about 10% lap-time improvement after five laps. |

## Related Concepts

- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Autonomous racing|Autonomous racing]] (pending)

## Related Papers

- [[Papers/betz2022|Betz et al. (2022), autonomous racing survey]]
- [[Papers/berntorp2020|Berntorp et al. (2020), friction-adaptive nonlinear MPC]]
- [[Papers/bongard2026|Bongard et al. (2026), robust nonlinear trajectory tracking]]
