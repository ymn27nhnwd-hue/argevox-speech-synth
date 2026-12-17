# Argevox Speech Synth — MPC, Windows and macOS

By **Argerax**. Sixteen speech pads built around the reconstructed S.A.M. engine.

**Restricted / unlicensed engine:** S.A.M. has no explicit redistribution
licence. Open MPC accepted the MPC entry on 2026-12-13 under its case-by-case
abandonware exception ([PR #1564](https://github.com/open-mpc/mpc-vst-plugins/pull/1564)). That catalog decision is not a rightsholder grant, an open-source
licence for the complete engine, or approval of the separate desktop alpha. See [provenance and evidence](SAM-PROVENANCE.md), including
the still-accessible SoftVoice website, and [credits](THIRD-PARTY-NOTICES.md).

## Desktop alpha 3 for Windows and macOS

**0.1.0-alpha.3** is a test build. Windows x64 uses VST3. The universal Mac package installs VST3 and Audio Unit for Intel and Apple Silicon.

[Automated tests](https://github.com/ymn27nhnwd-hue/argevox-speech-synth/actions/runs/49971859568) passed on Windows and on both Mac architectures, including Apple’s Audio Unit validation. Testing this alpha in Ableton Live and Logic Pro is still pending. The installers are unsigned and the Mac package is not notarized.

## Windows VST3 — previous tester prerelease

**Desktop 0.1.0-alpha.2 for Windows x86-64** is available separately from the stable MPC version.
[Download Windows alpha 2](https://github.com/ymn27nhnwd-hue/argevox-speech-synth/releases/tag/desktop-v0.1.0-alpha.2).
[English desktop guide](DESKTOP-README.md) · [Instalacion en espanol](DESKTOP-INSTALAR-ES.txt).
The Windows ZIP includes complete source and licensing notices.

Immediate voice selection, original MPC robot, native typing, scalable horizontal editor and per-pad automation.
Author confirmed playback and saved-project word/settings recall in Ableton on Windows; exact Live version not recorded.
pluginval strictness 5 and DLL-host tests pass. Multiple instances, recorded automation and long sessions still need tester reports.

![Native Windows editor rendered by the test host, not an Ableton screenshot](interface-desktop.png)

## Stable MPC 1.0.0

Confirmed by the author on MPC One+ with OS 3.10.1.12 and, after upgrading on 2026-12-16, OS 3.11.0.12.
The tagged v1.0.0 release and packages remain unchanged.

## Interface

Actual MPC One+ display capture, 2026-12-12, including the corrected Pitch and
Speed animation. This is not a rendered mockup.

![Actual Speech Synth 1.0.0 MPC screen](interface-device.png)

The keyboard view below is a rendered preview, not a device capture.

![Rendered touch-keyboard preview](interface-keyboard.png)

## Play

Each pad stores a word/phrase, Pitch, Speed, Mouth, Throat and phonetic mode.
Six voices: SAM classic, Argetron, Bit Kid, Metal Vox, Orbital and Slow Ghost.
Tap the word or ABC to edit with the custom touchscreen keyboard. Preset
arrows apply to the selected pad. Up to eight words play together. The robot
mouth reacts to audio. Save the MPC project to recall words and settings.

Two pages: PADS (four voice controls) and SETUP (pad mapping/output).
Default A1 is MIDI 24 / C0; use Chromatic. English text rules or SAM phonemes.

## Install and downloads

Use the **Releases** page for the combined SDK-format manual-install ZIP and
the per-architecture Open MPC ZIPs. If no release is visible, packaging is
still being published; do not mistake a source ZIP for the installer.

For MPC OS **3.10.1 or later**, unzip the SDK package and copy the whole
`Argerax - VST - Argevox Speech Synth` folder into `VST2 Plugins` on a loadable
drive. Enable Preferences > Enhancements (Beta) > Enable Enhancements and
External Plugin Support. Save the project and restart MPC. Find it under
External Plugins > Argerax. ARMv7 is tested on MPC One+; AArch64 is built but
untested on hardware. Back up projects and existing plugin folders first.

## Manuals

[English](manual-en.md) Â· [EspaÃ±ol](manual-es.md) Â· [Deutsch](manual-de.md)

## Validation

Installed final package: 129 files verified; app restarted. The author confirms
saved words/settings restoration, correct sequence playback and corrected
Pitch/Speed graphics. Full scope: [hardware report](hardware-validation.json).

- Standard device benchmark: **PASS**, p99 **0.8%**, worst block **1.5%**.
- Supplementary real-time-paced benchmark: **PASS**, p99 **1.2%**, worst block
  **2.3%**, background work up to **1.7% of one core**.
- 128-frame / 44.1 kHz callback budget: 2902 us. These are callback-budget
  percentages, not overall MPC CPU. The 16-note test still uses this engine's
  eight-voice maximum. [Standard log](benchmark.txt), [paced log](benchmark-paced.txt).
- Offline simulator: 18 passes, one known normalized-state-byte warning,
  no failures; semantic state restoration tested separately.
- Skin validator: zero errors, zero warnings. Final full SETUP/Q-Link sweep
  has not been separately re-confirmed. No Gen2 hardware claim is made.

## Complete source and building

`Argevox-Speech-Synth-1.0.0-complete-source.zip` contains the integration,
modified reconstructed engine/tables, skins, SDK framework/tools and build
instructions. It excludes binaries, user projects, credentials and ROM images.
The SDK retains MIT; Argerax's original work is MIT; SAM remains unlicensed.
See the archive's BUILDING.md for the exact Windows cross-build route used
for this release and alternative SDK builds. No permission for the underlying
engine is manufactured by this source publication.

## Credits and review status

Original instrument/UI/art/presets: Argerax. S.A.M. reconstruction: Sebastian
Macke. Original S.A.M.: Don't Ask Software (1982), later associated with
SoftVoice, Inc. SDK: inMusic Brands, Inc. Notices are retained in the package.

Independent project; not affiliated with or endorsed by those companies or
Commodore. No other company's logo or original panel art is used.
Open MPC enquiry: [#1458](https://github.com/open-mpc/mpc-vst-plugins/issues/1458).
The MPC catalog entry was accepted on 2026-12-13; a rights-holder objection will be acted
on promptly, including removing distribution and requesting delisting.
