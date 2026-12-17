---
type: paper
citekey: ngoune2026
authors: [Seuffo Akouan’ha Ngoune, Alessandro Toschi, Paolo Burgio, Marko Bertogna]
year: 2026
doi: "10.48550/arXiv.2609.10202"
status: unreviewed
methods: [Moving horizon estimation, Local observability analysis, Sine saturation tyre model]
topics: [Lateral velocity estimation, Axle force capacity, Autonomous racing]
---

# IMU-Centric Moving Horizon Estimation for Lateral Dynamics Estimation Across Vehicles and Grip Conditions

\cite{ngoune2026} · [Original PDF](../../literature/ngoune2026.pdf). AI-generated, unreviewed. Page numbers are one-based PDF pages.

## Research Objective

Estimate lateral velocity $v_y$ and effective front and rear lateral force capacities using measured longitudinal speed $v_x$, yaw rate $r$, lateral acceleration $a_y$, steering $\delta$ and longitudinal acceleration $a_x$. The estimator targets operation without external lateral-velocity updates and with few vehicle-specific parameters (pp. 1–4).

## Methodology

A planar single-track model uses a sine saturation tyre (SST) law with a prescribed shape for each axle. The MHE estimates the state trajectory, corrections to measured inputs and one bounded capacity coefficient per axle shared across each window. Fourth-order Runge–Kutta integration, multiple shooting and a primal–dual warm start are implemented in CasADi and IPOPT. Observability analysis uses the reduced force-balance representation of $a_y$ even though the numerical formulation includes it as a state (pp. 2–5).

## Mathematical Formulation

For axle $j\in\{f,r\}$, $l_j$ denotes its distance from the centre of gravity, $F_{z,j}$ its normal load, $B_j$ its fixed shape parameter and $\eta_{y,j}$ its estimated, dimensionless force-capacity coefficient (p. 3, Eqs. 6–7).

$$
\alpha_f=\delta-\arctan\frac{v_y+l_f r}{v_x},\quad
\alpha_r=-\arctan\frac{v_y-l_r r}{v_x},\qquad
F_{y,j}=\eta_{y,j}F_{z,j}\sin(B_j\alpha_j).
$$

Thus $\partial F_{y,j}/\partial\eta_{y,j}=F_{z,j}\sin(B_j\alpha_j)$. Near zero slip the capacity has little influence on measured forces. Independent contributions to lateral acceleration (force sum) and yaw acceleration (force moment) permit local separation of the two capacities when both axles are excited and $\cos\delta\ne0$ (pp. 3–4, §IV.D–E).

With $a=k-N$, the objective is (p. 5, Eqs. 17–23)

$$
J=\|x_a-\hat x_a\|_P^2+
\sum_{i=a}^{k-1}(\|\varepsilon_i\|_Q^2+\|\nu_i\|_U^2)
+\sum_{i=a}^{k}\|y_i-h(x_i)\|_R^2+\|\theta-\hat\theta\|_S^2.
$$

Here $\theta=(\eta_{y,f},\eta_{y,r})$, hats denote priors, $y_i$ is the measured output, $h$ the output model and $\nu_i$ corrects measured input $u_i^m$. The dynamics satisfy $x_{i+1}=f_d(x_i,u_i^m+\nu_i,\theta)+\varepsilon_i$. The weight matrices $P,Q,U,R,S$ penalise arrival, dynamics, input, measurement and parameter residuals, respectively. Bounds apply to states, corrected inputs and capacities (p. 5).

## Assumptions

$B_j$ is selected so that observed slip angles lie on the monotone branch $|B_j\alpha_j|<\pi/2$. The implementation clamps longitudinal speed near zero. The capacity is constant within a window and may absorb load-model and other modelling errors. For the two historic cars, missing parameters led the authors to omit aerodynamic loads and longitudinal load transfer and approximate yaw inertia from mass and geometry (pp. 3–6).

## Key Findings

| Offline test | Reference and result | PDF pages |
| --- | --- | --- |
| Ferrari 250 LM, Palm Beach | With a 0.1 s window (10 steps) and near-nominal starting capacities, estimated lateral velocity tracked the post-processed dual-antenna GNSS/INS reference during cornering. | 5–6, Fig. 3 |
| Corvette Grand Sport, Palm Beach | On laps 2–4 the authors fitted separate Pacejka curves to two reconstructions. One used filtered IMU data and reference lateral velocity, the other MHE estimates. The fits overlapped over the observed slip range. | 5–6, Fig. 4 |
| Super Formula EAV-25, Yas Marina | With underestimated initial capacity on the lower-grip qualifying lap, $v_y$ converged by the first corner apex against an optical reference. A UKF with a fixed, underestimated peak factor retained a bias. The other UKF used parameters fitted to the same lap after the fact. | 6–7, Fig. 5 |
| Runtime | At a 10 ms sample period on an Intel Core i9-14900HX, mean solves were 3.9 ms for $N=10$ (3.65–4.68 ms) and 6.3 ms for $N=30$ (5.98–8.25 ms). | 5, §VI |

## Limitations

Bounded regularisation limits parameter drift on straights but supplies no new measurement information about capacity. Long windows can accumulate mismatch because the capacity is fixed throughout the window. Very short windows increase sensitivity to noise. The reported timing is offline, and the Corvette reference forces share inertial data with the estimator (pp. 4–8).

**Project interpretation.** An MPC using $\eta_{y,j}$ as an axle-specific force scale would inherit the assumed $B_j$ and load model. Since small-angle stiffness is $\eta_{y,j}F_{z,j}B_j$, a change in fitted capacity can also compensate for a slope error. Independent peak-force evidence would be needed to interpret the estimate as road friction (pp. 3–4, 6–7).

## Evidence and Page References

| Source location | Supporting passage |
| --- | --- |
| [p. 3, §III.B(iv)](../../literature/ngoune2026.pdf#page=3) | “acting as an amplitude correction” |
| [p. 4, §IV.E](../../literature/ngoune2026.pdf#page=4) | “the parameter sensitivities in (14) collapse” |
| [p. 5, §VI](../../literature/ngoune2026.pdf#page=5) | “All results are reported offline” |
| [p. 7, §VI.C](../../literature/ngoune2026.pdf#page=7) | “convergence is already achieved by the apex” |

## Related Concepts

- [[Concepts/Observability and identifiability|Observability and identifiability]]
- [[Concepts/State constraints|State constraints]]
- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Arrival cost|Arrival cost]]

## Related Papers

- [[Papers/malvezzi2026|Malvezzi et al. (2026), radar-aided lateral force and grip estimation]]
- [[Papers/haseltine2005|Haseltine and Rawlings (2005), comparison of MHE and filtering]]
