# Argevox Speech Synth 1.0.0 — Benutzerhandbuch

Von Argerax. Sprachsynthese als Instrument für die eigenständige MPC.

## Installation

MPC OS 3.10.1 oder neuer sowie Enable Enhancements und External Plugin Support sind erforderlich. Den vollständigen Ordner Argerax - VST - Argevox Speech Synth in VST2 Plugins auf einem geeigneten Laufwerk ablegen. Das aktuelle Projekt speichern und die MPC-Anwendung neu starten. Das Instrument befindet sich unter External Plugins > Argerax.

## PADS

Jedes der sechzehn Pads speichert ein Wort oder eine Phrase mit eigenen Stimmeinstellungen. Ein Bildschirm-Pad wählt das Wort aus und spielt es ab. MIDI-Noten folgen der Zuordnung in SETUP. Bis zu acht Wörter können gleichzeitig erklingen. Die Wiedergabe läuft als One-Shot: Loslassen der Note bricht das Wort nicht ab. Ein Transport-Stopp beendet aktive Stimmen.

Das Wort oder ABC öffnet die eigene QWERTY-Tastatur des Plugins. CLEAR leert den Text, DELETE löscht das letzte Zeichen und SPACE fügt ein Leerzeichen ein. Maximal 48 Zeichen pro Pad. DONE, X oder ein Tippen außerhalb des Feldes schließen die Tastatur. KEY zeigt die zuletzt empfangene Taste. MIDI-Noten ändern beim Schreiben das ausgewählte Pad nicht.

Die vier Q-Links steuern Pitch, Speed, Mouth und Throat. Ein höherer Pitch-Wert erzeugt eine höhere Stimme; ein höherer Speed-Wert beschleunigt sie. Mouth und Throat verändern die vokalen Resonanzen. Die Werte sind keine Notenskala und keine anatomischen Messwerte.

Die Pfeile neben dem Stimmnamen wählen SAM classic, Argetron, Bit Kid, Metal Vox, Orbital oder Slow Ghost. Geändert werden nur die vier Stimmparameter des ausgewählten Pads. Text und Phonetic-Modus bleiben erhalten. Custom kennzeichnet eine eigene Kombination.

PHONETIC aus: englischer Text wird mit den ursprünglichen SAM-Regeln ausgesprochen. PHONETIC ein: SAM-Phonemcodes direkt eingeben, zum Beispiel /HEH3LOW2 für «hello». Der Schalter übersetzt vorhandenen Text nicht automatisch. Zahlen geben die Betonung an. Damit lassen sich Aussprache und künstliche Silben gestalten.

Der Pixelroboter reagiert mit drei Mundstellungen und einfachem Blinzeln auf den Ausgangspegel. Er bildet keine einzelnen Phoneme ab. Beim Schreiben wird die Animation angehalten.

## SETUP

Chromatic ordnet sechzehn aufeinanderfolgende MIDI-Noten zu. Pad 1 Note beginnt standardmäßig bei 24, C0 in der MPC-Bezeichnung. Auf der MPC Chromatic und Bank A wählen. Falls A1 nicht das erste Wort spielt: Learn A1 aktivieren und das physische Pad A1 drücken. Nach einem Oktavwechsel erneut lernen. Eine Tonleiter wie C Major überspringt Noten und passt nicht zu dieser chromatischen Zuordnung.

Classic verwendet die traditionelle MPC-Schlagzeugzuordnung. Last MIDI Note zeigt die empfangene Nummer. Volume regelt den Gesamtpegel. MIDI-Noten wählen Wörter; melodischer Gesang ist in dieser Version nicht vorgesehen.

## Speichern und Prüfstand

Das MPC-Projekt speichert die sechzehn Texte, Stimmeinstellungen und Pad-Zuordnung. Beim erneuten Öffnen werden sie mit einer kompatiblen Installation wiederhergestellt. Text und geänderte Stimmen werden außerhalb der Audioverarbeitung erzeugt; eine kurze Wartezeit ist möglich.

Der Autor meldet erfolgreiche Wiedergabe-, Touch- und Speicher-/Ladetests mit angepassten Pads auf MPC One+ / OS 3.10.1.12. Das endgültige Paket 1.0.0 muss noch separat installiert und geprüft werden. Ein Hardwaretest für AArch64 und eine CPU-Messung liegen nicht vor.

Integration und eigene Grafik: Argerax. Rekonstruierte SAM-Engine: Sebastian Macke; ursprüngliche Software: Don't Ask Software. Framework: inMusic MPC Plugin Builder SDK. Die Weitergaberechte der SAM-Engine sind ungeklärt; Hinweise zu Drittanbietern und Distribution beachten.

Hardware validation updated 2026-12-12: installation, project recall and sequence playback confirmed on MPC One+ / 3.10.1.12. Standard and paced CPU tests PASS. Pitch/Speed graphical correction confirmed. AArch64 hardware untested. Full scope: hardware-validation.json.
