[Nocturno](../README.md) / Arquitectura

# Del gesto MIDI al archivo de audio

Nocturno combina un motor C++17 de cinco voces con una interfaz JUCE. El instrumento recibe MIDI, genera audio y puede trabajar con salida mono o estéreo. La grabadora se crea únicamente en Standalone. En los formatos de plugin la pista del DAW proporciona la entrada MIDI y gestiona la grabación.

## Ruta de síntesis

```mermaid
flowchart TD
    A["MIDI y teclado gráfico"] --> B{"Fuente"}
    B --> C["KEYS"]
    B --> D["ARP"]
    B --> E["SEQ-32"]
    C --> F["Asignación de cinco voces"]
    D --> F
    E --> F
    F --> G["OSC A, OSC B y ruido"]
    H["Poly-Mod, LFO y envolventes"] --> G
    H --> I["Filtro resonante y VCA"]
    G --> I
    I --> J["Suma estéreo"]
```

En polifonía, la asignación reutiliza la voz de una nota ya pulsada. Después da prioridad a las voces libres, a las que están en liberación y finalmente a las ocupadas, por antigüedad dentro de cada grupo. **UNISON** reúne las cinco voces en una nota.

- **OSC A** ofrece sierra, pulso, anchura variable y sincronía con B. **OSC B** añade triángulo, afinación fina, modo grave y seguimiento del teclado. La sierra y el pulso aplican corrección de discontinuidades.
- **Poly-Mod** combina la envolvente del filtro con OSC B. Puede actuar sobre la afinación y el ancho de pulso de A y sobre el filtro. B alimenta esa modulación antes de su propio fader, así que bajar su nivel en MIXER puede dejar intacta su acción sobre A.
- El **filtro paso bajo** tiene cuatro etapas y realimentación resonante. Su corte instantáneo depende de CUTOFF, envolvente, teclado y modulación. El porcentaje del potenciómetro no equivale a una frecuencia fija. La amplitud tiene su propia envolvente ADSR.
- **AGE**, **DRIFT** y **VARIATION** afectan a la respuesta, la deriva y las diferencias entre voces. **EXT** habilita la apertura estéreo por voz mediante SPREAD y las rutas de expresión. Con EXT desactivado se puede seguir oyendo anchura por los efectos.
- **REV 1** y **REV 2** comparten el perfil disponible. **REV 3** cambia la respuesta del filtro y de la envolvente. Los modelos de los circuitos son aproximaciones algorítmicas pendientes de calibración comparativa con hardware.

## Ganancia y carácter

| Modo | Qué escuchar al igualar niveles |
| --- | --- |
| **DIRECT** | Referencia sin el tratamiento del previo. AUTO GAIN queda fuera de esta ruta. |
| **IRON** | Transformadores de entrada y salida. INPUT determina cuánto se excita el primero. |
| **TUBE I** | Una etapa de válvula con DRIVE y BIAS. |
| **TUBE II** | Dos etapas de válvula para explorar una saturación más intensa. |

**INPUT** precede al modelo de transformador 31267 y **OUTPUT** sigue al LO1166. Cada ajuste tiene un recorrido de −18 a +18 dB y el centro corresponde a 0 dB. **IRON AMT** regula la contribución del modelado magnético. **AUTO GAIN** aplica una estimación estática de compensación. **MASTER** controla la salida final de forma independiente.

El previo puede situarse antes o después de los efectos. Para oír la diferencia, mantén un acorde corto con eco. En **PRE FX**, el delay recibe la señal que ya ha pasado por el previo. En **POST FX**, las repeticiones y la señal directa llegan juntas al previo. Cambia la posición conservando el nivel percibido para comparar la saturación de las colas.

## Efectos y salida

1. **Chorus BBD** usa retardos modulados por canal.
2. **Phaser** utiliza etapas de paso total moduladas.
3. **Delay de cinta** ofrece sincronía, realimentación, saturación, wow, flutter y ping-pong. Con el ping-pong activo, la primera entrada del efecto es la suma mono en la línea izquierda. La derecha recibe la realimentación cruzada. El [análisis estéreo](auditoria.md) cuantifica este comportamiento.
4. **Reverberación** ofrece perfiles SPRING, PLATE y HALL.

La síntesis y el procesamiento interno funcionan a dos veces la frecuencia de la sesión. Después de MASTER hay una protección suave a partir de 0,90 de escala completa. Un FIR de 33 coeficientes devuelve la señal a la frecuencia de salida. La latencia declarada es de **ocho muestras** del host, unos 0,167 ms a 48 kHz. Esa cifra no comprende los búferes del dispositivo, el controlador ni la latencia total de monitorización.

Tras la reducción, otra protección actúa por encima de 0,96 en valor absoluto. Está diseñada para picos de muestra. Un control de picos entre muestras requeriría una medición distinta. La saturación del previo es una decisión tímbrica independiente de estas protecciones.

## Control, reloj y persistencia

El adaptador procesa cada evento MIDI en su posición dentro del bloque y lee los parámetros del panel por bloque. El motor suaviza los cambios. La entrada de los 16 canales alimenta un único instrumento. La pareja canal y CC sigue siendo significativa para MIDI Learn.

El reloj puede tomar los BPM del host y se pone en marcha al recibir una nota. La sincronización de tempo deja por verificar el comportamiento con saltos, bucles y posición musical absoluta en el DAW. Se distinguen cuatro estados que conviene conservar por separado.

| Estado | Qué contiene |
| --- | --- |
| Sonido | [99 parámetros](parametros.md) y edición del patrón activo con sus alturas. |
| Banco de trabajo | Copias de los 25 patrones y alturas compartidas entre ellos. |
| Mapa MIDI | Asignaciones, límites, inversión y recogida del valor. RUN se puede aprender además de los 99 parámetros. |
| Interpretación | Mensajes recibidos y resultado sonoro. Las teclas retenidas y la historia de los efectos no se recuperan con el preset. |

## Grabación sin escritura de disco en el hilo de audio

```mermaid
flowchart TD
    A["REC en la interfaz"] --> B["Carpeta, preset y mapa inicial"]
    C["Bloque de audio"] --> D["Salida de escucha"]
    C --> E["Cola estéreo"]
    F["Entrada MIDI con posición temporal"] --> G["Cola de eventos"]
    E --> H["Hilo de escritura"]
    G --> H
    B --> H
    H --> I["WAV PCM24 y SMF"]
```

El productor publica bloques completos en dos colas circulares. Sus capacidades son 1 048 576 fotogramas estéreo y 65 536 eventos. El escritor independiente vacía ambas colas. Si STOP llega a mitad de bloque, el cierre espera a que se publique ese bloque. Con salida mono se duplica la señal en los dos canales del archivo.

El MIDI se escribe en formato SMF 0 con 9 600 pulsos por negra. Los tiempos se calculan desde el contador de muestras. Al terminar, el escritor cierra las notas y pedales todavía activos en el archivo sin enviar esas órdenes al motor. La [guía de grabación](grabadora.md) detalla los avisos y los límites de recuperación.

[Pruebas y alcance por versión](validacion.md) · [Auditoría de audio](auditoria.md)
