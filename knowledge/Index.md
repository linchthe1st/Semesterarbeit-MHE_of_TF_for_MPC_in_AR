# Knowledge index

The concept map draws on 22 paper notes and eight book notes. Ten concept notes are drafted and marked unreviewed. Sixteen pending concepts are listed with sources for further extraction. The drafted notes give formulations, source locations and open questions.

## Estimation and identification

### Drafted concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation (MHE)]] covers state and parameter estimation over a sliding window.
- [[Concepts/Arrival cost|Arrival cost]] covers boundary weighting for information outside the estimation horizon.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] covers grip potential and tyre–road adhesion coefficient (TRAC) estimation. The note distinguishes peak capacity, used friction and effective force scales.
- [[Concepts/Observability and identifiability|Observability and identifiability]] covers state reconstruction, parameter identifiability and the excitation provided by a data window.
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]] covers longitudinal slip stiffness and cornering stiffness, including their relationship to the fitted tyre-force curve.
- [[Concepts/State constraints|State constraints]] covers hard bounds, trajectory feasibility and stability conditions in constrained MHE.

### Pending concepts

| Concept | Entry points |
| --- | --- |
| Extended Kalman filtering (EKF) | [[Papers/haseltine2005]], [[Papers/rao2000]], [[Papers/hoffmann2026]] |
| Particle filtering | [[Papers/berntorp2020]], [[Papers/vaskov2024]] |
| Recursive least squares (RLS) | [[Papers/choi2013]], [[Papers/kebbati2023]], [[Papers/khaleghian2017]] |
| Gaussian process regression | [[Papers/vaskov2024]], [[Papers/kebbati2025]], [[Papers/stano2023]] |

## Tyre and vehicle dynamics

### Drafted concepts

- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] covers pure- and combined-slip parameterisations and their application to prediction and estimation.
- [[Concepts/Tyre slip|Tyre slip]] covers longitudinal slip ratio, tyre slip angle and their coordinate and sign conventions.
- [[Concepts/Combined slip|Combined slip]] covers the coupling of longitudinal and lateral tyre forces and its use in estimation and racing control.

### Pending concepts

| Concept | Entry points |
| --- | --- |
| Tyre self-aligning torque and pneumatic trail | [[Papers/acosta2017]], [[Papers/khaleghian2017]], [[Books/pacejka2012/04-magic-formula|Aligning torque]] |
| Transient tyre dynamics and relaxation length | [[Books/pacejka2012/01-planar-vehicle-dynamics|Planar vehicle dynamics]], [[Books/pacejka2012/Overview#Chapter structure and extraction status|Pacejka, Ch. 7]], [[Papers/berntorp2020]], [[Papers/betz2023]], [[Papers/bongard2026]] |
| Vehicle dynamics (including planar and bicycle models) | [[Books/pacejka2012/01-planar-vehicle-dynamics|Planar vehicle dynamics]], [[Papers/kebbati2023]], [[Papers/berntorp2020]], [[Papers/zanon2013]], [[Papers/wang2022]] |
| Load transfer and normal-load estimation | [[Books/pacejka2012/01-planar-vehicle-dynamics|Roll-coupled planar equations]], [[Papers/zanon2013]], [[Papers/bongard2026]], [[Papers/malvezzi2026]] |
| Track banking and three-dimensional track geometry | [[Papers/betz2023]], [[Papers/bongard2026]], [[Papers/hoffmann2026]] |

## Predictive control and autonomous racing

### Drafted concept

- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control (NMPC)]] covers receding-horizon tracking and friction adaptation, including the use of model and estimate uncertainty.

### Pending concepts

| Concept | Entry points |
| --- | --- |
| Model predictive control (MPC) | [[Papers/stano2023]], [[Papers/kebbati2023]], [[Books/rawlings2017/Overview#Chapter structure and extraction status|Rawlings et al., Chs. 1–2]] |
| Model predictive contouring control (MPCC) | [[Papers/nguyen2026]], [[Papers/kebbati2023]], [[Papers/betz2022]] |
| Stochastic model predictive control | [[Papers/vaskov2024]], [[Books/rawlings2017/Overview#Chapter structure and extraction status|Rawlings et al., Ch. 3]] |
| Tube model predictive control | [[Papers/betz2023]], [[Papers/bongard2026]], [[Books/rawlings2017/Overview#Chapter structure and extraction status|Rawlings et al., Ch. 3]] |
| Friction and acceleration envelopes | [[Papers/hoffmann2026]], [[Papers/betz2023]], [[Papers/bongard2026]], [[Papers/raji2026]] |
| Real-time iteration (RTI) | [[Papers/zanon2013]], [[Papers/bongard2026]], [[Papers/berntorp2020]] |
| Autonomous racing architecture | [[Papers/betz2022]], [[Papers/betz2023]], [[Papers/hoffmann2026]], [[Papers/raji2026]] |

## Books

- [[Books/rawlings2017/Overview|Rawlings, Mayne and Diehl, Model Predictive Control]] links the three extracted book sections on arrival cost, constraints and estimator–controller coupling.
- [[Books/pacejka2012/Overview|Pacejka, Tyre and Vehicle Dynamics]] links the three extracted book sections on planar dynamics, combined slip and the Magic Formula. The supplied PDF is the 2006 second edition and requires a matching bibliographic entry for LaTeX citation.
