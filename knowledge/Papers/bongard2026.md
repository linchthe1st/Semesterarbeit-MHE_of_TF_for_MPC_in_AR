---
type: paper
citekey: bongard2026
authors:
  - J. F. Bongard
  - G. Jank
  - S. Sagmeister
  - B. Lohmann
year: 2026
doi:
status: unreviewed
methods:
  - Nonlinear model predictive control
  - Dynamic constraint tightening
  - Three-dimensional single-track modelling
  - Double-track vehicle simulation
topics:
  - Autonomous racing
  - Track banking
  - Vertical tyre loads
  - Combined slip
  - Robust trajectory tracking
---

# Robust Nonlinear Trajectory Tracking Control for Autonomous Racing on Three-Dimensional Tracks

*2026 European Control Conference (ECC)*, 3230–3237. \cite{bongard2026} · [Original PDF](../../literature/bongard2026.pdf#page=1)

AI-generated, unreviewed. Proceedings p. 3230 corresponds to PDF page 1. The repository bibliography supplies no DOI and none is printed on the opening page.

## Research Objective

Bongard et al. investigate how a nonlinear model predictive controller (NMPC) can exploit changes in vertical tyre load on a non-planar race track while maintaining a margin for uncertain tyre forces. They compare three levels of geometric detail in the prediction model and evaluate path deviation, stability and computation time in simulation (pp. 3230–3231, 3235–3236).

## Methodology

1. **Represent the road as a rotating frame.** The planner supplies the reference orientation and its spatial rates. Angular and linear momentum balances yield a three-dimensional dynamic single-track model. The authors use an order-of-magnitude analysis to discard selected small terms (pp. 3231–3232, Fig. 2 and Table I).
2. **Predict tyre forces.** A load-dependent Magic Formula combines axle slip angle, vertical force and longitudinal force. The model includes longitudinal load transfer and a heuristic to avoid overestimating rear grip at large sideslip (p. 3233).
3. **Account for uncertainty.** The controller propagates a scalar tube size and tightens selected constraints along the prediction horizon. The underlying contraction analysis uses a planar model with bounded uncertainty (pp. 3234–3235, Eqs. 24–25 and Fig. 3).
4. **Compare model variants.** A high-fidelity dynamic double-track simulation supplies the vehicle response. Plane 2D omits terrain effects, Static 3D retains banking and slope, and Dynamic 3D includes the additional accelerations from the rotating frame. Cost and slack weights are identical across variants (pp. 3235–3236).

## Mathematical Formulation

### State, inputs and path kinematics

The lateral offset $d$ is positive to the left of the reference. The heading error is $\Delta\psi$, body velocities are $v_x,v_y$, yaw rate is $\dot\psi$, steering angle is $\delta$, and $T,B\in[0,1]$ denote normalised throttle and brake. Inputs are their respective actuator rates (pp. 3231–3232, Eqs. 9–10).

$$
\begin{aligned}
\mathbf x&=[d,\Delta\psi,v_x,v_y,\dot\psi,\delta,T,B]^\top,\\
\mathbf u&=[u_{d\delta},u_{dT},u_{dB}]^\top
=[\dot\delta,\dot T,\dot B]^\top,\\
\dot d&=v_x\sin\Delta\psi+v_y\cos\Delta\psi,\\
\dot s&\approx\frac{v_x\cos\Delta\psi-v_y\sin\Delta\psi}{1-d\widehat\chi'},\qquad
\Delta\dot\psi=\dot\psi-\widehat\chi'\dot s .
\end{aligned}
$$

Here $s$ is progress along the reference. The components $(\widehat\phi',\widehat\theta',\widehat\chi')$ describe rotation of the trajectory frame per unit progress. They combine the spatial derivatives of banking $\phi$, slope $\theta$ and heading $\chi$ through successive rotations (pp. 3231–3232, Eqs. 1–4).

### From track geometry to axle loads

Write $l_F,l_R$ for the distances from the centre of gravity to the axles, $l_{\mathrm{wb}}=l_F+l_R$, $m$ for mass, $I_z$ for yaw inertia and $g$ for gravitational acceleration. $F_d,F_l$ are aerodynamic drag and lift. The height $h$ and offset $\Delta h$ locate the centre of gravity and aerodynamic force application point as in Fig. 2. The vehicle has rear-wheel drive and brakes on both axles (pp. 3231–3233, Eqs. 12–16).

$$
\begin{aligned}
F_{xF}&=-C_{BF}B-mg C_{rr}l_R/l_{\mathrm{wb}},\\
F_{xR}&=C_TT-C_{BR}B-mg C_{rr}l_F/l_{\mathrm{wb}},\\
F_{z,\mathrm{tot}}&=m\left(\dot v_z+\widehat\phi'\dot s\,v_y
-\widehat\theta'\dot s\,v_x+g\cos\theta\cos\phi\right)-F_l,\\
\Delta F_z&=\frac{I_z\dot\psi\,\widehat\phi'\dot s-\Delta h F_d-h(F_{xF}+F_{xR})}{l_{\mathrm{wb}}},\\
F_{zF}&=F_{z,\mathrm{tot}}l_R/l_{\mathrm{wb}}+\Delta F_z,\qquad
F_{zR}=F_{z,\mathrm{tot}}l_F/l_{\mathrm{wb}}-\Delta F_z .
\end{aligned}
$$

$C_T,C_{BF},C_{BR},C_{rr}$ are the drive, front and rear braking, and rolling resistance constants. The model approximates vertical velocity by $v_z\approx d\widehat\phi'\dot s$. Differentiation introduces path acceleration $\ddot s$ into the load calculation. With $\beta=\arctan(v_y/v_x)$ the body sideslip, the approximation is (pp. 3232–3233, Eq. 17 and following discussion)

$$
\begin{aligned}
\ddot s&\approx\frac{T_{\mathrm{eff}}C_T-B(C_{BF}+C_{BR})-mgC_{rr}-F_d}{m},\\
T_{\mathrm{eff}}&=
\begin{cases}
T,&|\beta|\le0.06\,\mathrm{rad},\\
0,&|\beta|>0.06\,\mathrm{rad}.
\end{cases}
\end{aligned}
$$

The substitution applies to Eq. 17. The rear longitudinal force in Eq. 13 still uses $T$. The authors introduce this heuristic because the rigid model can anticipate a rear load increase faster than the suspension permits (p. 3233).

### Load-dependent combined-slip forces

For axle $i\in\{F,R\}$, $F_{z0,i}$ is the nominal normal force and $\lambda_{\mu,i}$ scales the peak factor. The empirical coefficients $p_{Dy1,i},p_{Dy2,i}$ give its affine dependence on relative load. $B_i,C_i,E_i$ shape the slip curve and $C_{Gy,i}$ sets the influence of longitudinal force (p. 3233, Eqs. 18–21).

$$
\begin{aligned}
\alpha_F&=\delta-\arctan\frac{v_y+l_F\dot\psi}{v_x},\qquad
\alpha_R=-\arctan\frac{v_y-l_R\dot\psi}{v_x},\\
dF_{zi}&=\frac{F_{zi}-F_{z0,i}}{F_{z0,i}},\qquad
D_i=(p_{Dy1,i}+p_{Dy2,i}dF_{zi})\lambda_{\mu,i},\\
G_{y\kappa,i}&=\cos\!\left(\arctan(C_{Gy,i}F_{xi})\right),\\
F_{yi}&=F_{zi}D_iG_{y\kappa,i}\sin\!\left(
C_i\arctan\!\left[B_i\alpha_i-E_i\big(B_i\alpha_i-\arctan(B_i\alpha_i)\big)\right]\right).
\end{aligned}
$$

**Interpretation for MHE.** At fixed slip angle and longitudinal force, both $F_{zi}$ and $\lambda_{\mu,i}$ affect the amplitude of $F_{yi}$. A friction estimator using a planar load model could attribute a change in vertical load to a change in grip. A useful test would hold true friction fixed and compare inferred $\lambda_{\mu,i}$ through Lesmo I using the three load models. This is a proposed estimation experiment based on Eqs. 15 and 20–21 and Fig. 6 (pp. 3233, 3235–3236).

### NMPC and constraint tightening

For prediction index $k$, $\mathbf p_k$ is the planner information and $\mathbf f_d$ the discrete dynamics. Write $\mathbf s_k$ for the paper's nonnegative slack vector, distinct from scalar track progress $s$. With output, input and terminal weights $Q,R,Q_N$, the objective and selected constraints are (pp. 3233–3234, Eqs. 22–23, grouped for clarity)

$$
\begin{aligned}
\min_{\mathbf x,\mathbf u,\mathbf s}\quad&
\sum_{k=0}^{N-1}\left(\mathbf y_k^\top Q\mathbf y_k+
\mathbf u_k^\top R\mathbf u_k+\rho(\mathbf s_k)\right)+\mathbf y_N^\top Q_N\mathbf y_N,\\
\mathbf y_k&=[d_k,\dot d_k,v_k-v_{\mathrm{ref},k},T_kB_k,\dot a_{y,\mathrm{kin},k},v_k/\dot s_k]^\top,\qquad
\mathbf y_N=[\dot d_N],\\
\rho(\mathbf s_k)&=\sum_i\left(q_1^i s_k^i+q_2^i(s_k^i)^2\right),\\
\mathbf x_{k+1}&=\mathbf f_d(\mathbf x_k,\mathbf u_k,\mathbf p_k),\\
\widetilde a_{x,k}+m_{r,k}\widetilde a_{y,k}&\le C_{r,k}+s_k^{9,r},\quad r=1,\ldots,8,\qquad
v_N\le v_{\mathrm{ref},N}.
\end{aligned}
$$

Here $v$ and $v_{\mathrm{ref}}$ are vehicle and reference speeds. The kinematic jerk term approximates $\mathrm d(\delta v_x^2)/\mathrm dt$. The weights $q_1^i,q_2^i$ penalise slack use. The planner supplies the coefficients $m_{r,k},C_{r,k}$ for the octagonal envelope of apparent longitudinal and lateral accelerations $\widetilde a_x,\widetilde a_y$. The problem also bounds path deviation, steering, throttle, braking, actuator rates and axle slip angles (pp. 3232–3234, Eqs. 11, 22–23).

For a one-sided constraint $h_j\le0$, the authors use a tightening coefficient $c_j$ and tube size $\sigma$. With slacks omitted, Eqs. 24–25 give (p. 3234)

$$
h_j(\mathbf x,\mathbf u)+c_j\sigma\le0,\qquad
\dot\sigma=-(\beta_{\mathrm{ct}}-L_E-C_\sigma)\sigma+f_\sigma(\mathbf x,\mathbf u).
$$

$\beta_{\mathrm{ct}}$ denotes the contraction constant printed as $\beta$ in Eq. 25. $L_E$ also relates to contraction under disturbances, $C_\sigma$ accounts for bounded parameter error, and $f_\sigma$ bounds state- and input-dependent uncertainty. The tightening applies to Eqs. 22c–g and 22j. The authors impose axle slip limits separately in Eq. 22h (pp. 3233–3235).

## Assumptions

- **Rigid vehicle.** Each axle is represented by one wheel. The prediction model omits suspension roll dynamics and uses small heading error in the angular-rate approximation. Small steering angles simplify load transfer to avoid an algebraic loop. Steering dependence remains in the main dynamics and tyre forces (pp. 3231–3233).
- **Progress and reference.** Equation 17 assumes small $\Delta\psi$, $d\widehat\chi'$ and $\delta$. The prediction treats the reference data as time-varying inputs under sufficiently close tracking (pp. 3233–3234).
- **Uncertainty.** The tube calculation assumes bounded disturbances and parameter errors. The tightening margin itself does not vary with vertical load. Track geometry affects the acceleration limits to which the margin is applied (pp. 3234–3236).

## Key Findings

| Evaluation | Conditions and results | Original evidence |
| --- | --- | --- |
| Implementation | The authors use acados, fourth-order Runge–Kutta integration, 36 intervals of 60 ms and a 2.16 s horizon. At 100 Hz each update uses one warm-started linearisation and one HPIPM quadratic programme solve. | pp. 3235–3236, §III |
| Simulated track | The Monza model has 13 m elevation change and 2.6% maximum slope. Speeds reached 255 km/h. Each scenario comprised an out-lap and a race lap, with scaled planner and controller acceleration limits. | pp. 3235–3236, Figs. 4–5 |
| Tracking and stability | The authors report lower maximum absolute deviation and stable operation at higher limits with Dynamic 3D. At scale 0.96, the plotted maxima are approximately 1.35 m for Dynamic 3D, 1.45 m for Static 3D and 2.1 m for Plane 2D. These are visual estimates from Fig. 5. | pp. 3235–3236, Fig. 5 and §III |
| Axle loads | At scale 0.98 through Lesmo I, the road levels after a descent. Both simpler models underestimate the increased vertical forces. Dynamic 3D follows the simulated axle loads more closely. The difference is smaller at Lesmo II. | pp. 3235–3236, Fig. 6 |
| Solver time | Over 60 s on an AMD Ryzen 7 PRO 7840U rated at 2.7 GHz, all variants averaged about 3.4 ms. Median times were 3.3 ms for Dynamic 3D, 3.4 ms for Static 3D and 3.3 ms for Plane 2D. | p. 3236, Fig. 7 and §III |

## Limitations

- **Model mismatch.** The nominal model includes three-dimensional load changes while the tightening analysis remains planar. Pitch dynamics and a more detailed coupled tyre model could address adverse throttle incentives at additional computational cost (pp. 3236–3237).
- **Validation scope.** The reported comparison uses a simulated circuit and vehicle. The solver timing excludes any proposed online friction estimator. The paper does not establish a hardware-tested racing benefit for joint estimation and control (pp. 3235–3237).
- **Manual verification.** The text reports 20 scenarios. Figure 5 appears to contain 21 groups from 0.80 through 1.00 inclusive. The authors provide no table of the underlying errors. The text gives peak solve times of 5.3 ms for Static 3D and 5.6 ms for Plane 2D but describes the Dynamic 3D peak only as slightly higher (pp. 3235–3236).

## Evidence and Page References

The following passages are from \cite{bongard2026}.

| Evidence | Printed page and location | Supporting passage |
| --- | --- | --- |
| Tyre model | [p. 3231](../../literature/bongard2026.pdf#page=2), §II-A | “a simplified load-dependent combined-slip Pacejka Magic Formula” |
| Load-transfer approximation | [p. 3233](../../literature/bongard2026.pdf#page=4), §II-A.2 | “the system reacts more slowly than the prediction model anticipates” |
| Tube dynamics | [p. 3234](../../literature/bongard2026.pdf#page=5), §II-B.2 | “a two-dimensional single-track model under bounded uncertainty” |
| Comparison | [p. 3235](../../literature/bongard2026.pdf#page=6), Fig. 5 | “Maximum absolute path deviation across two laps” |
| Validation scope | [p. 3236](../../literature/bongard2026.pdf#page=7), §III | “a set of 20 scenarios in a high-fidelity dynamic double-track vehicle simulation” |
| Computation | [p. 3236](../../literature/bongard2026.pdf#page=7), §III | “a similar average solve time of approximately 3.4 ms” |
| Robustness limitation | [p. 3236](../../literature/bongard2026.pdf#page=7), §IV | “the design is inherently 2D” |

## Related Concepts

- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Tube model predictive control|Tube model predictive control]] (pending)
- [[Concepts/Track banking|Track banking]] (pending)
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]

## Related Papers

- [[Papers/betz2023|Betz et al. (2023) — TUM Autonomous Motorsport at the Indy Autonomous Challenge]]
- [[Papers/berntorp2020|Berntorp et al. (2020) — Friction-adaptive nonlinear MPC]]
- [[Papers/hoffmann2026|Hoffmann et al. (2026) — Head-to-head autonomous racing in the A2RL Challenge]]
