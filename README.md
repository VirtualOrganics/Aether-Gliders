# Aether-Gliders

Interactive WebGL2 (`RGBA32F`) continuum PDE laboratory and Shadertoy exports exploring **self-sustaining, non-merging 2D solitons, unwalled orbital wave-bullets, and dense stiff-medium rarefaction arches** — zero rigid bodies, zero painted tracks, and zero fake particle glue.

> **Live Demos (GitHub Pages):**
> 1. **Purwins + Snell Refraction & Waterfall Flow:** https://virtualorganics.github.io/Aether-Gliders/
> 2. **2D Saturable NLS + Unwalled Nonlocal Medium Well (`Wave Re(ψ)`):** https://virtualorganics.github.io/Aether-Gliders/nls_wave_bullets.html
> 3. **2D Dense Stiff Aether (`Pure Stiff GP` / Jones–Roberts Arches):** https://virtualorganics.github.io/Aether-Gliders/dense_aether_gp.html ([Visual Anatomy Diagram](https://virtualorganics.github.io/Aether-Gliders/dense_aether_anatomy.html))
>
> *(Requires WebGL2 + `EXT_color_buffer_float`; supports live ON/OFF ablation, Click+Drag launching, and Pause / Stop 0% GPU.)*

---

## 1. Purwins + Snell Refraction & Waterfall Flow (`index.html`)

### Motivation: Attraction Without Ignition

In standard 3-component Purwins (1999) gliders, the fast long-range inhibitor $c$ ($D_c = 64\,D_a$) provides a clean arm's-length exclusion buffer that stops gliders from merging into expanding Barkley waves — **but** it only produces repulsion/deflection.

Adding an excitatory overlap term directly into $\partial_t a$ couples attraction to ignition: any dip strong enough to bend gliders into a convoy or closed ring triggers single-spot splitting or spontaneous nucleation out of resting space.

**`index.html`** separates attraction from ignition completely by adding a 4th long-range **Dip / Cold-Lens** field $d(\mathbf{x}, t)$ coupled via two strictly **ignition-free** operators (zero source term added to $\partial_t a$):

$$\frac{\partial a}{\partial t} = r(d)\!\left[D_a\nabla^2 a + \lambda a - a^3 - b - k_3 c + k_1\right] - \mathbf{v}\cdot\nabla a$$
$$\frac{\partial b}{\partial t} = r(d)\!\left[\frac{D_b\nabla^2 b + a - b}{\tau}\right] - \mathbf{v}\cdot\nabla b$$
$$\frac{\partial c}{\partial t} = r(d)\!\left[D_c\nabla^2 c + a - c\right] - \mathbf{v}\cdot\nabla c$$
$$\frac{\partial d}{\partial t} = \frac{D_d\nabla^2 d + \mathrm{src}(a, b) - d}{\tau_d}$$

1. **Option 1 — Snell / Thermal Refraction (`SIM_MODE 1`):**  
   Local clock rate $r(d) = 1 / (1 + \alpha_{\text{ref}} d) \in [0.20, 1.0]$ slows propagation where dips overlap. By Snell's law, gliders curve inward toward the slower side. In flat resting medium $\partial_t a = 0$, so $r(d)\cdot 0 \equiv 0$ (mathematically zero ignition).
2. **Option 2 — Waterfall Inflow Advection (`SIM_MODE 2`):**  
   Surrounding medium flows inward to refill excavated dips with velocity $\mathbf{v} = +\beta\nabla d$, transporting $(a, b, c)$ via stable upwind advection ($-\mathbf{v}\cdot\nabla$). In flat resting medium $\nabla a = \mathbf{0}$, so advection cannot ignite empty space, while Purwins' $64\times$-faster thinning buffer $c$ still enforces hard arm's-length deflection up close.

### Verified 4-Gate C Telemetry (Purwins ON vs. OFF Ablation)

Verified in standalone compiled C (`192×128` periodic torus, pure continuum PDE):

| Mode | Gate 1 · Single Autonomy | Gate 2a · Convoy (`dy₀=6`) | Gate 2b · Ring (`R₀=24`, 3k steps) | Gate 3 · Collision |
|---|---|---|---|---|
| **0 · OFF (Plain Purwins)** | **PASS** (`n=1, A=31, d=49`) | `sep=19.7, dy=10.0` (drifts apart) | `n=8, R→71.0` (flies apart) | **PASS** (`n=2, A=52`) |
| **1 · Snell Refraction (`8.0`)** | **PASS** (`n=1, A=28, d=31`) | `sep=20.6, dy=8.0, tr=36` | `n=8, R=44.1, rot=+67°` | **PASS** (`n=2, A=54`) |
| **2 · Waterfall Flow (`2.20`)** | **PASS** (`n=1, A=20, d=30`) | **`sep=15.0, dy=0.0, tr=35`** | **`n=8, R=22.3, rot=+117°`** | **PASS** (`n=2, A=44`) |

---

## 2. 2D Saturable NLS + Unwalled Nonlocal Medium Well (`nls_wave_bullets.html`)

Inspired directly by Dan Wills' `SATURABLE_NLS` scenes in [`danwills/rdui`](https://github.com/danwills/rdui), this demo explores **unwalled** self-trapping orbits (no painted ring tracks or bowl boundaries) using a split-step unitary complex wave field $\psi(\mathbf{x}, t)$ coupled to an **instantaneous symmetric nonlocal medium well** $\Phi$:

$$i\frac{\partial \psi}{\partial t} = -\frac{1}{2}\nabla^2 \psi - \left(\frac{g\,|\psi|^2}{1 + s\,|\psi|^2} + g_\Phi\,\Phi\right)\psi, \qquad \Phi = G * G * |\psi|^2$$

### Key Physics & Findings
- **Zero Self-Drag Symmetry:** A lagging wake ($\tau_\Phi > 0$) sits slightly behind a moving bullet and brakes it via self-drag (cutting lone travel from `d = 99.3 → 5.4`). Making the nonlocal medium depression $\Phi$ instantaneous and spatially symmetric eliminates self-drag completely: a lone wave-bullet glides at constant speed (`d = 98.1`, norm drift `dP = 0.0000`) while multi-bullet formations bend cleanly into closed orbits.
- **Phase-Encoded Repulsion (`π vs 0 Hit`):** Opposite-phase ($\Delta\phi = \pi$) wave-bullets interfere destructively in the gap between them and bounce cleanly without merging.
- **View Modes:** Toggle **`Phase + Φ`** (phase hue + nonlocal well contours), **`Intensity`** ($|\psi|^2$), and **`Wave Re(ψ)`** (the real carrier wave ripples carrying internal momentum $\mathbf{k} = \nabla\theta$). Click & drag anywhere to sling new wave-bullets with phase `0` or `π`.

### Verified 4-Gate C Telemetry (`256²`, `DX = 0.45`, `DT = 0.08`)
- **Gate 1 (Single Bullet Autonomy):** `PASS` — lone bullet travels `d = 98.1`, norm error `dP = 0.0000`.
- **Gate 2a (Unwalled 6-Ring Orbit, `gΦ = 8.0`):** `PASS` — locks at radius `R = 30.2`, net rotation `rot = +181°` (flies apart cleanly when `Medium Φ: OFF`).
- **Gate 2b (Unwalled Binary Orbit, `gΦ = 14.0`):** `PASS` — locks at `sep = 17.4`, net rotation `rot = +598°`.
- **Gate 3 (`π vs 0` Head-On Collision):** `PASS` — discrete elastic bounce, zero merger.

---

## 3. 2D Dense Stiff Aether — Pure Stiff GP (`dense_aether_gp.html`)

Flipping the sign of the nonlinearity from focusing on empty space to **repulsive on a uniform super-dense background** ($\rho_{\text{bg}} = |\psi|^2 = 1$) gives the **2D defocusing Gross–Pitaevskii equation** (`Pure Stiff GP`):

$$i\frac{\partial \psi}{\partial t} = -\frac{1}{2}\nabla^2 \psi + g\left(|\psi|^2 - 1\right)\psi \qquad (g = 1.4,\;\text{DX}=0.45,\;\text{DT}=0.06)$$

### Exact Fluid / Stiff-Aether Interpretation (Madelung Transform)

Writing $\psi = \sqrt{\rho}\,e^{i\theta}$ with density $\rho = |\psi|^2$ and flow velocity $\mathbf{v} = \nabla\theta$ converts that single PDE (with zero approximations) into a super-dense, frictionless compressible Aether:

$$\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho\,\mathbf{v}) = 0$$
$$\frac{\partial \mathbf{v}}{\partial t} + (\mathbf{v}\cdot\nabla)\mathbf{v} = \underbrace{-g\,\nabla(\rho - 1)}_{\text{stiff Aether pressure}} \;+\; \underbrace{\frac{1}{2}\nabla\!\left(\frac{\nabla^2\sqrt{\rho}}{\sqrt{\rho}}\right)}_{\text{4th-order arch bending stiffness}}$$

Because $\psi$ is complex, $\rho$ can touch $0$ at two points, allowing quantized $\pm 1$ flank recirculation to nucleate spontaneously from a pure smooth localized push (`Smooth Push` preset — zero vortices seeded!).

### Visual Anatomy of a `Pure Stiff GP` Arch

Full interactive diagram: [**`dense_aether_anatomy.html`**](https://virtualorganics.github.io/Aether-Gliders/dense_aether_anatomy.html)

1. **Front Bow Compression (`ρ > 1.04`, `+++`):** High-density bow lobe pushed ahead of the advancing arch that splits incoming dense medium sideways toward both flanks.
2. **Curved Rarefaction Arch Waist (`ρ ≈ 0.45–0.65`, `ooo`):** Concave low-density bridge carved by Bernoulli acceleration of the fast forward jet threading straight through the center ($V \propto 1/\text{span}$, subsonic $V < c_s = \sqrt{g} \approx 1.18 \implies$ zero radiation drag).
3. **Counter-Rotating Flank Waterfalls (`+1` CCW top / `-1` CW bottom, `ρ → 0`):** The two flank cores pin the arch span at a finite width (`span ≈ 5.0`, `asp ≈ 3.0`) and wrap displaced bow medium around both tips into the rear.
4. **Rear Push Compression (`ρ > 1.04`, `+++`):** Secondary high-density lobe directly behind the arch waist where the returning top and bottom flank waterfalls converge back into the forward center jet.
5. **Interactions & Exact 3D Extension:**
   - **Trailing Slipstream (`Leapfrog`):** The follower narrows and accelerates inside the leader's forward jet ($V \propto 1/\text{span}$), slips cleanly through the center, and swaps roles.
   - **Head-On Collision (`90° Head-On`):** Top `+ / −` cores re-pair upward and bottom `− / +` cores re-pair downward for an elastic 90° partner swap (`n = 2`, `1.5%` RMS acoustic ripple, zero mergers).
   - **2D → 3D Revolution:** Revolving this exact 2D arch around its travel axis yields a 3D curved rarefaction **cap-shell / micro-vortex ring** (continuous closed vortex rim, through-center forward jet, zero 3D self-drag).

### 6,000-Step Conservation Audit & Numerics
- **Strang Split-Step Unitary Integrator:** Uses a separable 13-tap exact Bessel Fresnel dispersion kernel (`K_FR`) with **exact DC unitary normalization** ($\operatorname{Re}(K_0 + 2\sum_{n=1}^{6} K_n) = 1.0000000$, $\operatorname{Im} = 0$) to eliminate long-run float32 background mass drift.
- **Why `Quiet Sponge` defaults to `OFF` (`Pure Stiff GP`):** A 6,000-step C conservation audit revealed that turning `Quiet Sponge: ON` (`damp = 0.30` on $|\rho - 1| < 0.25$) damps both the `+++` front/rear compression lobes and the $1/r^2$ dipole tail, steadily shrinking every arch until its tips annihilate around `t ≈ 2000–3000`. With **`Quiet Sponge: OFF`**, a single arch holds **`E = 100.0%`**, locked **`span = 5.0`**, and a dead-quiet **`0.89%` RMS** outer sea through `t = 6000` (and `Smooth Push` nucleates cleanly with `0` seeded poles: `n = 1, d = 52.3`).

---

## Honest Scope & Open Research Questions

All three live demos above are clean, verified **reference baselines** built on known continuum PDEs (Purwins, Saturable NLS, Defocusing GP). In particular, `Pure Stiff GP` behaves remarkably like curved arches with flank waterfalls, **but** physically it is still superfluid Jones–Roberts vortex-pair dynamics rather than a structural/phase-changed barrier arch.

Three concrete open puzzles remain active research targets:
1. **Unwalled Memory-Latch Self-Trapping:** Leaving a bistable wake in open 2D/3D without painted compartment walls (`membrane`) without the leading glider stalling inside its own fresh wake.
2. **Non-Vortex Finite-Span Phase Arch:** In a conserved dense stiff medium ($\partial_t\rho + \nabla\cdot(\rho\mathbf{u}) = 0$) where a local phase-change arch shrinks into a dip ($P = c^2[\rho(1 - \beta s) - 1]$) and inward waterfalls carve an outer thinning moat ($\rho < 1$), how to cap the tips at a stable finite width $L^*$ without choking the advancing crown at the same threshold.
3. **Leapfrogging → Flexible Chains:** Moving from pairwise leapfrogging / 90° swaps to self-assembling flexible trailing trains and closed 3D loops/knots without external tracks.

---

## Included Files & Shadertoy Exports

| File | Description |
|---|---|
| [`index.html`](index.html) | Interactive WebGL2 (`RGBA32F`) Purwins + Refraction & Waterfall lab (`224×128`, `4× / 10× / 20×` speed, Click+Drag launcher, live `.json` exporter) |
| [`nls_wave_bullets.html`](nls_wave_bullets.html) | 2D Saturable NLS + instantaneous symmetric nonlocal medium well `Φ` (`256²` split-step unitary WebGL2, unwalled 6-Ring & Binary orbits, `Phase + Φ / Intensity / Wave Re(ψ)` views) |
| [`dense_aether_gp.html`](dense_aether_gp.html) | 2D Dense Stiff Aether (`Pure Stiff GP`, DC-normalized 13-tap Fresnel kernel, `Quiet Sponge: OFF` default for 100% energy conservation, `Leapfrog / 90° Head-On / Grazing / Smooth Push / 8-Swarm`) |
| [`dense_aether_anatomy.html`](dense_aether_anatomy.html) | Standalone Visual Anatomy SVG diagram of a `Pure Stiff GP` Jones–Roberts arch (front/rear compression lobes, $\pm 1$ flank recirculation, leapfrogging, 90° swap, and 2D→3D cap-shell revolution) |
| [`shadertoy/purwins_refract_waterfall_fast_6x.json`](shadertoy/purwins_refract_waterfall_fast_6x.json) | **Fast Shadertoy Edition (`~6.4×` native speed):** runs **4 complete PDE steps/frame** (`Buffer A → B → C → D`) at `DT = 0.135` using a single-pass 81-tap stride-3 circular Gaussian for `(c, a)` and 29-tap stride-2 kernel for `d` (`FLOW_STR = 1.75`, 4-Gate verified: `Ring R = 23.3, +124°`). |
| [`shadertoy/purwins_refract_waterfall_2x.json`](shadertoy/purwins_refract_waterfall_2x.json) | Exact separable X/Y blur Shadertoy edition (`2` PDE steps/frame at `DT = 0.085`). |

To import either `.json` into [Shadertoy](https://www.shadertoy.com/), use the ShaderToy Chrome Plugin (or paste the `Common`, `Buffer A–D`, and `Image` tabs) and edit `#define SIM_MODE`, `PRESET`, and `VIEW_MODE` at the top of `Common`.

---

## Credits, References & Related Work

- **Schenk–Purwins (1999) Dissipative Solitons:** C. P. Schenk, A. W. Liehr, M. Bode, and H.-G. Purwins (1999), *"Quasi-Particles in a Three-Dimensional Three-Component Reaction-Diffusion System"*, High Performance Computing in Science and Engineering, pp. 354–364; and the GollyGang [`Ready`](https://github.com/GollyGang/ready) reference pattern (`Patterns/Purwins1999/glider.vti`).
- **Jones–Roberts Rarefaction Solitons (1982):** C. A. Jones and P. H. Roberts (1982), *"Motions in a Bose condensate IV. Axisymmetric solitary waves"*, J. Phys. A: Math. Gen. 15, 2599.
- **Dan Wills (`rdui`):** Special acknowledgement to **Dan Wills** ([`danwills/rdui`](https://github.com/danwills/rdui) / [rdui.app](https://rdui.app)) — his WebGPU reaction-diffusion toolkit, headless GPU ablation methodology (`lab/`), `SATURABLE_NLS` scenes, and studies on **Momentum Bubbles**, phase-carried transport, wake interactions, and `GS_HW_MEMORY` directly informed the diagnostics, ablation discipline, and continuum explorations in this series.
- **Companion Repositories & Papers (Michel Van de gaer / VirtualOrganics):**
  - [Aether-Shells](https://github.com/VirtualOrganics/Aether-Shells) — 3D/2D nematic curved shells & torus-knot formations
  - [Aether-Strings](https://github.com/VirtualOrganics/Aether-Strings) — Supercritical depth-wave, continuum & IB arch-wave studies
  - *A Path to Knots Formation in an Adaptive Medium* — [Zenodo DOI: 10.5281/zenodo.21792846](https://zenodo.org/records/21792846)

---

## License

Released under the [MIT License](LICENSE).
