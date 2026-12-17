---
type: paper
citekey: kebbati2025
authors:
  - Y. Kebbati
  - A. Rauh
  - N. Ait-Oufroukh
  - D. Ichalal
  - V. Vigneron
year: 2025
doi: "10.1080/00207179.2024.2409305"
status: unreviewed
methods:
  - Moving horizon state estimation
  - Nonlinear model predictive control
  - Gaussian process regression
  - Offline racing line optimisation
topics:
  - Autonomous racing
  - Model mismatch
  - State reconstruction
  - Trajectory tracking
---

# Learning-based model predictive control with moving horizon state estimation for autonomous racing

*International Journal of Control*, 98(7), 1542–1552 (2025). \cite{kebbati2025} · [Original PDF](../../literature/kebbati2025.pdf#page=1)

AI-generated, unreviewed. The repository PDF is HAL draft hal-04745064v1, submitted on 20 October 2024. The year and journal details above follow the matching DOI in the bibliography. References below use the manuscript numbers, with p. 1 on PDF page 2 after the HAL cover.

## Research Objective

Kebbati et al. investigate whether an autonomous race car can track an offline racing line with a computationally inexpensive online model. Moving horizon estimation (MHE) reconstructs the vehicle state from noisy observations. Gaussian process (GP) regression corrects the prediction errors of the nonlinear model predictive controller (NMPC). The evaluation compares standard and learning-enhanced MPC (L-MPC) in simulation (pp. 1–3, 5–9, Fig. 3).

## Methodology

1. **Simulate the vehicle.** A six-state dynamic bicycle model represents a 1:10 scale electric race car. It includes nonlinear lateral tyre forces and rear-wheel traction. Table 1 specifies $m=1.98\,\mathrm{kg}$, yaw inertia $I_z=0.1217\,\mathrm{kg\,m^2}$ and front and rear axle distances $l_f=l_r=0.125\,\mathrm m$ from the centre of gravity (pp. 2–4, Eqs. 1–2).
2. **Plan offline.** The planner uses the dynamic model and a polynomial centreline parameterised by arc length. It trades tracking error against progress over a long horizon while respecting track limits (pp. 4–5, Eqs. 5–8).
3. **Estimate and control online.** Both the MHE and the nominal tracking controller use the reduced four-state model. The MHE fits a recent history of state measurements and measured inputs. The NMPC receives the estimates and applies the first optimised control action (pp. 3–6, Eqs. 3–4 and 9, Figs. 2–3).
4. **Learn model corrections.** Previous laps driven by standard NMPC supply data for four scalar GP regressors. The authors add the estimated mismatch to the MPC prediction. Figure 3 routes the correction to the controller, while §3.3 specifies the reduced dynamics for MHE (pp. 5–6, Eqs. 9–13).
5. **Compare performance.** The authors run two consecutive laps on each of an L-shaped circuit and an oval. They use MATLAB, CasADi and IPOPT for the three optimisation problems and scikit-learn for GP regression (pp. 6–10, Figs. 4–19).

## Mathematical Formulation

### Simulated vehicle and tyre forces

The dynamic state is $\breve x=[X,Y,\psi,v_x,v_y,\omega]^\top$ with global position $(X,Y)$, yaw $\psi$, body velocities $v_x,v_y$ and yaw rate $\omega=\dot\psi$. The controls are $u=[\delta,D]^\top$ with front steer angle $\delta$ and motor duty cycle $D$. Using $j\in\{f,r\}$ for the front and rear axles, the tyre laws are (pp. 2–3, Eqs. 1–2)

$$
\begin{aligned}
\alpha_f&=\delta-\arctan\!\left(\frac{v_y+l_f\omega}{v_x}\right),&
\alpha_r&=\arctan\!\left(\frac{l_r\omega-v_y}{v_x}\right),\\
F_{y,j}&=D_j\sin\!\bigl(C_j\arctan(B_j\alpha_j)\bigr),\\
F_{x,r}&=(C_{m1}-C_{m2}v_x)D-C_{ro}-C_d v_x^2,\\
I_z\dot\omega&=l_f F_{y,f}\cos\delta-l_r F_{y,r}.
\end{aligned}
$$

Here $\alpha_j$ is tyre slip angle, $F_{y,j}$ lateral force and $F_{x,r}$ rear traction after resistive terms. $B_j,C_j,D_j$ parameterise the simplified Pacejka curves. $C_{m1},C_{m2}$ represent the motor, $C_{ro}$ rolling resistance and $C_d$ drag. The indexed $D_j$ and the duty cycle $D$ play different roles (p. 3).

### Reduced prediction and estimation model

The online state is $x=[X,Y,\psi,v]^\top$ with speed $v$. Define $g_1=l_r/(l_r+l_f)$ and $g_2=1/(l_r+l_f)$. With the resistance terms written in the order printed in Eq. 3d, the reduced model reads (pp. 3–4, Eq. 3 and Table 1)

$$
\begin{aligned}
\dot X&=v\cos(\psi+g_1\delta),&
\dot Y&=v\sin(\psi+g_1\delta),\\
\dot\psi&=v\delta g_2,&
\dot v&=(C_{m1}-C_{m2}v)D-C_{r2}v^2-C_{r1}-(v\delta)^2g_1^2g_2 .
\end{aligned}
$$

$C_{r1},C_{r2}$ are the resistance coefficients of the reduced model. The authors use $v_x\approx v$ and $v_y\approx vg_1\delta$. The discrete propagation map $f$ in the following problems derives from this model (pp. 3–5).

### Moving horizon estimation

At sample $k$, the estimator chooses state and input trajectories over $N_e$ intervals. For $\lVert z\rVert_M^2=z^\top Mz$, Eq. 9 gives (p. 5, §3.3)

$$
\begin{aligned}
\min_{x,u}\quad &
\sum_{i=k-N_e}^{k}\lVert\tilde y_i-h(x_i)\rVert_V^2
+\sum_{i=k-N_e}^{k-1}\lVert\tilde u_i-u_i\rVert_W^2,\\
\text{subject to}\quad
&x_{i+1}=f(x_i,u_i+\omega_{u,i}),\\
&y_i=h(x_i)+\omega_{y,i},\qquad u_k\in\mathcal U,\quad x_k\in\mathcal X .
\end{aligned}
$$

$\tilde y_i,\tilde u_i$ are measured outputs and controls, $h$ the sensor map, $y_i$ the modelled observation and $\mathcal U,\mathcal X$ the admissible sets. The output and input measurement errors $\omega_y,\omega_u$ are zero-mean Gaussian with covariances $\sigma_y,\sigma_u$. These noise symbols are distinct from the vehicle yaw rate. The estimator weights are inverse covariances (pp. 5–7, Eqs. 9 and 14, Table 2)

$$
\begin{aligned}
\sigma_y&=\operatorname{diag}(0.05,0.05,0.035,0.1),\qquad V=\sigma_y^{-1},\\
\sigma_u&=\operatorname{diag}(0.2,0.035),\qquad W=\sigma_u^{-1}.
\end{aligned}
$$

**Window interpretation.** With $N_e=6$ and sample time $T_s=33\,\mathrm{ms}$, the printed summation limits give seven output residuals and six input residuals over 198 ms. Equation 9 contains no explicit arrival cost or friction parameter. The displayed bounds use index $k$ and the text leaves the detailed sensor map and treatment of the input noise in the solver unspecified (pp. 5–7).

### Planning and tracking objectives

The planner penalises signed normal distance $e_j$ to the centreline and rewards terminal progress $\nabla_{N_p}$. In the authors' notation $\nabla$ denotes a projection along the path. For tracking, $r_j$ denotes the reference, $\Delta u_j=u_j-u_{j-1}$ the input move, and $P$ the terminal weight. With $x_{\rm end}$ denoting the terminal state, the two costs are (pp. 4–5, Eqs. 4–8, reindexed)

$$
\begin{aligned}
J_{\rm plan}&=\sum_{j=1}^{N_p}q e_j^2-r\nabla_{N_p},\\
J_{\rm track}&=\sum_{j=1}^{N}\left(\lVert r_j-x_j\rVert_Q^2+
\lVert\Delta u_j\rVert_R^2\right)+\lVert x_{\rm end}\rVert_P^2 .
\end{aligned}
$$

The planner uses $N_p=65$, distance weight $q=0.025$ and progress weight $r=1.25$. The tracker uses $N=16$, $Q=\operatorname{diag}(0.015,0.015,0,0)$ and $R=\operatorname{diag}(0.003,0.0025)$. The position components are bounded by cubic spline approximations to the track boundaries. The controller also constrains states, controls and increments, with $-\pi/6\le\delta\le\pi/6$ and $-1\le D\le1$ (pp. 4–7, Eqs. 4, 8 and 14, Table 2).

### Learned residual

Write $z_{k+1}^{\rm veh}$ for the simulated next state restricted to the four quantities compared with the nominal prediction $F_{\rm mpc}$. The following distinguishes the training target $e_k$ from its GP prediction $\hat e_k$ (pp. 5–6, Eqs. 11–13)

$$
\begin{aligned}
e_k&=z_{k+1}^{\rm veh}-F_{\rm mpc}(x_k,u_k),\\
\hat e_{i,k}&=\mathcal{GP}_i(X_k,Y_k,\psi_k,v_k,\delta_k,D_k),
\qquad i\in\{X,Y,\psi,v\},\\
F_{\rm learned}(x_k,u_k)&=F_{\rm mpc}(x_k,u_k)+\hat e_k .
\end{aligned}
$$

The authors use radial basis function and constant kernels. Each regressor learns one state discrepancy. The learned quantity is a state prediction correction with no explicit mapping to a tyre-force parameter (pp. 5–6).

## Assumptions

- The simulated car is symmetric and moves in a plane. The reduced model neglects load changes, pitch, roll and tyre–road interactions, and relies on a small-steering-angle approximation (pp. 2–3).
- MHE uses noisy observations of the vehicle and its control inputs. Figures 4–5 show both controls and four state channels. The speed plot is labelled $v_x$ while the reduced state contains $v$ (pp. 3–5, 7).
- The GP data come from previous laps with standard NMPC. The authors split the data into 85% training and 15% test data. They do not specify a split by independent track or friction condition (pp. 5–6).

## Key Findings

| Evaluation | Conditions and results | Original evidence |
| --- | --- | --- |
| State reconstruction | Estimated trajectories follow the simulated ground truth under noisy inputs and outputs. The paper shows time histories without a separate numerical MHE error table. | pp. 6–7, Figs. 4–5 |
| GP training | Training on a lap took about 15–20 s. The authors associate the largest prediction uncertainties with high-speed corners. | pp. 6–7, Fig. 6 |
| First circuit | The authors report tracking RMSE of 0.091 m for L-MPC and 0.121 m for standard MPC in the first comparison. Reported maximum speeds were 2.90 and 2.78 m/s and mean speeds 2.51 and 2.40 m/s, respectively. | pp. 6–8, §4.2 and Figs. 7–10 |
| Oval | Reported whole-track $Y$ RMSE was 0.044 m for L-MPC versus 0.082 m for MPC. The corresponding $X$ values were 0.10 and 0.13 m. | pp. 9–10, Figs. 16–19 |
| Computation | On a Ryzen 7 5800H laptop with 32 GB RAM, the authors report mean times of 9.5 ms for MHE and 20.9 ms for MPC. Figure 15 plots separate timings during lap 1 on track 2. | pp. 6, 8–9, §§4.1–4.2 and Fig. 15 |

## Limitations

**Attribution.** The comparison changes the prediction correction. It supplies no independent measurement of the benefit of adding MHE, no ground-truth friction recovery experiment and no on-car validation. The authors identify experimental testing and obstacle avoidance as future work (pp. 5–10).

**Timing requires verification.** Section 4.1 reports 130 Hz for both algorithms, equivalent to about 7.69 ms per cycle. The later mean solve times sum to 30.4 ms if executed sequentially, against $T_s=33\,\mathrm{ms}$. These calculations use the authors' numbers. The scheduling and measurement conditions needed to reconcile the rates are unspecified. Separate average times cannot establish a worst-case closed-loop deadline (pp. 6–9, Table 2 and Fig. 15).

**Model and implementation checks.** Table 1 labels both 42.53 and 161.59 as $D_f$. Its units for $C_{r1}$ and $C_{r2}$ appear reversed relative to Eq. 3d. The projection in Eq. 5 uses a minimum squared distance where Eqs. 6–8 require a path coordinate. Equation 11 selects the first four vehicle components, whose fourth entry is $v_x$ in §2, while Eq. 12 uses $v$. The numerical terminal weight $P$ is absent from Eq. 14 and Table 2 (pp. 2–7).

**Reporting checks.** The text describes a 95% interval, but the Fig. 6 legend reads $\pm\sigma$. The review of GP performance names a coefficient of determination without giving numerical scores. The first RMSE comparison lacks an explicit aggregation formula. The oval errors above reproduce the prose and should be checked against the data underlying Figs. 18–19 before reuse (pp. 6–10).

**Implication for the project.** The state-only MHE provides a baseline for testing an augmented model with friction-sensitive tyre dynamics. A controlled comparison could hold the GP correction fixed, vary the availability of friction estimation and report friction error, constraint violations and tracking error separately. Improvements in position tracking alone cannot identify which physical mechanism a learned residual captures (pp. 3–7, 9).

## Evidence and Page References

The following passages are from \cite{kebbati2025}.

| Evidence | Manuscript page and location | Supporting passage |
| --- | --- | --- |
| Simulation model | [p. 3](../../literature/kebbati2025.pdf#page=4), §2 | “simulating vehicle behaviour and validating the controller” |
| Estimator model | [p. 5](../../literature/kebbati2025.pdf#page=6), §3.3 | “same system dynamics introduced in (3)” |
| Learning data | [p. 6](../../literature/kebbati2025.pdf#page=7), §3.4 | “previous racing laps performed by the regular NMPC controller” |
| Frequency claim | [p. 6](../../literature/kebbati2025.pdf#page=7), §4.1 | “an average frequency of 130Hz” |
| Tracking | [p. 7](../../literature/kebbati2025.pdf#page=8), §4.2 | “0.091m compared to 0.121m” |
| Mean solver times | [p. 8](../../literature/kebbati2025.pdf#page=9), §4.2 | “9.5ms compared to 20.9ms for MPC” |
| Validation status | [p. 9](../../literature/kebbati2025.pdf#page=10), §5 | “Future works shall address the experimental validation” |

## Related Concepts

- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Autonomous racing|Autonomous racing]] (pending)
- [[Concepts/Gaussian process regression|Gaussian process regression]] (pending)
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]

## Related Papers

- [[Papers/haseltine2005|Haseltine and Rawlings (2005) — Extended Kalman filtering and moving horizon estimation]]
- [[Papers/kebbati2023|Kebbati et al. (2023) — Lateral control for autonomous wheeled vehicles]]
- [[Papers/zanon2013|Zanon et al. (2013) — Combined state and friction coefficient estimation]]
- [[Papers/wang2022|Wang et al. (2022) — MHE-based friction estimation for path tracking]]
