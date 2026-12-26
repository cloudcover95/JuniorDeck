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

synthesizer, modular-synth, bitnet, ternary-computing, local-ai, live-production, python-audio, midi-2, mpe, eurorack-cv, openscad, raspberry-pi, apple-silicon, ardour, local-first