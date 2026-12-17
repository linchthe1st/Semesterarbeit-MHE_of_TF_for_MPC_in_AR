---
type: book-section
citekey: pacejka2012
source_year: 2006
section: "4.3.1"
status: unreviewed
---

# Magic Formula Model Description

[[Books/pacejka2012/Overview|Book overview]] · [Original PDF, §4.3.1](../../../literature/pacejka2012.pdf#page=188). AI-generated, unreviewed. Page references refer to the 2006 second edition. The directory key identifies the indexed filename and requires bibliographic reconciliation before citation.

## Pure-slip force

For fixed normal load $F_z$ and camber angle $\gamma$, the original sine form is (pp. 173–174, Eqs. 4.49–4.51 and Fig. 4.9)

$$
Y(X)=D\sin\!\left(C\arctan\!\left[Bx-E(Bx-\arctan(Bx))\right]\right)+S_V,
\qquad x=X+S_H.
$$

$X$ is longitudinal slip $\kappa$ for longitudinal force $F_x$ or $\tan\alpha$ for lateral force $F_y$, where $\alpha$ is the slip angle. $B$ sets stiffness in combination with $C$ and $D$, $C$ shapes the curve, $D$ gives the typical peak relative to the shifted axis, and $E$ affects curvature and peak location. $S_H,S_V$ shift the abscissa and ordinate, respectively. The slope of the unshifted curve at $x=0$ is $BCD$. The coefficients can depend on load and camber and are fitted to measured data (pp. 173–177, Eqs. 4.49–4.56).

## Combined slip and aligning torque

The lateral-force construction weights the pure lateral force $F_{y0}$ by a normalised cosine factor and adds a longitudinal-slip-dependent shift (pp. 179–180, Eqs. 4.65–4.69)

$$
F_y=G_{y\kappa}F_{y0}+S_{Vy\kappa},
\qquad
G_{y\kappa}=
\frac{\cos[C_{y\kappa}\arctan(B_{y\kappa}(\kappa+S_{Hy\kappa}))]}
{\cos[C_{y\kappa}\arctan(B_{y\kappa}S_{Hy\kappa})]}.
$$

$B_{y\kappa},C_{y\kappa}$ control the weighting curve, $S_{Hy\kappa}$ shifts that curve and $S_{Vy\kappa}$ models a lateral-force offset induced by longitudinal slip. The normalisation gives $G_{y\kappa}=1$ at $\kappa=0$, where Eq. 4.69a also gives $S_{Vy\kappa}=0$. The analogous $F_x$ construction weights the pure longitudinal force as side slip increases and uses no vertical shift in the described example (pp. 179–182, Eqs. 4.64–4.69 and Figs. 4.15–4.17).

For pure side slip, $M_z=-tF_y+M_{zr}$, with pneumatic trail $t$ and residual aligning torque $M_{zr}$. The combined-slip extension evaluates trail and residual torque using equivalent slip arguments and adds a moment from the lateral lever arm of $F_x$ (pp. 177–178, 183, Eqs. 4.57–4.61 and 4.73–4.74).

## Limitations and project interpretation

- The coefficients and combined-slip weighting are empirical. Pacejka discusses supplementing fitted data with similarity-method results at extreme conditions when available measurements do not cover large combined slip (p. 182).
- **Project interpretation.** In a local fit around the shifted origin, force slope constrains the product $BCD$. Estimating the peak scale and stiffness factor independently from these data requires additional information or parameter restrictions. This is a deduction from the curve, with practical identifiability depending on the data and the chosen model (pp. 173–174, Eqs. 4.49–4.51 and Fig. 4.9).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [pp. 173–174, Eqs. 4.49–4.54](../../../literature/pacejka2012.pdf#page=188) | The sine curve has a peak factor, a slope proportional to $BCD$ and explicit offsets. |
| [pp. 176–177, Eq. 4.56](../../../literature/pacejka2012.pdf#page=191) | Normal load and camber can change the fitted cornering stiffness. |
| [pp. 179–182, Eqs. 4.64–4.69](../../../literature/pacejka2012.pdf#page=194) | Normalised weighting recovers the pure lateral curve at zero longitudinal slip, and the lateral-force offset models slip-induced ply steer. |

## Related papers

- [[Papers/nguyen2026|Regularised online MHE of Magic Formula parameters]]
- [[Papers/sui2010|Magic Formula parameter estimation during braking]]
