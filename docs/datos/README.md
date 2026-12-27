[Nocturno](../../README.md) / [Auditoría](../auditoria.md) / Datos

# Mediciones de UI05.1

Estos CSV permiten revisar las cifras publicadas con más precisión que las tablas redondeadas. Se conservan las columnas originales del banco, con coma de separación y punto decimal. No incluyen muestras de audio, secuencias MIDI ni archivos de configuración personales.

| Datos | Contenido |
| --- | --- |
| [toma.csv](toma.csv) | Resumen del WAV completo, primer fotograma de audio, primera diferencia de canales y muestras en los extremos PCM. |
| [pasajes.csv](pasajes.csv) | Ataque, ecos y ventanas de comparación. `t0` y `t1` son segundos desde el principio de la toma. |
| [grabadora.csv](grabadora.csv) | Diferencia de canales antes y después de escribir PCM24, discrepancias frente a la cuantización y error máximo en unidades del último bit. |
| [motor.csv](motor.csv) | 40 ejecuciones de cinco segundos, con el primer segundo fuera de las estadísticas de estado estable. |
| [tonos.csv](tonos.csv) | Frecuencias de búsqueda y niveles de los órdenes 9, 25 y 27. Varias filas corresponden a un mismo ensayo. |
| [filtro.csv](filtro.csv) | Respuesta del FIR de reducción con 96 kHz internos y salida a 48 kHz, en pasos de 100 Hz. |

## Cálculos que se pueden contrastar

- **Tiempo al primer rebote.** En `toma.csv`, resta `first_audio` de `first_diff` y divide por `rate`. La diferencia es de 11 995 fotogramas, unos 249,9 ms.
- **Balance.** `L_R_dB` es el RMS izquierdo en dBFS menos el derecho, antes de redondear. `rho` es la correlación de Pearson. `mono_dB` compara la potencia de (L+R)/2 con la media de las dos potencias de canal.
- **Brillo.** En `pasajes.csv`, resta la columna `relative_2_20k_dB` de la fila `inicio` a la de `final`. La diferencia es de 9,04 dB. La referencia es la banda de 20 Hz a 20 kHz. Se aplicó Welch, con ventanas Hann de 100 ms y solapamiento del 50 %, sumando las potencias de los dos canales.
- **Estéreo del motor.** En `motor.csv`, filtra por `fs=48000` y compara `ref`, `sin_pp`, `sin_delay` y `sin_pre` para una misma `key`. La columna `diff_max` es el máximo absoluto de L−R en escala lineal. La tecla es el estímulo del arpegiador.
- **CUTOFF.** `c50`, `c65`, `c80` y `c100` son posiciones fijas. `rampa` cambia la posición cada 64 muestras durante cuatro segundos. La referencia parte de 0,335751 del recorrido.
- **Plegado.** Para la frecuencia de salida Fs y una banda de destino [a, b), se integra en la señal interna filtrada la potencia de las frecuencias f que cumplen a ≤ Fs−f < b. Se divide por la potencia de 20 Hz a 20 kHz antes de reducir y se calcula diez veces el logaritmo decimal. Las columnas `fold20_20k_dB`, `fold20_16k_dB` y `fold20k_nyq_dB` usan destinos de 20 Hz a 20 kHz, 20 Hz a 16 kHz y 20 kHz al límite de salida, respectivamente. La última banda cambia de anchura al variar Fs.
- **Integridad de observación.** `equal_public` compara la salida normal con la instrumentada. `equal_fir_float` comprueba la reconstrucción en coma flotante con el mismo orden de sumas. `max_error_fir64` recoge la diferencia máxima respecto a una convolución de doble precisión.

## Lectura del ensayo de tonos

En `tonos.csv`, `fs` indica frecuencia de muestreo, `hz` es la fundamental y `k` el orden armónico. `signal` separa el seno aplicado a la etapa de color del ensayo de OSC B triangular en el sintetizador. `preamp` distingue TUBE II y bypass. Cada ruta se ensayó con cuatro tonos y cuatro frecuencias de muestreo.

La columna `probe` identifica dónde se midió. `actual` busca el armónico en su posición prevista para la frecuencia del ensayo. `control_48` y `control_44` buscan en las posiciones correspondientes a 48 y 44,1 kHz. `directo` busca en la frecuencia armónica sin plegar cuando cabe en el espectro.

Se descartaron 500 ms y se midió el segundo siguiente con ventana Hann periódica y separación de 1 Hz. `dBc` compara la potencia de cinco celdas alrededor de `target_Hz` con la de cinco celdas alrededor de la fundamental. `local_peak_Hz` señala el máximo local de esas celdas incluso cuando solo se mide ruido numérico.

**Ejemplo.** Filtra por `signal=seno`, `preamp=TUBE_II`, `hz=3203`, `k=9` y `probe=actual`. Las filas de 44 100, 48 000 y 96 000 Hz permiten comprobar el desplazamiento del pico sin confundirlo con las búsquedas de control.

## Alcance

El banco se ejecutó en Linux x86-64 con GCC 14.2, Python 3.12, NumPy 2.3.5 y SciPy 1.17. Las tablas permiten verificar los cálculos derivados y contrastar el informe. Para regenerar los ensayos desde cero harían falta además las fuentes, el banco ejecutable o sus rutinas, el preset y el WAV originales. La energía de la reducción final no incluye el aliasing previo del motor ni constituye un umbral de audibilidad.
