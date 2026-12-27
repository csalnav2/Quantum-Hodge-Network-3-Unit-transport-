# Mathematical framework — Quantum Hodge Network

This document gives the public mathematical foundations and definitions used to interpret the studio and research extensions. Model-specific configuration and implementation details are retained separately. All displayed numerical examples are simulation outputs, not measured quantum-hardware performance.

## 1. Hyperspherical geometry, graph and quantum state

Let a finite set of sites be sampled on the unit sphere

```math
S^d=\{x\in\mathbb R^{d+1}:x^\top x=1\},\qquad d\in\{2,3,4,7\}.
```

The intrinsic geodesic distance is

```math
d_S(x_u,x_v)=\arccos(x_u^\top x_v).
```

A graph constructed from such sites can use these distances to determine admissible edges and coupling strengths. The graph is finite, and its topology depends on the selected edges and oriented faces. A rendered spherical boundary is not itself a dynamical boundary condition. Archived Phase 5 connected graphs and the independent geodesic spherical-chain extension are different model cohorts.

A single-excitation hopping Hamiltonian on the site space has the general Hermitian form

```math
H(t)=\sum_i\epsilon_i(t)|i\rangle\langle i| +\sum_{i\lt j}\left(H_{ij}(t)|i\rangle\langle j|+H_{ij}^*(t)|j\rangle\langle i|\right).
```

Where applicable, memory sites, vacuum/loss states and a reference qubit augment the Hilbert space. The density operator obeys

```math
\rho\succeq0,\quad\mathrm{Tr}\rho=1.
```

A trace-preserving open-system model on the specified enlarged space can use the Lindblad equation

```math
\dot\rho=-\frac{i}{\hbar}[H,\rho]+\sum_a\mathcal D[L_a]\rho,
```

```math
\mathcal D[L]\rho=L\rho L^\dagger-\frac{1}{2}\{L^\dagger L,\rho\}.
```

The fixed policy maintains its graph. Scheduled growth activates graph elements according to a predetermined rule. State-dependent feedback is a separate model in which state-derived signals change subsequent graph settings. Fixed and scheduled-growing graphs may share a final architecture without sharing their trajectories.

## 2. Derivation of the coherent probability current

Take the population at site $i$:

```math
p_i=\rho_{ii},\qquad \dot p_i=-\frac{i}{\hbar}\sum_j(H_{ij}\rho_{ji}-\rho_{ij}H_{ji})+\ell_i.
```

Hermiticity makes the second product the complex conjugate of the first. Therefore,

```math
\boxed{J_{j\to i}=\frac{2}{\hbar}\mathrm{Im}(H_{ij}\rho_{ji})},\qquad J_{i\to j}=-J_{j\to i}.
```

Here $\ell_i$ accounts for dissipative and other external exchange terms not represented in the designated graph current. Using a vertex-edge incidence matrix $B_1$ whose column has −1 at its tail and +1 at its head gives

```math
\dot{\mathbf p}=B_1\mathbf J+\boldsymbol\ell.
```

The current depends on both the coupling and coherence; population alone does not specify it. For a closed graph $\mathbf1^\top B_1=0$ and coherent hopping conserves total population. If population exchanges with vacuum or external memory, the ledger must account for those terms separately.

## 3. Discrete Hodge decomposition

Let $B_2$ be the oriented edge-face incidence matrix. The boundary-of-boundary identity is

```math
B_1B_2=0.
```

For the unweighted Euclidean edge inner product used in the cited audit, the edge Hodge Laplacian and projectors are

```math
L_1=B_1^\top B_1+B_2B_2^\top,
```

```math
P_G=B_1^\top(B_1B_1^\top)^+B_1,\quad P_C=B_2(B_2^\top B_2)^+B_2^\top,\quad P_H=I-P_G-P_C.
```

The superscript $+$ denotes the Moore–Penrose pseudoinverse. Applying these projectors to the same edge vector produces

```math
\boxed{\mathbf J=\mathbf J_G+\mathbf J_C+\mathbf J_H},\qquad \mathbf J_k=P_k\mathbf J.
```

Equivalently:

```math
\mathbf J=B_1^\top\phi+B_2\psi+\mathbf h,
```

```math
B_1\mathbf h=0,\quad B_2^\top\mathbf h=0.
```

The three components are orthogonal because the image spaces of $B_1^\top$ and $B_2$ are orthogonal by $B_1B_2=0$, and the harmonic part is their orthogonal complement. In particular,

```math
\|\mathbf J\|_2^2=E_G+E_C+E_H,\qquad E_k=\|\mathbf J_k\|_2^2.
```

The dimension of the harmonic subspace is

```math
\beta_1=m-\mathrm{rank}B_1-\mathrm{rank}B_2,
```

where $m$ is the edge count. This is a Betti number of the finite complex, not necessarily of its ambient hypersphere.

For any complete receiver vertex set $R$, its coherent net influx is

```math
I_R=\mathbf1_R^\top B_1\mathbf J=\mathbf1_R^\top B_1\mathbf J_G.
```

Curl and harmonic currents cancel algebraically across the complete receiver cut because they are divergence-free. They can still affect local circulating flow, coherences and later dynamics; the cancellation does not imply dynamical irrelevance.

When topology changes, compare currents on a common signed edge union, with absent edges zero-padded and projectors embedded on their respective active subspaces. Writing $\Delta P_k=P_k^g-P_k^f$ and using midpoint averages gives an exact identity:

```math
\Delta\mathbf J_k =\bar P_k\Delta\mathbf J+\Delta P_k\bar{\mathbf J}.
```

Thus a component change can come from changing current, changing decomposition geometry, or both. Across different graphs the component differences are not guaranteed to remain mutually orthogonal. A weighted model would require matching weighted adjoints and inner products; these equations must not silently be applied to a different metric.

## 4. Phase-kick perturbations

For a projector $P=P^\dagger=P^2$ onto a specified subset of states, use the convention

```math
U_\theta=e^{i\theta P}=I+(e^{i\theta}-1)P,\qquad \rho^+=U_\theta\rho^-U_\theta^\dagger.
```

For an instantaneous phase drive, $\theta$ represents the signed integrated pulse area. It is not an independent amplitude and duration scan. A finite-duration pulse model would need those separate parameters and simultaneous dynamics.

Relative to the $P\oplus(I-P)$ partition, write

```math
\rho^-=\begin{pmatrix} A & C\\ C^\dagger & B\end{pmatrix}.
```

The kick changes only cross-block coherences:

```math
\rho^+-\rho^-= \begin{pmatrix}0&(e^{i\theta}-1)C\\(e^{-i\theta}-1)C^\dagger&0\end{pmatrix}.
```

The singular values of this Hermitian difference are those of $(e^{i\theta}-1)C$, each repeated twice. The trace distance is therefore

```math
D(\rho^+,\rho^-)=2|\sin(\theta/2)|\,\|C\|_1.
```

This explains why opposite signed kicks have equal immediate displacement magnitude but may evolve differently afterward, and why the same nominal angle can produce different displacements in different initial states. Populations in the kicked basis do not jump; currents can jump because the coherence phases change. Smooth visualization should not erase that physical discontinuity.

The 0° case is a no-kick control. The 0–180° sweep does not cover signed asymmetry; −90° and 270° produce the same unitary in this projector convention, whereas +90° generally differs.

## 5. Receiver metrics and Wigner functions

For a normalized reduced state $\rho_R$, obtained by tracing out the remaining degrees of freedom,

```math
D(\rho_R^f,\rho_R^g)=\frac{1}{2}\|\rho_R^f-\rho_R^g\|_1.
```

A difference-of-responses contrast is a distinct quantity:

```math
\frac{1}{2}\|(\rho_R^{g,\theta}-\rho_R^{g,0})-(\rho_R^{f,\theta}-\rho_R^{f,0})\|_1.
```

It bounds the absolute change in fixed/growing trace distance by the reverse triangle inequality; it is not itself the ordinary trace distance between two density operators.

To quantify retrieval, an input may be entangled with an independent reference, and the target Bell projector evaluated on the receiver-reference state:

```math
F_{\rm Bell}=\langle\Phi|\rho_{AR}|\Phi\rangle.
```

Whether this is per attempted launch or conditional on a capture event must be explicit. Per-launch overlap includes erasure/no-capture outcomes. If a flagged successful state has capture probability $p_{\rm cap}$, the successful contribution to the unconditioned Bell overlap is $p_{\rm cap}F_{\rm Bell|cap}$. Different receiver decoders and conditioning conventions cannot be mixed.

Quantum mutual information and logarithmic negativity are

```math
I(A:R)=S(\rho_A)+S(\rho_R)-S(\rho_{AR}),\quad S(\rho)=-\mathrm{Tr}\rho\log_2\rho,
```

```math
E_N=\log_2\|\rho_{AR}^{T_R}\|_1.
```

For a two-qubit density operator, let the descending nonnegative $\lambda_i$ be square roots of the eigenvalues of $\rho\tilde\rho$, with $\tilde\rho=(\sigma_y\otimes\sigma_y)\rho^*(\sigma_y\otimes\sigma_y)$. Wootters' concurrence is

```math
C=\max(0,\lambda_1-\lambda_2-\lambda_3-\lambda_4).
```

For a parametrized family $\rho_\vartheta$, the symmetric logarithmic derivative solves

```math
\partial_\vartheta\rho_\vartheta=\frac{1}{2}(L_\vartheta\rho_\vartheta+\rho_\vartheta L_\vartheta),\qquad F_Q=\mathrm{Tr}(\rho_\vartheta L_\vartheta^2).
```

The relevant encoded parameter and subsystem must be named. A QFI for encoded logical phase is not automatically QFI for estimating the applied phase kick.

For oscillator phase space (complex coordinate $\alpha$), the displaced-parity convention is

```math
W(\alpha)=\frac{2}{\pi}\mathrm{Tr}[D^\dagger(\alpha)\rho D(\alpha)\Pi],\quad \Pi=(-1)^{a^\dagger a},
```

where $D(\alpha)=e^{\alpha a^\dagger-\alpha^*a}$. Its signed difference is $\Delta W=W_g-W_f$. Both quantities depend only on the state or reduced state plotted; a similar reduced Wigner function does not constrain all correlations in the full system.

## 6. Sampled information backflow and matched memory controls

For two distinct initial states evolved using the same specified channel, define

```math
D(t)=\frac{1}{2}\|\rho_1(t)-\rho_2(t)\|_1.
```

Trace distance contracts under CPTP maps. A CP-divisible evolution therefore cannot increase $D$ for any pair on the specified system. The BLP measure maximizes integrated positive growth over initial pairs:

```math
\mathcal N_{\rm BLP}=\max_{\rho_1(0),\rho_2(0)}\int_{\dot D\gt 0}\dot D(t)\,dt.
```

A saved discrete trajectory supplies a selected-pair lower-bound-style sampled witness, not a globally optimized value:

```math
\sigma_{+,j}=\frac{[D_j-D_{j-1}]_+}{t_j-t_{j-1}},\qquad \mathcal N_{\rm sampled}=\sum_j[D_j-D_{j-1}]_+.
```

Physical timestamps must be matched. Different sample rates may resolve different amounts of backflow. Distinguish the source, receiver, full reduced network and system-plus-environment. Receiver distinguishability can increase simply because information arrives; local source revival can arise from coherent internal transfer. Neither observation alone establishes external reservoir memory.

For an illustrative isolated memory degree of freedom coupled coherently to a system amplitude, consider

```math
\dot s=-ig a,\qquad\dot a=-ig s-\frac{\kappa}{2} a.
```

For $a(0)=0$,

```math
a(t)=-ig\int_0^te^{-\kappa(t-u)/2}s(u)\,du,
```

```math
\dot s(t)=-g^2\int_0^te^{-\kappa(t-u)/2}s(u)\,du.
```

The reduced amplitude has a finite memory kernel. This illustrative elimination explains the mechanism; an entire network may require additional terms. R27 tests finite coherent-reservoir coupling versus direct Markovian loss under matched Hamiltonians and initial input pairs, separately calibrating site survival and total survival. These are different controls and do not guarantee identical loss throughout a coupled network. A classical exponential filter of earlier graph currents is not, by itself, evidence of this quantum reservoir mechanism.

## 7. Feedback, graph interventions and lagged diagnostics

A phase kick and a graph schedule can be crossed. Let $Y_{ab}$ be an outcome with kick status $a\in\{0,1\}$ and imposed graph-schedule status $b\in\{0,1\}$, where $b=1$ uses the adaptive kicked-run schedule. Then

```math
Y_{11}-Y_{00}=(Y_{10}-Y_{00})+(Y_{11}-Y_{10}).
```

The crossed-schedule interaction is

```math
Y_{11}-Y_{10}-Y_{01}+Y_{00}.
```

These controlled replay contrasts distinguish the direct kick on a fixed schedule from the additional schedule effect within the model; they do not identify general causation outside the simulated intervention.

The proposed component/backflow association is evaluated on aligned trajectories:

```math
C_k(\tau)=\mathrm{Corr}(E_k(t),\sigma_+(t+\tau)).
```

Positive lag means the current feature precedes the backflow feature. Constants have undefined correlation. Independent graph-level train/held-out splits, block-bootstrap uncertainty, multiplicity control and population/coherence baselines are important because many time samples of the same trajectory are not independent. Lag association alone does not imply causation. R27 did not establish a robust universal component-specific predictor across held-out graph families.

## 8. Fourier spectra, persistent structures and growth events

For a uniformly sampled signed component on a fixed edge basis, mean-center and window the discrete signal:

```math
\widehat{\mathbf J}_{k,m}=\sum_{n=0}^{N-1}w_n(\mathbf J_{k,n}-\bar{\mathbf J}_k)e^{-2\pi i mn/N}.
```

A one-sided window-normalized periodogram is

```math
P_{k,m}=\frac{c_m\Delta t}{\sum_n w_n^2}\,\|\widehat{\mathbf J}_{k,m}\|_2^2,
```

with $c_m=2$ for positive interior frequencies and $1$ at DC and Nyquist where applicable. Frequency spacing is $1/(N\Delta t)$. The resulting power density integrates to the window-normalized fluctuation energy. Do not infer frequencies from irregular sampling or a presentation frame rate.

When topology and orthogonal projectors are fixed, squared spectral norms of the components add frequency by frequency. Time-varying projectors do not generally commute with Fourier transformation, and cross-terms can appear; fixed-topology windows are therefore a useful separate audit.

A finite-sample growth-event excess change in component magnitude can be defined as

```math
q_{k,j}=(\|J^g_k(t_j)\|-\|J^g_k(t_{j-1})\|)-(\|J^f_k(t_j)\|-\|J^f_k(t_{j-1})\|).
```

This is not a norm of the signed vector difference or an instantaneous discontinuity. The independent sampled growth-event study found no monotonic dimensional law or validated logarithmic/saturation law.

Persistent structures may be suggested by spectral or wavelet modes, but establishing them requires duration, robustness and predictive controls. A continuous-flow Lagrangian coherent-structure construction cannot be assumed to apply directly to a discrete graph without a justified flow or graph analogue.

## 9. Graph Ricci curvature

For a graph with unweighted shortest-path metric $d_G$, define the lazy random-walk measure at vertex $u$:

```math
\mu_u=\frac{1}{2}\delta_u+\frac{1}{2\deg(u)}\sum_{v\sim u}\delta_v.
```

For adjacent vertices, Ollivier–Ricci curvature is

```math
\kappa_{\rm OR}(u,v)=1-\frac{W_1(\mu_u,\mu_v)}{d_G(u,v)},
```

```math
W_1(\mu,\nu)=\min_{\pi\in\Pi(\mu,\nu)}\sum_{x,y}d_G(x,y)\pi(x,y).
```

The transport plan $\pi$ has marginals $\mu,\nu$. This is discrete architectural curvature, not continuum Ricci curvature of $S^d$, and not curvature of a quantum-state metric. The unweighted graph Forman edge curvature gives an alternative sensitivity diagnostic:

```math
\kappa_{\rm F}(u,v)=4-\deg(u)-\deg(v).
```

A current-weighted mean curvature depends algebraically on the measured current, so it cannot be treated as an independent architectural predictor of that current. R28's matched graph schedules have identical unweighted curvature regardless of memory setting; different backflow outcomes at equal curvature preclude a claim that curvature alone identifies memory. The curvature/current associations are observational and do not establish a causal control mechanism.

## Literature

These established works support the mathematical tools, not a claim of novelty or experimental validation for this project.

1. Lek-Heng Lim (2020), *Hodge Laplacians on Graphs*, SIAM Review. [10.1137/18M1223101](https://doi.org/10.1137/18M1223101).
2. Göran Lindblad (1976), *On the generators of quantum dynamical semigroups*, Communications in Mathematical Physics. [10.1007/BF01608499](https://doi.org/10.1007/BF01608499).
3. Heinz-Peter Breuer et al. (2009), *Measure for the Degree of Non-Markovian Behavior of Quantum Processes in Open Systems*, Physical Review Letters. [10.1103/PhysRevLett.103.210401](https://doi.org/10.1103/PhysRevLett.103.210401).
4. B. M. Garraway (1997), *Nonperturbative decay of an atomic system in a cavity*, Physical Review A. [10.1103/PhysRevA.55.2290](https://doi.org/10.1103/PhysRevA.55.2290).
5. Antoine Royer (1977), *Wigner function as the expectation value of a parity operator*, Physical Review A. [10.1103/PhysRevA.15.449](https://doi.org/10.1103/PhysRevA.15.449).
6. Samuel L. Braunstein & Carlton M. Caves (1994), *Statistical distance and the geometry of quantum states*, Physical Review Letters. [10.1103/PhysRevLett.72.3439](https://doi.org/10.1103/PhysRevLett.72.3439).
7. William K. Wootters (1998), *Entanglement of Formation of an Arbitrary State of Two Qubits*, Physical Review Letters. [10.1103/PhysRevLett.80.2245](https://doi.org/10.1103/PhysRevLett.80.2245).
8. G. Vidal & R. F. Werner (2002), *Computable measure of entanglement*, Physical Review A. [10.1103/PhysRevA.65.032314](https://doi.org/10.1103/PhysRevA.65.032314).
9. Yann Ollivier (2009), *Ricci curvature of Markov chains on metric spaces*, Journal of Functional Analysis. [10.1016/j.jfa.2008.11.001](https://doi.org/10.1016/j.jfa.2008.11.001).
10. Robin Forman (2003), *Bochner’s Method for Cell Complexes and Combinatorial Ricci Curvature*, Discrete & Computational Geometry. [10.1007/s00454-002-0743-x](https://doi.org/10.1007/s00454-002-0743-x).

