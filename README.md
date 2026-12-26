# JuniorDeck
live production local music AI synth etc software built on trit pack bitnet ternary python codebase 

**JuniorDeck** is a local-first, deterministic live production synthesizer and modular control platform built on a **BitNet b1.58 ternary Python (`trit-pack`) codebase**. Engineered for low-latency, air-gapped edge performance on Apple Silicon (`M1–M4`) and Raspberry Pi 4/5 hosts, it replaces bloated cloud-dependent audio AI with multiplier-free ternary synthesis (`Winsor-P95 -> {-1, 0, 1} -> I2_S` via `junior_absmean`), hardware-gated modulation, and uniform open-source physical expansion.

#### Signal Shaping & Ternary Filtering
- **Trit-Wave & Bit-Plane DSP:** Generates and shapes audio/modulation streams through zero-multiply ternary oscillators (`sin + drift -> clip {-1, 0, 1}`), Winsor-P95 dynamic clipping, and `ham_pq` bit-plane spectral filtering.
- **Deterministic Analog Boundary Filtering (`analog_ok()`):** Enforces strict signal hygiene at the I/O rail—capping control voltage at **±5 V**, audio at **2 Vpp**, **10 kΩ** input impedance, and **48 kHz** clocking—automatically rejecting out-of-spec noise or unstable third-party module feeds before they hit the synthesis engine.
- **Zero-Drift Live State:** Runs on `127.0.0.1` loopback with bounded `n=32` fieldcore caches (`trit_cache + receipt_cache`), keeping live performance patches reproducible and free of cloud jitter or thermal throttling.

#### Full-Stack Modularity (Software & Mechanical)
- **Swappable DSP & AI Modules:** Hot-compose oscillators, ternary filters, generative sequencers, and local BitNet inference agents as isolated Python modules under `goldend-osai-omega/1`, with every add-on validated through the **Flagstaff 6-vote AND** gate (`osai_gate_prod.py`) before mounting.
- **Open Mechanical Port Standard (`config/deck_port.toml`):** Standardized **24 mm** rigid chassis mounts and a uniform **2.54 mm 2×8 pin grid** let custom physical control surfaces, sensor packs, and third-party expansion plates snap cleanly onto the parametric OpenSCAD geode enclosure (`cad/deck_shell_field.scad`).
- **DAW & Ecosystem Composability:** Drops directly into live Linux/macOS production rigs via native **Ardour Lua** (`ardour_ext/juniordeck.lua`) and **Hydrogen** host hooks (`scripts/deck_pi_host.py`), while logging immutable session/patch receipts to `~/.juniorhome/gaia_mesh/deck.jsonl`.

#### Modern Hardware Integrations
- **MIDI 2.0, MPE & Bidirectional Control:** Built for modern expressive controllers—supporting high-resolution 32-bit Universal MIDI Packets (UMP), MIDI-CI auto-configuration/property exchange, MPE per-note articulation, and local OSC over loopback.
- **Modular Analog & Eurorack Bridging:** Exposes CV/Gate-ready routing bounds (`±5 V` CV, `2 Vpp` audio) for seamless integration with Eurorack skiffs, semi-modular synths, and external clock/sync chains.
- **Low-RF Wired Edge Computing:** Targets class-compliant **USB-C Audio/MIDI**, Raspberry Pi 4/5 & SFF under-desk compute bases, **Raspberry Pi Pico PIO** state-machine telemetry, and deterministic wired HID/IMU input surfaces (`ATmega32U4` / `MPU-6050` via `crispy-mouse`) with zero mandatory Wi-Fi or Bluetooth overhead.

## JuniorDeck — Goldend Local Control Surface

<p align="center">
  <a href="deck.html">
    <img src="docs/media/juniordeck_control.png"
         alt="JuniorDeck Goldend Control UI showing cad/deck_shell_field.scad top view (4x4 pads, 8x8 keys, 10.1in DSI, ADC 26-29), 80-cell I2_S trit field, ET CalendarOrchestrator, M4 fallback metrics, and 127.0.0.1 loopback API panels"
         width="960">
  </a>
</p>

<p align="center">
  <sub>
    <code>goldend-osai-omega/1</code> · rate <code>0.05</code> · <code>127.0.0.1</code> loopback only · zero CDN / zero external requests ·
    hardware flags: <code>flashed=false</code> · <code>live=false</code> · <code>dma_present=false</code> · <code>admit=false</code>
  </sub>
</p>

Interactive single-file control surface (`deck.html`) paired with the parametric OpenSCAD chassis (`cad/deck_shell_field.scad`). Every pad and key cycles ternary state (`−1 → 0 → +1`) in real time and packs all 80 cells directly into LSB-first `I2_S` hex with zero cloud dependencies.

### Hardware & Signal Surface (`cad/deck_shell_field.scad`)

| Subsystem | Spec / Dimensions (mm) | Signal / Control Binding |
|---|---|---|
| **Chassis Shell** | `252 × 411.4`, wall `3`, height `16` | Parametric field plate with trit-flow grooves |
| **4×4 Pad Well** | `104` well, pitch `24`, `d18`, rings `d24/d28` | `MX 0–15` (note) · `pads 16–23` (step) |
| **8×8 Key Matrix** | `158.4` well, pitch `19.05`, cut `14` | 64-cell ternary state matrix (80 cells total w/ pads) |
| **ADC 26–29 Knobs** | 4 × `d8` channels | `γ threshold` · `filter` · `clock` · `mix` |
| **Display Window** | `218 × 137` (`10.1 in` DSI) | Local status surface (`tripack c869849457b76fd5`, `drift 0`) |
| **Trit Packing** | 80 cells → 20 bytes (`I2_S` hex) | `Winsor-P95 → junior_absmean` (`\|x\| > 0.5·γ`), LSB-first `0→00, +1→01, −1→10` |

### Local Loopback Panels & M4 Baseline

When `desktop_server` is running on `127.0.0.1`, the right rail polls live JSON from five local endpoints; when offline, it degrades cleanly to measured Apple Silicon M4 reference baselines (never extrapolated to the active host):

- **Loopback Endpoints:** `/api/mce/status`, `/api/registry/pins` (25 public repos / 19 live pins), `/api/security/posture` (`6/6` Flagstaff votes, `0` secret hits), `/api/agent/status`, `/api/brain/status`
- **M4 Offline Fallback (measured on M4, not host):** 4B class (`3.322B` params, `TQ2_0`, `1.032 GB`), `3.657 GB` resident @ 32k ctx (`12.343 GB` headroom on 16 GB), Betti `b0/b1 = 1/67`, FEP `0.186 → 0.004`, local agent `qwen3.5:9b`

<details>
<summary><strong>CalendarOrchestrator (ET Grid) & Protocol Guardrails</strong></summary>

| ET | Slot | Role |
|---|---|---|
| `07:05` | `QuantLock` | Quant lock window `07:05–09:05` Indianapolis |
| `08:00` | `FSD` | Drive / field systems |
| `12:00` | `PinSync` | Registry pin sync (`25` pins) |
| `13:00` | `T67` | `juniorctl` T67+ slice |
| `16:45` | `Audit` | Daily audit; Flagstaff 6-vote |

- **Locked Flags:** `mint=false`, `socket=false`, `fetch=false`, `model_pull=false`, `ue5_launch=false`, `ml_kem=false`, `watts measured=false` unless explicitly labelled M4.
- **Local Preview:** Open `deck.html` directly for offline trit-field/fallback inspection, or serve over `127.0.0.1` alongside the local `JuniorHome` desktop server for live API panels.

</details>

synthesizer, modular-synth, bitnet, ternary-computing, local-ai, live-production, python-audio, midi-2, mpe, eurorack-cv, openscad, raspberry-pi, apple-silicon, ardour, local-first