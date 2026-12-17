---
type: paper
citekey: berntorp2020
authors:
  - K. Berntorp
  - R. Quirynen
  - T. Uno
  - S. Di Cairano
year: 2020
doi: "10.1080/00423114.2019.1697456"
status: unreviewed
methods:
  - Noise-adaptive particle filtering
  - Tyre model selection
  - Nonlinear model predictive control
topics:
  - Tyre-road friction
  - Tyre stiffness estimation
  - Autonomous vehicle trajectory tracking
---

# Trajectory tracking for autonomous vehicles on varying road surfaces by friction-adaptive nonlinear model predictive control

*Vehicle System Dynamics*, 58(5), 705–725. \cite{berntorp2020} · [Original PDF](../../literature/berntorp2020.pdf#page=2)

AI-generated, unreviewed. Page references use the journal pagination. PDF page 2 corresponds to p. 705.

## Research Objective

Berntorp et al. seek to track a reference position, heading and longitudinal speed as road conditions change, using production-type sensors and an automotive processor. Identifying the entire tyre-force curve online would require exciting the nonlinear region while the controller still relies on an uncertain model. The authors instead estimate the initial slope at small slip and use it to select a complete force curve from a calibrated library (pp. 705–707, 710–711).

## Methodology

1. **Measure vehicle motion.** GPS supplies position and heading. Wheel and steering encoders supply individual wheel speeds and the front wheel angle. An inertial measurement unit (IMU) supplies longitudinal and lateral acceleration and yaw rate (p. 710, §2.2).
2. **Estimate state and stiffness.** A noise-adaptive particle filter estimates vehicle velocities, yaw rate and the statistics of stiffness variations. Each sampled state trajectory permits a recursive update of the stiffness statistics. A conditional Kalman filter estimates IMU bias given that trajectory and the stiffness parameters (pp. 715–716, §§4.1–4.2).
3. **Select the tyre model.** The controller compares estimated lateral stiffness with the initial slopes of stored Pacejka models. The authors give three selection rules that differ in how they account for uncertainty and the risk of overestimating grip (pp. 717–718, §5 and Algorithm 1).
4. **Update the controller.** Nonlinear model predictive control (NMPC) uses the state estimate and selected tyre parameters. Direct multiple shooting divides the horizon into $N$ intervals of length $T/N$ with constant inputs on each interval. ACADO generates code for one warm-started sequential quadratic programming iteration per control step, with PRESAS solving the quadratic subproblem. The initial state is predicted forward to compensate for communication and actuation delay (pp. 711–712, 714, 718).

## Mathematical Formulation

### Vehicle and tyre dynamics

The single-track model uses body-frame velocities $v^X,v^Y$, yaw rate $\dot\psi$, front steering angle $\delta_f$ and axle forces $F_i^x,F_i^y$ in the tyre frame, with $i\in\{f,r\}$. The mass is $m$, the yaw inertia is $I_{zz}$ and $l_f,l_r$ are distances from the centre of gravity to the axles (p. 708, Eqs. 1–2).

$$
\begin{aligned}
m(\dot v^X-v^Y\dot\psi)&=F_f^x\cos\delta_f+F_r^x-F_f^y\sin\delta_f,\\
m(\dot v^Y+v^X\dot\psi)&=F_f^y\cos\delta_f+F_r^y+F_f^x\sin\delta_f,\\
I_{zz}\ddot\psi&=l_f F_f^y\cos\delta_f-l_r F_r^y+l_f F_f^x\sin\delta_f,\\
\begin{bmatrix}\dot p^X\\ \dot p^Y\end{bmatrix}
&=\mathcal R(\psi)\begin{bmatrix}v^X\\v^Y\end{bmatrix}.
\end{aligned}
$$

For compactness, let $q_i^x=\lambda_i$ denote longitudinal slip ratio and $q_i^y=\alpha_i$ lateral slip angle. In direction $h\in\{x,y\}$, $\mu_i^h$ is the friction coefficient and $B_i^h,C_i^h,E_i^h$ are the stiffness, shape and curvature factors. Together these parameters form $\boldsymbol\theta=\{\mu_i^h,B_i^h,C_i^h,E_i^h\}_{i=f,r}^{h=x,y}$. The Magic Formula gives the pure-slip forces $F_{0,i}^h$. A friction ellipse couples the forces under combined slip (p. 709, Eqs. 4–5).

$$
\begin{aligned}
F_{0,i}^h &= \mu_i^h F_i^z \sin\!\left(
C_i^h\arctan\!\left[B_i^h(1-E_i^h)q_i^h+
E_i^h\arctan(B_i^h q_i^h)\right]\right),\\
F_i^y &= F_{0,i}^y\sqrt{1-\left(\frac{F_{0,i}^x}{\mu_i^x F_i^z}\right)^2},\\
F_f^z&=\frac{mgl_r}{l_f+l_r},\qquad F_r^z=\frac{mgl_f}{l_f+l_r}.
\end{aligned}
$$

The nonlinear prediction model includes relaxation length $\sigma$, wheel radius $R_w$, wheel inertia $I_w$ and angular speed $\omega_i$. The rotation $\mathcal R(\delta_i)^\top$ expresses wheel velocity in the tyre frame (pp. 709–710, Eqs. 6–9).

$$
\begin{aligned}
\frac{\sigma}{v_i^x}\dot\alpha_i+\alpha_i
&=-\arctan\!\left(\frac{v_i^y}{v_i^x}\right),&
\lambda_i&=\frac{R_w\omega_i-v_i^x}{v_i^x},\\
\begin{bmatrix}v_i^x\\v_i^y\end{bmatrix}
&=\mathcal R(\delta_i)^\top
\begin{bmatrix}v^X\\v^Y+c_i\dot\psi\end{bmatrix},&
c_f&=l_f,\quad c_r=-l_r,\\
I_w\dot\omega_i&=T_i^e-T_i^b-F_i^xR_w.
\end{aligned}
$$

Steering and engine torque follow first-order dynamics. The controller adds an estimated steering offset $\delta_f^{\mathrm{off}}$ to the nominal steering command. Setting the offset to zero recovers Eq. 3 (pp. 709–710, 712, Eqs. 3, 10 and 14).

$$
\dot\delta_f=-\frac{\delta_f-(\delta_f^{\mathrm{cmd}}+\delta_f^{\mathrm{off}})}{\tau_s},
\qquad
\dot T_i^e=-\frac{T_i^e-T_i^{e,\mathrm{cmd}}}{\tau_e}.
$$

### Joint state and stiffness estimation

The estimator linearises the forces at small slip. It decomposes stiffness into a known nominal component and a time-varying deviation (p. 715, Eqs. 19–21).

$$
\begin{aligned}
F^x &\approx C_{s,i}^x\lambda_i, &
F^y &\approx C_{s,i}^y\alpha_i,\\
\alpha_f &\approx \delta_f-\frac{v^Y+l_f\dot\psi}{v^X}, &
\alpha_r &\approx \frac{l_r\dot\psi-v^Y}{v^X},\\
C_s^x &= C_{s,n}^x+\Delta C_s^x, &
C_s^y &= C_{s,n}^y+\Delta C_s^y.
\end{aligned}
$$

Here $\mathbf x=[v^X,v^Y,\dot\psi]^\top$. The input $\mathbf u$ contains wheel speeds $\omega_{i,j}$ and $\delta_f$, and $\mathbf y=[a^X,a^Y,\dot\psi]^\top$. The unknown stiffness components enter through $\mathbf w_k$ in both equations, inducing dependence between process and measurement disturbances (pp. 715–716, Eqs. 22–23).

$$
\begin{aligned}
\mathbf x_{k+1}
&=\mathbf f(\mathbf x_k,\mathbf u_k)+\mathbf g(\mathbf x_k,\mathbf u_k)\mathbf w_k,\\
\mathbf y_k
&=\mathbf h(\mathbf x_k,\mathbf u_k)+\mathbf b_k+
\mathbf d(\mathbf x_k,\mathbf u_k)\mathbf w_k+\mathbf e_k,\\
\mathbf w_k&\sim\mathcal N(\mathbf C_k,\boldsymbol\Sigma_k),\qquad
\mathbf e_k\sim\mathcal N(\mathbf 0,\mathbf R).
\end{aligned}
$$

The authors associate the mean $\mathbf C_k$ with changes in stiffness across surfaces. The covariance $\boldsymbol\Sigma_k$ represents uncertainty from surface variability and unmodelled effects. The IMU bias $\mathbf b_k$ follows a random walk. The filter factorises the posterior given the measurement history $\mathbf y_{0:k}$ (pp. 715–716, Eqs. 24–25).

$$
\begin{aligned}
&p(\mathbf b_k,\mathbf C_k,\boldsymbol\Sigma_k,\mathbf x_{0:k}\mid\mathbf y_{0:k})\\
&\quad=p(\mathbf b_k\mid\mathbf C_k,\boldsymbol\Sigma_k,\mathbf x_{0:k},\mathbf y_{0:k})\\
&\qquad{}\times p(\mathbf C_k,\boldsymbol\Sigma_k\mid\mathbf x_{0:k},\mathbf y_{0:k})\\
&\qquad{}\times p(\mathbf x_{0:k}\mid\mathbf y_{0:k}).
\end{aligned}
$$

### From stiffness to a nonlinear tyre model

Linearising Eq. 4 at zero lateral slip gives the link between the estimated slope $\widehat C_{s,i}^y$ and the parameters of a candidate model (p. 717, Eqs. 26–27).

$$
F^y\approx\mu_i^y F_i^z C_i^y B_i^y\alpha_i,
\qquad
\mu_i^y F_i^z C_i^y B_i^y=\widehat C_{s,i}^y.
$$

**Interpretation.** Even with known $F_i^z$, the slope constrains a product of three parameters. The library supplies the nonlinear shape and peak friction associated with a candidate slope. This explains why the authors can adapt NMPC from small-slip data while the peak coefficient remains ambiguous (pp. 707, 717, 724).

For brevity, write $K_{i,j}=\mu_{i,j}^yF_i^z C_{i,j}^y B_{i,j}^y$ for the lateral stiffness of axle $i$ in library entry $\boldsymbol\theta_j$. The paper denotes the library by $\{\boldsymbol\theta_j\}_{j=1}^M$ and the selected parameter set by $\boldsymbol\theta^\star$. The index notation in Eqs. 28 and 33 is retained as printed (pp. 717–718).

**Minimum absolute difference.** The simplest rule treats errors in either direction equally and ignores uncertainty (p. 717, Eq. 28).

$$
\boldsymbol\theta^\star=\arg\min_{j\in\{1,M\}}\left|K_{i,j}-\widehat C_{s,i}^y\right|.
$$

**Ordered statistical test.** Candidates are ordered by increasing peak friction. For the lowest-friction candidate, $\Sigma_{i,k}$ is the diagonal covariance entry for axle $i$. The authors use a normalised residual and an approximate chi-squared test with one degree of freedom at significance level $\eta$ (pp. 717–718, Eqs. 29–32).

$$
\begin{aligned}
\epsilon_k&=\boldsymbol\Sigma_k^{-1/2}
(K_{i,1}-\widehat C_{s,i}^y)\sim\mathcal N(\mathbf 0,\mathbf I),\\
T(K_{i,1})&=\frac{(K_{i,1}-\widehat C_{s,i}^y)^2}{\Sigma_{i,k}}
\ \sim\ \chi_\eta^2(1).
\end{aligned}
$$

Equation 32 prints the following condition for selecting $\boldsymbol\theta_1$. Otherwise the algorithm proceeds to candidates with higher peak friction (p. 718).

$$
T(K_{i,1})>\chi_\eta^2(1).
$$

**Maximum likelihood.** The third rule uses the estimated stiffness distribution to reduce the preference for lower-friction models (p. 718, Eq. 33).

$$
\boldsymbol\theta^\star=\arg\max_{j\in\{1,M\}}
\mathcal N\!\left(K_{i,j}\mid\mathbf C_k,\boldsymbol\Sigma_k\right).
$$

### NMPC formulation

The prediction model has 15 states and five inputs. Its path variable $\tau$ lets the optimiser adjust progress along the reference. The vectors below belong to NMPC, whose state includes the three vehicle states used by the filter (p. 711, Eqs. 11–12).

$$
\begin{aligned}
\mathbf x={}&[p^X,p^Y,\psi,v^X,v^Y,\dot\psi,\delta_f,\omega_f,\omega_r,
\alpha_f,\alpha_r,\delta_f^{\mathrm{cmd}},T_f^e,T_r^e,\tau]^\top,\\
\mathbf u={}&[\dot\delta_f^{\mathrm{cmd}},T_f^{e,\mathrm{cmd}},T_r^{e,\mathrm{cmd}},\dot\tau,s]^\top.
\end{aligned}
$$

The selected parameters $\boldsymbol\theta^\star$ remain fixed over each prediction horizon $[0,T]$. The general tracking problem starts from the delay-compensated estimate $\widehat{\mathbf x}_0=\widehat{\mathbf x}(t+T_d)$ and includes path and terminal constraints (pp. 712, 714, Eq. 13 and §3.2).

$$
\begin{aligned}
\min_{\mathbf x(\cdot),\mathbf u(\cdot)}\quad
&\int_0^T\|\mathbf F(\mathbf x(t),\mathbf u(t))-\mathbf y_{\mathrm{ref}}(t)\|^2\,dt\\
\text{subject to}\quad
&\mathbf x(0)=\widehat{\mathbf x}_0,\\
&\dot{\mathbf x}(t)=\mathbf f_{\boldsymbol\theta^\star}(\mathbf x(t),\mathbf u(t)),\\
&\mathbf h(\mathbf x(t),\mathbf u(t))\le 0,\qquad
\mathbf r(\mathbf x(T))\le 0.
\end{aligned}
$$

The implemented objective penalises tracking error, state and input magnitudes, and the nonnegative slack $s$. The reference polynomials have coefficients $\mathbf d$. Each $\Delta$ in the tracking residual denotes the actual value minus its reference at $\tau$ (pp. 712–713, Eqs. 15–16).

$$
\begin{aligned}
J &=\int_0^T\left(
\|\mathbf F_{\mathrm{ref}}(\mathbf x(t))-\mathbf y_{\mathrm{ref}}(\tau,\mathbf d)\|_W^2
+\|\mathbf x(t)\|_Q^2+\|\mathbf u(t)\|_R^2+r_s s(t)\right)\,dt,\\
\mathbf F_{\mathrm{ref}}-\mathbf y_{\mathrm{ref}}
&=[e^Y,\Delta p^X,\Delta p^Y,\Delta\psi,\Delta v^X]^\top,\\
e^Y&=\cos(\psi_{\mathrm{ref}})\Delta p^Y-\sin(\psi_{\mathrm{ref}})\Delta p^X.
\end{aligned}
$$

For $z\in\{e^Y,\delta_f,a^Y\}$, the slack softens the bounds on path error, steering angle and lateral acceleration. Engine torque commands at each axle $i$, steering command rate and path progression have hard limits (p. 713, Eqs. 17–18, written compactly).

$$
\begin{aligned}
|z|&\le\bar z+s,\qquad s\ge0,\\
\underline T_i^{e,\mathrm{cmd}}&\le T_i^{e,\mathrm{cmd}}\le\overline T_i^{e,\mathrm{cmd}},\\
|\dot\delta_f^{\mathrm{cmd}}|&\le\overline{\dot\delta}_f^{\mathrm{cmd}},\qquad
1-\Delta\bar\tau\le\dot\tau\le1+\Delta\bar\tau.
\end{aligned}
$$

## Assumptions

- **Operating range.** The estimator assumes moderate steering angles and small drive or brake torques. Its activation depends on whether the estimated slip angles satisfy the small-angle approximation within a predefined tolerance (pp. 715–716, Remark 4.1).
- **Vehicle model.** The controller lumps each axle into one tyre, neglects roll and pitch, and uses static axle loads. The friction ellipse reduces lateral force under combined slip while leaving longitudinal force independent of lateral slip. Brake torque acts instantaneously (pp. 708–710).
- **Library coverage.** The library must represent the surfaces of interest well enough to capture properties such as peak friction. The authors rely on feedback to tolerate residual errors in tyre and vehicle parameters (pp. 717, 724).
- **Optimisation.** The real-time iteration scheme assumes a kinematically feasible, constraint-aware reference close enough to a local solution for linearisation. The stability argument relies on a sufficiently long horizon and assumptions on the value function and equilibrium location (p. 714).

## Key Findings

| Evaluation | Reported result | Original evidence |
| --- | --- | --- |
| Simulated surface changes | At a reference speed of $10\,\mathrm{m/s}$, the road changed from asphalt to snow at $70\,\mathrm{s}$ and back at $140\,\mathrm{s}$. The authors report surface detection in less than $0.5\,\mathrm{s}$. More aggressive steering slightly biased the stiffness estimates. | pp. 719–720, §6.1 and Fig. 3 |
| Simulated double lane changes | The adaptive controller tracked the reference through surface changes. With a fixed asphalt model, the front and rear tyres entered deeper saturation. | pp. 720–721, Figs. 4–6 |
| Parameter sensitivity | The vehicle remained stable in four simulations with tyre parameters sampled uniformly within $\pm30\%$ of their true values. Tracking deteriorated slightly in some runs. | pp. 721–722, §6.3 and Fig. 7 |
| Embedded execution | On a dSPACE MicroAutoBox-II, worst-case total turnaround was $21.1\,\mathrm{ms}$ for $(N_c,N_{\mathrm{PF}})=(20,500)$ and $30.8\,\mathrm{ms}$ for $(30,750)$. The particle filter accounted for $4.7$ and $7.1\,\mathrm{ms}$, respectively. Both configurations met the $50\,\mathrm{ms}$ sampling period. | p. 722, Table 1 and §6.4 |
| Preliminary vehicle test on snow | At a target speed of $40\,\mathrm{km/h}$ in Hokkaido, the adaptive controller reduced peak lateral tracking error by more than $50\%$ relative to NMPC with a fixed asphalt model. The snow model was already active before the double lane change. | pp. 723–724, §6.5 and Fig. 8 |

The authors report the experimental peak error as $\max_t|e^Y(t)|=\max_t|p_{\mathrm{ref}}^Y(t)-p^Y(t)|$ (p. 724). The general NMPC objective uses the orthogonal path error defined on p. 713.

## Limitations

- **Ambiguous friction inference.** A larger initial slope can coexist with a lower friction peak. The authors cite wet asphalt as an example and identify the ordered test as potentially conservative (pp. 717–718).
- **Validation scope.** The authors simulated a nonlinear double-track vehicle with load transfer, roll, pitch, measurement noise and steering bias. They adapted only lateral tyre forces, used 100 particles and omitted braking inputs. The separate timing tests used larger particle counts (pp. 719, 722).
- **Experimental scope.** The snow-track test measures tracking with the snow model already selected. The reported sub-second transition detection comes from simulation. The authors identify physical testing across surface transitions as outstanding (pp. 719–720, 723–724).

### Missing information

- The paper gives no numerical slip-angle activation tolerance or test significance level $\eta$. Algorithm 1 lists three selection rules without identifying the rule used for each reported run (pp. 716, 718–719).
- Figure 3 normalises stiffness estimates for confidentiality. Absolute stiffness values cannot be recovered from that figure alone (p. 720).
- The authors refer to Berntorp and Di Cairano, *Tire-stiffness and vehicle-state estimation based on noise-adaptive particle filtering* (their reference [11]), for filter details and tuning. The literature index and bibliography lack a standalone entry for that paper (pp. 714–716, 719, 725).

## Evidence and Page References

The links open the corresponding pages of \cite{berntorp2020}.

| Evidence | Printed page and location | Supporting passage |
| --- | --- | --- |
| Small-slip identification | [p. 707](../../literature/berntorp2020.pdf#page=4), §1 | “using only data from the linear region” |
| Estimator activation | [p. 716](../../literature/berntorp2020.pdf#page=13), Remark 4.1 | “moderate steering angles and sufficiently small driving/braking torques” |
| Identifiability | [p. 717](../../literature/berntorp2020.pdf#page=14), §5 | “the correspondence between the tyre stiffness and the peak friction is not one-to-one” |
| Simulated detection time | [p. 720](../../literature/berntorp2020.pdf#page=17), Fig. 3 | “The surface detection time is less than 0.5 s.” |
| Perturbation tests | [p. 722](../../literature/berntorp2020.pdf#page=19), §6.3 | “the vehicle maintains stability in all of the simulations” |
| Execution time | [p. 722](../../literature/berntorp2020.pdf#page=19), Table 1 | “Total turnaround time” — $21.1\,\mathrm{ms}$ and $30.8\,\mathrm{ms}$ |
| Test conditions | [p. 723](../../literature/berntorp2020.pdf#page=20), §6.5 | “the model for snow is already in use” |
| Experimental peak error | [p. 724](../../literature/berntorp2020.pdf#page=21), §6.5 | “reduces the peak lateral tracking error” … “by more than 50%” |

## Related Concepts

- [[Concepts/Observability and identifiability|Observability and identifiability]]
- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Particle filtering|Particle filtering]] (pending)
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]

## Related Papers

- [[Papers/vaskov2024|Vaskov et al. (2024) — Friction-Adaptive Stochastic Nonlinear Model Predictive Control for Autonomous Vehicles]]
- [[Papers/zanon2013|Zanon et al. (2013) — Nonlinear Moving Horizon Estimation for Combined State and Friction Coefficient Estimation in Autonomous Driving]]
