---
type: concept
aliases: [Magic Formula, Pacejka tyre model, Pacejka tire model, MF tyre model]
tags: [tyre-dynamics, vehicle-modelling]
status: unreviewed
---

# Pacejka Magic Formula

## Definition

The Magic Formula is a semi-empirical family of functions fitted to tyre force or moment data as a function of slip. The parameters specify the local slope, amplitude and shape of the curve and can vary with operating conditions such as normal load and camber. Simplified versions retain different subsets of these parameters. [Pacejka, 2006, pp. 173–177, §4.3.1](../../literature/pacejka2012.pdf#page=188). \cite{acosta2017,malvezzi2026} (Acosta et al., pp. 10–11, Eqs. 16–20. Malvezzi et al., PDF p. 5, Eqs. 27–32.)

## Mathematical Background

For fixed normal load and camber, the original sine form is

$$
Y(X)=D\sin\!\left(C\arctan\!\left[Bx-E(Bx-\arctan(Bx))\right]\right)+S_V,\qquad x=X+S_H.
$$

In the book, $X$ is longitudinal slip ratio $\kappa$ or $\tan\alpha$ for slip angle $\alpha$, and $Y$ can be force. $B$ is the stiffness factor, $C$ the shape factor, $D$ the amplitude or peak factor, $E$ the curvature factor, and $S_H,S_V$ the horizontal and vertical offsets. The derivative at the shifted origin $X=-S_H$ is $BCD$, obtained by differentiating the sine form. A normalised-force formulation such as Malvezzi et al.'s multiplies the curve by $F_z$, so its shifted-origin force slope is $F_zBCD$ in the paper's slip-angle coordinate. [Pacejka, 2006, pp. 173–174, Eqs. 4.49–4.54 and Fig. 4.9](../../literature/pacejka2012.pdf#page=188). \cite{malvezzi2026} (PDF p. 5, Eqs. 27–32.)

The book describes a coupled lateral force $F_y=G_{y\kappa}F_{y0}+S_{Vy\kappa}$, with pure lateral force $F_{y0}$ and

$$
G_{y\kappa}=
\frac{\cos[C_{y\kappa}\arctan(B_{y\kappa}(\kappa+S_{Hy\kappa}))]}
     {\cos[C_{y\kappa}\arctan(B_{y\kappa}S_{Hy\kappa})]}.
$$

The coefficients $B_{y\kappa}$ and $C_{y\kappa}$ set the weighting shape, $S_{Hy\kappa}$ is its horizontal shift and $S_{Vy\kappa}$ is a lateral-force offset induced by longitudinal slip. The normalisation gives $G_{y\kappa}=1$ at $\kappa=0$ where $S_{Vy\kappa}=0$, recovering pure lateral slip. [Pacejka, 2006, pp. 179–180, Eqs. 4.65–4.69](../../literature/pacejka2012.pdf#page=194).

## Assumptions

- Force and moment curves depend on the slip, sign and load conventions used during fitting. Malvezzi et al. use $\alpha$ directly as the lateral argument and scale by a load model with downforce and longitudinal transfer. Nguyen et al. also use $\alpha$, with a reduced lateral sine–arctangent form $D_j\sin(C_j\arctan(B_j\alpha_j))$. [Pacejka, 2006, pp. 173–177](../../literature/pacejka2012.pdf#page=188). \cite{malvezzi2026,nguyen2026} (Malvezzi et al., PDF p. 5, Eqs. 25–32. Nguyen et al., PDF pp. 2–3, Eqs. 2–6.)
- The book's curves in §4.3.1 describe steady-state forces. Model use where tyre relaxation or large combined slip matters requires evidence beyond the pure-slip fit. [Pacejka, 2006, p. 22, Eq. 1.41, and pp. 179–183](../../literature/pacejka2012.pdf#page=37).

## Advantages

The parametric curve represents nonlinear force changes and a fitted amplitude using a small set of coefficients. Its reduced forms can be embedded in prediction and estimation. Berntorp et al. exploit a small-slip stiffness estimate and a model library to select a nonlinear curve. Bongard et al. use a simplified load-dependent, combined-slip Magic Formula to represent axle forces on three-dimensional tracks. \cite{berntorp2020,bongard2026} (Berntorp et al., pp. 709–712 and 716–718, §§2–3 and 5. Bongard et al., pp. 3231–3234, §§II-A–B.)

## Limitations

**Derivation.** For data concentrated near the shifted origin, the first-order term constrains $BCD$ and gives limited information for separating the factors. Sui and Johansen report weak individual observability of $B$ and $E$ on the simulated snow curve, which has no distinct peak. Acosta et al.'s rigid-surface example similarly shows a low-slip region with nearly identical slopes at two peak coefficients. Predicting forces beyond observed slip requires calibration or further modelling. [Pacejka, 2006, pp. 173–174 and 182](../../literature/pacejka2012.pdf#page=188). \cite{sui2010,acosta2017} (Sui and Johansen, pp. 1382–1384, Figs. 4–6. Acosta et al., pp. 15–16, Fig. 11.)

## Applications

- **Tyre parameters in estimation.** Sui and Johansen fit a braking friction curve scaled by $\theta$. Zanon et al. fit a shared $\mu$ in a combined-slip map. Malvezzi et al. use lateral curves with offsets and interpret $D$ as a grip indicator. Nguyen et al. fit reduced lateral curves from rolling measured-state increments. \cite{sui2010,zanon2013,malvezzi2026,nguyen2026} (Sui and Johansen, pp. 1380–1383. Zanon et al., pp. 4131–4133. Malvezzi et al., PDF pp. 5 and 7. Nguyen et al., PDF pp. 2–3.)
- **Vehicle prediction.** Bongard et al. and Raji et al. use Magic Formula-based nonlinear vehicle models for racing control. Kebbati et al. use nonlinear tyre forces in their simulated vehicle model to evaluate a reduced prediction and estimation model. \cite{bongard2026,raji2026,kebbati2025} (Bongard et al., pp. 3231–3234. Raji et al., PDF pp. 3–4. Kebbati et al., manuscript pp. 3–5.)
- **Project interpretation.** Matching the force normalisation and slip convention between estimator and controller is necessary before transferring fit coefficients. A peak factor can be interpreted as a friction coefficient only when the model is normalised consistently, the relevant peak is represented and any offsets are accounted for. [Pacejka, 2006, pp. 173–174](../../literature/pacejka2012.pdf#page=188). \cite{sui2010,malvezzi2026} (Sui and Johansen, pp. 1380 and 1383. Malvezzi et al., PDF pp. 5 and 7.)

## Supporting Literature

- [[Books/pacejka2012/04-magic-formula|Pacejka, Magic Formula model description]], [[Books/pacejka2012/03-combined-slip-brush-model|combined-slip brush model]] and [[Books/pacejka2012/01-planar-vehicle-dynamics|planar vehicle dynamics]]. The [indexed PDF title and copyright pages](../../literature/pacejka2012.pdf#page=4) identify the 2006 second edition. The existing BibTeX key **pacejka2012** describes the 2012 publication. The 2006 page references require a matching bibliographic entry before insertion into LaTeX.
- [[Papers/acosta2017]], [[Papers/khaleghian2017]], [[Papers/kebbati2023]], [[Papers/stano2023]], [[Papers/berntorp2020]], [[Papers/vaskov2024]], [[Papers/bongard2026]], [[Papers/raji2026]], [[Papers/sui2010]], [[Papers/zanon2013]], [[Papers/kebbati2025]], [[Papers/malvezzi2026]] and [[Papers/nguyen2026]]. [[Papers/ngoune2026]] evaluates a reduced sine-saturation surrogate and uses Pacejka fits in a curve comparison (PDF pp. 3 and 6, Fig. 4).
- **Agreement and scope.** The sources agree on the utility of a nonlinear force curve. The apparent difference between using stiffness to select a full curve and fitting multiple coefficients online follows from the model library used by Berntorp et al., the available measurements and the range of sampled slips. The reviewed results provide no common-data comparison of parameter identifiability. \cite{berntorp2020,sui2010,malvezzi2026} (Berntorp et al., pp. 716–718. Sui and Johansen, pp. 1382–1384. Malvezzi et al., PDF pp. 6–9.)

## Related Concepts

- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]] distinguishes a fitted curve amplitude from an independently established peak.
- [[Concepts/Moving horizon estimation|Moving horizon estimation]] fits selected coefficients using data on a bounded window.
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]] evaluates how the fitted force law affects predicted motion and constraint feasibility.
- **Pending** Combined slip addresses simultaneous force demands. Tyre stiffness estimation examines the local derivative. Transient tyre dynamics addresses the lag between changes in slip and the corresponding force response.

## Open Questions

- **Project evidence gap.** The examined studies provide no common calibration dataset for the intended racing tyre covering load, temperature, combined slip and transient response. The appropriate coefficient subset and extrapolation error for the project remain unverified. [Pacejka, 2006, pp. 176–182](../../literature/pacejka2012.pdf#page=191). \cite{malvezzi2026,bongard2026} (Malvezzi et al., PDF pp. 7–9. Bongard et al., pp. 3235–3236.)
