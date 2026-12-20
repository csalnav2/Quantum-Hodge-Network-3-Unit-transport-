# Quantum Hodge Network · Flow and Aligned Wigner Studio

### Topological Edge-Current Decomposition, Autonomous Simplicial Growth, and Multi-Mode Phase-Space Wigner Diagnostics on Hyperspherical Quantum Networks ($S^2$, $S^3$, $S^4$, $S^7$)

The Quantum Hodge Network is a topological framework for modeling quantum information transfer and harnessing distributed quantum memory across dynamic networks. By combining discrete Hodge flow decomposition with phase-space Wigner diagnostics, this project investigates noise-resilient topologies for storing and disseminating quantum states—designed to serve as modular patches or quantum information reservoirs within larger quantum infrastructure.

> **Code & Archive Access Notice:** This repository publishes the mathematical formulation, architectural overview, verified benchmark summaries, and cryptographic artifact digests for the **Quantum Hodge Network · Flow and Aligned Wigner Studio**. Full executable solver code, interactive WebGL/SVG dashboard modules, and lossless simulation archives are distributed **under approved research and technical collaboration** via a **timestamped application and approval workflow** (see **Code Access, Collaboration Policy & Timestamped Application** below).

## Overview

The **Quantum Hodge Network · Flow and Aligned Wigner Studio** is a self-contained numerical physics and visualization framework designed to audit quantum excitation transport, delocalized logical-qubit memory, and phase-space interference across **fixed-final** versus **autonomously growing** simplicial complexes embedded on unit hyperspheres ($S^2$, $S^3$, $S^4$, $S^7$).

Rather than conflating graph connectivity, local probability currents, entanglement, and logical-qubit recoverability, the framework evaluates each layer explicitly:

1. **Discrete Exterior Calculus on Simplicial Graphs:** Decomposes quantum probability currents along oriented links into orthogonal **gradient (exact)**, **curl (coexact)**, and **harmonic** components governed by the discrete Hodge 1-Laplacian.
2. **Matched Fixed vs. Growing Topologies:** Compares a **Fixed-Final** reference network (initialized at $t = 0$ with all 11 terminal nodes and 18 links) against a **Growing** network (initialized with 6 seed nodes and 8 links, grafting 5 reserve sites and 10 links at deterministic probe-validated timestamps) across **closed Hermitian**, **open Lindblad (CPTP)**, and **monitored non-Hermitian no-jump** regimes.
3. **Aligned Multi-Mode Wigner Phase-Space Surfaces:** Evaluates displaced-parity Wigner quasiprobability distributions—alongside signed **Growing − Fixed** ($\Delta W$) difference maps—across the 12-level regular network register, a **Nested 2-Mode Harmonic Oscillator** memory ($7 \times 7$ levels), a **Five-Mode ABABA** correlated register ($7^5$ levels), and a **Bare Handoff** write endpoint.
4. **Information-Theoretic & Erasure-Scored Recovery Audits:** Benchmarks classical site-plus-vacuum readout Fisher Information against Symmetric Logarithmic Derivative (SLD) Quantum Fisher Information (QFI), Bures/Berry/Uhlmann geometric diagnostics, and Choi-matrix negativity upper bounds with vacuum loss scored strictly as erasure rather than post-selected away.

**Scientific Scope & Boundaries:** All trajectories and phase-space surfaces represent classical finite-dimensional numerical simulations in dimensionless model units ($\hbar = 1$) using exact sparse/dense matrix exponentials and completely positive trace-preserving (CPTP) Strang splitting. No physical quantum-hardware execution, asymptotic quantum advantage, material crystal prediction, or continuum PINN surrogate is claimed.

## Mathematical Formulation

### 1. Simplicial Complexes and the Discrete Hodge 1-Laplacian

Let $\mathcal{K} = (V, E, F)$ be an oriented 2-dimensional finite simplicial complex with vertex set $V$ ($\lvert V \rvert = n$), oriented edge set $E$ ($\lvert E \rvert = m$, ordered by increasing vertex index $u \lt v$), and filled triangular face set $F$ ($\lvert F \rvert = f$).

Let $B_1 \in \lbrace -1, 0, +1 \rbrace^{n \times m}$ denote the signed vertex-edge incidence operator (tail $-1$, head $+1$) and $B_2 \in \lbrace -1, 0, +1 \rbrace^{m \times f}$ denote the signed edge-face boundary operator. Because the boundary of a face boundary vanishes, the chain complex satisfies the fundamental topological identity:

$$
B_1 B_2 = 0
$$

Equipping 0-cochains, 1-cochains, and 2-cochains with standard Euclidean inner products, the discrete **Hodge 1-Laplacian** acting on edge space $\mathbb{C}^m$ is:

$$
L_1 = B_1^\top B_1 + B_2 B_2^\top
$$

In the **edge-sector coevolution demonstrator**, single-excitation edge states $\lvert \psi \rangle \in \mathbb{C}^m$ evolve under $\psi(t + \Delta t) = e^{-i H_{\mathrm{edge}} \Delta t}\psi(t)$ with the dimensionless Hermitian Hamiltonian:

$$
H_{\mathrm{edge}} = \frac{3}{\lVert L_1 \rVert_F} L_1 + D(\theta) + \frac{0.6}{\lVert A \rVert_F} A, \qquad A = B_1^\top B_1 - \mathrm{diag}(B_1^\top B_1), \qquad D_{ee} = \frac{\theta_u + \theta_v}{2}
$$

where the explicit off-diagonal adjacency mixing term $A$ lifts the $L_1 = 4I$ degeneracy on closed tetrahedral surfaces, and $\theta \in \mathbb{R}^8$ are bounded site potentials parameterized by control coordinates $q \in [-1.5, 1.5]^2$. Local parameter sensitivity is quantified by the positive-semidefinite $8 \times 8$ Jacobian Gram matrix $J^\top J$ (distinct from topological connectivity), where:

$$
J_{ej} = \frac{\partial \lvert \psi_e(t + \Delta t) \rvert^2}{\partial \theta_j}
$$

### 2. Hyperspherical Embeddings ($S^d$) and Delocalized Logical Qubit Encoding

In the **Spherical Qubit Lab**, sites $u \in \lbrace 0, \dots, N - 1 \rbrace$ are placed at fixed unit vectors $x_u \in S^d \subset \mathbb{R}^{d+1}$ for sphere dimensions $d \in \lbrace 2, 3, 4, 7 \rbrace$ ($\lVert x_u \rVert_2 = 1$). While browser views project coordinates orthographically onto three display axes, all physical couplings and candidate grafts use exact ambient geodesic distances on $S^d$:

$$
d_{uv} = \arccos\left(\mathrm{clip}(x_u^\top x_v, -1, 1)\right)
$$

Active edges $(u, v) \in E(t)$ carry symmetric Gaussian hopping amplitudes:

$$
H_{uv}(t) = H_{vu}(t) = 0.31 \exp\left(-\frac{d_{uv}^2}{2 \cdot 1.25^2}\right)
$$

The physical register spans the single-excitation site basis augmented by an explicit vacuum state $\lvert \mathrm{vac} \rangle$ accounting for excitation loss, yielding $\mathcal{H} = \mathrm{span}\lbrace \lvert 0 \rangle, \dots, \lvert N - 1 \rangle, \lvert \mathrm{vac} \rangle \rbrace \cong \mathbb{C}^{N+1}$. On the initial 6-site seed complex ($N_{\mathrm{init}} = 6$, $8$ edges, $2$ filled triangles $(0,1,2)$ and $(3,4,5)$), one logical qubit is encoded across two orthonormal Fourier codewords:

$$
\lvert 0_L \rangle = \frac{1}{\sqrt{6}} \sum_{j=0}^{5} \lvert j \rangle, \qquad \lvert 1_L \rangle = \frac{1}{\sqrt{6}} \sum_{j=0}^{5} e^{2\pi i j / 6} \lvert j \rangle
$$

with zero initial amplitude on reserve sites ($j \ge 6$) and $\lvert \mathrm{vac} \rangle$. Representative states take the Bloch form (default $\theta = \pi/2$, $\phi = \pi/4$):

$$
\lvert \psi(\theta, \phi) \rangle = \cos\left(\frac{\theta}{2}\right)\lvert 0_L \rangle + e^{i\phi}\sin\left(\frac{\theta}{2}\right)\lvert 1_L \rangle
$$

while full channel diagnostics introduce an untouched 2-dimensional spectator reference qubit $R$ initialized in the maximally entangled logical Bell state $\lvert \Phi_L^+ \rangle = \frac{1}{\sqrt{2}}(\lvert 0_R 0_L \rangle + \lvert 1_R 1_L \rangle)$.

### 3. Quantum Probability Currents and 3-Way Orthogonal Hodge Decomposition

For any register density matrix $\rho(t) \in \mathbb{C}^{(N+1) \times (N+1)}$, the instantaneous signed excitation current along oriented active edge $e = (u \to v)$ is:

$$
J_{u \to v}(t) = 2 \mathrm{Im}\left(H_{vu}(t)\rho_{uv}(t)\right) = 2 \mathrm{Im}\left(H_{uv}^{\ast}(t)\rho_{uv}(t)\right)
$$

Let $p_u(t) = \rho_{uu}(t)$ denote site occupation probabilities. Under closed-system evolution, nodal probability continuity reads $\dot{p} = B_1 J$; with site-dependent amplitude loss rate $\gamma_u \ge 0$, continuity generalizes to:

$$
\dot{p}_u(t) = (B_1 J(t))_u - \gamma_u p_u(t), \qquad \dot{\rho}_{\mathrm{vac},\mathrm{vac}}(t) = \sum_{u=0}^{N-1} \gamma_u p_u(t)
$$

By the finite-dimensional **Hodge Decomposition Theorem** on the active complex $\mathcal{K}(t)$, the edge-current vector $J(t) \in \mathbb{R}^{\lvert E(t) \rvert}$ splits uniquely into three pairwise orthogonal subspaces:

$$
\mathbb{R}^{\lvert E \rvert} = \mathrm{im}(B_1^\top) \oplus \mathrm{im}(B_2) \oplus \ker(L_1)
$$

$$
J(t) = J_{\mathrm{grad}}(t) + J_{\mathrm{curl}}(t) + J_{\mathrm{harm}}(t) = B_1^\top \varphi(t) + B_2 \chi(t) + h(t)
$$

| Hodge Component | Subspace Definition | Physical & Topological Role |
| :--- | :--- | :--- |
| **Gradient (Exact)** | $J_{\mathrm{grad}} = P_{\mathrm{grad}} J = B_1^\top \varphi \in \mathrm{im}(B_1^\top)$ | Potential-driven flow carrying **100% of nodal divergence** ($B_1 J = B_1 B_1^\top \varphi$); satisfies $B_2^\top J_{\mathrm{grad}} = 0$. |
| **Curl (Coexact)** | $J_{\mathrm{curl}} = P_{\mathrm{curl}} J = B_2 \chi \in \mathrm{im}(B_2)$ | Divergence-free local circulation around **filled 2-simplices (triangular faces)**; satisfies $B_1 J_{\mathrm{curl}} = 0$. |
| **Harmonic** | $J_{\mathrm{harm}} = (I - P_{\mathrm{grad}} - P_{\mathrm{curl}}) J = h \in \ker(L_1)$ | Simultaneously divergence-free and curl-free global flow ($B_1 h = 0$, $B_2^\top h = 0$) around **unfilled topological 1-cycles** ($\dim \ker L_1 = \beta_1$). |

### 4. Dynamical Regimes and Knill–Laflamme Preservation Conditions

All three dynamical branches share the exact same deterministic topology-growth schedule $\lbrace t_k \rbrace$:

**Closed Hermitian Evolution:** Piecewise constant $H(t)$ propagates $\rho(t + \Delta t) = U(\Delta t)\rho(t)U(\Delta t)^\dagger$ via exact spectral decomposition $U(\Delta t) = e^{-i H \Delta t}$. At a site birth, the state is isometrically embedded into the preallocated register with zero initial amplitude on the newly activated site.

**Open Trace-Preserving Lindblad Evolution:** Combines coherent hopping with site-local amplitude loss $L_{\mathrm{loss}, u} = \sqrt{\gamma_u}\lvert \mathrm{vac} \rangle\langle u \rvert$ and local pure dephasing $L_{\mathrm{deph}, u} = \sqrt{\gamma_\phi}\lvert u \rangle\langle u \rvert$ (default $\gamma_\phi = 0.07$ on active sites, $\Delta t = 0.04$). Integration composes exact CPTP maps via symmetric Strang splitting:

$$
\rho(t + \Delta t) = \left(\mathcal{D}_{\Delta t / 2} \circ \mathcal{U}_{\Delta t} \circ \mathcal{D}_{\Delta t / 2}\right)(\rho(t))
$$

Over each half-step $\tau = \Delta t / 2$, off-diagonal site coherences ($u \neq v$, $u,v \lt N$) damp by $\exp\left(-\frac{\tau}{2}(\gamma_u + \gamma_v + 2\gamma_\phi)\right)$, diagonal site populations damp by $e^{-\tau \gamma_u}$, and vacuum population increases by $\sum_{u=0}^{N-1}(1 - e^{-\tau \gamma_u})\rho_{uu}$, strictly preserving $\mathrm{Tr}(\rho) = 1$ and $\rho \succeq 0$.

**Effective Non-Hermitian (Monitored No-Jump) Evolution:** Generates the unnormalized conditional trajectory prior to jump detection via:

$$
H_{\mathrm{eff}} = H - \frac{i}{2}\sum_{k} L_k^\dagger L_k, \qquad \tilde{\rho}(t + \Delta t) = e^{-i H_{\mathrm{eff}} \Delta t}\tilde{\rho}(t)e^{i H_{\mathrm{eff}}^\dagger \Delta t}
$$

where $p_{\mathrm{surv}}(t) = \mathrm{Tr}[\tilde{\rho}(t)] \in (0, 1]$ is the no-jump branch survival probability and $\rho_{\mathrm{cond}}(t) = \tilde{\rho}(t) / p_{\mathrm{surv}}(t)$ is the post-selected state.

Let $P = \lvert 0_L \rangle\langle 0_L \rvert + \lvert 1_L \rangle\langle 1_L \rvert$ be the projector onto the 2D logical code subspace:

* **Passive Closed Storage:** Sufficient condition $H(t) P = E(t) P$ prevents leakage and relative logical phase drift.
* **Exact Open-Channel Recovery (Knill–Laflamme):** For CPTP Kraus operators $\lbrace E_a \rbrace$, exact recoverability requires $P E_a^\dagger E_b P = c_{ab} P$ for Hermitian scalars $c_{ab}$.
* **State-Independent No-Jump Recoverability:** For conditional Kraus evolution $K$, distortion-free conditional storage requires $P K^\dagger K P = p P$ with survival weight $p \gt 0$ and a known restoring isometry.

### 5. Autonomous Site-Birth Scheduler and Subspace Overlap Certificate

At candidate growth intervals ($\Delta t_{\mathrm{growth}} = 1.0$), the scheduler proposes reserve sites from a seeded pool ($N_{\mathrm{pool}} = 16$). A candidate complex $\mathcal{K}_{\mathrm{prop}}$ is accepted only if it satisfies all structural and quantum-memory constraints simultaneously:

* **Graph & Spectral Bounds:** Connected attachment, maximum vertex degree $\deg(v) \le 6$, and spectral norm $\lVert H_{\mathrm{prop}} \rVert_2 \le 1.15$.
* **Homological Hole Preservation:** Retains a designated non-trivial 1-cycle ($\beta_1 \ge 1$) of the initial complex.
* **Short-Horizon Logical Overlap Bound:** Propagating the orthonormal logical code basis $V_0 = [\lvert 0_L \rangle, \lvert 1_L \rangle]$ over probe horizon $\tau_{\mathrm{probe}} = 0.24$ on both the current graph ($V_{\mathrm{curr}}$) and proposed graph ($V_{\mathrm{prop}}$) forms the $2 \times 2$ overlap matrix:

$$
M = V_{\mathrm{curr}}^\dagger V_{\mathrm{prop}} \in \mathbb{C}^{2 \times 2}
$$

Aligning global phase $\alpha$ and defining the Hermitian real part $\mathrm{Re}_{\mathrm{Herm}}(e^{-i\alpha} M) = \frac{1}{2}(e^{-i\alpha} M + e^{i\alpha} M^\dagger)$, the worst-case same-input state fidelity across all Bloch states is lower-bounded by:

$$
F_{\mathrm{probe}} \ge \max_{\alpha \in [0, 2\pi)} \left[\max\left(0, \lambda_{\min}\left(\mathrm{Re}_{\mathrm{Herm}}(e^{-i\alpha} M)\right)\right)\right]^2 \ge s_{\min}
$$

(default threshold $s_{\min} = 0.97$), alongside subspace capture $\sigma_{\min}^2(M)$ (smallest squared singular value of $M$). Rejected grafts leave the active topology unchanged.

### 6. Multi-Mode Displaced-Parity Wigner Functions and Signed Difference Maps

For a bosonic or finite-level Fock mode with annihilation operator $a$, number operator $n = a^\dagger a$, and phase-space displacement operator $D(\alpha) = \exp(\alpha a^\dagger - \alpha^{\ast} a)$ ($\alpha \in \mathbb{C}$), the **displaced parity kernel** is:

$$
\Delta(\alpha) = \frac{2}{\pi} D(\alpha) (-1)^{a^\dagger a} D(\alpha)^\dagger
$$

For an $m$-mode density matrix $\rho$, evaluating a 2D phase-space slice along mode $k$ while holding spectator displacements $\lbrace \alpha_j \rbrace_{j \neq k}$ fixed contracts spectator kernels into the effective single-mode Hermitian operator:

$$
Q_k = \mathrm{Tr}_{j \neq k}\left[\rho \left(I_k \otimes \bigotimes_{j \neq k} \Delta(\alpha_j)\right)\right], \qquad W(\alpha_1, \dots, \alpha_m) = \mathrm{Tr}\left[Q_k \Delta(\alpha_k)\right]
$$

**Single-Mode Marginal vs. Joint Slice:** Replacing every spectator kernel $\Delta(\alpha_j)$ ($j \neq k$) by the identity $I_j$ yields the partial-trace marginal $W_k(\alpha_k) = \mathrm{Tr}[\rho_k \Delta(\alpha_k)]$. Conditioned on register capture weight $p_{\mathrm{cap}} = \mathrm{Tr}(\rho) \gt 0$, magnitudes satisfy exact parity bounds:

$$
\left\lvert W_{\mathrm{joint, cond}}(\alpha_1, \dots, \alpha_m) \right\rvert = \frac{\lvert W(\alpha_1, \dots, \alpha_m) \rvert}{p_{\mathrm{cap}}} \le \left(\frac{2}{\pi}\right)^m, \qquad \left\lvert W_{\mathrm{marg, cond}}(\alpha_k) \right\rvert \le \frac{2}{\pi} \approx 0.636620
$$

**Evaluated Phase-Space Models:**

1. **Regular Network Register** ($t \in [0, 6]$): Maps $\lvert \mathrm{vac} \rangle$ and the 11 sorted terminal site modes onto Fock levels $\lvert 0 \rangle, \dots, \lvert 11 \rangle$ (with an optional reduced logical-qubit mapping onto normalized even/odd oscillator cat states or $\lvert 0 \rangle / \lvert 1 \rangle$ Fock states).
2. **Nested Two-Mode Oscillator Memory** ($t \in [0, 2]$, $41$ samples at $\Delta t = 0.05$, $7 \times 7$ levels): Evolves under the cross-Kerr and beam-splitter Hamiltonian below across four $0.5$-unit stages $(s, g) \in \lbrace (1, 0.11), (1, 0), (-1, 0.11), (1, 0) \rbrace$ with Lindblad loss, gain, and number-dephasing rates $(0.036, 0.010, 0.017)$ on mode $A$ and $(0.054, 0.014, 0.023)$ on mode $B$. Taylor matrix-exponential degree $d$ is chosen so that the single-step remainder satisfies $e^{\lVert M \rVert_\infty}\lVert M \rVert_\infty^{d+1}/(d+1)! \lt 2 \times 10^{-18}$ for $M = \Delta t \mathcal{L}$.

$$
H_{\mathrm{nested}} = s\left(0.77 n_A + 1.09 n_B + 0.33 n_A n_B + g(a^\dagger b + b^\dagger a)\right)
$$

3. **Five-Mode ABABA Storage** ($t \in [0, 2]$, $41$ samples, $7^5$ register): Propagates a correlated 32-dimensional $\lbrace \lvert 0 \rangle, \lvert 1 \rangle \rbrace^{\otimes 5}$ write block through local 7-level dissipative oscillator channels without artificial post-selection.

**Signed Difference Map:** At matched model timestamps $t$ (such as the aligned window $t \in [0, 2]$), slice coordinates, and normalization convention, the signed topology differential is:

$$
\Delta W(\alpha; t) = W_{\mathrm{growing}}(\alpha; t) - W_{\mathrm{fixed}}(\alpha; t)
$$

### 7. Quantum Geometry, Phase Fisher Information, and Choi Erasure-Recovery Bounds

**Bures Statistical Distance & Geometric Holonomies:** Between density operators $\rho$ and $\sigma$ on the shared physical register (including $\lvert \mathrm{vac} \rangle$), root fidelity and Bures distance are:

$$
f(\rho, \sigma) = \mathrm{Tr}\sqrt{\sqrt{\rho}\sigma\sqrt{\rho}}, \qquad d_B(\rho, \sigma) = \sqrt{2 - 2 f(\rho, \sigma)}
$$

Virtual control-loop family probes $H(x, y) = H + x X + y Y$ evaluate discrete Fukui–Hatsugai–Suzuki plaquette Berry phases and SVD polar-factor Uhlmann parallel-transport holonomies of Gibbs states $e^{-\beta H(x,y)} / Z$, while closed-sector trajectories track shortest-geodesic Pancharatnam phases.

**Classical vs. SLD Quantum Fisher Information (QFI):** For encoded input phase $\phi$ (with parameter-independent graph schedule and noise rates fixed), complete projective site-plus-vacuum occupation readout $\lbrace p_x(\phi) \rbrace$ yields classical Fisher Information $F_{\mathrm{cl}}(\phi)$, upper-bounded via the Braunstein–Caves inequality by the Symmetric Logarithmic Derivative QFI $F_Q(\phi)$:

$$
F_{\mathrm{cl}}(\phi) = \sum_{x \in V \cup \lbrace \mathrm{vac} \rbrace} \frac{\left(\partial_\phi p_x(\phi)\right)^2}{p_x(\phi)} \le F_Q(\phi) = \mathrm{Tr}\left[\rho_\phi L_\phi^2\right], \qquad \frac{\partial \rho_\phi}{\partial \phi} = \frac{1}{2}\left(\rho_\phi L_\phi + L_\phi \rho_\phi\right)
$$

**Mutual Information Decomposition & Choi Negativity Ceiling (Vacuum as Erasure):** Let $\chi_{RB} \in \mathbb{C}^{2n \times 2n}$ ($n = d_{\mathrm{rec}} + 1$) be the normalized Choi state formed by sending half of a maximally entangled reference Bell state through the channel to a $d_{\mathrm{rec}}$-dimensional occupied receiver block plus decoupled vacuum erasure mode ($\mathrm{Tr}_B \chi_{RB} = I_2 / 2$).

* Reference-to-receiver quantum mutual information decomposes exactly into an arrival-flag term and an occupied-weighted term, $I_{\mathrm{total}} = I_{\mathrm{weighted}} + I_{\mathrm{flag}}$ (both terms can contain classical and quantum correlations).
* Let $Q_{\mathrm{occ}} \in \mathbb{C}^{2 d_{\mathrm{rec}} \times 2 d_{\mathrm{rec}}}$ be the occupied sub-block with arrival probability $p_{\mathrm{occ}} = \mathrm{Tr}(Q_{\mathrm{occ}})$ and partial-transpose negativity $\mathcal{N}(Q_{\mathrm{occ}}) = -\sum_{\lambda_i \lt 0} \lambda_i(Q_{\mathrm{occ}}^{T_R})$. Under strict **vacuum-as-erasure scoring** (erasures score $0$ overlap and are never discarded by post-selection), **every** CPTP decoder acting on the occupied receiver satisfies the rigorous two-sided Bell-overlap bounds:

$$
F_{\mathrm{Bell}}^{\mathrm{floor}} = \frac{1}{2}\lambda_{\max}\left(\mathrm{Tr}_B Q_{\mathrm{occ}}\right) \le F_{\mathrm{Bell}}^{\mathrm{decoded}} \le \min\left(p_{\mathrm{occ}}, \frac{p_{\mathrm{occ}}}{2} + \mathcal{N}(Q_{\mathrm{occ}})\right)
$$

## Verified Benchmark Results

### Matched-Schedule $S^4$ and $S^7$ Study (Seed 7, Open Channel, $t = 6.0$)

All four schedules share the exact same initial 6-site Fourier encoding ($\theta = \pi/2$, $\phi = \pi/4$), ambient coordinate pool, time grid ($\Delta t = 0.04$), and per-active-site Lindblad loss/dephasing law. **Frozen initial** remains on 6 sites (leaving the 5 growth-target receiver sites dormant), while **Growth**, **Fixed final** (11 sites from $t = 0$), and **Early switch** (6 sites until $t = 1.0$, then 11 sites) share the identical terminal graph.

| Geometry | Schedule | Receiver Pop. | Regional Log-Negativity (bits) | Readout FI ($F_{\mathrm{cl}}$) | Phase QFI ($F_Q$) | All-Trial Decoded Bell Overlap |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| $S^4$ | Frozen initial | 0.0000 | 0.0000 | 0.1408 | 0.4607 | 0.5650 |
| $S^4$ | Growth | 0.3483 | 0.2702 | 0.2464 | 0.4738 | 0.5646 |
| $S^4$ | Fixed final | 0.3404 | 0.2681 | 0.2938 | 0.5053 | 0.5703 |
| $S^4$ | Early switch | 0.4012 | 0.3484 | 0.2654 | 0.4902 | 0.5684 |
| $S^7$ | Frozen initial | 0.0000 | 0.0000 | 0.1259 | 0.4627 | 0.5656 |
| $S^7$ | Growth | 0.1278 | 0.1198 | 0.1197 | 0.4648 | 0.5693 |
| $S^7$ | Fixed final | 0.3605 | 0.2030 | 0.0949 | 0.4676 | 0.5747 |
| $S^7$ | Early switch | 0.3198 | 0.2120 | 0.1182 | 0.4716 | 0.5718 |

### Multi-Seed $S^7$ Open-Channel Transfer Audit ($t = 6.0$)

Auditing 8 archived $S^7$ seeds confirms that $I_{\mathrm{total}} = I_{\mathrm{weighted}} + I_{\mathrm{flag}}$ to machine precision ($\lt 10^{-10}$) and illustrates why mutual information or internal site-pair concurrence must not be conflated with logical qubit recovery (for example, in **Seed 23**, Growing increases total mutual information and strongest internal site-pair concurrence relative to Fixed-final, yet decoded logical Bell overlap decreases under the frozen nominal decoder and vacuum-as-erasure scoring).

| Seed | Fixed $I_{\mathrm{total}}$ (bits) | Growing $I_{\mathrm{total}}$ (bits) | Fixed Decoded Bell | Growing Decoded Bell | Fixed Max Pair Concurrence | Growing Max Pair Concurrence |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **7** | 0.330188 | 0.178831 | 0.198079 | 0.083362 | 0.209167 | 0.225709 |
| **11** | 0.497709 | 0.392758 | 0.281276 | 0.171952 | 0.168029 | 0.191095 |
| **23** | 0.412812 | 0.441700 | 0.236184 | 0.128647 | 0.141219 | 0.213251 |
| **41** | 0.243013 | 0.209149 | 0.143233 | 0.076827 | 0.140190 | 0.185844 |
| **59** | 0.263126 | 0.363884 | 0.155764 | 0.157481 | 0.205533 | 0.203636 |
| **71** | 0.331301 | 0.392358 | 0.200072 | 0.173373 | 0.159195 | 0.205266 |
| **83** | 0.327778 | 0.176143 | 0.199518 | 0.066233 | 0.163424 | 0.186425 |
| **97** | 0.143344 | 0.250285 | 0.096678 | 0.090301 | 0.178513 | 0.141934 |

**Synthetic Choi-Screen Controls** ($p_{\mathrm{occ}} = 0.60$, constant-output floor $0.15$): Coherent 60%-arrival fixture attains exact ceiling $0.60$; completely dephased 60%-arrival fixture ($\mathcal{N} = 0$) attains exact ceiling $0.30$.

## Studio Architecture (Available to Approved Collaborators)

The full Studio workspace (`208` verified source, data, and test modules) comprises four layers:

* **Core Hodge & Spherical Solvers** (`core.py`, `spherical_hodge.py`, `hodge_geometry.py`, `hodge_qfi.py`): Exact signed boundary construction ($B_1$, $B_2$), sparse unitary and symmetric CPTP split-step propagators, Bures/Berry/Uhlmann holonomy evaluators, SLD QFI solvers, and matched-observable reproduction pipelines (`research/matched_observables/`).
* **Full-Register & Multi-Mode Joint Wigner Engines** (`register/build.py`, `joint/build.py`, `joint/joint.js`): Reconstructs and cross-checks all 1,208 open-system regular network density matrices against logged site populations and edge currents ($\le 5 \times 10^{-11}$ roundoff tolerance) and evaluates 4D/10D displaced-parity slices in real time.
* **Interactive Studio & Standalone UHD HTML Exporter** (`app.py`, `launcher.py`, `offline_export/`, `comparison/`): Password-gated local/Colab server (`scrypt` in-memory hashing, host-only pre-login nonce, CSRF validation) plus credential-free standalone browser exports (`Quantum_Hodge_Sharp_Wigner_UHD.html` and `Quantum_Hodge_S7_Flow_Companion.html`) featuring SVG/Canvas dual-lane route guides, signed Hodge current overlays, hardware WebGL / Three.js 4K (`3840 × 2160`) Wigner terrains, and `151 × 151` signed $\Delta W$ difference maps.
* **Offline Verification Suite** (`test_*.py`, `test_*.cjs`, `register/check_solver.py`, `joint/test_joint.*`): End-to-end Python `unittest` and Node.js cross-checks validating $B_1 B_2 = 0$, trace/positivity, Hodge current reconstruction, 2,304 joint Wigner slices, and 2,304 marginal traces completely offline.

## Code Access, Collaboration Policy & Timestamped Application

### Distribution Policy

Full source code, interactive Colab/Jupyter Studio notebooks (`Quantum_Hodge_Aligned_Wigner.ipynb`), solver modules, and lossless simulation archives are **not released for unrestricted anonymous download**. Access is granted **under formal research, academic, or engineering collaboration** following review and approval.

Every collaboration request, review decision, and code handoff is recorded with **explicit ISO-8601 UTC timestamps** (`YYYY-MM-DDTHH:MM:SSZ`) and pinned SHA-256 artifact digests to preserve provenance, priority, and reproducibility.

### Step-by-Step Collaboration & Timestamped Release Workflow

| Stage | Action | Required Timestamp & Provenance Record |
| :--- | :--- | :--- |
| **1. Collaboration Inquiry** | Applicant submits a formal collaboration proposal via `[Collaboration Application Channel / Email]` detailing research objectives, intended application domain, and institutional/team affiliation. | `application_submitted_utc` logged upon receipt (`YYYY-MM-DDTHH:MM:SSZ`). |
| **2. Scope & Terms Review** | `[Project Lead / Maintainer Name]` reviews scientific alignment, attribution terms, and non-redistribution agreement (`[Collaboration Agreement / License Tier]`). | `review_completed_utc` and reviewer sign-off recorded. |
| **3. Collaboration Approval** | Upon approval, a unique collaboration ID and **Timestamped Approval Record** are issued to the collaborator before any code or archive transfer occurs. | `collaboration_approved_utc` permanently bound to the collaborator's application ID. |
| **4. Timestamped Code & Archive Provisioning** | Approved collaborators receive private repository access or the signed Studio bundle accompanied by a **Provisioning Timestamp** and SHA-256 verification manifest for downstream applications and publications. | `artifact_provisioned_utc` + verified SHA-256 checksums checked at step 1 unpack. |

### Collaboration Application Template

To request collaboration review and timestamped code access, submit the following details to **`[Maintainer Contact Email / Portal URL]`**:

```text
Subject: Quantum Hodge Studio — Collaboration & Code Access Application

1. Applicant Name & Role: [Full Name, Title]
2. Organization / Affiliation: [University / Research Lab / Company]
3. Official Contact Email & GitHub Handle: [Email, @github-handle]
4. Proposed Collaboration Scope: [1–2 paragraphs describing theoretical, numerical, or applied goals]
5. Planned Application & Downstream Use: [Target study, benchmark extension, or joint publication plan]
6. Agreement to Attribution & Non-Redistribution Terms: [Yes / Requested Custom Terms]
7. Applicant Submission Timestamp (UTC): [YYYY-MM-DDTHH:MM:SSZ]
```

### Cryptographic Provenance Manifest (For Approved Collaborators)

Once approved for collaboration and provisioned with the timestamped release package, verify integrity against the canonical SHA-256 digests below before running downstream applications:

| Artifact / Dataset | Canonical SHA-256 Digest |
| :--- | :--- |
| Studio Source Archive (`lzma`-decompressed ZIP payload) | `ed5bd9a9d0b1ef86d8b8d23ba993338128f743440b381a52676d033b8ed8de24` |
| Reconstructed Full-Register Wigner JSON (`ORIGINAL_DATA_SHA`) | `7d52453dd6ccf6b4ec46bad77dd923ec416b73a954bd1129d50f5d366f2f231a` |
| Four-Sphere Regular Replay Dataset (`wigner_replay.html` `run-data`) | `fd36e5be4af0d33967fac4aee98089562aa837519be6f82430b1663c5dde174e` |
| Phase-5 Multi-Mode Storage Reference (`results/flow_blocks.npz`) | `e923cf13d06f1a6f6c98f6d18a2196a933f1996d5ea2da89984610bfa571d4e6` |
| Standalone $S^7$ Growing/Open Flow Companion HTML | `19c4abe1ee71d9b33d1b5503b06030ca39fe11d509786e918d53f5333942a042` |

## Primary References

1. Lek-Heng Lim, *Hodge Laplacians on Graphs*, SIAM Review 62(3), 685–715 (2020). https://doi.org/10.1137/18M1223101
2. Göran Lindblad, *On the generators of quantum dynamical semigroups*, Communications in Mathematical Physics 48, 119–130 (1976). https://doi.org/10.1007/BF01608499
3. Jean Dalibard, Yvan Castin, and Klaus Mølmer, *Wave-function approach to dissipative processes in quantum optics*, Physical Review Letters 68, 580–583 (1992). https://doi.org/10.1103/PhysRevLett.68.580
4. Emanuel Knill and Raymond Laflamme, *Theory of quantum error-correcting codes*, Physical Review A 55, 900–911 (1997). https://doi.org/10.1103/PhysRevA.55.900
5. Samuel L. Braunstein and Carlton M. Caves, *Statistical distance and the geometry of quantum states*, Physical Review Letters 72, 3439–3443 (1994). https://doi.org/10.1103/PhysRevLett.72.3439
6. Takahiro Fukui, Yasuhiro Hatsugai, and Hiroshi Suzuki, *Chern Numbers in Discretized Brillouin Zone: Efficient Method of Computing (Spin) Hall Conductances*, Journal of the Physical Society of Japan 74, 1674–1677 (2005). https://arxiv.org/abs/cond-mat/0503172
7. Armin Uhlmann, *A gauge field governing parallel transport along mixed states*, Letters in Mathematical Physics 21, 229–236 (1991). https://doi.org/10.1007/BF00420373
8. Ryotaro Hayakawa, Yu-An Chen, and Min-Hsiu Hsieh, *Quantum Walks on Simplicial Complexes and Harmonic Homology*, Quantum 10, 2138 (2026). https://quantum-journal.org/papers/q-2026-06-15-2138/

## Contact & Maintainer

* **Maintainer / Principal Investigator:** `[Project Lead / Maintainer Name]`
* **Affiliation:** `[Institution / Organization Name]`
* **Collaboration Inquiries:** `[Maintainer Contact Email / Application Portal URL]`
* **Repository Status:** Active Research Prototype · Controlled Timestamped Collaboration Release
