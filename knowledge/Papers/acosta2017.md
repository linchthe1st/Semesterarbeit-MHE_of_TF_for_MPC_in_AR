---
type: paper
citekey: acosta2017
authors:
  - M. Acosta
  - S. Kanarachos
  - M. Blundell
year: 2017
doi: "10.3390/app7121230"
status: unreviewed
methods:
  - Literature review
  - Slip-based friction estimation
  - Vibration-based surface classification
topics:
  - Tyre-road friction
  - Tyre stiffness estimation
  - Excitation and identifiability
  - Tyre self-aligning torque
---

# Road Friction Virtual Sensing: A Review of Estimation Techniques with Emphasis on Low Excitation Approaches

*Applied Sciences*, 7(12), 1230. \cite{acosta2017} · [Original PDF](../../literature/acosta2017.pdf#page=1)

AI-generated, unreviewed. Article page numbers coincide with PDF pages. The quantitative evidence below comes from studies discussed in the review. Bracketed study numbers refer to the review's own bibliography.

## Research Objective

Acosta et al. ask how accurately a vehicle can infer the maximum available tyre–road friction coefficient $\mu_{\max}$ during ordinary driving, when longitudinal and lateral excitation are weak. This distinction matters for anticipatory control because a vehicle may need an estimate of the available grip before it makes a demanding manoeuvre (pp. 1, 15–16, 38–39).

## Methodology

1. **Define the observable quantities.** The review relates vehicle motion to tyre forces and slips, then describes how the Magic Formula, Brush and Dugoff models represent friction and saturation (pp. 3–5, 9–12).
2. **Compare slip-based estimators.** The authors separate longitudinal stiffness identification, nonlinear force fitting and active excitation. They also examine lateral force observers and methods that infer friction from tyre self-aligning torque (SAT). A central comparison is the fraction of available grip used when estimates become informative (pp. 15–30, §§3.1–3.4).
3. **Examine signals available during free rolling.** The review contrasts low-frequency vibration methods that infer stiffness with higher-frequency methods that classify road conditions from vibration or acoustic features. Table 8 compares signal requirements, calibration demands and operating limits (pp. 31–39).

## Mathematical Formulation

### Current force utilisation and peak friction

Let $F_x,F_y,F_z$ denote longitudinal, lateral and normal forces. The normalised forces are $\mu_j=F_j/F_z$ for $j\in\{x,y\}$. In the simplified Magic Formula, write $s_x=\lambda$ for slip ratio and $s_y=\alpha$ for slip angle. The pure-slip coefficients and combined-slip forces are (pp. 10–11, Eqs. 16–20, in compact notation)

$$
\begin{aligned}
\mu_{j0}(s_j)&=D_j\sin\!\left(C_j\arctan\!\left[
B_js_j-E_j\big(B_js_j-\arctan(B_js_j)\big)\right]\right),\\
F_x&=F_zG_{x\alpha}\mu_{x0},\qquad
F_y=F_zG_{y\lambda}\mu_{y0}.
\end{aligned}
$$

The parameters $B_j,C_j,D_j,E_j$ are fitted empirically. The factors $G_{x\alpha}$ and $G_{y\lambda}$ account for slip in the other direction. The review neglects load sensitivity in this force conversion. The current force ratio $\mu_j$ depends on the operating point. Estimating $\mu_{\max}$ requires information about the shape of the force–slip relation (pp. 10, 15–16).

### Why small longitudinal slip can be uninformative

For positive longitudinal slip below full sliding, write $K=c_p l^2$ for the stiffness term in the longitudinal Brush model. The review identifies $c_p$ as tread stiffness but leaves the length convention for $l$ unspecified in this derivation (pp. 10–11, Eqs. 21–24).

$$
\begin{aligned}
\sigma_x&=\frac{\lambda}{1+\lambda},\qquad
\theta_x=\frac{K}{3\mu_{\max}F_z},\qquad
\lambda_{\mathrm{sl}}=\frac{1}{\theta_x-1},\\
\mu_x&=3\mu_{\max}\theta_x\sigma_x
\left(1-|\theta_x\sigma_x|+\frac{|\theta_x\sigma_x|^2}{3}\right).
\end{aligned}
$$

The sliding branch has $\mu_x=\mu_{\max}\operatorname{sign}(\lambda)$. **Derivation for this note.** With fixed $K$ and $F_z$, the leading term of $F_x=F_z\mu_x$ is $K\lambda$ as $\lambda\to0^+$. Peak friction cancels from this term. The review discusses how a deformable surface layer can change the effective stiffness and complicate this argument (pp. 10, 15, 17–18).

The empirical slip-slope approaches reviewed on pp. 17–18 use longitudinal stiffness $C_\lambda$, normalised slope $\kappa=C_\lambda/F_z$ and slip bias $\rho$. Two versions are given in Eqs. 43–44 and the accompanying text.

$$
\lambda=\frac{\mu_x}{\kappa}+\rho,\qquad
F_x=\kappa\lambda F_z\ \text{when }\rho=0,\qquad
\mu_{\max}=A\kappa+C.
$$

The last expression is a separate calibration with empirical constants $A,C$. Its reported calibration on dry asphalt and gravel leaves transfer to other rigid pavements unresolved (p. 18).

### Additional information from steering torque

The pneumatic trail $t_p$ relates lateral force to SAT. In the reviewed linearised trail model, $\alpha_f$ is front slip angle, $c_0,c_1$ are model coefficients and $I_f$ is the reciprocal of peak friction force (pp. 25–26, Eqs. 49–50 and Fig. 17).

$$
\tau_a=F_y t_p,\qquad
t_p=c_0+c_1|\tan\alpha_f|I_f,\qquad
I_f=\frac{1}{\mu_{\max}F_z}.
$$

Before full sliding, the trail can respond to a change in friction while the lateral force curves remain close. Recovering tyre SAT from steering signals requires compensation for other moments, including the contribution of mechanical trail (pp. 25–26, 38–39).

## Assumptions

- **Surface mechanics.** The rigid-road models discussed on p. 15 attribute initial stiffness to the tyre. Snow, gravel or another compliant layer can alter the effective interface stiffness. Inflation pressure and tread wear also affect the slope (pp. 15, 17–18).
- **Signal reconstruction.** Slip-based methods need reliable force and slip estimates. If all wheels slip during braking, wheel speeds alone make the reference speed difficult to recover (pp. 15, 30).
- **Classification.** An acoustic classifier depends on the tyre, vehicle and surface conditions represented during training. Mapping its output to available friction introduces a separate calibration problem (pp. 36–39).

## Key Findings

| Evidence reviewed | Conditions and result | Article location |
| --- | --- | --- |
| Pure longitudinal slip | In a parameterised MF 6.1 model for a 205/65 R16 tyre, the slope differs negligibly between $\mu_{\max}=1$ and $0.6$ below $2\%$ slip. | pp. 15–16, Fig. 11a |
| Braking on two surfaces [7] | The repeated tests yielded overlapping $\kappa$ ranges of 23–40 on dry asphalt and 17–28.2 on soapy asphalt. The corresponding peak coefficients were 0.85–1.15 and 0.45–0.75. | p. 17, Table 2 |
| Rigid pavement tests [45] | The study covered five pavements, summer and winter tyres, two manufacturers, new and worn tyres and a 0.4 mm water film. Stiffness varied with tyre type and wear but failed to discriminate the pavements. | p. 18, §3.1 |
| Nonlinear least squares [16] | For Brush model fits at $\mu_{\max}\approx1$ and $0.2$, the review reports that 70–85% grip utilisation was required for estimates within a 10% error band. | p. 18, §3.1 |
| Pneumatic trail observer [40] | In ramp steering and slalom tests on dry asphalt, estimates converged above 50% utilisation. Sharp turns on gravel gave accurate estimates at about 50%. | p. 26, §3.3 |
| Acoustic classification [47, 132] | One tyre and one passenger vehicle were tested on five surface types. A support vector machine using tyre-cavity sound above 5 kHz attained 91.8% classification accuracy after post-processing. Test speeds were unavailable. | p. 36, Fig. 24 and text |

## Limitations

The studies use different definitions of excitation, sensors, surfaces and accuracy criteria. The authors report a lower lateral acceleration requirement of about $0.3g$ for SAT methods, which can already consume the available grip on ice. A lateral acceleration in units of $g$ and a fraction of available grip therefore require separate interpretation (pp. 37–39).

**Missing evidence.** The review identifies limited evaluation of SAT during combined braking and cornering. It also reports inconsistent measurement of temperature, water level and tread depth. The acoustic classification result above gives no numerical error bound for $\mu_{\max}$ (pp. 36–37, 39–40).

**Implication for the project.** A moving horizon estimator (MHE) could track how strongly predicted force changes with $\mu_{\max}$ over the current window before passing a revised grip limit to model predictive control (MPC). Small residuals during free rolling alone would provide weak justification for raising that limit. This is a proposed use of the sensitivity argument above. The review provides no racing MHE validation for this rule (pp. 10, 15–18, 39–40).

## Evidence and Page References

The following passages are from \cite{acosta2017}.

| Evidence | Article page and location | Supporting passage |
| --- | --- | --- |
| Low-slip sensitivity | [p. 15](../../literature/acosta2017.pdf#page=15), §3 | “the slope of these forces does not change significantly” |
| Overlap in calibration | [p. 17](../../literature/acosta2017.pdf#page=17), Table 2 | “Dry asphalt” and “Soapy asphalt” with $\kappa$ ranges 23–40 and 17–28.2 |
| Identification threshold | [p. 18](../../literature/acosta2017.pdf#page=18), §3.1 | “a grip utilisation between 70% and 85% is required” |
| Dry asphalt steering tests | [p. 26](../../literature/acosta2017.pdf#page=26), §3.3 | “above 50% grip utilisation” |
| Acoustic classifier | [p. 36](../../literature/acosta2017.pdf#page=36), §4.2 | “an accuracy of 91.8%” |
| Comparability | [p. 37](../../literature/acosta2017.pdf#page=37), §4.3 | “The field trials in the different studies are not consistent or standardised.” |
| Research gap | [p. 40](../../literature/acosta2017.pdf#page=40), §6.2 | “a more detailed evaluation during coupled dynamics” |

## Related Concepts

- [[Concepts/Observability and identifiability|Observability and identifiability]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Tyre self-aligning torque|Tyre self-aligning torque]] (pending)
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]

## Related Papers

- [[Papers/berntorp2020|Berntorp et al. (2020) — Trajectory tracking on varying road surfaces by friction-adaptive NMPC]]
- [[Papers/choi2013|Choi et al. (2013) — Linearized recursive least squares for friction identification]]
- [[Papers/khaleghian2017|Khaleghian et al. (2017) — A technical survey on tire-road friction estimation]]
