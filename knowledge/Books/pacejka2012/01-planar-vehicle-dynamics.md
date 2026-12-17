---
type: book-section
citekey: pacejka2012
source_year: 2006
section: "1.3.1"
status: unreviewed
---

# Differential Equations for Plane Vehicle Motions

[[Books/pacejka2012/Overview|Book overview]] · [Original PDF, §1.3.1](../../../literature/pacejka2012.pdf#page=32). AI-generated, unreviewed. Page references refer to the 2006 second edition. The directory key identifies the indexed filename and requires bibliographic reconciliation before citation.

## Definitions and assumptions

Pacejka derives planar vehicle motion on a flat, level road with an additional body-roll coordinate. The moving-frame variables are longitudinal velocity $u$, lateral velocity $v$ and yaw rate $r$. Positions $X,Y$ locate reference point $A$ in the inertial plane, $\psi$ is yaw and $\phi$ is roll. The derivation retains body roll and allows longitudinal speed to vary. It assumes equal left and right longitudinal forces, models suspension damping as linear in roll rate, and linearises the equations in small roll and steer angles (pp. 17–20, Eqs. 1.25–1.34).

## Mathematical formulation

The moving-frame velocity transformation and the external tyre-force resultants are (pp. 18–19, Eqs. 1.26 and 1.31)

$$
\begin{aligned}
u &= \dot X\cos\psi+\dot Y\sin\psi,\qquad
v=-\dot X\sin\psi+\dot Y\cos\psi,\qquad r=\dot\psi,\\
Q_u &= F_{x1}\cos\delta-F_{y1}\sin\delta+F_{x2},\\
Q_v &= F_{x1}\sin\delta+F_{y1}\cos\delta+F_{y2},\\
Q_r &= a(F_{x1}\sin\delta+F_{y1}\cos\delta)
-bF_{y2}+M_{z1}+M_{z2}.
\end{aligned}
$$

$Q_u,Q_v$ are the longitudinal and lateral generalised forces and $Q_r$ is the yaw moment. Indices 1 and 2 denote the front and rear axles, $F_{xi},F_{yi}$ are their tyre-force components, $M_{zi}$ are aligning moments, $\delta$ is front steering angle and $a,b$ are the distances from $A$ to the front and rear axles.

For small slip angles and $s_i|r|\ll u$, where $s_i$ is axle half-track, the book gives (pp. 20–21, Eq. 1.36)

$$
\alpha_1=\delta+\psi_1-\frac{v+ar-e\dot\delta}{u},
\qquad
\alpha_2=\psi_2-\frac{v-br}{u}.
$$

$\psi_i$ are additional roll and compliance steer angles and $e$ is the caster length. The linear tyre approximation gives $F_{yi}=C_{F\alpha i}\alpha_i+C_{F\gamma i}\gamma_i$ and $M_{zi}=-t_i C_{F\alpha i}\alpha_i$ when the direct camber contribution to aligning torque is neglected. Here $\gamma_i$ is camber, $C_{F\alpha i}$ and $C_{F\gamma i}$ are the cornering and camber stiffnesses, and $t_i$ is pneumatic trail (p. 21, Eq. 1.37).

## Limitations and project interpretation

- The small-angle slip relations rely on forward speed dominating the left–right velocity difference and contain $1/u$. The derivation discusses wheel rotational degrees of freedom when longitudinal forces are computed from longitudinal slip. It also identifies normal load, camber and combined slip as relevant to lateral force (pp. 20–21).
- In the constant-speed linear model, a first-order lag replaces cornering stiffness by $C_{F\alpha i}/(1+s\sigma_{\alpha i}/u)$ in the Laplace domain. Here $s$ is the Laplace variable and $\sigma_{\alpha i}$ is lateral relaxation length (p. 22, Eq. 1.41).
- **Project interpretation.** The force and moment resultants provide a starting point for a vehicle prediction model, with the choice of axle load, roll and tyre-transient states tied to the intended manoeuvres and bandwidth (pp. 19–22).

## Evidence and page references

| Source location | Supporting content |
| --- | --- |
| [pp. 18–19, Eqs. 1.26 and 1.31](../../../literature/pacejka2012.pdf#page=33) | The velocity transformation and virtual-work resultants show where the front tyre forces enter the lateral and yaw dynamics. |
| [pp. 20–21, Eqs. 1.34–1.37](../../../literature/pacejka2012.pdf#page=35) | The roll-coupled equations identify load transfer, steering geometry and the linear tyre-force approximation. |
| [p. 22, Eq. 1.41](../../../literature/pacejka2012.pdf#page=37) | The first-order lag relates side-force response to relaxation length and forward speed. |

## Related papers

- [[Papers/berntorp2020|Friction-adaptive nonlinear MPC]]
- [[Papers/bongard2026|Nonlinear trajectory tracking on three-dimensional tracks]]
