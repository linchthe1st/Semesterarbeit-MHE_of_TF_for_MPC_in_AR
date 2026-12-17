---
type: concept
aliases: [Tire slip, Slip ratio, Longitudinal slip, Slip angle, Tyre sideslip angle]
tags: [tyre-dynamics, vehicle-modelling]
status: unreviewed
---

# Tyre slip

## Definition

Longitudinal slip describes the relative motion produced when the circumferential speed associated with wheel rotation differs from forward travel. The tyre slip angle describes the deviation between the tyre heading and its local velocity direction. Both are defined in the tyre or contact frame. Vehicle body sideslip describes the velocity direction at the vehicle reference point and can differ from either axle's tyre slip angle. Pacejka (2006) [pp. 66–69, §2.2](../../literature/pacejka2012.pdf#page=81). \cite{zanon2013} [p. 4131, Fig. 1 and §II.B](../../literature/zanon2013.pdf#page=2). \cite{bongard2026} [p. 3233, Eqs. 18–19 and preceding discussion](../../literature/bongard2026.pdf#page=4).

## Mathematical Background

For forward motion on a flat road under Pacejka's simplified wheel-centre assumptions, let $V_{x,w},V_{y,w}$ be velocity components in the wheel frame, $r_e$ be the effective rolling radius and $\Omega$ be the spin rate. Pacejka's driving-positive convention gives

$$
\kappa=\frac{r_e\Omega-V_{x,w}}{V_{x,w}},\qquad
\tan\alpha=-\frac{V_{y,w}}{V_{x,w}},\qquad V_{x,w}>0.
$$

The ratio is zero at free rolling in this reference definition and $-1$ at wheel lock. Choi et al. use the same longitudinal sign with the velocity along each wheel's heading. Sui and Johansen define braking-positive slip $\lambda=(v-r\omega)/v$. With the same wheel velocity and radius, this is $-\kappa$. Pacejka (2006) [pp. 66–69, Eqs. 2.2–2.5 and 2.9–2.14](../../literature/pacejka2012.pdf#page=81). \cite{choi2013} [p. 2907, Eq. 3](../../literature/choi2013.pdf#page=2). \cite{sui2010} [p. 1380, Eq. 3](../../literature/sui2010.pdf#page=2).

In the front-steered single-track convention of Ha Ngoune et al., with body velocities $v_x,v_y$, yaw rate $r$, front steer $\delta$ and axle distances $l_f,l_r$,

$$
\alpha_f=\delta-\arctan\frac{v_y+l_fr}{v_x},\qquad
\alpha_r=-\arctan\frac{v_y-l_rr}{v_x}.
$$

Malvezzi et al. define the negative of these two angle expressions and fit their lateral force model using their own convention. Choi et al. give the corresponding steer-minus-velocity-angle expressions with individual steering angles, and Zanon et al. define slip for each of the four wheels in their estimator. Preserve each angle convention with its original force equation. \cite{ngoune2026} [PDF p. 3, Eq. 6](../../literature/ngoune2026.pdf#page=3). \cite{malvezzi2026} [PDF p. 5, Eqs. 25–26 and 30–32](../../literature/malvezzi2026.pdf#page=5). \cite{choi2013} [p. 2907, Eq. 4](../../literature/choi2013.pdf#page=2). \cite{zanon2013} [p. 4131, §II.B](../../literature/zanon2013.pdf#page=2).

## Assumptions

- The displayed wheel-centre formulas omit camber and turn-slip corrections. Pacejka distinguishes velocity at the wheel centre from contact-centre velocity in the general formulation. A single-track representation also aggregates each axle and uses a common axle velocity. Pacejka (2006) [pp. 67–69, §2.2](../../literature/pacejka2012.pdf#page=82). \cite{ngoune2026} [PDF pp. 2–3, §III](../../literature/ngoune2026.pdf#page=2).
- These are kinematic inputs. Berntorp et al. additionally use a first-order relaxation law for the prediction variable $\alpha_i$, driven by the kinematic angle, so the two angles agree in the steady limit. \cite{berntorp2020} [p. 709, Eq. 6](../../literature/berntorp2020.pdf#page=6).

## Advantages

Wheel-frame slip variables express driving, braking and cornering in terms of wheel and vehicle motion and serve as inputs to pure-slip and combined-slip force models. Slip reconstructions can enable estimation from measured wheel speeds and estimated body motion without dedicated tyre-force sensors. Pacejka (2006) [pp. 67–69](../../literature/pacejka2012.pdf#page=82). \cite{choi2013} [pp. 2907–2908, §II](../../literature/choi2013.pdf#page=2).

## Limitations

Longitudinal-speed normalisation is ill-conditioned near zero forward speed, and slip reconstruction depends on the rolling radius and reference velocity. Acosta et al. describe loss of a reliable wheel-speed-based velocity reference when all wheels slip. Malvezzi et al. gate their lateral-force residual by speed, partly to avoid the low-speed angle singularity. When the vehicle runs nearly straight without wheel torque, the lack of slip can reduce the information available about grip in the model used by Zanon et al. \cite{acosta2017} [pp. 15 and 30](../../literature/acosta2017.pdf#page=15). \cite{malvezzi2026} [PDF p. 5, §VII](../../literature/malvezzi2026.pdf#page=5). \cite{zanon2013} [p. 4135, §IV](../../literature/zanon2013.pdf#page=6).

## Applications

**Project interpretation.** Define the sign, rolling radius, reference frame and low-speed treatment at the interface between estimation and control. Preserve the distinction between measured wheel speeds, inferred kinematic slip and a dynamic tyre-model slip state when comparing logs. \cite{zanon2013} [p. 4131](../../literature/zanon2013.pdf#page=2). \cite{berntorp2020} [p. 709, Eqs. 6–7](../../literature/berntorp2020.pdf#page=6). \cite{malvezzi2026} [PDF p. 5](../../literature/malvezzi2026.pdf#page=5).

## Supporting Literature

- [[Books/pacejka2012/Overview#Chapter structure and extraction status|Pacejka, Chapter 2]], [[Books/pacejka2012/01-planar-vehicle-dynamics|Planar vehicle dynamics]] and [[Books/pacejka2012/03-combined-slip-brush-model|Combined-slip brush model]]. These page references belong to the supplied 2006 second edition. The repository key **pacejka2012** describes the 2012 publication.
- Kinematics, sign conventions and their uses: [[Papers/choi2013]], [[Papers/sui2010]], [[Papers/zanon2013]], [[Papers/berntorp2020]], [[Papers/ngoune2026]], [[Papers/malvezzi2026]], [[Papers/bongard2026]], [[Papers/kebbati2023]], [[Papers/kebbati2025]], [[Papers/nguyen2026]] and [[Papers/raji2026]]. [[Papers/acosta2017]] reviews limitations in estimating slip.

## Related Concepts

- [[Concepts/Combined slip|Combined slip]] models the simultaneous effect of longitudinal and lateral slip on tyre forces.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] uses longitudinal slip or lateral angle in its pure-slip force law.
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]] measures the sensitivity of force to slip in a defined operating region.
- [[Concepts/Observability and identifiability|Observability and identifiability]] connects the slip present in the data to the information available for a force-parameter estimate.

## Open Questions

- How sensitive are inferred longitudinal slip and tyre-force capacity to rolling radius, wheel-speed errors and velocity bias over a racing stint?
- Do the available sampling and manoeuvres support a transient slip state, and which low-speed treatment preserves consistent behaviour across the estimator and controller?
