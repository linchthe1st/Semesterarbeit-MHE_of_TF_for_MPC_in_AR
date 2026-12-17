---
type: paper
citekey: vaskov2024
authors: [Sean Vaskov, Rien Quirynen, Marcel Menner, Karl Berntorp]
year: 2024
doi: "10.1080/00423114.2023.2219791"
status: unreviewed
methods: [Stochastic nonlinear model predictive control, Marginalised particle filtering, Gaussian process regression]
topics: [Friction-adaptive control, Tyre-model uncertainty, Chance constraints]
---

# Friction-Adaptive Stochastic Nonlinear Model Predictive Control for Autonomous Vehicles

\cite{vaskov2024} · [Original PDF](../../literature/vaskov2024.pdf). AI-generated, unreviewed. Page references use printed journal pagination. Printed p. 347 is PDF page 2 because the PDF includes a publisher cover sheet.

## Research Objective

Track a reference trajectory across changing road surfaces by learning the lateral tyre-force characteristics online and propagating tyre-model uncertainty into controller constraints. The comparison tests whether estimating the full friction curve, estimating only its initial slope, and accounting for estimate covariance improve behaviour during an abrupt surface transition (pp. 347–350, 361–365).

## Methodology

- Both estimation variants use a marginalised particle filter to estimate vehicle lateral velocity and yaw rate. Conditional on each sampled state trajectory, tyre-parameter statistics are updated analytically. The stiffness estimator uses a linear lateral friction model with uncertain slopes. The full-curve estimator approximates a Gaussian process (GP) with a finite expansion of Laplace eigenfunctions and enforces an antisymmetric force–slip relation (pp. 352–356, §§3.1–3.3).
- The SNMPC uses the posterior mean in the vehicle prediction and propagates covariance to tighten chance constraints. The stiffness variant adds acceleration and sideslip bounds based on a peak friction proxy calibrated from stiffness on asphalt and snow. The optimiser uses a real-time iteration with one SQP step per control update, with PRESAS solving the quadratic subproblem (pp. 356–361, §§4–5).
- Validation compares fixed-model, adaptive nominal and adaptive stochastic controllers. An oracle receives the true simulated tyre curve. Tests use MATLAB Monte Carlo simulations, a high-fidelity CarSim model, and execution on a dSPACE MicroAutoBox-II (pp. 361–369).

## Mathematical Formulation

For axle $i\in\{f,r\}$, the lateral force is $F_i^y=F_i^z\mu_i^y(\alpha_i)$, where $F_i^z$ is its normal load, $\alpha_i$ is slip angle and $\mu_i^y$ is the lateral force normalised by normal load. The stiffness estimator uses $\mu_i^y=C_i^y\alpha_i$ with $C_i^y=C_{i,n}^y+\Delta C_i^y$, the sum of nominal and uncertain slope terms. The reduced GP instead uses $\mu^y\approx A\phi(\alpha)$, where $\alpha=(\alpha_f,\alpha_r)^\top$, $\phi$ stacks the basis functions, and $A$ is a matrix of estimated coefficients (pp. 350–353, 355–356, Eqs. 5–8 and 15–18).

For prediction step $k$ at control update $t$, the main covariance recursion and deterministic chance-constraint back-off are (pp. 357, 359–361, Eqs. 21d, 26–27 and 30)

$$
\begin{aligned}
P_{k+1}
&=F_kP_kF_k^\top+G_k\Sigma_t(x_k,u_k)G_k^\top,\\
c_j(x_k,u_k)+
\nu\sqrt{(\partial_{x_k}c_j)\,P_k\,(\partial_{x_k}c_j)^\top}
&\le0,\qquad
\nu=\sqrt{2}\,\operatorname{erf}^{-1}(1-2\epsilon).
\end{aligned}
$$

$x_k,u_k$ are predicted states and controls, $P_k$ is the predicted state covariance, $F_k$ is the state Jacobian of the mean prediction, $G_k$ maps friction uncertainty into the state update, and $\Sigma_t$ is the friction covariance from the current estimator. In the GP case the state Jacobian includes the sensitivity of the basis functions through slip angle, and the second term becomes $g_k\operatorname{cov}(A\phi_k)g_k^\top$, where $g_k$ is the dynamics' sensitivity to tyre friction and $\phi_k=\phi(\alpha(x_k))$. Constraint $j$ has nominal expression $c_j$ and target satisfaction probability $1-\epsilon$ under the normal approximation. The closed-loop cost sums the tracking stage cost. The score integrates positive excursions beyond the lateral-position bounds, so zero score signifies no measured violation of those bounds (p. 362, Eqs. 32–33).

## Assumptions

- The prediction model lumps each axle into one tyre and uses static normal loads with roll and pitch omitted. Wheel encoders, steering angle and IMU measurements supply the estimator inputs. The estimation exercise targets lateral tyre friction, with known Gaussian measurement-noise covariance assumed (pp. 350–354).
- The reference is available in advance, and the chance-constraint approximation uses linearised covariance propagation and approximately normal state trajectories. In the simulations the individual chance constraints target 95% satisfaction. The tracking formulation allows penalised slack for soft inequalities (pp. 356–359, 362).
- MATLAB tests use an SUV model and nine double lane changes with the middle three on snow. Surface changes occur on straights where the friction curve is unobservable. The estimators run at 100 Hz with 100 particles, the GP implementation reports five retained basis functions per direction, and the controller runs at 20 Hz with a 2 s prediction horizon. For each of two reference speeds, 200 runs use uniformly sampled perturbations of the nominal Pacejka parameters within ±10% on asphalt and ±20% on snow (pp. 361–364).

## Key Findings

- In one closed-loop run at 22 m/s, the GP estimator adapted in roughly 1 s after the asphalt-to-snow transition near 13 s. Uncertainty increased before the estimate converged and was larger at poorly excited slip angles. The stiffness estimator underestimated the initial slope when the manoeuvre entered the nonlinear regime (pp. 363–364, Figs. 3–5).
- The MATLAB Monte Carlo study reports the following costs and lateral-bound violation scores (p. 365, Tables 1–2).

| Controller | 19 m/s mean cost | 19 m/s mean score | 22 m/s mean cost | 22 m/s mean score | 22 m/s max score |
| --- | ---: | ---: | ---: | ---: | ---: |
| Friction-SNMPC | 0.938 | 0 | 2.187 | 0 | 0 |
| Friction-NMPC | 0.917 | 0 | 557 | 22 | 2,973 |
| Stiffness-SNMPC | 1.254 | 0.008 | 2.716 | 0.002 | 0.055 |
| Stiffness-NMPC | 1.740 | 0.018 | 2.833 | 0.006 | 0.0677 |
| Snow-NMPC | 3.332 | 0.035 | 4.391 | 0.077 | 0.111 |
| Oracle | 0.710 | 0 | 1.682 | 0 | 0 |

- In the 18 m/s CarSim manoeuvre, the fixed asphalt controller showed substantial tracking deterioration at the snow transition, while Friction-SNMPC showed an adaptation transient and continued tracking. Figure 9 plots a cost of about 0.1 for Friction-SNMPC where the fixed snow controller exceeds 0.6 (pp. 366–367, Figs. 8–9).
- On the 900 MHz dSPACE unit, the full-curve variant's maximum total turnaround was 39.4 ms for a 0.75 s horizon with 200 particles and 43.3 ms for a 1 s horizon with 100 particles. The stiffness variant's maxima were 34.2 and 39.5 ms for the 0.75 s and 1 s configurations with 1,000 and 500 particles, respectively. All four measured maxima were within the 50 ms control period (pp. 361, 367–369, Tables 3–4).

## Limitations

The reported controller comparison covers simulation and embedded timing for a particular lane-change sequence, vehicle and tuning. The full-curve posterior is weakly informed outside the excited slip-angle range. The stiffness-to-peak-friction mapping is calibrated for asphalt and snow. The normal approximation and soft constraints qualify the interpretation of the nominal chance level, and the timing configurations use shorter horizons than the 2 s Monte Carlo benchmark (pp. 352–359, 361–365, 367–369).

**Project interpretation.** The ablation with the same GP estimator shows why transmitting only a mean curve to a controller can be inadequate after a surface change. The study motivates carrying an uncertainty or confidence signal with an MHE estimate if comparable covariance or confidence information can be obtained from the estimator (pp. 363–365).

## Evidence and Page References

| Source location | Supporting passage or data |
| --- | --- |
| [pp. 352–356, §3](../../literature/vaskov2024.pdf#page=7) | The two Bayesian estimators infer either lateral tyre stiffness or a nonlinear force curve and associated covariance. |
| [pp. 359–361, Eqs. 26–30](../../literature/vaskov2024.pdf#page=14) | State covariance determines constraint back-off. The GP covariance propagation includes slip-angle sensitivity of the mean. |
| [pp. 363–365, Figs. 3–5 and Tables 1–2](../../literature/vaskov2024.pdf#page=18) | Adaptation took roughly 1 s in the illustrated run. At 22 m/s, GP-based SNMPC had a maximum lateral violation score of zero versus 2,973 for its nominal counterpart. |
| [pp. 367–369, Tables 3–4](../../literature/vaskov2024.pdf#page=22) | The largest reported turnaround for the full-curve variant was 43.3 ms on the embedded platform. |

## Related Concepts

- [[Concepts/Observability and identifiability|Observability and identifiability]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Model predictive control|Model predictive control]] (pending)

## Related Papers

- [[Papers/berntorp2020|Berntorp et al. (2020), friction-adaptive tracking NMPC]]
- [[Papers/bongard2026|Bongard et al. (2026), uncertainty-aware constraint tightening]]
- [[Papers/nguyen2026|Nguyen et al. (2026), adaptive vehicle-model and weight updates]]
