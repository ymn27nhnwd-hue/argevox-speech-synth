# Argevox Speech Synth 1.0.0 — User manual

By Argerax. A standalone MPC speech instrument.

## Installation

Requires MPC OS 3.10.1 or later with Enable Enhancements and External Plugin Support enabled. Copy the entire Argerax - VST - Argevox Speech Synth folder into VST2 Plugins on a drive the MPC can load. Save the current project and restart the MPC application. Find the instrument under External Plugins > Argerax.

## PADS

Each of the sixteen pads stores a word or phrase and independent voice settings. An on-screen pad selects and plays its word. MIDI notes play pads according to SETUP. Up to eight words can overlap. Words play as one-shots: releasing a note does not truncate them. Stopping transport clears active voices.

Tap the word or ABC to open the plugin's own QWERTY keyboard. CLEAR empties the text, DELETE removes its last character and SPACE adds a space. Each pad allows up to 48 characters. Close with DONE, X or a tap outside the panel. KEY shows the last received key. MIDI playback does not switch the editing target while the keyboard is open.

The four main Q-Links edit Pitch, Speed, Mouth and Throat. Increasing Pitch raises the voice; increasing Speed accelerates speech. Mouth and Throat shape its vocal resonances. These values are neither a musical note scale nor physical vocal-tract measurements.

Use the arrows around the voice name to cycle through SAM classic, Argetron, Bit Kid, Metal Vox, Orbital and Slow Ghost. A voice changes only the selected pad's four voice controls, preserving its text and phonetic mode. Custom indicates settings that no longer match a factory voice.

With PHONETIC off, S.A.M. uses its original English text-to-phoneme rules. With it on, enter SAM phoneme codes directly; /HEH3LOW2 is an example for «hello». Switching it on does not translate existing text. Numbers express stress. This mode helps adjust pronunciation and construct artificial syllables.

The pixel robot follows the plugin's output level using three mouth shapes and a simple blink. It does not track phonemes. Animation pauses while typing.

## SETUP

Chromatic maps sixteen consecutive MIDI notes, starting at Pad 1 Note. The default is 24, C0 in MPC naming. Choose Chromatic and bank A on the MPC. If A1 does not trigger the first word, enable Learn A1 and hit physical A1. Repeat after changing octaves. A scale such as C Major skips notes and does not match the consecutive layout.

Classic selects the traditional MPC drum-note layout. Last MIDI Note shows the received number; Volume controls the overall level. MIDI pitches select words, not a sung melody in this version.

## Projects and validation

Save the MPC project to keep all sixteen texts, voice settings and pad mapping. A compatible installation restores them when reopened. Changed text and voice settings are synthesized off the audio thread, so allow a short generation delay.


Original integration and graphics: Argerax. Reconstructed S.A.M. engine: Sebastian Macke; original software: Don't Ask Software. Framework: inMusic MPC Plugin Builder SDK. See the third-party and distribution notices: the engine's redistribution terms remain unresolved.

Hardware validation updated 2026-12-12: installation, project recall and sequence playback confirmed on MPC One+ / 3.10.1.12. Standard and paced CPU tests PASS. Pitch/Speed graphical correction confirmed. AArch64 hardware untested. Full scope: hardware-validation.json.
