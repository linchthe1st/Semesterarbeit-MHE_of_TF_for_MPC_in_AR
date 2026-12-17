---
type: concept
aliases: [Tire-road friction estimation, road friction virtual sensing, tyre-road adhesion coefficient estimation, grip estimation, TRAC estimation]
tags: [tyre-dynamics, parameter-estimation]
status: unreviewed
---

# Tyre-road friction estimation

## Definition

Tyre–road friction estimation infers the available force capacity at the contact patch from measurements or calibrated proxies. The target may be a peak coefficient, a direction-dependent force–slip curve or an effective force scale in a specified model. Acosta et al. use *road grip potential* for available grip. Liu et al. use *tire-road adhesion coefficient* (TRAC) to characterise maximum adhesion capacity. Instantaneous force utilisation and tyre stiffness describe operating-point quantities that can inform the estimation. \cite{acosta2017,khaleghian2017,liu2025} (Acosta et al., pp. 2 and 10–11. Khaleghian et al., p. 124, Fig. 1. Liu et al., p. 12820, §II.A.)

## Mathematical Background

For normal load $F_z>0$, longitudinal and lateral forces $F_x,F_y$ and pure longitudinal slip $s_x$, an illustration at fixed load and tyre condition is

$$
\mu_x=\frac{F_x}{F_z},\qquad \mu_y=\frac{F_y}{F_z},\qquad
\mu_{x,\max}=\max_{s_x}\left|\frac{F_{x0}(s_x)}{F_z}\right|.
$$

$F_{x0}$ denotes the pure-longitudinal force curve. In combined slip, normalised force components depend on both slip variables. A single $\mu_{\max}$ can parameterise capacity under a specified isotropic contact model. The combined-slip brush model in the supplied Pacejka edition gives resultant saturation at $\mu F_z$ with isotropic tread stiffness and a common friction coefficient. \cite{acosta2017,khaleghian2017} (Acosta et al., pp. 10–11, Eqs. 16–20. Khaleghian et al., pp. 124 and 136–137. [Pacejka, 2006, pp. 104–108, Eqs. 3.28–3.50](../../literature/pacejka2012.pdf#page=119).)

**Derivation.** On the positive, low-slip branch of the brush model reviewed by Acosta et al., $\sigma_x=s_x/(1+s_x)$ and $\theta_x=K/(3\mu_{\max}F_z)$, with $K$ the model's stiffness term. The leading term is $F_x\simeq 3F_z\mu_{\max}\theta_x\sigma_x\simeq Ks_x$. Under fixed $K$, the peak coefficient cancels at first order. This calculation explains why fitting the initial slope can leave capacity weakly identified. \cite{acosta2017} (pp. 10–11, Eqs. 21–24, and p. 15, Fig. 11.)

## Assumptions

- Dynamics-based estimation depends on informative slip, an applicable force law and reasonably constrained load, slip and force reconstruction errors. Wheel-radius error can distort longitudinal slip. Zanon et al. identify loss of sensitivity on unexcited straights, and Choi et al. find stronger excitation is required as more parameters are fitted. \cite{khaleghian2017,zanon2013,choi2013} (Khaleghian et al., p. 128. Zanon et al., pp. 4133–4134. Choi et al., pp. 2912–2915, Figs. 7–9.)
- A stiffness-based inference relies on an empirical calibration, a tyre-model library or additional measurements. Berntorp et al. select a nonlinear model from a predetermined library and explicitly discuss the nonunique relation between tyre stiffness and peak friction. Liu et al. describe information from road appearance and exteroceptive sensing as further inputs. \cite{berntorp2020,liu2025} (Berntorp et al., pp. 716–718, §5. Liu et al., pp. 12820–12822 and 12827.)

## Advantages

Force-based estimation can use measured responses during informative manoeuvres and update the force model presented to a controller. Acosta et al. review pneumatic-trail observations that provide information about grip at lower utilisation in specific manoeuvres. Vaskov et al. estimate a lateral force characteristic with uncertainty that varies over slip angle and can be propagated into stochastic constraint margins. \cite{acosta2017,vaskov2024} (Acosta et al., pp. 25–26, §3.3. Vaskov et al., pp. 352–356 and 359–364, §§3, 4 and 6.1.)

## Limitations

Acosta et al. report overlapping slip-slope ranges for dry and soapy asphalt and summarise rigid-pavement tests where tyre wear and type affected slope while the tested surfaces were indistinguishable by slope. Liu et al. likewise report poor tracking of adhesion changes during steady straight driving for effect-based dynamics methods. Sui and Johansen distinguish lack of excitation from weak sensitivity caused by the shape of the modelled snow curve. Their simulation shows that a plausible friction scale can coexist with poor state estimates when the shape factors are inaccurate. \cite{acosta2017,liu2025,sui2010} (Acosta et al., pp. 15–18, Fig. 11 and Table 2. Liu et al., p. 12827. Sui and Johansen, pp. 1382–1384, Figs. 4–6.)

## Applications

- **Scalar friction in MPC.** Zanon et al. estimate a common $\mu$ over a spatial window. Wang et al. estimate a scalar via a UniTire-based MHE and use a separate compensated friction value for prediction. Choi et al.'s recursive identification compares shared and split-friction parameters under combined slip, exposing the trade-off between parameter resolution and convergence. \cite{zanon2013,wang2022,choi2013} (Zanon et al., pp. 4131–4134. Wang et al., pp. 147–151, Eqs. 12–14 and Fig. 14. Choi et al., pp. 2912–2917, Figs. 7–14.)
- **Model-dependent grip indicators.** Malvezzi et al. use a load-normalised Pacejka peak factor as an indicator of available grip. Ha Ngoune et al. use effective axle lateral force capacities to improve state estimation. Nguyen et al. adapt lateral tyre-curve factors for contouring control and also estimate a longitudinal drive gain. These quantities represent different controller inputs and need independent calibration before comparison to a shared physical peak. \cite{malvezzi2026,ngoune2026,nguyen2026} (Malvezzi et al., PDF pp. 5 and 7, Eq. 31 and Fig. 6. Ha Ngoune et al., PDF pp. 3–5. Nguyen et al., PDF pp. 2–3 and 7–8, Eqs. 2–6 and Fig. 8.)
- **Project interpretation.** The relevant interface is the quantity consumed by the MPC. A scalar capacity, an entire force curve and a spatially calibrated acceleration envelope carry different information. Hoffmann et al.'s track-specific envelope scaling illustrates the map-based case. \cite{berntorp2020,vaskov2024,hoffmann2026} (Berntorp et al., pp. 716–718. Vaskov et al., pp. 352–359. Hoffmann et al., PDF pp. 10–13 and 25, §2.1.3 and §4.)

## Supporting Literature

- [[Books/pacejka2012/03-combined-slip-brush-model|Pacejka, combined-slip brush model]] and [[Books/pacejka2012/04-magic-formula|Magic Formula model description]]. The indexed book is the 2006 second edition.
- [[Papers/acosta2017]], [[Papers/khaleghian2017]], [[Papers/liu2025]], [[Papers/choi2013]], [[Papers/zanon2013]], [[Papers/wang2022]], [[Papers/sui2010]], [[Papers/berntorp2020]], [[Papers/vaskov2024]], [[Papers/malvezzi2026]], [[Papers/ngoune2026]], [[Papers/nguyen2026]] and [[Papers/hoffmann2026]].
- **Disagreement over the slip-slope proxy.** Acosta et al. review both positive empirical correlations and rigid-surface tests showing little relation to peak friction. Pressure, wear and compliance of the surface layer help explain the differing conditions. Berntorp et al.'s library-based adaptation depends on a calibrated mapping within its operating conditions. The available sources support a conditional proxy with uncertain transfer to other tyres and surfaces. \cite{acosta2017,berntorp2020} (Acosta et al., pp. 15–18 and 29–31. Berntorp et al., pp. 716–718, §5.)

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]] fits grip parameters from a window of dynamic observations.
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]] separates shape, stiffness and amplitude factors whose sensitivities vary across the force curve.
- [[Concepts/Nonlinear model predictive control|Nonlinear model predictive control]] uses the inferred force characteristic in predictions, constraints or both.
- **Pending** Observability and identifiability address whether the window carries enough information to separate friction from other unknowns. Tyre stiffness estimation and combined slip address the local force slope and force coupling, respectively.

## Open Questions

- **Project evidence gap.** The corpus provides no independent peak-friction reference for the intended racing platform and no validated mapping from its low-slip stiffness or fitted effective force scales to peak grip across tyre temperatures, loads and surfaces. \cite{acosta2017,berntorp2020,malvezzi2026,ngoune2026} (Acosta et al., pp. 17–18 and 40. Berntorp et al., pp. 716–718. Malvezzi et al., PDF pp. 7–9. Ha Ngoune et al., PDF pp. 5–8.)
