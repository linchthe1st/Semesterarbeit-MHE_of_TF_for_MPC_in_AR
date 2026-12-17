---
type: concept
aliases: [Combined tyre slip, Combined tire slip, Longitudinal-lateral tyre force coupling]
tags: [tyre-dynamics, vehicle-modelling, predictive-control]
status: unreviewed
---

# Combined slip

## Definition

Combined slip occurs when a tyre has simultaneous longitudinal and lateral slip, such as in braking or acceleration while cornering. The two force components share the contact patch's traction capacity. A force law describes how the components vary with slips and load. A friction or acceleration envelope used by a controller describes the feasible force or acceleration combinations at the modelled operating point. Pacejka (2006) [pp. 104–109, §3.2.3](../../literature/pacejka2012.pdf#page=119). \cite{choi2013} [p. 2907, §II and Fig. 3](../../literature/choi2013.pdf#page=2). \cite{bongard2026} [p. 3233, Eqs. 20–22](../../literature/bongard2026.pdf#page=4).

## Mathematical Background

In the steady-state isotropic brush model, with the book's practical slips $\kappa$ and $\alpha$ and positive rolling speed, the theoretical slip vector is $\boldsymbol\sigma=[\kappa,\tan\alpha]^\top/(1+\kappa)$. For $\sigma=\|\boldsymbol\sigma\|$, contact half-length $a$, tread stiffness per unit contact length $c_p$, normal load $F_z$ and common friction coefficient $\mu$, let $\theta=2c_pa^2/(3\mu F_z)$. Then

$$
F(\sigma)=
\begin{cases}
\mu F_z[1-(1-\theta\sigma)^3], & 0\le \sigma\le 1/\theta,\\
\mu F_z, & \sigma>1/\theta,
\end{cases}
\qquad
\boldsymbol F=F(\sigma)\boldsymbol\sigma/\sigma \quad(\sigma>0).
$$

The force is zero at $\sigma=0$. The saturation magnitude gives a circular envelope in this isotropic model. Choi et al. use a related brush law with distinct stiffnesses $C_x,C_\alpha$. Their unsaturated resultant is $f=\sqrt{(C_x\kappa/(1+\kappa))^2+(C_\alpha\tan\alpha/(1+\kappa))^2}$, and the magnitude follows $f-f^2/(3\mu F_z)+f^3/(27\mu^2F_z^2)$ up to $f=3\mu F_z$, then saturates at $\mu F_z$. Their component force signs follow Eqs. 1–2. Pacejka (2006) [pp. 105–108, Eqs. 3.32–3.50](../../literature/pacejka2012.pdf#page=120). \cite{choi2013} [p. 2907, Eqs. 1–2](../../literature/choi2013.pdf#page=2).

For the semi-empirical Magic Formula, Pacejka gives $F_y=G_{y\kappa}F_{y0}+S_{Vy\kappa}$, with $G_{y\kappa}=1$ and $S_{Vy\kappa}=0$ at zero longitudinal slip so that the pure lateral force $F_{y0}$ is recovered. Bongard et al. apply the simpler weighting $G_{y\kappa,i}=\cos[\arctan(C_{Gy,i}F_{x,i})]$ to their lateral axle force and compute longitudinal force from throttle, braking and rolling resistance. Pacejka (2006) [pp. 179–180, Eqs. 4.64–4.69](../../literature/pacejka2012.pdf#page=194). \cite{bongard2026} [p. 3233, Eqs. 12–13 and 18–21](../../literature/bongard2026.pdf#page=4).

## Assumptions

- The analytical brush derivation assumes steady state, parabolic contact pressure, equal longitudinal and lateral tread stiffness, and a common constant $\mu$. Its rolling-speed normalisation requires a separate limiting treatment for a locked wheel. Pacejka (2006) [pp. 104–108, §3.2.3](../../literature/pacejka2012.pdf#page=119).
- Berntorp et al. reduce the lateral force through a friction-ellipse approximation while keeping the longitudinal force independent of lateral slip. Bongard et al. also model longitudinal-to-lateral coupling directly, with load transfer entering their lateral prediction separately. These approximations omit the reciprocal coupling captured in the formulations of Pacejka and Choi et al. \cite{berntorp2020} [p. 709, Eq. 5](../../literature/berntorp2020.pdf#page=6). \cite{bongard2026} [p. 3233, Eqs. 12–21](../../literature/bongard2026.pdf#page=4). \cite{choi2013} [p. 2907, Eqs. 1–2](../../literature/choi2013.pdf#page=2).

## Advantages

Accounting for coupling represents the reduction in lateral force during braking or propulsion and lets a friction estimator use both longitudinal and lateral force information. Choi et al. report pre-saturation friction estimation in their simulated tests, including a split-friction case. Their results describe the investigated manoeuvres and force reconstruction method. \cite{choi2013} [pp. 2906–2907 and 2913–2917, abstract and §§V–VI](../../literature/choi2013.pdf#page=1).

## Limitations

**Derivation for this note.** With fixed stiffness, load and slip, the friction-dependent terms of Choi et al.'s unsaturated force magnitude start at order $f^2$. Simultaneous slip at very small amplitudes can therefore still give weak friction sensitivity. Malvezzi et al. attribute the lateral-force discrepancy in their hot-lap simulation primarily to omitting the limited-slip differential's effect on the reconstructed forces. They identify neglected longitudinal effects as a smaller contribution that can still matter under combined slip. The sources agree on the need to represent coupling where it is appreciable. Their models use different assumptions about force direction, stiffness and reciprocity. \cite{choi2013} [p. 2907, Eqs. 1–2](../../literature/choi2013.pdf#page=2). \cite{malvezzi2026} [PDF pp. 7–8, Fig. 8 and §VIII](../../literature/malvezzi2026.pdf#page=7).

## Applications

Racing controllers can enforce combined-acceleration limits in addition to using a force model. Bongard et al. use polygonal acceleration inequalities in their MPC, and Hoffmann et al. describe using an octagonal acceleration region in the tracking controller. **Project interpretation.** In brake-in-turn and power-on exit tests, assess both the estimated force trade-off and the effect of this estimate on the controller's feasible acceleration region. Mapping an axle-level force law to the vehicle-level envelope requires accounting for tyre loads and how forces are distributed. \cite{bongard2026} [p. 3233, Eqs. 14–22](../../literature/bongard2026.pdf#page=4). \cite{hoffmann2026} [PDF pp. 17–19, §2.1.7](../../literature/hoffmann2026.pdf#page=17).

## Supporting Literature

- [[Books/pacejka2012/03-combined-slip-brush-model|Combined-slip brush model]] and [[Books/pacejka2012/04-magic-formula|Magic Formula model description]]. These page references belong to the supplied 2006 second edition. The repository key **pacejka2012** describes the 2012 publication.
- Force models and estimators: [[Papers/choi2013]], [[Papers/zanon2013]], [[Papers/berntorp2020]], [[Papers/malvezzi2026]], [[Papers/khaleghian2017]], [[Papers/acosta2017]], [[Papers/liu2025]] and [[Papers/kebbati2023]].
- Racing prediction and envelopes: [[Papers/bongard2026]], [[Papers/hoffmann2026]], [[Papers/raji2026]], [[Papers/betz2022]] and [[Papers/betz2023]].

## Related Concepts

- [[Concepts/Tyre slip|Tyre slip]] defines the longitudinal and lateral inputs and their sign conventions.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] uses weighting functions to extend pure-slip curves.
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]] is affected by the operating slip range and assumed force coupling.
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] uses force changes to infer the capacity of the shared contact patch.
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]] combines a force model for prediction with feasibility constraints for its planned manoeuvre.

## Open Questions

- What is the effect of reciprocal coupling on the estimated friction and NMPC predictions relative to a longitudinal-to-lateral approximation on the chosen vehicle?
- Which measured combined-slip manoeuvres can separate changing grip from load transfer, actuator effects and differential behaviour?
