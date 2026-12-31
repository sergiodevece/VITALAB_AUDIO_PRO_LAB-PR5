# LAB-PR5 · Nocturno

**VITALAB Audio Pro** · Sintetizador polifónico de cinco voces para macOS · *designed by SerxDev*

En Nocturno puedes sostener un arpegio, soltar las teclas y usar las dos manos para tocar el sonido. Al abrir **CUTOFF**, la resonancia, los transformadores y las etapas de válvula dan al patrón su carácter agresivo. La grabadora del Standalone conserva la interpretación con los efectos y las colas que se escuchan al tocar.

[![Frontal de Nocturno UI05.1 con la firma de SerxDev, el teclado y la grabadora estéreo](docs/img/LAB-PR5-UI05.1-SerxDev.png)](docs/img/LAB-PR5-UI05.1-SerxDev.png)

*Vista de referencia de UI05.1 en Standalone. El contador y los niveles ilustran el estado de grabación.*

**[Tocar y configurar el M32](docs/interpretacion.md) · [Grabar una toma](docs/grabadora.md) · [Probar el preset de Logic](docs/smoke-logic-01.md) · [Leer la auditoría](docs/auditoria.md) · [Abrir el PDF](docs/Nocturno-UI05.1-Auditoria.pdf)**

## El instrumento

| Sección | Qué permite hacer |
| --- | --- |
| **SYNTH** | Combinar dos osciladores por voz, ruido, Poly-Mod, filtro resonante y envolventes independientes de filtro y amplitud. |
| **MOD / ARP** | Modular el sonido y mantener arpegios con cinco órdenes de lectura, hasta cuatro octavas y HOLD propio. |
| **PREAMP / FX** | Elegir DIRECT, IRON, TUBE I o TUBE II. Colocar el previo antes o después del chorus, phaser, delay de cinta y reverberación. |
| **SEQ-32** | Editar 25 patrones de 32 pasos. Variar la nota raíz sin reiniciar el ciclo y conservar alturas fijas por paso. |
| **MIDI** | Aprender controles por CC, recuperar el valor con PICKUP y asignar los ocho potenciómetros del M32. |
| **REC** | Guardar audio estéreo PCM de 24 bits, MIDI de entrada, preset y mapa de control desde el Standalone. |

## Primera toma

1. Activa el teclado en **MIDI** y comprueba la salida en **KEYS**. Si prefieres usar el ratón, toca el teclado gráfico.
2. Selecciona **ARP** y activa **ARP HOLD**. Pulsa **REC** antes de la primera nota, toca un acorde y explora el filtro con el primer mando del perfil M32.
3. Suelta el acorde y desactiva HOLD. Espera al último eco, pulsa **STOP** y abre **TOMAS** cuando aparezca **TOMA GUARDADA**.

El WAV contiene el resultado sonoro. El MIDI registra las teclas y los controles recibidos. Los dos archivos JSON conservan el sonido y el mapa iniciales. La [guía de grabación](docs/grabadora.md) explica qué se puede recuperar de cada uno.

## Estado a 31 de diciembre de 2026

**[Cierre documental de diciembre](docs/cierre-diciembre-2026.md).** El 28 de diciembre se entregó un candidato Standalone universal UI05.1 para Intel y Apple Silicon, mediante compilación cruzada. Sus 283 pruebas de banco y la paridad del adaptador fueron comunicadas por el entorno de entrega; la ejecución física de este candidato en ambos Mac sigue pendiente. La propuesta de diagnóstico mono de LAB2C y LABQ8 no se ha ejecutado.

### Evidencias anteriores (27 de diciembre de 2026)

**UI05.1** incorpora la firma *designed by SerxDev* sobre AGE, DRIFT y VARIATION. Mantiene la grabadora de UI05 y el sonido de referencia. El AU y el VST3 se compilaron y firmaron localmente para Apple Silicon. El [historial](docs/validacion.md) distingue las pruebas de cada formato.

**[Smoke 01 en Logic Pro](docs/smoke-logic-01.md) · PASS funcional del AU.** Serx compuso un riff y lo exportó en cuatro versiones con Nocturno, LAB2C, LABQ8, LAB-D e Impossible Spaces. La guía recoge las rutas, el [preset sin delay](docs/presets/Nocturno-Preset-smoke-logic-01.json) y la comparación a igual sonoridad.

La auditoría de UI05.1 encontró que el primer eco del ping-pong explica la inclinación estéreo observada. También confirmó aliasing en pruebas controladas. Queda por determinar si se distingue en la interpretación. Se conserva el recorrido de CUTOFF y la saturación intencional.

| Para consultar | Documento |
| --- | --- |
| Los modos de interpretación, los 25 patrones y el aprendizaje de los ocho mandos | [Guía de interpretación](docs/interpretacion.md) |
| Flujo de grabación, archivos de una toma y solución de avisos | [Grabadora del Standalone](docs/grabadora.md) |
| Voces, rutas del previo, efectos, sobremuestreo e hilos de captura | [Arquitectura de audio](docs/arquitectura.md) |
| Identificadores, rangos, opciones y valores iniciales | [Los 99 parámetros](docs/parametros.md) |
| Versiones, formatos probados y comprobaciones pendientes | [Historial y validación](docs/validacion.md) · [Cierre de diciembre](docs/cierre-diciembre-2026.md) |
| Configuración en Logic, cuatro cadenas y resultados en mono y estéreo | [Smoke 01](docs/smoke-logic-01.md) · [Mediciones CSV](docs/datos/smoke-logic-01.csv) |
| Estéreo, aliasing, barrido de CUTOFF y criterios de escucha | [Auditoría](docs/auditoria.md) · [Gráficas en PDF](docs/Nocturno-UI05.1-Auditoria.pdf) · [Datos CSV](docs/datos/README.md) |

Este repositorio reúne la documentación pública del proyecto y el preset de demostración del Smoke 01. Las fuentes del instrumento, los instaladores, los demás presets personales y las grabaciones musicales quedan fuera de esta edición.
