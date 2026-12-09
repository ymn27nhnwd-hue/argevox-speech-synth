# Argevox Speech Synth 1.0.0 — Manual de usuario

Fabricante: Argerax. Instrumento de síntesis de voz para MPC standalone.

## Instalación

Requiere MPC OS 3.10.1 o posterior y Enable Enhancements / External Plugin Support activados. Copiar la carpeta completa Argerax - VST - Argevox Speech Synth dentro de VST2 Plugins, en una unidad que la MPC pueda cargar. Guardar el proyecto y reiniciar la aplicación MPC. Buscarlo en External Plugins > Argerax.

## PADS

Cada uno de los dieciséis pads conserva su propia palabra o frase y sus ajustes de voz. Tocar un pad en pantalla lo selecciona y reproduce su contenido. Las notas MIDI también lo reproducen según el mapa de SETUP. Hasta ocho palabras pueden sonar simultáneamente. Cada pulsación reproduce la palabra completa; soltar la nota no la corta. Detener el transporte limpia las voces activas.

Tocar la palabra o ABC abre el teclado propio del plugin. CLEAR vacía el texto; DELETE borra el último carácter; SPACE introduce un espacio. Límite: 48 caracteres por pad. DONE, X o tocar el marco fuera del panel cierran el teclado. El indicador KEY permite ver la última tecla recibida. Mientras se escribe, las notas MIDI no cambian el pad que se está editando.

Los cuatro Q-Links principales corresponden a Pitch, Speed, Mouth y Throat. Más Pitch produce una voz más aguda; más Speed, una voz más rápida. Mouth y Throat cambian el carácter de las resonancias vocales. Estos controles no son una escala de notas ni valores físicos de una boca humana.

Las flechas junto al nombre de voz recorren y aplican SAM classic, Argetron, Bit Kid, Metal Vox, Orbital y Slow Ghost. Solo cambian los cuatro controles del pad seleccionado; conservan el texto y Phonetic. Si una combinación ya no coincide con una voz de fábrica, aparece Custom.

Con PHONETIC apagado, S.A.M. interpreta palabras usando sus reglas de pronunciación inglesas. Encendido, requiere sus códigos fonéticos, por ejemplo /HEH3LOW2 para una pronunciación de «hello». Activarlo no convierte automáticamente el texto existente. Los números indican énfasis. Es útil para ajustar pronunciación o inventar sílabas robóticas.

La cabeza pixelada mueve la boca según el nivel de audio del plugin y parpadea. Es una animación sencilla de amplitud, no sincronización fonética. Se pausa mientras el teclado está abierto.

## SETUP y pads físicos

Pad Layout: Chromatic recibe dieciséis notas consecutivas. Pad 1 Note empieza en 24, C0 según la nomenclatura MPC. Elegir Chromatic y banco A en la MPC. Si A1 no dispara la primera palabra, activar Learn A1 y tocar A1. El resto queda alineado a partir de esa nota. Repetir si se cambia de octava. Las escalas como C Major omiten notas y no coinciden con este mapa consecutivo.

Classic usa la distribución tradicional de notas de batería MPC. Last MIDI Note muestra el número recibido. Volume ajusta el nivel general. Las notas MIDI seleccionan palabras; esta versión no ofrece interpretación melódica afinada de una palabra.

## Guardar

Guardar el proyecto MPC conserva las dieciséis palabras, sus ajustes y el mapa de pads. Abrir de nuevo ese proyecto recupera su configuración. Las voces se regeneran fuera del hilo de audio cuando cambia el texto o un ajuste; puede existir una breve espera antes de oír el cambio. La lectura de proyectos de otro equipo requiere una instalación compatible del plugin.

## Verificación y créditos

El autor comunicó pruebas satisfactorias en MPC One+ con OS 3.10.1.12, incluido guardar y reabrir pads personalizados. El paquete final 1.0.0 requiere su comprobación de instalación. El binario AArch64 no tiene una prueba física registrada. No se presenta una medición de CPU en hardware.

S.A.M. reconstruido por Sebastian Macke, basado en el software original de Don't Ask Software. Integración y gráficos originales de Argerax. Framework inMusic MPC Plugin Builder SDK. La redistribución del motor S.A.M. sigue sin aclarar: consultar los avisos de terceros. Gratuito no equivale a una licencia de distribución.
