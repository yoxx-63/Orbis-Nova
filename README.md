<p align="center">
  <img src="banner.png" width="100%">
</p>

<p align="center">
  <b>A new graphics engine. A new era for the PlayStation 4 interface.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PlayStation%204-0070D1">
  <img src="https://img.shields.io/badge/Tested%20Firmware-14.02-blue">
  <img src="https://img.shields.io/badge/Status-Active%20Development-orange">
  <img src="https://img.shields.io/badge/Hardware-PS4%20Slim-black">
  <img src="https://img.shields.io/badge/Rendering-GPU%20Procedural-8A2BE2">
</p>

---

## About Orbis Nova

Orbis Nova is an experimental graphics and UI framework designed to transform the native PlayStation 4 interface.

Powered by **NovaGraphics**, the project extends the capabilities of the original PS4 interface through custom GPU rendering, procedural graphics, real-time animations and redesigned user interfaces — all running directly inside the native PS4 ShellUI.

- No external launcher.
- No firmware downgrade.
- Native controller navigation.
- Native game launching.
- Preservation of native system functionality.

<p align="center">
  <img src="media/ps5-dashboard.gif" width="85%">
  <br>
  <sub>PS5-style interface running on a real PlayStation 4 (firmware 14.02).</sub>
</p>

---

## NovaGraphics

<p align="center">
  <img src="novagraphics.png" width="250">
</p>

NovaGraphics is the experimental custom graphics engine at the heart of Orbis Nova.

It is designed to extend the rendering capabilities of the native PS4 ShellUI and to provide the graphics foundation required to recreate modern and legacy PlayStation interfaces directly on PS4 hardware.

### Capabilities demonstrated on real hardware

The following have all been demonstrated on a real PlayStation 4 running firmware 14.02:

- Custom GPU shader execution (vertex and pixel shaders).
- GPU-accelerated procedural rendering.
- Custom render targets and HDR render passes.
- Custom rendering layers composited inside the native ShellUI.
- Loading of custom graphical assets.
- Replacement of the original PS4 dynamic background.
- Real-time animated backgrounds rendered behind the native interface.
- Custom game carousel rendering.
- Rounded game covers, including focused tiles.
- Custom selection borders and glow effects.
- Animated carousel transitions with fixed-position selection.
- Automatic retrieval of native game covers.
- Native controller navigation and native game launching.

These capabilities are currently delivered through experimental prototypes.

---

## Demonstrations

All demonstrations below are recorded on real PlayStation 4 hardware (PS4 Slim, firmware 14.02).

### NovaShellUI — PS5-style interface

A redesigned home experience inspired by the PlayStation 5 interface: a dashboard of information cards (console storage, controllers, trophies, friends, messages and more) composited over a custom animated background, with native navigation preserved.

<p align="center">
  <img src="media/ps5-dashboard.gif" width="85%">
</p>

<p align="center"><a href="media/ps5-dashboard.mp4">▶ Watch the full clip</a></p>

- PS5-style information dashboard.
- Rounded game covers and custom tile layout.
- Custom selection borders and glow effects.
- Fixed-position selection with a dynamically scrolling row.
- Integration with installed PS4 games and applications.
- Native controller navigation and native game launching.

### Cosmic Silver — real-time animated background

A complete custom dynamic background that showcases the real-time GPU rendering power of NovaGraphics. The first procedural GPU background was demonstrated on **November 29, 2026**, and the complete version was validated on real PS4 hardware on **November 30, 2026**.

<p align="center">
  <img src="media/cosmic-silver.gif" width="85%">
</p>

<p align="center"><a href="media/cosmic-silver.mp4">▶ Watch the full clip</a></p>

Rendered in real time, directly on the PS4 GPU, behind the native interface:

- Procedural star field with differential motion, colored highlights and flares.
- Volumetric nebula and distinct galaxies.
- Animated meteors.
- Bloom on highlights and full HDR render passes.
- Output at 1080p, targeting ~60 fps.
- Replacement of the original PS4 animated background, with the native layer cleanly restored.

### NovaGraphics — GPU procedural rendering

A real-time GPU particle field rendered behind the native interface, demonstrating custom shader execution and procedural animation directly on PS4 hardware.

<p align="center">
  <img src="media/gpu-particles.gif" width="85%">
</p>

<p align="center"><a href="media/gpu-particles.mp4">▶ Watch the full clip</a></p>

### PS5 Ambient Background — in development

A faithful recreation of the PlayStation 5 ambient home background, built on the NovaGraphics engine:

- Soft volumetric light cone.
- Drifting golden particles with depth-of-field.
- Dark, moody base with subtle bloom.

The background and particle shaders are implemented and compiling. This feature is **in active development** and has not yet been validated on hardware.

---

## Interface Projects

The long-term objective of Orbis Nova is to let multiple generations of PlayStation interfaces coexist on the PS4.

| Interface | Objective | Status |
|---|---|---|
| Modern PS5 | Recreate the modern PS5 interface | ![In Development](https://img.shields.io/badge/In%20Development-orange) |
| Legacy PS5 | Recreate previous versions of the PS5 interface | ![Planned](https://img.shields.io/badge/Planned-gray) |
| Original PS4 (2013) | Restore the original PS4 interface experience | ![Planned](https://img.shields.io/badge/Planned-gray) |
| Legacy PS4 | Recreate older PS4 interface designs | ![Planned](https://img.shields.io/badge/Planned-gray) |
| PS3 XMB | Recreate the classic PlayStation 3 interface | ![Planned](https://img.shields.io/badge/Planned-gray) |

The goal is not simply to create custom themes, but to recreate complete interface layouts, navigation systems, animations and visual effects using NovaGraphics.

All interfaces are intended to operate directly within the native PS4 environment.

---

## Development Progress

### Achieved

- [x] Native ShellUI integration
- [x] Custom GPU shader execution
- [x] Custom vertex and pixel shaders
- [x] Custom rendering layers
- [x] Custom render targets and HDR passes
- [x] GPU-accelerated procedural rendering
- [x] Custom graphical asset loading
- [x] Replacement of the original PS4 dynamic background
- [x] Complete real-time animated background (Cosmic Silver)
- [x] PS5-style game carousel
- [x] PS5-style information dashboard
- [x] Rounded game covers
- [x] Custom selection borders and glow effects
- [x] Custom navigation animations
- [x] Native controller navigation
- [x] Native game launching

### In progress

- [ ] PS5 ambient background (volumetric light + particles)
- [ ] Complete NovaGraphics rendering foundation
- [ ] Complete modern PS5 interface

### Planned

- [ ] Recreate legacy PS5 interfaces
- [ ] Restore the original 2013 PS4 interface
- [ ] Recreate older PS4 interfaces
- [ ] Recreate the PS3 XMB interface
- [ ] Public experimental release

---

## Compatibility

| Hardware / Requirement | Status |
|---|---|
| PS4 Slim | Tested |
| PS4 Fat | Not tested |
| PS4 Pro | Not tested |
| Firmware 14.02 | Tested |
| Other firmware versions | Not tested |
| Jailbreak | Required |
| External launcher | Not required |
| Firmware downgrade | Not required |

---

## Development Status

Orbis Nova is in active experimental development.

All demonstrated capabilities have been tested on real PS4 hardware through experimental prototypes.

The source code remains private during this development stage. This repository serves as the official public showcase for development updates, screenshots and technical demonstrations.

No public release date has been announced.

---

## Disclaimer

Orbis Nova is an independent research and development project.

It is not affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment.

PlayStation, PS3, PS4 and PS5 are trademarks of their respective owners.

---

<p align="center">
  <img src="orbis-nova.png" width="150">
</p>

<p align="center">
  <b>Orbis Nova — Beyond the original interface.</b>
</p>
