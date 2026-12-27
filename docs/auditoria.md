[Nocturno](../README.md) / Auditoría de audio · UI05.1 · 27 de diciembre de 2026

# Estéreo, apertura del filtro y aliasing

**Decisión de diseño.** Conservar el DSP, los transformadores, TUBE II y todo el recorrido de CUTOFF. El primer eco del ping-pong explica la inclinación a la izquierda observada en el banco. El aliasing se puede medir en el motor bajo estímulos controlados. Falta establecer si es audible en la interpretación grabada.

[Informe original con gráficas en PDF](Nocturno-UI05.1-Auditoria.pdf) · [Mediciones y método de lectura](datos/README.md)

**Prueba posterior en Logic Pro.** El [Smoke 01 del AU](smoke-logic-01.md) compara cuatro cadenas a 48 kHz con otro preset y una interpretación distinta. El balance del sintetizador solo fue de +0,67 dB a favor de L. La correlación pasó de +0,465 a +0,142 al añadir LAB2C y LABQ8. Estas medidas describen las cadenas completas. Las secciones siguientes y el PDF conservan los resultados del banco original.

## 1. Qué contiene la toma

Se analizó el WAV estéreo completo de 175,616 s, con 8 429 568 fotogramas a 48 kHz y 24 bits. La comparación del sonido se hizo con dos ventanas de igual duración. El preset 12 disponible era anterior a la toma. El MIDI, el mapa y el estado exacto al iniciar REC no estaban disponibles para esta auditoría.

| Magnitud | Canal izquierdo | Canal derecho |
| --- | ---: | ---: |
| RMS | −9,49 dBFS | −12,12 dBFS |
| Pico de muestra | −0,93 dBFS | −3,89 dBFS |

La diferencia RMS calculada antes de redondear es **+2,64 dB** a favor de L. La correlación global es de **+0,660**. Al promediar los dos canales para obtener mono, el nivel baja 0,89 dB respecto de la potencia media estéreo. La cifra global puede ocultar cancelaciones locales.

| Ventana de 7,5 s | Proporción entre 2 y 20 kHz | L menos R | Correlación |
| --- | ---: | ---: | ---: |
| 0:05,48–0:12,98 | −18,57 dB | +2,66 dB | 0,677 |
| 2:45,48–2:52,98 | −9,53 dB | +2,41 dB | 0,671 |

Entre ambos pasajes, el peso de los agudos respecto a la banda de 20 Hz a 20 kHz aumenta **9,04 dB** y el desequilibrio baja 0,25 dB. Esta medida recoge los armónicos buscados, la modulación, el ruido y cualquier plegado que exista. Por sí sola no determina qué parte corresponde a aliasing.

## 2. Por qué el ataque está centrado y la cola se desplaza

La primera señal aparece a 1,84054 s. L y R son idénticos durante 11 995 muestras. Se separan a 2,09044 s, **249,9 ms** después. En cuatro ventanas consecutivas de 250 ms desde 2,25 s, la diferencia alterna entre +12,17, −11,52, +11,55 y −11,59 dB.

Con el preset de referencia, el eco sincronizado dura medio pulso a 120 bpm, unos 250 ms. La mezcla de cinta es del 56,9 % y la realimentación efectiva vale 0,358. PING PONG envía la suma mono a la línea izquierda. La derecha recibe la repetición cruzada, que llega después y con menos energía.

Para contrastar esta explicación se usó una instancia nueva por ensayo, una tecla a velocidad 100 y cinco segundos de señal. Se midieron los cuatro segundos finales. Cada fila cambia una sola condición respecto a la referencia.

| Diferencia RMS L−R a 48 kHz | MIDI 36 | MIDI 48 | MIDI 60 | MIDI 72 |
| --- | ---: | ---: | ---: | ---: |
| Preset de referencia | +2,80 dB | +2,87 dB | +2,66 dB | +2,68 dB |
| Solo PING PONG apagado | 0,00 dB | 0,00 dB | 0,00 dB | 0,00 dB |
| DELAY apagado | 0,00 dB | 0,00 dB | 0,00 dB | 0,00 dB |
| Previo en bypass | +2,37 dB | +2,84 dB | +2,76 dB | +2,81 dB |

Con PING PONG apagado, ambos canales coinciden muestra por muestra aun con el previo y el delay activos. La atribución al eco es consistente con la toma y se reproduce en el banco. Una compensación fija de canal también movería el ataque centrado.

**Control independiente de la grabadora.** Se pasaron por el módulo de captura los cinco segundos completos de la prueba de tecla 36. Los 480 000 valores PCM coincidieron con la cuantización prevista a 24 bits. El error máximo respecto al flotante fue de media unidad del último bit. La diferencia L/R de 2,7703 dB se mantuvo al guardar. El intervalo de cinco segundos explica la pequeña diferencia con la primera celda de la tabla.

## 3. Cómo se identificó el aliasing

Cuando un armónico supera el límite representable a una frecuencia de muestreo determinada, puede reaparecer a una frecuencia inferior. Para identificarlo se comprobó que la línea se desplazara según la predicción al subir el tono y al cambiar la frecuencia de muestreo.

Se probaron cuatro senos de amplitud de pico 0,125 con la etapa de color del preset 12, TUBE II y entrada a +18 dB. Se repitió la prueba en bypass y con el motor configurado para aislar OSC B triangular, una voz y filtro abierto. El banco cubrió 44,1, 48, 96 y 192 kHz, para un total de 64 ensayos.

| Tono de entrada | 9.º armónico | Línea medida a 48 kHz | Seno con TUBE II | OSC B con TUBE II |
| ---: | ---: | ---: | ---: | ---: |
| 3 151 Hz | 28 359 Hz | 19 641 Hz | −53,3 dBc | −67,7 dBc |
| 3 203 Hz | 28 827 Hz | 19 173 Hz | −56,8 dBc | −71,2 dBc |
| 3 251 Hz | 29 259 Hz | 18 741 Hz | −60,5 dBc | −74,8 dBc |
| 3 301 Hz | 29 709 Hz | 18 291 Hz | −64,7 dBc | −79,0 dBc |

El pico baja al subir el tono. En los cuatro casos sigue exactamente la trayectoria `48 000 − 9 × frecuencia de entrada`. Los dBc expresan el nivel relativo a la fundamental de cada ensayo. No deben compararse directamente con los dBFS de la grabación.

### Control con un seno de 3 203 Hz

| Frecuencia de salida | Posición del 9.º armónico en la salida | Nivel |
| --- | ---: | ---: |
| 44,1 kHz | 15 273 Hz | −86,1 dBc |
| 48 kHz | 19 173 Hz | −56,8 dBc |
| 96 kHz | 28 827 Hz | −28,9 dBc |

A 96 kHz el armónico de 28 827 Hz cabe en la banda de salida. El contenido en la posición anterior de 19 173 Hz cae por debajo de −140 dBc. También cae por debajo de ese nivel con el seno a 48 kHz al omitir el previo.

Hay otro mecanismo dentro de la ruta a 2×. Con salida a 48 kHz, el armónico 25 del mismo tono correspondería a 80 075 Hz. A 96 kHz internos aparece una línea en 15 925 Hz y −59,0 dBc. El plegado ocurrido antes del filtro final queda fuera de la estimación de la tabla siguiente.

## 4. Qué aumenta al abrir CUTOFF

Se observaron las dos fases de la señal interna tras el filtro FIR de 33 coeficientes. La tabla estima la energía que la reducción final pliega hacia 20 Hz–20 kHz, relativa a la energía de esa banda antes de reducir. Los valores más negativos indican una contribución menor. Son medidas del banco, específicas de esta etapa.

| Mando y frecuencia de salida | MIDI 36 | MIDI 48 | MIDI 60 | MIDI 72 |
| --- | ---: | ---: | ---: | ---: |
| 33,6 % · 48 kHz | −120,3 dB | −97,6 dB | −82,9 dB | −73,1 dB |
| 50 % · 48 kHz | −101,2 dB | −82,0 dB | −72,1 dB | −64,4 dB |
| 65 % · 48 kHz | −85,1 dB | −72,6 dB | −66,7 dB | −61,7 dB |
| 80 % · 48 kHz | −75,7 dB | −68,7 dB | −65,1 dB | −60,6 dB |
| 100 % · 48 kHz | −71,7 dB | −67,6 dB | −65,1 dB | −61,0 dB |
| Barrido de 4 s · 48 kHz | −77,9 dB | −71,1 dB | −67,2 dB | −62,3 dB |
| 100 % · 96 kHz | −140,9 dB | −133,4 dB | −129,7 dB | −124,2 dB |

El barrido recorre del 33,6 % al 100 % del mando. El resultado depende del registro y de la modulación. El máximo de la tabla a 48 kHz se dio al 80 % en la tecla 72, con −60,6 dB. La contribución hacia frecuencias inferiores a 16 kHz en ese caso fue de −106,4 dB respecto a la misma referencia. Casi todo el plegado estimado de esa etapa dentro de la banda analizada se concentró entre 16 y 20 kHz.

Las 40 salidas de la compilación instrumentada y de la normal coincidieron muestra por muestra. Se verificaron antes y después las huellas SHA-256 de las entradas y fuentes auditadas. El ensayo se ejecutó sobre el núcleo C++ y el grabador en Linux x86-64. El binario ARM64 y Logic quedan fuera de esta prueba.

## Prueba de escucha pendiente

1. Guardar una interpretación controlada con su MIDI, estado inicial, mapa y movimientos de CUTOFF reproducibles. Incluir un pasaje grave y otro agudo.
2. Generar en copias de prueba la misma secuencia a 48 y 96 kHz. Mantener el previo, las modulaciones, los efectos y la duración de las colas.
3. Convertir las dos salidas a una frecuencia común con filtrado adecuado. Alinear los ataques, igualar el nivel y ocultar la identidad de cada versión.
4. Separar dos preguntas. ¿Se distingue una versión de otra de forma consistente? ¿Cuál conserva mejor el carácter buscado? Una diferencia audible podría deberse a otros cambios del motor al variar la frecuencia de muestreo.

[Datos de las mediciones](datos/README.md) · [Arquitectura de audio](arquitectura.md) · [Historial de validación](validacion.md)
