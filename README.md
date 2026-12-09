# Argevox Speech Synth

By **Argerax**. A sixteen-pad speech instrument for standalone MPC, adapted around the reconstructed S.A.M. speech engine.

Each pad holds its own word or phrase, Pitch, Speed, Mouth and Throat settings. Six voices include SAM classic and Argetron. The interface includes a touch keyboard and an original pixel robot that reacts to the sound. Words and settings are saved in MPC projects.

## Interface previews

These are rendered views made from the actual interface assets and layout, not photographs or screenshots captured from MPC hardware. Displayed values illustrate the controls.

![PADS: sixteen speech pads, voice selector and controls](interface-pads.png)

![Word editor: custom touchscreen keyboard](interface-keyboard.png)

## Source and current availability

[Download the original integration and interface source](Argevox-Speech-Synth-1.0.0-Argerax-source.zip). The archive preserves the project folders, original C++ integration, presets, touchscreen assets and manuals. This is a source publication for review, not an installer or a complete buildable release.

The reconstructed **S.A.M. engine and its tables are excluded**, as are all compiled plugins. Its upstream redistribution terms remain unresolved. No Open MPC acceptance, permission from the original rightsholder, or completed build-yourself workflow is claimed. We are seeking maintainer guidance before choosing a release format. No automatic build or binary release is enabled.

## Manuals and hardware feedback

- [English](manual-en.md)
- [Español](manual-es.md)
- [Deutsch](manual-de.md)

The manuals describe the working development plugin. They do not imply an installer is supplied here. MPC One+ / OS 3.10.1.12 playback, pad mapping, touchscreen editing, presets, sequence playback and customized-project save/reopen were confirmed by the author. The final 1.0.0 installation-package smoke test and hardware CPU benchmark remain pending. AArch64 hardware is untested. See [validation scope](hardware-validation.json).

## Credits and licensing

Original interface, artwork, pad instrument integration, project-state implementation and presets: **Argerax**. The MIT terms in LICENSE apply only to our original contributions. The inMusic MPC Plugin Builder SDK retains its own MIT notice in SDK-LICENSE.txt.

Speech synthesis in the working development build uses [Sebastian Macke's reconstruction of S.A.M.](https://github.com/s-macke/SAM), based on the original Software Automatic Mouth published by Don't Ask Software. We retain that provenance and do not claim ownership of the original engine. See [upstream license discussion](https://github.com/s-macke/SAM#license), [third-party notices](THIRD-PARTY-NOTICES.md) and [distribution notice](DISTRIBUTION-NOTICE.txt).

An independent community project; not affiliated with or endorsed by the makers of S.A.M., Commodore, or Akai/inMusic.
