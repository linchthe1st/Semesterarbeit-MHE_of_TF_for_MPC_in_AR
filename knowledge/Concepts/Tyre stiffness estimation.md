---
type: concept
aliases: [Tire stiffness estimation, Cornering stiffness estimation, Longitudinal slip stiffness estimation]
tags: [tyre-dynamics, parameter-estimation]
status: unreviewed
---

# Tyre stiffness estimation

## Definition

Longitudinal slip stiffness and cornering stiffness describe the initial slopes of the longitudinal and lateral force curves under their respective pure-slip conditions. An estimator can fit these slopes directly or infer them from fitted force-curve parameters. The force may refer to a single tyre or a lumped axle. Its sign follows the chosen force and slip coordinates, and its magnitude depends on whether the force was normalised by load. \cite{berntorp2020} [pp. 715–717, Eqs. 19 and 26–27](../../literature/berntorp2020.pdf#page=12). \cite{choi2013} [p. 2907, Eqs. 1–4](../../literature/choi2013.pdf#page=2). Pacejka (2006) [pp. 173–177, §4.3.1](../../literature/pacejka2012.pdf#page=188).

## Mathematical Background

Using a convention with positive force slopes, a local pure-slip approximation at fixed load is $F_x\simeq K_x\kappa$ and $F_y\simeq K_\alpha\alpha$. For the unshifted Magic Formula $F(s)=D\sin[C\arctan(Bs-E(Bs-\arctan Bs))]$, direct differentiation gives

$$
\left.\frac{\partial F}{\partial s}\right|_{s=0}=BCD.
$$

Here $s$ is the slip input of the fitted curve, with Pacejka's lateral example using $\tan\alpha$. With a horizontal shift $S_H$, the derivative $BCD$ applies at $s=-S_H$. If $F$ is normalised by a fixed $F_z$, the dimensional slope is $F_zBCD$. Thus $B$ is a shape coefficient that contributes to stiffness, while the slope depends on a product. In Berntorp et al.'s lateral formula, the product is $\mu_i^y F_{z,i}C_i^yB_i^y$. In the sine surrogate used by Ha Ngoune et al., the slope is $\eta_{y,i}B_iF_{z,i}$, and $B_i$ is held fixed. Pacejka (2006) [pp. 173–177, Eqs. 4.49–4.56](../../literature/pacejka2012.pdf#page=188). \cite{berntorp2020} [p. 717, Eqs. 26–27](../../literature/berntorp2020.pdf#page=14). \cite{ngoune2026} [PDF p. 3, Eqs. 7–9](../../literature/ngoune2026.pdf#page=3).

## Assumptions

- Direct slope estimation requires nonzero slip within the approximately linear region and usable force information. Berntorp et al. estimate state and stiffness jointly from wheel-speed, steering and inertial measurements and restrict their stiffness update to suitable manoeuvres. \cite{berntorp2020} [pp. 715–716, §4 and Remark 4.1](../../literature/berntorp2020.pdf#page=12).
- A slope estimated across changing load, camber or surface conditions is conditional on those data and on the chosen model. Pacejka gives a load- and camber-dependent cornering stiffness. Acosta et al. review changes due to tyre and surface conditions, including compliance of loose or deformable surfaces. Pacejka (2006) [pp. 176–177, Eq. 4.56](../../literature/pacejka2012.pdf#page=191). \cite{acosta2017} [pp. 15–18, §3.1](../../literature/acosta2017.pdf#page=15).

## Advantages

Berntorp et al. use a particle-filter stiffness estimate to select a complete model from a calibrated surface library, allowing an update during moderate driving. Choi et al. instead jointly fit longitudinal stiffness, cornering stiffness and friction from reconstructed forces and slips using a combined-slip brush model and linearised recursive least squares. Malvezzi et al. fit axle-level nonlinear curves in a radar-aided MHE, from which a local slope can be derived. \cite{berntorp2020} [pp. 715–717, §§4–5](../../literature/berntorp2020.pdf#page=12). \cite{choi2013} [pp. 2907 and 2911–2913, §§II and IV](../../literature/choi2013.pdf#page=6). \cite{malvezzi2026} [PDF pp. 5 and 7–8, Eqs. 31–32 and Figs. 7 and 10](../../literature/malvezzi2026.pdf#page=5).

## Limitations

The initial slope identifies a product in the small-slip Magic Formula. Separate peak, shape and stiffness factors require additional information. Berntorp et al. explicitly describe a non-unique correspondence between slope and peak friction, while Acosta et al. find substantial overlap in reported initial slopes on some rigid surfaces. Their findings qualify, rather than contradict, the use of stiffness to choose between distinct curves in a calibrated library. A fixed-shape sine model links amplitude and slope by construction, while the brush model considered by Choi et al. allows friction and stiffness to affect different orders of the force expansion. These are differences in parameterisation. \cite{berntorp2020} [p. 717, §5](../../literature/berntorp2020.pdf#page=14). \cite{acosta2017} [pp. 15–18, §3.1 and Table 2](../../literature/acosta2017.pdf#page=15). \cite{ngoune2026} [PDF p. 3, Eqs. 7–9](../../literature/ngoune2026.pdf#page=3). \cite{choi2013} [p. 2907, Eqs. 1–2 and accompanying definitions](../../literature/choi2013.pdf#page=2).

## Applications

**Project interpretation.** Treat slope adaptation for local force prediction and peak estimation for the controller's force limits as separate validation targets. Compare fitted axle slopes at comparable loads and test the peak against independent evidence from samples with enough nonlinear force response. The on-track velocities used to evaluate the radar-aided estimator give an independent reference for velocity, while the peak-force comparison uses simulated surface friction. \cite{berntorp2020} [p. 717](../../literature/berntorp2020.pdf#page=14). \cite{malvezzi2026} [PDF pp. 7–9, §§VIII.C and IX](../../literature/malvezzi2026.pdf#page=7).

## Supporting Literature

- [[Books/pacejka2012/04-magic-formula|Magic Formula model description]], [[Books/pacejka2012/01-planar-vehicle-dynamics|Planar vehicle dynamics]] and [[Books/pacejka2012/03-combined-slip-brush-model|Combined-slip brush model]]. These page references belong to the supplied 2006 second edition. The repository key **pacejka2012** describes the 2012 publication.
- Stiffness fits, force-capacity relationships and reviews: [[Papers/berntorp2020]], [[Papers/choi2013]], [[Papers/acosta2017]], [[Papers/khaleghian2017]], [[Papers/kebbati2023]], [[Papers/stano2023]], [[Papers/vaskov2024]], [[Papers/ngoune2026]], [[Papers/malvezzi2026]] and [[Papers/nguyen2026]].

## Related Concepts

- [[Concepts/Tyre slip|Tyre slip]] supplies the independent variable and fixes the slope's interpretation.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] separates the shape and force-scale factors that contribute to the initial slope.
- [[Concepts/Observability and identifiability|Observability and identifiability]] explains how multiple parameter vectors can fit small-slip data equally well.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] distinguishes a local slope from evidence about the maximum available force.

## Open Questions

- At comparable loads, can the project's measurements distinguish changes in cornering stiffness caused by pressure and temperature from changes associated with the road surface?
- Which tyre model and data coverage permit separate estimates of slope and peak for the intended racing platform?
