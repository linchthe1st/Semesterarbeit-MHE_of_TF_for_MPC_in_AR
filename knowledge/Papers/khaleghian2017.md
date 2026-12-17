---
type: paper
citekey: khaleghian2017
authors:
  - S. Khaleghian
  - A. Emami
  - S. Taheri
year: 2017
doi: "10.1007/s40544-017-0151-0"
status: unreviewed
methods:
  - Technical literature survey
  - Wheel and vehicle dynamics observers
  - Tyre model identification
  - Slip-slope regression
topics:
  - Tyre-road friction estimation
  - Combined slip
  - Tyre self-aligning torque
  - Excitation and identifiability
---

# A technical survey on tire-road friction estimation

*Friction*, 5(2), 123–146. \cite{khaleghian2017} · [Original PDF](../../literature/khaleghian2017.pdf#page=1)

AI-generated, unreviewed. Journal p. 123 corresponds to PDF page 1.

## Research Objective

Khaleghian et al. survey methods for estimating tyre–road friction and related quantities used by stability, braking and traction controllers. They distinguish the forces transmitted at the current operating point from the maximum normalised force attainable at the tyre–road interface. The review concentrates on widely used approaches and compares their accuracy and repeatability qualitatively (pp. 123–124, 140–141).

## Methodology

1. **Classify measurement strategies.** Experiment-based approaches correlate surface appearance, tyre noise or tread deformation with road condition or friction. Examples include infrared reflectance, image analysis, acoustic classification and sensors embedded in the tyre. The survey also covers patented approaches (pp. 124–127, Figs. 2–5 and Table 1).
2. **Reconstruct unmeasured states and forces.** Model-based methods combine measurements with wheel, roll, quarter-car, four-wheel or bicycle dynamics. The review identifies measured and estimated quantities for observers including extended and unscented Kalman filters and sliding mode observers (pp. 126–133, Figs. 6–11 and Tables 2–5).
3. **Infer friction from tyre behaviour.** When forces, moments and slips are available or can be estimated, the methods fit a tyre model or invert a force relation. The authors compare Magic Formula, Dugoff, Brush and LuGre models, then discuss regression on the low-slip region (pp. 132–139, Tables 6–7).
4. **Consider road and material properties.** The review also covers rubber contact mechanics and empirical relations involving slip speed and pavement macrotexture. It concludes with ordinal ratings for six method groups (pp. 139–141, §3.4 and Table 8).

## Mathematical Formulation

### Utilised traction, available friction and grip margin

Let $F_x,F_y$ be longitudinal and lateral tyre force and $F_z>0$ the normal load. The survey defines normalised traction $\rho$ and its maximum $\mu$. The grip margin $\varepsilon$ in the approach attributed to Nishihara et al. is the unused fraction of the friction-circle radius (pp. 124, 137, Fig. 1 and Table 6)

$$
\rho=\frac{\sqrt{F_x^2+F_y^2}}{F_z},\qquad
\mu=\max \rho,\qquad
\varepsilon=1-\frac{\rho}{\mu},\qquad
\mu=\frac{\rho}{1-\varepsilon}.
$$

The inversion requires $\varepsilon\ne1$. The reviewed Brush formulation uses lateral force, aligning moment $M_z$ and contact length $2a$ through a term $\xi=6M_z/(F_y a)$. The ratio requires non-zero lateral force and contact length (pp. 136–137, Eq. 30 and Table 6).

**Implication of the definitions.** If the tyre is below saturation, $\rho$ supplies a lower bound on the peak coefficient for the same operating conditions. Substituting $\rho$ directly for $\mu$ would assign zero remaining margin whenever $\rho>0$. This inference follows from the definitions on pp. 124 and 137.

### Longitudinal force and slip from wheel dynamics

For wheel inertia $J_w$, angular speed $\omega_w$, drive torque $T_w$, brake torque $T_b$, effective radius $r_w$, rolling resistance $F_{rr}$, rolling resistance coefficient $f_r$ and wheel load $W$, the torque balance gives (p. 128, Eqs. 3–4, rearranged in the second line)

$$
\begin{aligned}
J_w\dot\omega_w&=T_w-T_b-r_w(F_x+F_{rr}),\qquad F_{rr}=f_r W,\\
F_x&=\frac{T_w-T_b-J_w\dot\omega_w}{r_w}-F_{rr}.
\end{aligned}
$$

With $v_w$ denoting the wheel translation speed in the single-wheel diagram, the survey uses different denominators for braking and acceleration (pp. 128, 138, Fig. 7 and Eq. 34)

$$
s=\begin{cases}
(\omega_w r_w-v_w)/v_w,&\text{braking},\\
(\omega_w r_w-v_w)/(\omega_w r_w),&\text{acceleration}.
\end{cases}
$$

Both the reconstructed force and slip thus depend on $r_w$. The authors identify radius accuracy as a limitation of wheel-based force estimation (pp. 128, 133, Table 5).

### Dugoff model and sensitivity to peak friction

Let $C_x,C_y$ denote longitudinal and lateral stiffnesses, $\alpha$ the slip angle and $\lambda$ the saturation parameter. Under a uniform contact pressure, the coupled forces are (p. 134, Eq. 21)

$$
\begin{aligned}
F_x&=C_x\frac{s}{1+s}f(\lambda),&
F_y&=C_y\frac{\tan\alpha}{1+s}f(\lambda),\\
\lambda&=\frac{\mu F_z(1+s)}
{2\sqrt{(C_xs)^2+(C_y\tan\alpha)^2}},&
f(\lambda)&=\begin{cases}
(2-\lambda)\lambda,&\lambda<1,\\
1,&\lambda\ge1 .
\end{cases}
\end{aligned}
$$

**Derivation for this note.** With fixed stiffnesses, non-zero slip excitation, fixed load and $1+s>0$, $\lambda$ is proportional to $\mu$. Inside the $\lambda>1$ region both force derivatives with respect to $\mu$ vanish. On the other branch $\partial f/\partial\mu=2(1-\lambda)\lambda/\mu$ for $\mu>0$. This distinguishes the information about stiffness and friction in this particular model. The weighted longitudinal estimator reproduced in Eq. 24 retains its preceding peak estimate for $\lambda\ge1$ (p. 134, Eqs. 21–24).

### Brush model under combined slip

The model assumes common longitudinal and lateral tread stiffness $c_p$, common friction coefficient $\mu$ and a parabolic distribution of normal force. With half contact length $a$, combined theoretical slip $\sigma$, scale $\theta$ and transition $\sigma_{\rm sl}=1/\theta$, the resultant force magnitude is (p. 136, Eqs. 28–30)

$$
\begin{aligned}
\sigma_x&=\frac{s}{1+s},\qquad \sigma_y=\frac{\tan\alpha}{1+s},\qquad
\sigma=\sqrt{\sigma_x^2+\sigma_y^2},\\
\theta&=\frac{2c_p a^2}{3\mu F_z},\\
F&=\begin{cases}
\mu F_z\bigl[3\theta\sigma-3(\theta\sigma)^2+(\theta\sigma)^3\bigr],
&\sigma\le\sigma_{\rm sl},\\
\mu F_z,&\sigma>\sigma_{\rm sl}.
\end{cases}
\end{aligned}
$$

**Derivation for this note.** The leading term for small $\sigma$ is $2c_pa^2\sigma$, independent of $\mu$ at fixed tread stiffness and geometry. The higher-order terms retain friction dependence. In contrast with the constant branch of the Dugoff multiplier, the Brush model loses sensitivity progressively as slip approaches zero (pp. 134, 136, Eqs. 21 and 30).

### Slip-slope regression

To distinguish the local longitudinal force ratio from the peak coefficient, write $\mu_{\rm loc}=F_x/F_N$ for the ordinate called $\mu$ in §3.3, where $F_N$ is normal force. With slope $k$, zero-force slip offset $\delta$ and fitted polynomial coefficients $a_0,a_1,a_2$, two reviewed regressions are (pp. 138–139, Eqs. 35–36)

$$
\mu_{\rm loc}=k(s-\delta),\qquad
\mu_{\rm loc}=a_0+a_1s+a_2s^2 .
$$

The first method combines a Kalman filter with change detection. Inferring the peak from the fitted low-slip slope requires an empirical relation that remains valid under the current tyre conditions (pp. 138–140).

## Assumptions

- **Sensor availability.** Force–slip fitting requires measurements or estimates of the corresponding loads, forces, moments and slip variables. A bicycle model typically recovers front and rear lateral forces while ignoring vertical and roll motion and rear steering (pp. 132–133, Table 5).
- **Contact model.** The reviewed Brush approximation separates adhesion and sliding, treats the tread elements as linearly elastic and neglects carcass deformation. The survey characterises the Magic Formula as a steady-state fit and the dynamic LuGre model as capable of representing pre-sliding displacement and hysteresis (pp. 133–138, Table 7).
- **Transfer across conditions.** Sensor correlations depend on the calibration domain. Tyre pressure and temperature can change the low-slip slope even when that slope is used as a proxy for peak friction (pp. 126, 140).

## Key Findings

These are secondary reports from \cite{khaleghian2017}. Study numbers refer to the survey's own bibliography.

| Approach | Conditions and reported observations | Original evidence |
| --- | --- | --- |
| Optical and acoustic sensing | The illustrated road sensor uses 1,310 and 1,550 nm infrared diodes at a distance of 0.6–1 m. A separate camera and microphone study [29] analysed sound in the 100–600 Hz range. | p. 125, Fig. 3 and §2.1 |
| Instrumented tyres | Studies [45–47] used three triaxial accelerometers on smooth ice and concrete. Leading-edge radial vibrations were examined as surface indicators. | p. 126, §2.3 |
| Observer design | The survey describes a bicycle-model estimator for lateral force and aligning moment followed by a Brush-based sliding mode observer for sideslip and friction [103]. Another approach [89] minimised the mismatch between estimated lateral force and Dugoff force. | pp. 132, 134, Table 4 and §3.2.2 |
| Low slip angles | Study [127] exploited the stronger low-angle nonlinearity of self-aligning torque relative to lateral force to extend lateral friction estimation. The survey gives no numerical angle threshold for this result. | p. 137, Table 6 |
| Slip regression | The survey reports satisfactory operation of the quadratic fit in study [137] for slip below 0.3 (30%). This range applies to that fit. Study [138] fitted a separate rational relation to braking data. | p. 139, Eqs. 36–37 |

The authors' ordinal assessment uses the following categories (pp. 140–141, §4 and Table 8).

| Method | Accuracy | Repeatability |
| --- | --- | --- |
| Optical sensors and cameras | Medium | Medium |
| Acoustic sensors | Medium | Low |
| Tyre tread sensors | High | Medium |
| Vehicle dynamics | High | High |
| Tyre models | High | Medium |
| Slip slope | Medium | Low |

## Limitations

**Evidence quality.** Table 8 gives no common numerical error metric, repeated-trial statistics or confidence intervals. The methods estimate different targets, including forces, road class and peak friction. The ordinal ratings alone cannot establish the expected friction error of a racing estimator (pp. 124–126, 132–133, 140–141).

**Manual verification before implementation.** Equation 6 prints a dimensionless trigonometric ratio for a quantity described as a radius. Figure 7 and Eq. 2 use $v_w$ for wheel translation, whereas §3.3 calls it circumferential velocity. Equation 35 differentiates with respect to $x$ although the regression uses $s$. Check the radius normalisation, slip convention and regression variable before implementing these expressions, especially near standstill or wheel lock (pp. 128, 138).

**Implication for the project.** A friction MHE could monitor whether the current measurement window contains samples sensitive to the peak coefficient, and report normalised force utilisation alongside its peak estimate. A comparison across changes in tyre pressure, temperature and combined slip could reveal how much of a parameter update reflects stiffness or load errors. This is a proposed study motivated by the model equations and the review's repeatability concerns (pp. 124, 134, 136–140).

## Evidence and Page References

The following passages are from \cite{khaleghian2017}.

| Evidence | Printed page and location | Supporting passage |
| --- | --- | --- |
| Peak definition | [p. 124](../../literature/khaleghian2017.pdf#page=2), Fig. 1 and text | “its maximum value is called the friction coefficient” |
| Wheel sensitivity | [p. 128](../../literature/khaleghian2017.pdf#page=6), §3.1.1 | “accuracy of the effective rolling radius” |
| Dugoff assumption | [p. 134](../../literature/khaleghian2017.pdf#page=12), §3.2.2 | “a uniform vertical pressure distribution” |
| Combined slip | [p. 136](../../literature/khaleghian2017.pdf#page=14), §3.2.3.3 | “the normal force distribution is parabolic” |
| Lateral friction | [p. 137](../../literature/khaleghian2017.pdf#page=15), Table 6 | “self-aligning torque as the estimation basis” |
| Regression range | [p. 139](../../literature/khaleghian2017.pdf#page=17), §3.3 | “slip range of less than 0.3 (30%)” |
| Slope sensitivity | [p. 140](../../literature/khaleghian2017.pdf#page=18), §4 | “tire pressure, tire temperature” |

## Related Concepts

- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]
- [[Concepts/Tyre stiffness estimation|Tyre stiffness estimation]]
- [[Concepts/Tyre self-aligning torque|Tyre self-aligning torque]] (pending)
- [[Concepts/Combined slip|Combined slip]]
- [[Concepts/Pacejka Magic Formula|Pacejka Magic Formula]]
- [[Concepts/Moving horizon estimation|Moving horizon estimation]]

## Related Papers

- [[Papers/acosta2017|Acosta et al. (2017) — Road friction virtual sensing at low excitation]]
- [[Papers/choi2013|Choi et al. (2013) — Joint identification of stiffness and friction]]
- [[Papers/sui2010|Sui and Johansen (2010) — Moving horizon estimation during braking]]
- [[Papers/zanon2013|Zanon et al. (2013) — Combined state and friction coefficient estimation]]
