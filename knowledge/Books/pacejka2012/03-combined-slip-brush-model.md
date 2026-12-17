---
type: book-section
citekey: pacejka2012
source_year: 2006
section: "3.2.3"
status: unreviewed
---

# Interaction between Lateral and Longitudinal Slip

[[Books/pacejka2012/Overview|Book overview]] · [Original PDF, §3.2.3](../../../literature/pacejka2012.pdf#page=119). AI-generated, unreviewed. Page references refer to the 2006 second edition. The directory key identifies the indexed filename and requires bibliographic reconciliation before citation.

## Model and assumptions

The steady-state isotropic brush model uses identical longitudinal and lateral tread stiffness per unit contact length $c_p$, a common constant friction coefficient $\mu$ and a parabolic contact pressure distribution. At rolling speed $V_r>0$, tread deflection in adhesion grows with contact travel. Sliding begins when the magnitude of the local elastic force reaches $\mu q_z$, where $q_z$ is the local normal force per unit contact length (pp. 104–107, Eqs. 3.28–3.42).

## Mathematical formulation

For slip-velocity components $V_{sx},V_{sy}$, longitudinal travel speed $V_x$ and rolling speed $V_r=V_x-V_{sx}$, the theoretical slip vector is $\boldsymbol\sigma=-\boldsymbol V_s/V_r$. Using practical longitudinal slip $\kappa=-V_{sx}/V_x$ and sideslip angle $\alpha$ with $\tan\alpha=-V_{sy}/V_x$, the book obtains (p. 106, Eqs. 3.32–3.38)

$$
\boldsymbol\sigma
=\frac{1}{1+\kappa}
\begin{bmatrix}\kappa\\\tan\alpha\end{bmatrix},
\qquad
\boldsymbol q=
\begin{cases}
c_p(a-x)\boldsymbol\sigma & \text{in adhesion},\\
\mu q_z\boldsymbol\sigma/\|\boldsymbol\sigma\| & \text{in sliding}.
\end{cases}
$$

$a$ is the contact half-length, $x$ is the longitudinal position measured from its centre, and $\boldsymbol q$ is the local horizontal contact force per unit contact length. The rolling-speed normalisation is singular at wheel lock ($\kappa=-1$). The text separately gives the limiting force components for that case (p. 108).

With $\sigma=\|\boldsymbol\sigma\|$, normal load $F_z$, and $\theta=2c_pa^2/(3\mu F_z)$, the total tangential force magnitude is (pp. 107–108, Eqs. 3.45–3.50)

$$
F=
\begin{cases}
\mu F_z[1-(1-\theta\sigma)^3], & 0\le \sigma\le 1/\theta,\\
\mu F_z, & \sigma\ge 1/\theta .
\end{cases}
\qquad
\boldsymbol F=F\frac{\boldsymbol\sigma}{\sigma}\quad(\sigma>0),
\qquad
M_z=-t(\sigma)F_y.
$$

$F_x,F_y$ are the components of $\boldsymbol F$, $M_z$ is the aligning torque and $t(\sigma)$ is the pneumatic trail. At zero theoretical slip the force is zero. At total sliding the magnitude saturates at $\mu F_z$. Either slip component therefore reallocates part of the shared force capacity, as illustrated by the interaction curves (pp. 107–109, Figs. 3.11–3.12).

## Limitations and project interpretation

- The analytical result assumes steady state, isotropic stiffness and Coulomb friction with a common constant $\mu$. It describes a circular saturation envelope under these assumptions (pp. 104–108).
- **Project interpretation.** Expanding Eq. 3.48 at $\sigma=0$ gives initial force slope $3\mu F_z\theta=2c_pa^2$. If $c_p$ and $a$ are fixed, this slope is independent of $\mu$. The result helps explain why small-slip force data can provide weak information about the friction limit in this particular model (p. 107, Eqs. 3.46–3.48).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [pp. 104–106, Eqs. 3.28–3.38](../../../literature/pacejka2012.pdf#page=119) | The common friction coefficient and isotropic tread stiffness lead to a single theoretical slip vector and local sliding threshold. |
| [pp. 107–108, Eqs. 3.45–3.50](../../../literature/pacejka2012.pdf#page=122) | The integrated force follows a cubic up to total sliding and saturates at $\mu F_z$. |
| [pp. 108–109, Figs. 3.11–3.12](../../../literature/pacejka2012.pdf#page=123) | Simultaneous longitudinal and lateral slip reduces the force available in each component. |

## Related papers

- [[Papers/choi2013|Linearised recursive least squares with a combined-slip brush model]]
- [[Papers/acosta2017|Review of friction estimation under low excitation]]
