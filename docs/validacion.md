[Nocturno](../README.md) / Historial y validación

# Qué se ha probado en cada versión

**Última revisión documental del 27 de diciembre de 2026.** UI05.1 cuenta con una prueba musical del AU en Logic Pro y pruebas de AU y VST3 en Apple Silicon. La última evidencia conjunta de compilación y firma de los tres formatos, incluido el Standalone, corresponde a UI04.

## Evolución del instrumento

| Hito | Cambio | Evidencia y alcance |
| --- | --- | --- |
| P02 y DSP v1.2 | Diseño de Nocturno, arquitectura de síntesis y 25 patrones de fábrica. | Referencias de diseño aprobadas para el desarrollo. |
| N01 | Núcleo C++17 de cinco voces, adaptador JUCE y editor técnico. | 73 comprobaciones del motor en Linux. Catálogo y motor superan los dos objetivos de CTest. |
| UI01 y UI02 | La versión UI02 sustituye a la propuesta UI01 e integra el frontal de cuatro vistas, teclado completo o compacto, edición de pasos y presets. | UI02 se integra desde N01. El catálogo de esta etapa tenía 98 parámetros. |
| UI03 | Selección de entradas MIDI en Standalone, monitor de mensajes y SEQ HOLD independiente. | 65 comprobaciones adicionales. Se conserva la compatibilidad con los presets de 98 parámetros. |
| UI04 | MIDI Learn, asistente de ocho mandos, perfiles, PICKUP y controles del M32. | Pruebas portables, compilación y firma en Mac y recepción física del M32. |
| UI05 | Grabadora integrada en Standalone para WAV, MIDI, preset y mapa. | Pruebas de archivos, concurrencia, duración y comparación de señal con UI04. |
| UI05.1 | Firma **designed by SerxDev** sobre AGE, DRIFT y VARIATION. | Regresión, [auditoría de audio](auditoria.md), AU y VST3 para Apple Silicon y [Smoke 01 del AU en Logic](smoke-logic-01.md). |

## UI04 en macOS ARM64

La validación de integración comunicada desde el Mac registró los siguientes resultados. Se conserva la distinción entre el dispositivo físico, las pruebas automáticas y el uso en una estación de audio.

| Comprobación | Resultado comunicado |
| --- | --- |
| DSP | 73/73 |
| MIDI y SEQ HOLD | 65/65 |
| MIDI Learn | 81/81 |
| Frontal y asistente M32 | 51/51 |
| Standalone, AU y VST3 | Compilados y firmados |
| M32 conectado | 6 pulsaciones, 6 liberaciones y 1 762 mensajes CC |
| Mapa | Ocho mandos en canal 1, CC 14–21. Mapa guardado comprobado. |

Se comunicaron dos correcciones locales del adaptador JUCE, una en la restauración del asistente y otra en la duración del eco indicada al host. La sesión abierta se mantuvo en la compilación inicial. La revisión corregida quedaba para el siguiente arranque. La documentación de UI05.1 no permite asegurar que la copia local con ambos arreglos sea idéntica a la usada en el banco portátil.

La recepción del M32 demuestra actividad de teclas y mandos. La compilación y la firma de un plugin acreditan la construcción del artefacto. La carga, el MIDI y la restauración de una sesión dentro de un host requieren pruebas adicionales.

## UI05 y UI05.1 en el banco portátil

Las evidencias proceden de Linux x86-64. Las repeticiones de un mismo banco en diferentes versiones o compiladores no se suman como casos nuevos.

| Área | Resultado registrado |
| --- | --- |
| Motor y catálogo de UI05 | 73 comprobaciones y CTest 2/2. 99 parámetros, 25 patrones y 800 pasos. |
| MIDI y aprendizaje | 65 comprobaciones de MIDI y SEQ HOLD, 81 de MIDI Learn. Repetidas en UI05.1. |
| Interfaz | Recorridos de 111 controles mapeados, 61 teclas, cuatro vistas, edición, carga de presets, telemetría y modo compacto. |
| Grabadora | 64 comprobaciones con GCC y repetición con Clang en UI05. Nuevo pase de las 64 en UI05.1. |
| Lectura de archivos | Lector independiente del escritor para RIFF/WAV y SMF. Verificados canales, polaridad, duración y eventos a 22,05, 44,1, 48, 88,2, 96 y 192 kHz. |
| Captura durante la síntesis | 153 600 fotogramas con cola de efectos. Los 307 200 valores PCM24 quedaron como máximo a 0,5 unidades del último bit de la referencia. |
| Duración | Ocho minutos de prueba acelerada a 48 kHz. 23 040 000 fotogramas estéreo y 45 000 mensajes CC comprobados. |
| Concurrencia y fallos | 32 ciclos de arranque y parada con productor concurrente, STOP a mitad de bloque, desbordamiento, dispositivo, colisiones de nombre, límites y directorio inválido. |
| Integridad de sonido | Comparaciones UI04 → UI05 y UI05 → UI05.1. En cada comparación coincidieron bit a bit 144 000 fotogramas estéreo a 48 kHz entre KEYS, ARP y SEQ con SEQ HOLD apagado. |
| Firma gráfica | 24 comparaciones de renderizados de UI05 y UI05.1 en WebAssembly. Cuatro vistas, dos alturas y tres estados de grabadora. Todos los cambios quedaron en la zona de la firma. |

Los ensayos de la grabadora de UI05 con ASan y UBSan no detectaron incidencias. La detección de fugas estaba desactivada. No se observaron llamadas al operador de reserva de memoria instrumentado en el tramo de audio comprobado. Estos resultados no caracterizan por completo la aplicación nativa.

La comprobación de sintaxis con cabeceras JUCE en Linux y la compilación cruzada a objeto Mach-O ARM64 del banco portátil de grabación son verificaciones parciales. Quedan fuera de su alcance el enlace y la ejecución del Standalone en el Mac.

## UI05.1 en Apple Silicon

El informe de compilación del Mac identifica macOS 26.5, JUCE 9.0.3 y ARM64 nativo. Se utilizaron las fuentes locales corregidas de UI05 para la entrega de plugins UI05.1. Estos resultados proceden del informe de entrega y se registran por separado de la prueba de Logic.

| Comprobación | Resultado comunicado |
| --- | --- |
| Regresión | DSP 73/73, MIDI y SEQ HOLD 65/65, MIDI Learn 81/81 y adaptador JUCE 18/18. |
| Paridad sonora | 144 000 fotogramas idénticos en el ensayo de referencia. |
| AU | 14/14 comprobaciones de fábrica y selectores. |
| VST3 | `pluginval` superado en los niveles 5 y 10. |
| Empaquetado | AU y VST3 compilados. Firmas locales ad hoc verificadas tras extraer el ZIP, sin notarización. |

### Uso musical del AU en Logic Pro

**PASS funcional del 27 de diciembre.** Serx probó el instrumento en Logic y registró cuatro versiones de un riff original a 48 kHz. El [informe del Smoke 01](smoke-logic-01.md) reúne la configuración, los procesadores, el preset y el contraste de niveles, balance y suma mono. La evidencia disponible incluye siete capturas, un preset y cuatro WAV. Los archivos musicales se conservan en privado.

La sesión demuestra que el AU se pudo utilizar y exportar en este contexto. No se midieron el consumo de CPU, la latencia ni la estabilidad en sesiones prolongadas. La firma de los binarios, los validadores y las pruebas de restauración tienen alcances distintos.

## Escucha y criterio de diseño

La experiencia de interpretación identifica la saturación y la agresividad al abrir **CUTOFF** como parte del sonido buscado. La [auditoría de UI05.1](auditoria.md) documenta la causa del sesgo estéreo en el banco y la presencia de aliasing medible. La relevancia perceptiva del aliasing en la toma sigue abierta. Se mantiene el DSP de referencia.

## Comprobaciones pendientes

- [ ] Vincular los binarios probados con una revisión exacta de fuentes y sus identificadores. Confirmar la restauración del asistente y la duración de eco comunicada al host.
- [ ] Registrar la compilación, firma y ejecución del Standalone UI05.1 en el Mac.
- [ ] Probar con el M32 físico la recuperación del mapa y una toma completa con REC, STOP, TOMAS y apertura de los cuatro archivos.
- [ ] Ejecutar `auval -v` sobre la revisión identificada. En Logic, comprobar por separado los eventos MIDI, los cambios de tempo, el fin de las colas y la reapertura con el estado de cada instancia.
- [ ] Ejecutar el validador de Steinberg y verificar el VST3 en un host compatible. Registrar por separado la automatización y la restauración de estado por instancia.
- [ ] Si se quiere evaluar la audibilidad del aliasing, realizar la [comparación controlada](auditoria.md#prueba-de-escucha-pendiente) con niveles igualados.

La documentación pública no constituye una distribución de plugins. No se declara una certificación externa, una validación de todos los hosts ni una equivalencia medida con un instrumento físico.

[Instrumento](interpretacion.md) · [Grabación](grabadora.md) · [Arquitectura](arquitectura.md) · [Auditoría en PDF](Nocturno-UI05.1-Auditoria.pdf)
