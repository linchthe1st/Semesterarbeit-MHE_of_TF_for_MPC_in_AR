---
type: paper
citekey: zanon2013
authors: [Mario Zanon, Janick V. Frasch, Moritz Diehl]
year: 2013
doi: "10.23919/ECC.2013.6669832"
status: unreviewed
methods: [Moving horizon estimation, Direct multiple shooting, Real-time iteration, ACADO code generation]
topics: [Tyre-road friction estimation, State estimation, Combined slip, Observability, Spatial vehicle dynamics]
---

# Nonlinear Moving Horizon Estimation for Combined State and Friction Coefficient Estimation in Autonomous Driving

\cite{zanon2013} · [Original PDF](../../literature/zanon2013.pdf). AI-generated, unreviewed. Page references use proceedings pagination. PDF p. 1 corresponds to printed p. 4130.

## Research Objective

The authors develop a nonlinear MHE to estimate vehicle states and a single tyre–road friction coefficient jointly for autonomous driving. The work combines a spatial four-wheel model with code-generated optimisation and evaluates the estimator with nonlinear MPC in an obstacle-avoidance simulation (pp. 4130–4131, 4134–4135).

## Methodology

- The rigid chassis model retains planar motion and includes individual wheel speeds and first-order longitudinal and lateral load transfer. The spatial states are longitudinal and lateral velocity $v_x,v_y$, yaw rate $\dot\psi$, heading and lateral errors $e_\psi,e_y$, steer angle $\delta$, wheel speeds $\omega_i$ and load-transfer states $\Delta z_d$. Inputs are steer rate $\dot\delta$, engine torque $T^a$ and separate brake torques $T_i^b$ (pp. 4131–4133, Eqs. 1–3 and Table I).
- The assumed measurements are GPS position, IMU linear acceleration and angular velocity, steering-angle and wheel-speed encoders, and suspension force sensors for individual normal loads. The paper also penalises fitted controls departing from commanded inputs to account for actuator inaccuracies (p. 4133, Table II and Eq. 4).
- Direct multiple shooting discretises the dynamics, and a condensed Gauss–Newton sequential quadratic programme supplies one real-time iteration (RTI) per sample. The shifted solution is extended by integrating the model with the latest commanded inputs. ACADO exports problem-specific C code and separates preparation from feedback computations (pp. 4133–4134, §III).

## Mathematical Formulation

For wheel $i$, the combined-slip forces and spin dynamics are (pp. 4131–4132, §§II.B–D and Eqs. 2–3)

$$
\begin{aligned}
F_i^\ell&=f_P^\ell(\alpha_i,\kappa_i,\mu,F_i^z),\qquad
F_i^c=f_P^c(\alpha_i,\kappa_i,\mu,F_i^z),\qquad
\kappa_i=\frac{\omega_i R_e-v_i}{v_i},\\
I_w\dot\omega_i&=T_i^a+T_i^b-R_e F_i^\ell,\qquad
\dot{\Delta z}_d=\frac{\widetilde{\Delta z}_d-\Delta z_d}{\tau_{\mathrm{LT}}},
\qquad d\in\{\mathrm{lon},\mathrm{lat}\}.
\end{aligned}
$$

$F_i^\ell,F_i^c,F_i^z$ are longitudinal, cornering and normal forces, $f_P^\ell,f_P^c$ are the Pacejka force maps, $\alpha_i$ is wheel slip angle, $\kappa_i$ is longitudinal slip, $\mu$ is the common friction coefficient, $R_e$ is tyre radius, $v_i$ is wheel ground speed and $I_w$ is wheel inertia. $T_i^a,T_i^b$ are applied drive and signed brake torques. The equilibrium load transfers $\widetilde{\Delta z}_d$ depend on tyre forces. Filtering them with time constant $\tau_{\mathrm{LT}}$ avoids a direct algebraic loop in the force model.

With state $\xi$, input $\nu$, path arclength $s$ and nonzero progress rate $\dot s$, the spatial model uses $\xi'=d\xi/ds=\dot\xi/\dot s=f(\xi,\nu,\mu)$. The application-specific MHE solves (pp. 4132–4133, Eq. 4)

$$
\begin{aligned}
\min_{\xi(\cdot),\,\nu(\cdot),\,\mu}\quad&
\int_{s_k-S_E}^{s_k}
\left[
\left\|y(\xi(\tau),\mu)-\bar y(\tau)\right\|_{\Sigma_y}^2
+\left\|\nu(\tau)-\bar\nu(\tau)\right\|_{\Sigma_\nu}^2
\right]\,d\tau\\
\text{subject to}\quad&\xi'=f(\xi,\nu,\mu).
\end{aligned}
$$

$s_k$ is current track progress, $S_E$ is the estimation distance, $\bar y$ denotes measurements and $\bar\nu$ commanded inputs. $\Sigma_y,\Sigma_\nu$ are diagonal positive-definite weighting matrices. One scalar $\mu$ is fitted over each window. The generalisation in Eq. 5 introduces an initial-state arrival penalty and generic inequality constraints. Equation 4 is the stated application-specific formulation (p. 4133).

## Assumptions

- Front steering, rear-wheel drive, rigid suspension and wheel spin inertia are modelled. Explicit body roll, pitch and heave and tyre self-aligning moments are omitted. Longitudinal and lateral load-transfer effects enter the normal loads through additional states (pp. 4131–4132).
- The simulation uses $S_E=10$ m and ten uniform shooting intervals, with the spatial sampling distance equal to one interval (1 m). The dynamics are integrated with a second-order implicit Runge–Kutta method. Measurement weights use inverse squared nominal noise standard deviations (p. 4134, §III.D).
- Table II lists standard deviations of $0.1\,\mathrm{m/s^2}$ for linear acceleration, $0.1\,\mathrm{rad/s}$ for angular velocity, $0.1$ m for position, $5\times10^3$ N for vertical force, $10^{-3}\,\mathrm{rad/s}$ for wheel speed and $10^{-2}$ rad for steering angle (p. 4133).

## Key Findings

- At 10 m/s along a straight reference, obstacles become visible 20 m ahead. The simulated friction rises from 0.3 to 0.5 after 80 m, with an initial estimate of 0.5. The vehicle avoids the obstacles. Estimates track friction better while steering and become less accurate on straights. The authors associate this with encoder noise and lost friction observability in their model when neither steering nor applied wheel torque produces slip (pp. 4133–4134, Fig. 3 and §IV).
- Reported position-error traces show greater sensitivity of lateral distance from the reference to measurement noise than the other estimated states. The authors present traces for load transfer, wheel speeds, steering, path-relative heading and vehicle velocities (p. 4134, Figs. 4–5).
- On a 2.8 GHz mobile Intel i7 with 8 GB RAM, total computation stayed below 50 ms, of which feedback took about 10%. The conclusion reports feedback latency below 10 ms (pp. 4134–4135, Fig. 6).

## Limitations

- The reported assessment is a noisy simulation of one avoidance scenario with the stated sensor suite. The paper identifies rigorous friction observability analysis, explicit suspension modelling and parallel implementation as future work (pp. 4132, 4134–4135).
- The spatial transformation requires nonzero progress rate, and the wheel-slip ratio uses nonzero wheel ground speed. The detailed tyre coefficients are referred to an earlier publication rather than listed in the paper. The numerical input-residual weights $\Sigma_\nu$ are unspecified in the tuning subsection (pp. 4131–4134).

**Project interpretation.** The spatial horizon fixes the distance represented in the estimator. Its temporal extent therefore changes with vehicle speed. Friction comparison across manoeuvres should account for both the available slip excitation and the sensor configuration (pp. 4132–4134).

## Evidence and Page References

| Source location | Supporting content |
| --- | --- |
| [pp. 4131–4132, §§II.B–E](../../literature/zanon2013.pdf#page=2) | The four-wheel model combines slip-dependent tyre forces, wheel spin and filtered load transfer, and divides time derivatives by track progress rate. |
| [p. 4133, Eq. 4 and Table II](../../literature/zanon2013.pdf#page=4) | The estimator fits the states, controls and friction against measurements and commanded inputs. |
| [pp. 4133–4134, Fig. 3 and §§III.D–IV](../../literature/zanon2013.pdf#page=4) | The 10 m horizon spans ten intervals and the friction estimate is more accurate when steering excites slip. |
| [pp. 4134–4135, Fig. 6 and §V](../../literature/zanon2013.pdf#page=5) | The reported computation is below 50 ms per estimator update, with feedback latency below 10 ms. |

## Related Concepts

- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]]
- [[Concepts/Arrival cost|Arrival cost]]
- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Vehicle dynamics|Vehicle dynamics]] (pending)
- [[Concepts/Observability and identifiability|Observability and identifiability]]

## Related Papers

- [[Papers/sui2010|Excitation and regularisation in friction MHE]]
- [[Papers/ngoune2026|IMU-centric MHE for lateral vehicle dynamics]]
- [[Papers/wang2022|MHE-based friction estimation and MPC path tracking]]
