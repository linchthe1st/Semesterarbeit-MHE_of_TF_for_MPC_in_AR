---
type: paper
citekey: haseltine2005
authors:
  - E. L. Haseltine
  - J. B. Rawlings
year: 2005
doi: "10.1021/ie034308l"
status: unreviewed
methods:
  - Extended Kalman filtering
  - Constrained moving horizon estimation
  - Nonlinear reactor simulation
topics:
  - Arrival cost approximation
  - Initialisation sensitivity
  - State constraints
  - Multiple posterior modes
---

# Critical Evaluation of Extended Kalman Filtering and Moving-Horizon Estimation

*Industrial & Engineering Chemistry Research*, 44(8), 2451–2460. \cite{haseltine2005} · [Original PDF](../../literature/haseltine2005.pdf#page=1)

AI-generated, unreviewed. Journal p. 2451 corresponds to PDF page 1.

## Research Objective

Haseltine and Rawlings investigate why an extended Kalman filter (EKF) can converge to an incorrect state even with an accurate process model. They examine when physical constraints and a sequence of observations allow moving horizon estimation (MHE) to distinguish states that produce the same steady-state measurement (pp. 2451–2454, 2459).

## Methodology

1. **Define the estimation target.** The authors contrast the posterior mean with the mode. In their bimodal illustration the mean lies between the peaks, in a region of low probability. They distinguish maximising the marginal density of the current state from maximising a joint trajectory density (pp. 2451–2453, Fig. 1 and Eqs. 2–4).
2. **Compare estimators.** The discrete EKF linearises the system at each step. The authors also clip filtered values to admissible bounds. MHE enforces bounds during local nonlinear optimisation and uses a smoothing approximation for the contribution of older measurements (pp. 2452–2453, 2455–2456, 2458).
3. **Diagnose failure.** They solve the noise-free EKF fixed-point equations and compare the resulting concentrations with the true equilibria. Separate simulations include process and sensor noise. The first example uses pressure measurements in a batch reactor and a continuously stirred tank reactor (CSTR). A second batch example introduces a synthetic measurement with multiple physically admissible equilibria (pp. 2453–2458, Eqs. 5–10 and 17–44).
4. **Vary the available information.** The second example changes the initial guess, concentration bounds and number of measurements in the window. The authors also measure mean CPU time per update in GNU Octave on a 2.0 GHz processor using the NMPC toolbox for MHE (pp. 2457–2459, Tables 3–4).

## Mathematical Formulation

### Estimation targets and arrival cost

The sampled model with process disturbance $w_k$ and measurement error $v_k$ is (p. 2452, Eq. 1)

$$
\begin{aligned}
x_{k+1}&=F(x_k,u_k)+G(x_k,u_k)w_k,\qquad w_k\sim\mathcal N(0,Q_k),\\
y_k&=h(x_k)+v_k,\qquad v_k\sim\mathcal N(0,R_k).
\end{aligned}
$$

Here $x_k$ denotes the state at sample $k$, $u_k$ the known input held over the sampling interval, $F$ the integrated process model, $G$ the disturbance input matrix, $h$ the observation function and $y_k$ the measurement. $Q_k$ and $R_k$ are covariance matrices (p. 2452).

Let $T$ denote the current index, $N$ the number of measurements in the window, $a=T-N+1$ and $x_{i:j}$ the sequence from $i$ to $j$. With $p$ denoting a conditional density, the three estimation targets are (pp. 2452–2453, Eqs. 2–4, consistent sequence notation)

$$
\begin{aligned}
x_T^+ &= \arg\max_{x_T} p(x_T\mid y_{0:T}),\\
x_{0:T}^* &= \arg\max_{x_{0:T}} p(x_{0:T}\mid y_{0:T}),\\
x_{a:T}^* &= \arg\max_{x_{a:T}} p(x_{a:T}\mid y_{0:T}).
\end{aligned}
$$

The last expression retains conditioning on the complete measurement history. The arrival cost represents information preceding the window. The filtering approximation penalises deviations of the first window state from a prior estimate. The smoothing approximation penalises deviations along the trajectory. A uniform prior removes the initial deviation penalty. A local Gaussian approximation can favour one of several modes (p. 2453, §2.2).

### EKF update and failure criterion

With superscripts $-$ and $+$ denoting predicted and updated quantities, $P_k^-$ the predicted error covariance, $C_k$ the observation Jacobian and $L_k$ the filter gain, the measurement update is (pp. 2453–2454, Eqs. 7–8)

$$
\begin{aligned}
L_k&=P_k^- C_k^\top(C_kP_k^- C_k^\top+R_k)^{-1},\\
\hat x_k^+&=\hat x_k^-+L_k\bigl(y_k-h(\hat x_k^-)\bigr).
\end{aligned}
$$

In the absence of noise and model error, the authors define one form of failure by $\lim_{k\to\infty}\lVert\hat x_k^+-x_k\rVert>\epsilon$ for some $\epsilon>0$. At an incorrect model equilibrium that reproduces the observed output, the innovation vanishes. The authors check the full state and covariance fixed-point conditions for their examples (pp. 2453–2455, Eqs. 5–12).

### Measurement ambiguity in the batch model

The state is $x=[c_A,c_B,c_C]^\top$, where $c_j$ is the molar concentration of species $j$. With $R_{\rm gas}$ the ideal gas constant and $\Theta$ the reactor temperature, the two noise-free observation functions are (pp. 2455, 2457, Eqs. 20 and 41)

$$
h_1(x)=R_{\rm gas}\Theta(c_A+c_B+c_C),\qquad
h_2(x)=-c_A+c_B+c_C.
$$

For the pressure measurement, the equilibrium polynomial admits only one physically realisable solution in Example 1. With changed rate constants and the synthetic observation $h_2$, the polynomial in $c_B$ has two positive roots and one negative root. Non-negativity alone therefore leaves two candidates in Example 2 (pp. 2456–2457, Eqs. 24–29 and 40–42).

## Assumptions

- The input sequence is known and $G$ has full column rank. The authors use Gaussian noise for this formulation and explain that MHE can also accommodate other distributions (pp. 2452–2453).
- Example 1 uses well-mixed isothermal reactors. In the constant-volume batch case the true initial state is $[0.5,0.05,0]^\top$ and the prior mean is $[0,0,4]^\top$. The sampling interval is 0.25 time units, with initial covariance $0.5^2 I_3$, $G_k=I_3$, $Q_k=0.001^2 I_3$ and $R_k=0.25^2$, where $I_3$ is the three-dimensional identity (p. 2455, Eqs. 21–23).
- Example 2 changes the four rate constants to $[0.5,0.4,0.2,0.1]^\top$ and the measurement variance to $0.1^2$. The authors explicitly describe the new output as artificial (p. 2457, Eqs. 40–41).

## Key Findings

| Evaluation | Conditions and results | Original evidence |
| --- | --- | --- |
| Batch reactor | The noise-free EKF steady state was $[-0.0122,-0.1364,1.1746]^\top$ versus the actual $[0.0224,0.2006,0.6411]^\top$. Clipping produced a transient pressure overestimate of three orders of magnitude. Non-negative MHE recovered the states with 11 measurements spanning 2.5 time units. | pp. 2455–2456, Figs. 2–4 and Table 1 |
| CSTR | The EKF gave $c_A=-0.0274$ and $c_B=-0.2393$ versus 0.0124 and 0.1837 at the true noise-free equilibrium. Clipping overestimated pressure by up to two orders of magnitude. Constrained MHE converged with the same 11-measurement window. | pp. 2457–2458, Figs. 5–7 and Table 2 |
| Initialisation | With $x\ge0$ and prior mean $[3,0.1,3]^\top$, MHE converged at $N=11$ and the EKF failed. Given $[4,0,4]^\top$, both failed under the same bounds. | pp. 2457–2458, Table 3 |
| Bound and horizon interaction | Starting from $[4,0,4]^\top$, MHE succeeded at $N=11$ with $0\le c_j\le4.5$. With the upper bound relaxed to 5.5, MHE remained on a constraint at $N=11,21$ and converged at $N=41$ (10 time units). The clipped EKF remained on the constraint for both upper bounds. | p. 2458, Eqs. 43–44 and Table 3 |
| Computation | For the batch and CSTR cases in Example 1, mean EKF/MHE times were 0.003/0.737 s and 0.005/0.676 s per step, respectively. In Example 2, the EKF took 0.006 s and MHE took 1.756, 4.712 and 6.899 s at $N=11,21,41$. | pp. 2458–2459, §3.4 and Table 4 |

## Limitations

**Local optimisation.** The authors attribute the boundary solution in Example 2 to attraction towards an infeasible mode. They propose that a short window may contain too little information to overcome bias in the arrival cost. Switching to a uniform prior is a proposed remedy without a comparative result in Table 3 (pp. 2458–2459).

**Transcription and scope.** The left-hand sequence of Eq. 4 ends in $x_0$ in the PDF. This note uses $x_T$ as indicated by the maximisation variables and density on the right (p. 2453). Table 3 omits the duration numeral for $N=21$. The measurement count is explicit (p. 2458). The reactor timings provide no automotive execution-time guarantee (pp. 2458–2459).

**Implication for the project.** A friction MHE evaluation could vary the initial friction estimate, admissible interval and window length jointly. Recording time spent at each bound alongside prediction residuals and friction error would help identify persistent incorrect equilibria before passing estimates to MPC. This is a proposed vehicle experiment motivated by the reactor results (pp. 2456–2459, Tables 1–4).

## Evidence and Page References

The following passages are from \cite{haseltine2005}.

| Evidence | Printed page and location | Supporting passage |
| --- | --- | --- |
| Window and arrival cost | [p. 2453](../../literature/haseltine2005.pdf#page=3), §2.2 | “the effect of past data outside the current estimation horizon” |
| Clipping transient | [p. 2455](../../literature/haseltine2005.pdf#page=5), §3.2.1 | “pressure 3 orders of magnitude larger” |
| Physical equilibrium | [p. 2456](../../literature/haseltine2005.pdf#page=6), §3.2.1 | “only one physically realizable steady state” |
| Synthetic output | [p. 2457](../../literature/haseltine2005.pdf#page=7), §3.3 | “the measurement has no physical meaning” |
| Horizon sensitivity | [p. 2458](../../literature/haseltine2005.pdf#page=8), §3.3 | “increasing the horizon remedies this problem” |
| Local optimisation | [p. 2459](../../literature/haseltine2005.pdf#page=9), §4 | “the inability to identify multiple modes” |

## Related Concepts

- [[Concepts/Moving horizon estimation|Moving horizon estimation]]
- [[Concepts/Extended Kalman filtering|Extended Kalman filtering]] (pending)
- [[Concepts/Arrival cost|Arrival cost]]
- [[Concepts/State constraints|State constraints]]
- [[Concepts/Tyre-road friction estimation|Tyre-road friction estimation]]

## Related Papers

- [[Papers/rao2000|Rao and Rawlings (2000) — Nonlinear moving horizon state estimation]]
- [[Papers/zanon2013|Zanon et al. (2013) — Combined state and friction coefficient estimation]]
- [[Papers/kebbati2025|Kebbati et al. (2025) — Moving horizon state estimation for autonomous racing]]
