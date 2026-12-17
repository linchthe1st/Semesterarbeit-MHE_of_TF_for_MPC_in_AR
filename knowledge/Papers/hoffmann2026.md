---
type: paper
citekey: hoffmann2026
authors:
  - S. Hoffmann
  - S. Sagmeister
  - T. Betz
  - J. Bongard
  - S. Büttner
  - D. Ebner
  - D. Esser
  - G. Jank
  - S. Goblirsch
  - A. Langmann
  - M. Leitenstern
  - L. Ögretmen
  - P. Pitschi
  - A.-K. Schwehn
  - C. Schröder
  - M. Weinmann
  - F. Werner
  - B. Lohmann
  - J. Betz
  - M. Lienkamp
year: 2026
doi: "10.48550/arXiv.2602.08571"
status: unreviewed
methods:
  - Extended Kalman filtering
  - Spatially resolved acceleration constraints
  - Sampling-based trajectory planning
  - Tube model predictive control
topics:
  - Autonomous racing
  - Tyre temperature
  - Combined acceleration limits
  - Multi-vehicle interaction
---

# Head-to-Head autonomous racing at the limits of handling in the A2RL challenge

*arXiv:2602.08571v1* [cs.RO], 9 February 2026. \cite{hoffmann2026} · [Original PDF](../../literature/hoffmann2026.pdf#page=1)

AI-generated, unreviewed. Page numbers refer to the preprint and coincide with PDF pages. The competition took place in April 2024 (pp. 1–2).

## Research Objective

Hoffmann et al. describe how TUM Autonomous Motorsport developed, tested and deployed an autonomous racing system for the first Abu Dhabi Autonomous Racing League (A2RL). A central problem was to exploit the acceleration available at each location while the tyres warmed up and other cars contested the racing line. Official sessions started on cold tyres and precluded intervention by the team (pp. 1–3, 11–12, 22–25).

## Methodology

1. **Estimate vehicle motion.** A three-dimensional extended Kalman filter (EKF) combines GNSS, inertial, wheel-speed and optical velocity measurements with LiDAR and radar localisation against an offline map. The filter history compensates for registration latency. Measurement covariances change with GNSS and registration uncertainty (pp. 6, 9–11, Figs. 2 and 4).
2. **Determine spatial limits.** The team derives baseline acceleration limits by quasi-steady-state simulation with a two-track vehicle model. A point-mass representation makes these limits available for planning. Engineers refine a grid of local multipliers, called GripMap, using telemetry and successive test runs (pp. 6, 11–13, 22–25).
3. **Optimise the racing line.** The offline optimal control problem uses a three-dimensional track representation and explicit Runge–Kutta collocation. Local adjustments to the track bounds compensate for repeatable tracking errors. Speed caps account for transient weight transfer between corners (pp. 12–14, Fig. 5).
4. **Select an online trajectory.** The planner samples trajectories over 4 s, using fourth-order longitudinal and fifth-order lateral polynomials. It checks curvature, track boundaries, race-control speed limits and local acceleration limits. The cost accounts for line, speed and curvature errors, small acceleration violations, collision risk and proximity to predicted opponents (pp. 16–17, Fig. 7).
5. **Track the trajectory.** A high-level tube model predictive controller (TMPC) computes longitudinal and lateral acceleration requests. Cascaded PID controllers with feedforward realise these requests. Traction control and anti-lock braking use a fixed slip threshold. The controller also anticipates gear changes before corners (pp. 17–19, §2.1.7).
6. **Test progressively.** The team used multi-vehicle software-in-the-loop simulation with tyre and brake temperature dynamics. On track, it first tested interventions, then raised acceleration targets corner by corner and progressed from separate-line to same-line overtaking. The team used test data to model tyre warm-up for planning (pp. 21–24, §§2.3–3).

## Mathematical Formulation

### Spatial scaling of the acceleration envelope

The grid uses distance $s$ along the racing line and lateral displacement $n$ relative to it. Cell $(i,j)$ contains a dimensionless multiplier $\theta_{ij}$ that scales both global acceleration limits (pp. 11–12, §2.1.3, unnumbered equation)

$$
\begin{aligned}
a_{x,\max}(s,n)&=\theta_{ij}\,\tilde a_{x,\max}(v,a_z),\\
a_{y,\max}(s,n)&=\theta_{ij}\,\tilde a_{y,\max}(v,a_z).
\end{aligned}
$$

The tildes denote the global longitudinal and lateral limits, respectively. Speed $v$ and vertical acceleration $a_z$ account for aerodynamic and three-dimensional track effects. Indexing the two-dimensional array by position provides a constant-time lookup. The offline optimiser and online planner both use the locally scaled limits (pp. 11–12).

**Interpretation for this project.** At a fixed $(v,a_z)$ and for non-zero baseline limits, the two ratios $a_{x,\max}/\tilde a_{x,\max}$ and $a_{y,\max}/\tilde a_{y,\max}$ both equal $\theta_{ij}$. This follows directly from the displayed equations. Because the team also reduces limits for uncertain off-line conditions and controller performance, assigning $\theta_{ij}$ the meaning of a measured tyre–road friction coefficient $\mu$ would require separate calibration (pp. 11–12, 22–25).

### Coupled acceleration constraints

The authors replace the diamond-shaped approximation of the feasible acceleration region in the TMPC with an octagon to represent combined braking or propulsion and cornering more closely. The online planner can penalise small violations when avoiding a collision. The paper describes these two decisions separately and supplies no numerical octagon facets or explicit mapping of each GripMap cell into the controller inequalities (pp. 12, 16–19).

## Assumptions

- **Quasi-steady limits.** The baseline envelope omits transient dynamics. The offline corrections rely on part of the tracking deviation recurring from lap to lap (pp. 11–14).
- **Local information.** The planner can assign smaller multipliers away from the racing line because of sparse data and possible debris. The team used lateral accelerations previously attained at comparable tyre temperatures and speeds to select conservative targets (pp. 12, 22–23).
- **Interaction model.** The planner uses a predicted opponent trajectory and speed-dependent elliptical proximity regions. The authors identify the dependence of another driver's response on the ego plan as a source of uncertainty (pp. 14–17, 25).

## Key Findings

| Evaluation | Conditions and results | Original evidence |
| --- | --- | --- |
| Competition platform | Eight teams competed at Yas Marina. The EAV24 was a modified Super Formula SF23 with a 550 hp engine, limited-slip differential and racing slicks. The final comprised four cars and seven racing laps after a rolling start. | pp. 2–3, §1.2 and Fig. 1 |
| Local limits | The colour scale for turns 6 and 7 spans $\theta=0.70$ to $1.00$. The authors doubled the illustrated lateral tracking offset for visibility. The scale describes the plotted multipliers. | p. 13, Fig. 5 |
| Fastest pre-qualification lap | The team reports lateral deviation below 1 m except in turn 3 at about 18 s, acceleration magnitudes around $20\,\mathrm{m\,s^{-2}}$ in each direction, peak speed near $70\,\mathrm{m\,s^{-1}}$ and yaw rates up to $0.9\,\mathrm{rad\,s^{-1}}$. The component peaks need not coincide. | pp. 18–19, Fig. 8 and §2.1.7 |
| Timed performance | The pre-qualification lap took 118.985 s and ranked second. After two months of testing the authors report a gap below 10% to professional driver Daniil Kvyat. | pp. 23–24, §§3–4 |
| Attack and defence | Earlier-than-predicted braking by the opponent led to a collision approaching turns 6 and 7. The team placed second in this event. | pp. 23–25, §§3–4 |
| Grand final | Starting third after time-trial problems, the team won with the decisive pass on the inside of turn 5. The authors attribute their cold-tyre pace to the map and temperature model. Figure 7 reconstructs the pass with illustrative costs. | pp. 16–17, 24, Fig. 7 and §3 |

## Limitations

**Attribution and reproducibility.** The race results describe the integrated system. The paper gives no isolated lap-time improvement for the octagonal constraint, GripMap or temperature model. It does not specify a temperature-to-limit equation, numerical slip threshold or per-cell identification algorithm. The authors describe real-time map generation as future work (pp. 11–12, 19, 22–25).

**Robustness.** Opponents in simulation ran variants of the same software, which the authors identify as a potential source of overfitting. A single predicted trajectory failed to cover the braking manoeuvre in the collision. Transient dynamics and recursive feasibility under uncertain interactions remain open issues (pp. 21, 23–26).

**Implication for the project.** A useful comparison would retain the calibrated map as a planning baseline and evaluate whether an online moving horizon estimator can identify deviations during warm-up or combined braking and cornering. Logging controller interventions and physical friction estimates separately would help distinguish limits imposed by tracking performance from changes in grip. The paper reports EKF vehicle state estimation and offline map refinement. The proposed friction MHE experiment extends that architecture (pp. 6, 11–12, 17–19, 22–25).

## Evidence and Page References

The following passages are from \cite{hoffmann2026}.

| Evidence | Preprint page and location | Supporting passage |
| --- | --- | --- |
| Test condition | [p. 2](../../literature/hoffmann2026.pdf#page=2), §1.2 | “Each session started on cold tires” |
| Calibration | [p. 11](../../literature/hoffmann2026.pdf#page=11), §2.1.3 | “track data, telemetry, and iterative post-run analyses” |
| Local planning | [p. 12](../../literature/hoffmann2026.pdf#page=12), §2.1.3 | “either penalized or discarded to maintain feasibility” |
| Controller | [p. 19](../../literature/hoffmann2026.pdf#page=19), §2.1.7 | “Switching to an octagonal representation” |
| Timed lap | [p. 23](../../literature/hoffmann2026.pdf#page=23), §3 | “118.985 s during the pre-qualification” |
| Map generation | [p. 25](../../literature/hoffmann2026.pdf#page=25), §4 | “The manual effort required to generate the grip map was significant.” |

## Related Concepts

- [[Concepts/Autonomous racing|Autonomous racing]] (pending)
- [[Concepts/Tube model predictive control|Tube model predictive control]] (pending)
- [[Concepts/Extended Kalman filtering|Extended Kalman filtering]] (pending)
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Track banking|Track banking]] (pending)
- [[Concepts/Friction and acceleration envelopes|Friction and acceleration envelopes]] (pending)

## Related Papers

- [[Papers/betz2023|Betz et al. (2023) — TUM Autonomous Motorsport at the Indy Autonomous Challenge]]
- [[Papers/bongard2026|Bongard et al. (2026) — Robust trajectory tracking on three-dimensional tracks]]
- [[Papers/berntorp2020|Berntorp et al. (2020) — Friction-adaptive nonlinear model predictive control]]
- [[Papers/kebbati2025|Kebbati et al. (2025) — Moving horizon state estimation for autonomous racing]]
