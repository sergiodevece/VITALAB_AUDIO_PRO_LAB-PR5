[Nocturno](../README.md) / [Validación](validacion.md) / Smoke 01 en Logic Pro

# Nocturno UI05.1 en Logic Pro · Cuatro versiones de un riff

**27 de diciembre de 2026 · Audio Unit · PASS funcional en esta sesión**

Serx compuso e interpretó un riff para probar el LAB-PR5 como instrumento de software en Logic Pro. Primero grabó el sintetizador solo. Después añadió compresión y ecualización y comparó dos tratamientos del espacio con el delay interno apagado. El motivo grave, la respuesta aguda y los silencios entre frases permiten seguir los ataques y las colas al cambiar de cadena.

[Preset original sin delay](presets/Nocturno-Preset-smoke-logic-01.json) · [Mediciones de las cuatro tomas](datos/smoke-logic-01.csv) · [Método de análisis](datos/README.md#smoke-01-en-logic-pro) · [Auditoría del motor](auditoria.md)

## Las cuatro cadenas

| Toma | Recorrido de la señal en Logic | Qué comparar |
| --- | --- | --- |
| **A · Nocturno** | LAB-PR5 con Tape Delay y Plate, sin inserciones externas | Ataque en el grave, respuesta aguda y repeticiones del propio instrumento. |
| **B · Compresión y EQ** | A → LAB2C en M/S → LABQ8 en estéreo | Peso del grave, anchura y presencia del centro al pasar a mono. |
| **C · LAB-D** | LAB-PR5 con Plate y **sin Tape Delay** → LAB2C → LABQ8 → LAB-D | Alternancia de las repeticiones a negra y corchea. |
| **D · Impossible Spaces** | LAB-PR5 con Plate y **sin Tape Delay** → LAB2C → LABQ8 → Impossible Spaces | Persistencia de la voz aguda entre ataques y caída del efecto tras la última nota. |

**Sesión.** Logic muestra 4/4 y 118,3855 BPM. Los cuatro WAV originales son estéreo a 48 kHz en coma flotante de 32 bits. A y B duran 125,691 s y C y D, 131,773 s. La diferencia de longitud de las exportaciones equivale a tres compases. Por sí sola no mide la duración de la reverberación.

**Cómo se reconstruyó la ruta.** Se cruzaron la descripción de la sesión, los nombres de los WAV, siete capturas y el preset. Los archivos indican `LAB2AC` y el frontal del compresor muestra **LAB2C**. Se conserva el nombre original de cada WAV en el CSV. La asignación del Tape Delay a A y B se basa en la vista PREAMP / FX y en que C y D llevan la indicación «SIN DELAY». Los ajustes visibles sirven de referencia para recrear las cadenas. No se dispone del estado de cada instancia en el momento de cada exportación.

## Recuperar el sonido

1. Descarga [Nocturno-Preset-smoke-logic-01.json](presets/Nocturno-Preset-smoke-logic-01.json) con **Download raw file** en GitHub. Abre LAB-PR5 como AU de instrumento en una pista de Logic.
2. En **NOCTURNO → CARGAR**, elige el JSON. Comprueba el patrón **11** antes de pulsar **APLICAR**. Si has editado ese patrón, guárdalo primero desde [PATTERN MEMORY](interpretacion.md).
3. Mantén **KEYS** y el reloj **HOST**. Toca una frase con ataques graves separados y notas agudas sostenidas. El archivo guarda los [99 parámetros](parametros.md) y un patrón de 32 pasos. Aunque SEQ HOLD esté encendido, la fuente seleccionada es KEYS. La interpretación MIDI del riff y los ajustes de los insertos externos quedan fuera del preset.
4. Para A y B, enciende **PREAMP / FX → TAPE DELAY → ON**. Deja **SYNC** apagado y **PING-PONG** encendido. Para C y D, conserva el estado del JSON con **DELAY apagado** y **PLATE encendida**. En D, Impossible Spaces sustituye al LAB-D de C.
5. Para repetir la comparación, usa la misma región MIDI y el mismo punto de inicio en las cuatro rutas. Exporta una cola suficiente, conserva los niveles originales y aplica la compensación de escucha por separado.

### Valores de referencia del preset

Los porcentajes indican la posición de los mandos. El JSON conserva la precisión original. Su formato es `LAB-PR5/PRESET`, versión 1. La huella SHA-256 del archivo original es `326ac74127e98e1e006083ee2d6b97f77861f1ce32ef8fa8cf071fa49ce1f038`.

| Sección | Ajustes |
| --- | --- |
| Voces | REV 3, UNISON activo, GLIDE 10 %, SPREAD 38 %. AGE y DRIFT al 100 %, VARIATION al 98,70 %. |
| Osciladores | A en sierra al 79,24 % y B en triangular al 61 %, con seguimiento de tecla. Sin ruido. |
| Filtro | CUTOFF 44,72 %, RESONANCE 3,47 %, ENV AMT 51 %, KEY TRACK en HALF. Poly-Mod dirigido al filtro. |
| Previo | TUBE II antes de los efectos, DRIVE 15,03 %, IRON AMT 32 %, BIAS centrado y AUTO GAIN apagado. |
| Efectos | Plate activa con DECAY 72,89 % y MIX 35,33 %. Chorus y phaser apagados. |
| Cinta | `delay = 0`, `dly_sync = 0` y `ping_pong = 1`. TIME 31,66 %, FEEDBACK 71,73 %, SAT 55,84 %, WOW 14 %, FLUTTER 9 % y MIX 35,41 %. |
| Salida | MASTER 82,19 %. HOST activo. Los 120 BPM internos quedan como valor guardado. |

La separación nominal entre los osciladores es de **4,83 semitonos**, cerca de una cuarta justa. Se obtiene a partir de las posiciones de afinación de A y B, antes de la deriva y la modulación. Es una pista para entender por qué la línea parece doblada incluso en A.

Con el ajuste de tiempo libre guardado, el eco de cinta tiene un retardo nominal de **250,59 ms** antes de WOW y FLUTTER. La corchea del proyecto dura **253,41 ms**. Los dos retardos quedan a 2,82 ms de distancia, aunque solo el LAB-D sigue el tempo en esta comparación.

<details>
<summary>Referencia de los cuatro procesadores externos</summary>

| Procesador | Lectura de los controles visibles |
| --- | --- |
| **LAB2C** | M/S. En MID, filtro de paso alto del detector activo a 201 Hz. En SIDE, filtro apagado con 100 Hz en pantalla. Ambas vistas muestran recuperación rápida de 10 ms, lenta de 100 ms y OPTOMEMORY de 0,65. |
| **LABQ8** | STEREO, «Mix Bus - Glue». Realce de graves y agudos. Banda 2 en campana a 34 Hz, +3,4 dB, Q 1,0, fase mínima y dinámica apagada en esa banda. |
| **LAB-D** | SYNC, PING PONG, CLEAN, LINK apagado. L a 1/4 (506,82 ms) y R a 1/8 (253,41 ms). FEEDBACK 75 %, MIX 29 %, salida −1,6 dB, DRIVE 12 % y DUCK 0 %. EQ del eco activa. LFO senoidal manual a 0,02 Hz y fase de 140°. |
| **Impossible Spaces** | MIX 30 %, salida 0 dB, anchura 100 %, tamaño 30 m. PITCH +24 semitonos y PITCH MIX 36,46 %. LFO senoidal sobre SIZE sincronizado a cuatro compases. Estante de graves a 391 Hz, −17,7 dB y Q 0,71. REVERSE y GATE apagados. |

Las capturas del 27 de diciembre corresponden a LAB-D (19:49:23), LABQ8 (19:49:30), LAB2C SIDE y MID (19:49:39 y 19:49:43), SYNTH (19:49:52), Impossible Spaces (19:52:07) y PREAMP / FX (19:59:31). Se han transcrito los valores legibles. El preset y la última captura difieren en el encendido del delay.

</details>

## Resultados de la auditoría

| Toma | Sonoridad integrada | Pico real | RMS L−R | Correlación L/R | Cambio al sumar a mono | Ajuste para escuchar a −20 LUFS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | −23,12 LUFS | −10,88 dBTP | +0,67 dB | +0,465 | −1,36 dB | +3,12 dB |
| B | −17,39 LUFS | −2,64 dBTP | +0,91 dB | +0,142 | −2,44 dB | −2,61 dB |
| C | −20,29 LUFS | −6,10 dBTP | +0,92 dB | +0,112 | −2,55 dB | +0,29 dB |
| D | −17,12 LUFS | −2,83 dBTP | +0,67 dB | +0,159 | −2,37 dB | −2,88 dB |

- **Nivel.** Los cuatro picos reales quedan por debajo de 0 dBTP. B supera a A en 5,73 LU y D en 6,00 LU. La última columna permite comparar el timbre con una ganancia fija por versión.
- **Graves.** Una vez igualada la sonoridad, B conserva **4,89 dB más de energía entre 20 y 120 Hz** que A durante los primeros 60 compases. Conviene escuchar esa zona junto al bajo y al bombo antes de decidir cuánto realce mantener.
- **Balance.** El nivel global favorece ligeramente a L. En A la diferencia es de +0,67 dB. La [toma anterior del Standalone](auditoria.md) dio +2,64 dB con otra interpretación. Las condiciones cambiaron y el resultado no demuestra una corrección del motor.
- **Anchura y mono.** El mayor descenso de correlación aparece de A a B, antes de incorporar LAB-D o Impossible Spaces. En B la suma mono pierde 1,08 dB más que en A. Para atribuir el cambio, conviene repetir la misma señal de A con LAB2C solo, LABQ8 solo y ambos en serie. La correlación por sí sola no diagnostica un fallo.
- **Saturación y aliasing.** La agresividad al abrir CUTOFF forma parte del sonido buscado. El [banco de tonos](auditoria.md#3-cómo-se-identificó-el-aliasing) detectó aliasing bajo estímulos controlados. Las cuatro mezclas a 48 kHz no aíslan ese fenómeno ni establecen su audibilidad. Sigue pendiente la [escucha controlada a 48 y 96 kHz](auditoria.md#prueba-de-escucha-pendiente).

## Guía de escucha

Impresiones musicales de la comparación a nivel igualado. Las marcas se cuentan desde el comienzo de los WAV.

| Pasaje | Qué escuchar |
| --- | --- |
| 0:00–0:08 | En A, el ataque grave corto y la respuesta aguda sostenida. Alternar A y B en mono para comprobar cuánto peso conserva el centro. |
| 0:24–0:32 | El grano de la nota al subir de registro. En C, seguir el hueco que ocupan las repeticiones entre dos ataques. |
| 0:56–1:05 | En D, la parte de la reverberación desplazada dos octavas prolonga la frase como una segunda voz. |
| 1:21–1:30 | La subida y la caída hacia 1:29 ya se distinguen en A. En D queda una estela aguda al volver el grave. |
| 1:54–final | Comparar el último ataque y la extinción del eco de C con la cola de D, teniendo en cuenta las distintas longitudes de exportación. |

**Conclusión.** Serx valoró positivamente la respuesta de los plugins durante la interpretación. La sesión acredita el uso musical del AU en Logic, la combinación con los cuatro procesadores y la exportación de las cuatro versiones. Se mantiene el DSP de referencia. La validación formal del AU, la recuperación de la sesión y la prueba del VST3 en otro host se siguen por separado en el [historial de validación](validacion.md).

El repositorio incluye el preset de esta prueba y las medidas. El riff, los WAV, el reproductor que contiene las tomas y las capturas del escritorio permanecen fuera de la publicación.
