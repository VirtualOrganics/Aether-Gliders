# Aether-Gliders

Interactive WebGL2 (`RGBA32F`) continuum PDE laboratory and Shadertoy exports exploring **non-merging dissipative solitons with ignition-free attraction** — combining the 3-component **Schenk–Purwins (1999)** reaction-diffusion glider baseline with a 4th long-range excavated **Dip / Cold-Lens** field driving **Snell Refraction** and **Waterfall Inflow Advection**.

> **Live Demos (GitHub Pages):**
> 1. **Purwins + Snell Refraction & Waterfall Flow:** https://virtualorganics.github.io/Aether-Gliders/
> 2. **2D Saturable NLS + Unwalled Nonlocal Medium Well (`Wave Re(ψ)`):** https://virtualorganics.github.io/Aether-Gliders/nls_wave_bullets.html
> 3. **2D Dense Stiff Aether (`Pure Stiff GP` / Jones–Roberts Rarefaction Arches):** https://virtualorganics.github.io/Aether-Gliders/dense_aether_gp.html ([Visual Anatomy Diagram](https://virtualorganics.github.io/Aether-Gliders/dense_aether_anatomy.html))
>
> *(Requires WebGL2 + `EXT_color_buffer_float`; supports live ON/OFF ablation, Click+Drag launching, Pause / Stop 0% GPU.)*

---

## Motivation: Attraction Without Ignition

In standard 3-component Purwins (1999) gliders, the fast long-range inhibitor $c$ ($D_c = 64\,D_a$) provides a clean arm's-length exclusion buffer that stops gliders from merging into expanding Barkley waves — **but** it only produces repulsion/deflection.

Adding an excitatory overlap term directly into $\partial_t a$ couples attraction to ignition: any dip strong enough to bend gliders into a convoy or closed ring triggers single-spot splitting or spontaneous nucleation out of resting space.

**Aether-Gliders** separates attraction from ignition completely by adding a 4th long-range **Dip / Cold-Lens** field $d(\mathbf{x}, t)$ coupled via two strictly **ignition-free** operators (zero source term added to $\partial_t a$):

$$\frac{\partial a}{\partial t} = r(d)\!\left[D_a\nabla^2 a + \lambda a - a^3 - b - k_3 c + k_1\right] - \mathbf{v}\cdot\nabla a$$
$$\frac{\partial b}{\partial t} = r(d)\!\left[\frac{D_b\nabla^2 b + a - b}{\tau}\right] - \mathbf{v}\cdot\nabla b$$
$$\frac{\partial c}{\partial t} = r(d)\!\left[D_c\nabla^2 c + a - c\right] - \mathbf{v}\cdot\nabla c$$
$$\frac{\partial d}{\partial t} = \frac{D_d\nabla^2 d + \mathrm{src}(a, b) - d}{\tau_d}$$

1. **Option 1 — Snell / Thermal Refraction (`SIM_MODE 1`):**
   Local clock rate $r(d) = 1 / (1 + \alpha_{\text{ref}} d) \in [0.20, 1.0]$ slows propagation where dips overlap. By Snell's law, gliders curve inward toward the slower side. In flat resting medium $\partial_t a = 0$, so $r(d)\cdot 0 \equiv 0$ (mathematically zero ignition).
2. **Option 2 — Waterfall Inflow Advection (`SIM_MODE 2`):**
   Surrounding medium flows inward to refill excavated dips with velocity $\mathbf{v} = +\beta\nabla d$, transporting $(a, b, c)$ via stable upwind advection ($-\mathbf{v}\cdot\nabla$). In flat resting medium $\nabla a = \mathbf{0}$, so advection cannot ignite empty space, while Purwins' $64\times$-faster thinning buffer $c$ still enforces hard arm's-length deflection up close.

---

## Verified 4-Gate C Telemetry (ON vs. OFF Ablation)

Every mechanism was verified in standalone compiled C (`192×128` periodic torus, pure continuum PDE, zero marker bodies or fake glue) against four strict pass/fail gates:

- **Gate 1 (Single-Unit Autonomy):** Isolated glider in flat resting space survives and translates cleanly.
- **Gate 2a (Staggered Convoy):** Follower seeded 19 cells behind and 6 cells off-axis (`dy₀ = 6.0`).
- **Gate 2b (Closed Ring Orbit):** 8 gliders seeded tangent on radius `R₀ = 24.0` over 3,000 steps (tracking real orbital rotation `rot`).
- **Gate 3 (Grazing Head-On Collision):** Two colliding gliders keep an arm's-length buffer and stay discrete (zero Barkley mergers).

| Mode | Gate 1 · Single Autonomy | Gate 2a · Convoy (`dy₀=6`) | Gate 2b · Ring (`R₀=24`, 3k steps) | Gate 3 · Collision |
|---|---|---|---|---|
| **0 · OFF (Plain Purwins)** | **PASS** (`n=1, A=31, d=49`) | `sep=19.7, dy=10.0` (drifts apart) | `n=8, R→71.0` (flies apart) | **PASS** (`n=2, A=52`) |
| **1 · Snell Refraction (`8.0`)** | **PASS** (`n=1, A=28, d=31`) | `sep=20.6, dy=8.0, tr=36` | `n=8, R=44.1, rot=+67°` | **PASS** (`n=2, A=54`) |
| **2 · Waterfall Flow (`2.20`)** | **PASS** (`n=1, A=20, d=30`) | **`sep=15.0, dy=0.0, tr=35`** | **`n=8, R=22.3, rot=+117°`** | **PASS** (`n=2, A=44`) |

---

## Included Files & Shadertoy Exports

| File | Description |
|---|---|
| [`index.html`](index.html) | Standalone interactive WebGL2 (`RGBA32F`) Purwins + Refraction & Waterfall lab (`224×128`, `4× / 10× / 20×` speed, Click+Drag launcher, live `.json` exporter) |
| [`nls_wave_bullets.html`](nls_wave_bullets.html) | 2D Saturable NLS + instantaneous symmetric nonlocal medium well `Φ` (`256²` split-step unitary WebGL2, zero self-drag 6-Ring & Binary orbits without painted tracks, `Phase + Φ / Intensity / Wave Re(ψ)` views) |
| [`dense_aether_gp.html`](dense_aether_gp.html) | 2D Dense Stiff Aether (`Pure Stiff GP`: $i\partial_t\psi = -\frac{1}{2}\nabla^2\psi + g(|\psi|^2 - 1)\psi$ on $\rho = 1$, DC-normalized 13-tap Fresnel kernel, `Quiet Sponge: OFF` by default for 100% energy conservation, `Smooth Push / Leapfrog / 90° Head-On / Grazing / 8-Swarm`) |
| [`dense_aether_anatomy.html`](dense_aether_anatomy.html) | Visual anatomy SVG diagram of a `Pure Stiff GP` Jones–Roberts arch (front/rear compression lobes, $\pm 1$ flank recirculation, leapfrogging, 90° partner swap, and 2D→3D cap-shell revolution) |
| [`shadertoy/purwins_refract_waterfall_fast_6x.json`](shadertoy/purwins_refract_waterfall_fast_6x.json) | **Fast Shadertoy Edition (`~6.4×` native speed):** runs **4 complete PDE steps/frame** (`Buffer A → B → C → D`) at `DT = 0.135` using a single-pass 81-tap stride-3 circular Gaussian for `(c, a)` and 29-tap stride-2 kernel for `d` (`FLOW_STR = 1.75`, 4-Gate verified: `Ring R = 23.3, +124°`). |
| [`shadertoy/purwins_refract_waterfall_2x.json`](shadertoy/purwins_refract_waterfall_2x.json) | Exact separable X/Y blur Shadertoy edition (`2` PDE steps/frame at `DT = 0.085`). |

To import either `.json` into [Shadertoy](https://www.shadertoy.com/), use the ShaderToy Chrome Plugin (or paste the `Common`, `Buffer A–D`, and `Image` tabs) and edit `#define SIM_MODE`, `PRESET`, and `VIEW_MODE` at the top of `Common`.

---

## Credits, References & Related Work

- **Schenk–Purwins (1999) Dissipative Solitons:** C. P. Schenk, A. W. Liehr, M. Bode, and H.-G. Purwins (1999), *"Quasi-Particles in a Three-Dimensional Three-Component Reaction-Diffusion System"*, High Performance Computing in Science and Engineering, pp. 354–364; and the GollyGang [`Ready`](https://github.com/GollyGang/ready) reference pattern (`Patterns/Purwins1999/glider.vti`).
- **Dan Wills (`rdui`):** Special acknowledgement to **Dan Wills** ([`danwills/rdui`](https://github.com/danwills/rdui) / [rdui.app](https://rdui.app)) — his WebGPU reaction-diffusion toolkit, headless GPU ablation methodology (`lab/`), and studies on **Momentum Bubbles**, phase-carried transport, wake interactions, and self-crossing pulse loops directly informed the transport diagnostics, ablation discipline, and continuum explorations in this series.
- **Companion Repositories & Papers (Michel Van de gaer / VirtualOrganics):**
  - [Aether-Shells](https://github.com/VirtualOrganics/Aether-Shells) — 3D/2D nematic curved shells & torus-knot formations
  - [Aether-Strings](https://github.com/VirtualOrganics/Aether-Strings) — Supercritical depth-wave, continuum & IB arch-wave studies
  - *A Path to Knots Formation in an Adaptive Medium* — [Zenodo DOI: 10.5281/zenodo.21792846](https://zenodo.org/records/21792846)

---

## License

Released under the [MIT License](LICENSE).
