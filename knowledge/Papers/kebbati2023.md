---
type: paper
citekey: kebbati2023
authors:
  - Y. Kebbati
  - N. Ait-Oufroukh
  - D. Ichalal
  - V. Vigneron
year: 2023
doi: "10.1002/asjc.2980"
status: unreviewed
methods:
  - Technical literature review
  - Vehicle dynamics modelling
  - Constrained model predictive control
  - Comparison of lateral controllers
topics:
  - Path tracking
  - Tyre cornering stiffness
  - Adaptive control
  - Autonomous racing
---

# Lateral control for autonomous wheeled vehicles: a technical review

*Asian Journal of Control*, 25(4), 2539–2563. \cite{kebbati2023} · [Original PDF](../../literature/kebbati2023.pdf#page=1)

AI-generated, unreviewed. The repository holds HAL manuscript hal-04371558v1. The cover occupies PDF page 1. All page references below use the manuscript numbering, with p. 1 on PDF page 2. Journal pagination is bibliographic only.

## Research Objective

Kebbati et al. review how vehicle modelling and controller design affect path tracking in autonomous wheeled vehicles. They focus on steering to reduce lateral position and heading errors, and consider the interaction with longitudinal control, actuator limits, disturbances and computational cost (pp. 1–2, 5–6, 18–19).

## Methodology

1. **Compare vehicle models.** The review develops the progression from a kinematic bicycle model to a dynamic single-track model and a four-wheel model. It relates the additional dynamics to tyre forces, slip, load transfer and the distinction between control design and validation (pp. 2–5, Figs. 1–3).
2. **Compare control formulations.** The model-based section examines MPC, sliding mode control (SMC), $H_\infty$ control, linear quadratic regulation (LQR) and other feedback and geometric methods. The authors also describe supervised learning, reinforcement learning and fuzzy logic, including their use alongside model-based controllers (pp. 5–18, §§3.1–3.2).
3. **Compare reported applications.** The review relates model choice to simulation, on-vehicle demonstrations and racing examples. Table 1 groups controllers by model type, strengths and weaknesses. It provides a qualitative comparison across studies with different test conditions (pp. 6–9, 18–19).

## Mathematical Formulation

### Kinematic and dynamic bicycle models

For front steering angle $\delta_f$, speed $v$, heading $\psi$ and centre-of-gravity distances $l_f,l_r$ to the front and rear axles, respectively, the kinematic equations are (p. 3, Eqs. 1–5, with inertial coordinates denoted by $X,Y$)

$$
\begin{aligned}
\beta&=\arctan\!\left(\frac{l_r}{l_f+l_r}\tan\delta_f\right),\\
\dot X&=v\cos(\psi+\beta),\qquad \dot Y=v\sin(\psi+\beta),\\
\dot\psi&=\frac{v}{l_r}\sin\beta,\qquad \dot v=a.
\end{aligned}
$$

Here $\beta$ is the angle between the centre-of-gravity velocity and the vehicle longitudinal axis, and $a$ denotes longitudinal acceleration. The geometric angle $\beta$ can be non-zero even when the wheel velocities align with their wheel directions (pp. 2–3, Fig. 1 and Eq. 5).

In the dynamic model let $v_x,v_y$ denote the longitudinal and lateral body velocities, $r=\dot\psi$ yaw rate, $m$ vehicle mass, $I_z$ yaw inertia, $F_x,F_y$ body-axis force components and $M_z$ yaw moment. The planar balances are (p. 3, Eqs. 6–10)

$$
\sum F_x=m(\dot v_x-rv_y),\qquad
\sum F_y=m(\dot v_y+rv_x),\qquad
\sum M_z=I_z\dot r .
$$

### Linearised and nonlinear tyre forces

For front-only steering and small angles the review writes front and rear cornering forces $F_{cf},F_{cr}$ as products of cornering stiffnesses $C_f,C_r$ and tyre slip angles $\alpha_f,\alpha_r$ (p. 4, Eqs. 20–21 and 24–27)

$$
\begin{aligned}
F_{cf}&=C_f\alpha_f\approx C_f\!\left(\delta_f-\frac{v_y+l_f r}{v_x}\right),\\
F_{cr}&=C_r\alpha_r\approx-C_r\frac{v_y-l_r r}{v_x}.
\end{aligned}
$$

For a nonlinear characteristic the review gives the Magic Formula (p. 4, Eqs. 22–23)

$$
\begin{aligned}
\Theta(k)&=(1-e)(k+S_h)+\frac{e}{b}\arctan\!\bigl(b(k+S_h)\bigr),\\
F(k)&=d\sin\!\bigl(c\arctan(b\Theta(k))\bigr)+S_v .
\end{aligned}
$$

The argument $k$ denotes slip ratio for longitudinal force or slip angle for lateral force. The fitted coefficients $b,c,d,e$ govern stiffness, shape, peak scale and curvature, while $S_h,S_v$ shift the argument and force. Section 2.3 separately discusses the coupling of longitudinal and lateral slip in the four-wheel model (pp. 4–5).

**Derivation for this note.** With $S_h=S_v=0$, the slope at zero is $F'(0)=bcd$ by differentiation of Eqs. 22–23 (p. 4). If only this slope is observed, multiple triples $(b,c,d)$ give the same local behaviour. A measured change in cornering stiffness therefore needs additional information before it can be attributed to a change in peak force.

### Constrained predictive steering

The lateral model uses state $X=[y,v_y,\psi,r]^\top$ and steering input $U=\delta_f$. Here $y$ denotes lateral position. With sample index $k$, discrete state, input and output matrices $A_k,B_k,C_k$, and output $Y_k$, the review gives (pp. 4, 6, Eqs. 28–29 and 38–39)

$$
X_{k+1}=A_kX_k+B_kU_k,\qquad Y_k=C_kX_k .
$$

Let $Y_p,Y_{\rm ref}$ stack predictions and references over the prediction horizon $N_p$. Let $\Delta U$ stack input increments over the control horizon $N_c$. The quadratic objective uses diagonal tracking and move weights $Q_y,R_u$ (p. 6, Eqs. 40–47, column-vector notation)

$$
\begin{aligned}
\min_U\ J_k &=(Y_p-Y_{\rm ref})^\top Q_y(Y_p-Y_{\rm ref})
              +\Delta U^\top R_u\Delta U,\\
U_{\min}&\le U_{k+j\mid k}\le U_{\max},\\
\Delta U_{\min}&\le\Delta U_{k+j\mid k}\le\Delta U_{\max},\\
X_{\min}&\le X_{k+j\mid k}\le X_{\max}.
\end{aligned}
$$

The model propagates the predictions from $X_{k\mid k}=X_k$. The bounds apply componentwise at the relevant prediction steps $j$. Only the first input is implemented before solving again with new measurements (pp. 5–6).

## Assumptions

- The kinematic model neglects wheel slip and forces. The review associates this approximation with speeds typically below $5\,\mathrm{m\,s^{-1}}$. This is an indicative regime from the cited literature (p. 2, §2.1).
- The planar dynamic bicycle model retains longitudinal, lateral and yaw dynamics. Omitting longitudinal dynamics gives a two-degree-of-freedom tracking model. The review associates the lateral force linearisation with slip angles below about $5^\circ$ (pp. 3–4, §2.2).
- The illustrated four-wheel chassis model includes suspension and load transfer but assumes a flat road, omitting slope and banking. Additional powertrain and brake dynamics would require further modelling (pp. 4–5, §2.3).

## Key Findings

The numbered studies below are local reference numbers in \cite{kebbati2023}. Quantitative comparisons are secondary reports from the review. The underlying experiments have not been independently verified here.

| Comparison | Reported conditions and result | Manuscript evidence |
| --- | --- | --- |
| Longitudinal speed compensation | In MATLAB/CarSim simulations, changing predicted speed under constant acceleration gave similar performance to fixed-speed MPC on gently varying curves and reduced deviations during abrupt changes in curvature. The controller used a Fiala tyre model. | pp. 6–7, study [27] |
| Linear parameter-varying MPC (LPV-MPC) | On a curved circuit simulated in MATLAB with an electric rear-wheel-drive vehicle, an outer kinematic LPV-MPC and inner dynamic LPV-LQR achieved broadly similar tracking to NMPC, with differences under disturbances. The review reports a factor of 50 in computational speed. | pp. 7–8, study [31] and Fig. 6 |
| Online stiffness updates | Study [32] estimated variable cornering stiffnesses with recursive least squares for lateral LPV-MPC and used an optimised PID controller for speed. The estimated parameters in this description are $C_f,C_r$. | p. 7, §3.1.1 |
| Nonlinear tyre modelling | In CarSim/MATLAB simulations, the nonlinear controller with a Pacejka model gave less oscillation and overshoot than linear time-varying MPC, at greater computational cost. | p. 8, study [35] |
| Learning for racing | The review attributes 10% shorter lap times on the AMZ autonomous car to a contouring controller with online Gaussian-process learning of bicycle-model errors, compared with the controller without learning. | p. 9, study [41] |
| Path coordinates | A 1:43 scale race-car study used partial spatial reformulation and obstacle constraints to maximise path progress. The review describes simulation and experimental validation. | p. 9, study [49] |
| Controller selection | The authors highlight MPC for handling constraints and identify model accuracy and online computation as costs. They associate SMC with robustness and chattering, and learning methods with training or stability challenges. | pp. 18–19, §4 and Table 1 |

## Limitations

**Scope of the evidence.** The authors describe the review as non-exhaustive. They identify steering-system dynamics, sensor faults, measurement limitations and stability analysis as underdeveloped areas. The summary gives neither a common test protocol nor absolute solve times for the factor-of-50 comparison or baseline lap times for the 10% result (pp. 7, 9, 18–19).

**Manual verification before implementation.** On p. 4 the prose gives $Y=[\psi,y]^\top$, whereas the displayed $C$ selects $[y,\psi]^\top$. On p. 6 Eq. 43 uses $X_{k+1\mid k}$ for output step $k+j$. Equation 40 starts the tracking sum at $j=1$, while the vectors following Eq. 47 start at $k$. The output ordering and index convention must be reconciled before assigning weights or coding the prediction matrices (pp. 4, 6).

**Implication for the project.** A racing study could compare MPC with fixed stiffnesses, online stiffness adaptation and MHE of a nonlinear tyre-force limit. Reporting errors separately at small slip and during combined braking and cornering would test whether improvements reflect local slope identification or prediction near saturation. This comparison is proposed here on the basis of the tyre models and adaptive controllers reviewed on pp. 4–5 and 7–9.

## Evidence and Page References

The following passages are from \cite{kebbati2023}.

| Evidence | Manuscript page and location | Supporting passage |
| --- | --- | --- |
| Kinematic assumption | [p. 2](../../literature/kebbati2023.pdf#page=3), §2.1 | “when there are no slip angles” |
| Force linearisation | [p. 4](../../literature/kebbati2023.pdf#page=5), §2.2 | “slip angles and tire forces are proportional” |
| Receding horizon | [p. 6](../../literature/kebbati2023.pdf#page=7), §3.1.1 | “only the first control input is applied” |
| Computational comparison | [p. 7](../../literature/kebbati2023.pdf#page=8), §3.1.1 | “50 times faster than the NMPC” |
| Parameter adaptation | [p. 7](../../literature/kebbati2023.pdf#page=8), §3.1.1 | “adapted online using recursive least squares estimators” |
| Racing comparison | [p. 9](../../literature/kebbati2023.pdf#page=10), §3.1.1 | “10% shorter lap times” |
| Design gap | [p. 18](../../literature/kebbati2023.pdf#page=19), §4 | “faulty sensors and sensing limits” |

## Related Concepts

- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Recursive least squares|Recursive least squares]] (pending)
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Autonomous racing|Autonomous racing]] (pending)
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]

## Related Papers

- [[Papers/choi2013|Choi et al. (2013) — Joint identification of stiffness and friction]]
- [[Papers/berntorp2020|Berntorp et al. (2020) — Friction-adaptive nonlinear model predictive control]]
- [[Papers/stano2023|Stano et al. (2023) — Model predictive path tracking control]]
- [[Papers/kebbati2025|Kebbati et al. (2025) — Learning-based MPC with moving horizon state estimation]]
