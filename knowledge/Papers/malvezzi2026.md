---
type: paper
citekey: malvezzi2026
authors: [Davide Malvezzi, Nicola Musiu, Eugenio Mascaro, Francesco Iacovacci, Marko Bertogna]
year: 2026
doi: "10.1109/TIV.2026.3732711"
status: unreviewed
methods: [Moving horizon estimation, Radar Doppler fusion, Online Magic Formula identification]
topics: [Autonomous racing, Lateral tyre forces, Grip estimation]
---

# RAGE: A Tightly Coupled Radar-Aided Grip Estimator For Autonomous Race Cars

\cite{malvezzi2026} · [Original PDF](../../literature/malvezzi2026.pdf). AI-generated, unreviewed. Pages refer to the repository PDF.

## Research Objective

RAGE jointly estimates body-frame velocity, axle slip angles and the lateral force characteristics of a racing vehicle. Doppler returns constrain vehicle motion while inertial measurements and steering constrain the tyre model. The intended grip indicator is the peak of the fitted axle characteristic (pp. 1, 3–5).

## Methodology

The MHE propagates planar motion with the IMU, estimates IMU biases and fits a front and rear Magic Formula. It assigns delayed radar returns to the corresponding historical states, unwraps Doppler velocity using the predicted radial velocity, rejects inconsistent returns and applies a Cauchy loss to retained radar residuals. The 150 ms window accommodates typical observed radar latency of 80–100 ms. States are added every 10 ms. Three staggered 16.6 Hz radars supply a new observation approximately every 20 ms, triggering optimisation (pp. 3–6).

## Mathematical Formulation

The state is $x_k=(v_x,v_y,r,b_x,b_y,b_r)_k$, comprising body velocities, yaw rate and three IMU biases. The window shares one parameter vector $p_j=(B_j,C_j,D_j,E_j,S_{hj},S_{vj})$ per axle $j\in\{f,r\}$. In Eq. 7 the objective sums covariance-weighted residuals for the initial-state prior, parameter prior, transitions and available measurements, subject to physical parameter bounds. Updating the parameter prior from the preceding solution lets information about the force curve persist across windows (pp. 3–4, Eqs. 1–8).

Let $l_f,l_r$ be the distances from the centre of gravity to the axles, $\delta$ the measured steer angle and $F_{zj}$ the modelled normal axle load. With $z_j=B_j(\alpha_j+S_{hj})$, Eqs. 25–32 on p. 5 give

$$
\begin{aligned}
\alpha_f&=\arctan((v_y+r l_f)/v_x)-\delta,&
\alpha_r&=\arctan((v_y-r l_r)/v_x),\\
F_{yj}&=F_{zj}\left[D_j\sin\!\left(C_j\arctan\!\left[z_j-E_j(z_j-\arctan z_j)\right]\right)+S_{vj}\right].
\end{aligned}
$$

Here $B,C,D,E$ denote stiffness, shape, peak and curvature factors. $S_h,S_v$ shift the slip and normalised force axes. Normal loads include longitudinal load transfer and speed-dependent downforce. The lateral-force residual compares the calculated load-scaled force to an axle force inferred from measured lateral acceleration and vehicle geometry (p. 5, Eqs. 27–36).

## Assumptions

- The Doppler model assumes negligible vertical motion and low elevation angles. The predicted return represents a stationary target. Moving objects and ghost returns motivate rejection and robust weighting (pp. 4–5).
- For the rear-wheel-drive car at small steer angles, the axle-force reconstruction neglects the longitudinal-force contribution to lateral dynamics. A fitted axle curve aggregates the response of both tyres (p. 5).
- The formulation uses additive zero-mean Gaussian process and measurement noise as its baseline. The radar residual receives a separate robust loss (pp. 3, 5).

## Key Findings

| Evidence | Conditions and result | PDF page |
| --- | --- | --- |
| Simulated manoeuvres | An ISO 3888-1 double-lane change at 65 m/s used dry asphalt with $\mu=0.8$. A braking-induced spin started at 65 m/s on wet asphalt with $\mu=0.6$. The simulator supplied reference velocities and forces. | 6–7, Figs. 4–5 |
| Simulated grip and fitting | On the same trajectory, reducing simulated surface friction reduced the estimated peak factor $D$. In a separate hot lap with randomised initial parameters, the authors observed a substantially improved fit after two corners, about 20 s into the lap. | 7, Figs. 6–7 |
| Track measurements | An EAV-24 lap at Yas Marina reached 70 m/s and 28 m/s² lateral acceleration. Velocity traces were compared against a Kistler optical sensor filtered at 10 Hz. Figure 10 also shows variations in fitted stiffness with corner, pressure and temperature. | 7–9, Figs. 9–10 |
| Computation | On one AMD EPYC 7003-series CPU core, Ceres averaged 2.287 ms in the case study with limits of 8 ms and three iterations. | 9, §IX.B |

## Limitations

The on-track optical sensor provides a reference for velocity. It does not independently measure axle forces or available friction. The authors describe the track evidence as anecdotal and identify combined slip and the limited-slip differential as sources of force error in simulation (pp. 7–8, Fig. 8). The agreement of $D$ with a simulated friction trend does not establish a calibrated $D$-to-$\mu$ conversion on track (p. 7, §VIII.C).

**Project interpretation.** RAGE exposes two distinct validation tasks for friction-adaptive MPC. Velocity can be evaluated against an independent optical reference, whereas peak-force constraints require evidence near saturation and an independent grip reference. The cited track test addresses the first task directly (pp. 5, 7–8).

## Evidence and Page References

| Source location | Supporting passage |
| --- | --- |
| [p. 4, §III](../../literature/malvezzi2026.pdf#page=4) | “maximum allowed horizon length” of 150 ms |
| [p. 7, §VIII.C](../../literature/malvezzi2026.pdf#page=7) | “a model-based indicator of the available tire-road grip level” |
| [p. 7, §IX](../../literature/malvezzi2026.pdf#page=7) | “used exclusively as a reference to validate the estimated vehicle velocity” |
| [p. 9, §IX.B](../../literature/malvezzi2026.pdf#page=9) | “average execution time of 2.287 ms” |

## Related Concepts

- [[Concepts/Observability and identifiability|Observability and identifiability]]
- [[Concepts/State constraints|State constraints]]
- [[Concepts/Tyre slip|Tyre slip]]
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Arrival cost|Arrival cost]]

## Related Papers

- [[Papers/ngoune2026|Ngoune et al. (2026), IMU-centric lateral dynamics estimation]]
- [[Papers/berntorp2020|Berntorp et al. (2020), friction-adaptive NMPC]]
- [[Books/pacejka2012/04-magic-formula|Pacejka (2006), Magic Formula model description]]
