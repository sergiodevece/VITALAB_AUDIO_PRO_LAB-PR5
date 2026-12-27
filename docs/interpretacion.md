[Nocturno](../README.md) / Guía de interpretación

# Primer sonido, arpegios y secuencias

El selector **KEYS · ARP · SEQ** decide qué dispara las voces. Las cuatro pestañas cambian el panel que estás editando. Puedes dejar un arpegio sonando mientras vuelves a **SYNTH** o ajustas **PREAMP / FX**.

## Del teclado al primer patrón

1. En Standalone, abre **MIDI** y activa el puerto de notas del controlador. Prueba primero en **KEYS**. Si usas la interfaz gráfica, el icono del teclado alterna entre la vista compacta y las 61 teclas, de MIDI 36 a 96.
2. Pulsa y suelta una tecla. El monitor muestra canal, nota y velocidad. Si recibe datos pero no hay sonido, comprueba la salida en **MIDI → Ajustes de audio y MIDI** y el nivel de **MASTER**.
3. En **MOD / ARP**, selecciona **ARP** y toca un acorde. Activa **ARP HOLD** y suelta las teclas. Prueba **UP-DOWN**, una división de 1/16 y dos octavas. Cambia **GATE** para separar o unir los ataques.
4. Abre **PREAMP / FX**. Escoge **TUBE II** y compara con **DIRECT** compensando el nivel de salida. Vuelve a **SYNTH** y abre **CUTOFF** lentamente. Para oír mejor qué aporta el eco, compara el mismo gesto con **PING PONG** encendido y apagado.
5. Para terminar, suelta las teclas y el pedal y desactiva **ARP HOLD**. Deja decaer las repeticiones. Reserva **!** para un corte inmediato de voces y colas.

El arpegiador puede recorrer las notas en sentido ascendente, descendente, de ida y vuelta, aleatorio o en el orden de pulsación. **SWING** alterna la duración de pasos consecutivos. **INT** usa el tempo interno de 30 a 300 bpm. En un host, **HOST** toma el tempo disponible y **ARP SYNC** determina si el arpegiador sigue ese reloj.

## SEQ-32

**RUN** activa la fuente SEQ. Al tocar una tecla se inicia el patrón. Con **SEQ HOLD** activo, basta una pulsación breve. Una nueva nota cambia la raíz en el siguiente paso sin devolver el reloj al primero. Si cambias de patrón durante la reproducción, el nuevo ritmo entra al volver al paso 1.

| Acción | Cómo se hace |
| --- | --- |
| Recorrer los 32 pasos | Alterna **PAGE A** y **B** para ver 16 pasos cada vez. |
| Seleccionar o silenciar | En **EDIT**, pulsa el número para seleccionar el paso o su piloto para activarlo y desactivarlo. |
| Cambiar la articulación | Usa Opción + clic para el acento. Ajusta **GATE** y **PROBABILITY** para la duración y la probabilidad. |
| Fijar una altura | Ajusta **NOTE**. Un paso con altura propia la mantiene al cambiar de raíz. Doble clic devuelve el paso a **KEY**. |
| Corregir una edición | **UNDO / REDO** permite deshacer y rehacer la última edición. **FACTORY** restaura el ritmo sin borrar las alturas. |
| Detener | Suelta teclas y pedal y desactiva **SEQ HOLD**, o pulsa **RUN** para volver a KEYS. La última raíz se libera. |

**ARP HOLD** retiene un conjunto de notas. **SEQ HOLD** mantiene la raíz del secuenciador. Son independientes. Un preset conserva el estado de los interruptores. Al recuperarlo hay que volver a tocar las notas.

## Los 25 patrones de fábrica

Cada ritmo consta de 32 pasos de semicorchea. Los nombres indican el punto de partida rítmico. Las alturas se editan por separado y se comparten entre los ritmos.

| Familia | Patrón 1 | Patrón 2 | Patrón 3 | Patrón 4 | Patrón 5 |
| --- | --- | --- | --- | --- | --- |
| Techno | 01 Impulso | 02 Relevo | 03 Rotor | 04 Vacío | 05 Desfase |
| Industrial / EBM | 06 Prensa | 07 Doble turno | 08 Pistón | 09 Tracción | 10 Yunque |
| House | 11 Muelle | 12 Garaje | 13 Despegue | 14 Club | 15 Contraluz |
| Electro / Breaks | 16 Circuito | 17 Chispa | 18 Corte | 19 Órbita | 20 Quiebro |
| Trance | 21 Horizonte | 22 Flotación | 23 Ascenso | 24 Vértigo | 25 Regreso |

## Guardar un sonido o un ritmo

- **NOCTURNO → Guardar** conserva los 99 parámetros del instrumento, el patrón activo y las 32 alturas. Para recuperar un sonido, usa **CARGAR**, comprueba qué patrón se sustituirá y pulsa **APLICAR**. Los otros 24 ritmos mantienen sus pasos.
- **PATTERN MEMORY → SAVE / LOAD** sirve para intercambiar un patrón por separado. El mapa de controles tiene su propia gestión en **MIDI**.
- Arrastra verticalmente los potenciómetros o usa la rueda. Mayús permite ajustar con precisión. El doble clic recupera el valor inicial.

## Controlador KOMPLETE KONTROL M32

El perfil rápido de Nocturno espera los ocho potenciómetros en el canal 1. Activa el puerto de notas y comprueba el canal y el CC en pantalla. Si los potenciómetros controlan otro programa, cambia el M32 al modo MIDI con **SHIFT + PLUG-IN (MIDI)**.

| Pote | CC | Destino | Qué cambia |
| ---: | ---: | --- | --- |
| 1 | 14 | CUTOFF | Apertura del filtro |
| 2 | 15 | RESONANCE | Realce cerca de la frecuencia de corte |
| 3 | 16 | FILTER ENV | Profundidad de la envolvente de filtro |
| 4 | 17 | VCF DECAY | Tiempo de caída de esa envolvente |
| 5 | 18 | INPUT | Nivel que entra en el transformador |
| 6 | 19 | DRIVE | Excitación de TUBE I y TUBE II |
| 7 | 20 | TAPE MIX | Mezcla de cinta cuando DELAY está activo |
| 8 | 21 | REVERB MIX | Mezcla de reverberación cuando REVERB está activa |

### Aprendizaje y recuperación

1. Exporta el mapa actual si quieres conservarlo. En **MIDI → M32 / Nocturno**, aplica el perfil CC 14 a 21 en canal 1 o elige **Aprender los 8 potes de izquierda a derecha**.
2. Gira cada mando hasta que avance el contador. El asistente necesita ocho parejas distintas de canal y CC. El octavo paso sustituye el mapa completo. Esc o 30 segundos sin completar el siguiente paso cancelan el proceso y preservan el anterior.
3. Para un solo mando, abre el menú contextual con clic derecho o Control + clic, selecciona **MIDI LEARN** y gira el pote. Usa **MIDI UNLEARN** para liberar un CC ocupado.
4. Con **PICKUP**, sigue **SUBE** o **BAJA** hasta alcanzar el valor del preset. **MIN**, **MAX** e inversión adaptan el recorrido. **TOGGLE** permite alternar un botón mediante un CC momentáneo.

El aprendizaje admite CC absolutos de 7 bits en canales 1–16. Se reservan los CC 0, 1, 6, 11, 32, 38, 64, 96–101 y 120–127. Dos puertos con el mismo canal y CC comparten asignación. El perfil cambia el mapa de Nocturno y deja intacta la plantilla física.

En Standalone, el último mapa se guarda aparte del preset. En AU y VST3, cada instancia lo incorpora al estado del proyecto y recibe los mensajes desde la pista. Para conservar una interpretación con CC en el DAW, graba la entrada MIDI de la pista. Evita asignar el mismo CC simultáneamente al host y al instrumento.

**Si desconectas el teclado** durante una secuencia retenida, comprueba que las notas se liberan. Al reconectar, vuelve a seleccionar la entrada si ha cambiado su identificador y toca de nuevo la raíz.

[Grabar desde el Standalone](grabadora.md) · [Referencia de parámetros](parametros.md) · [Validación del M32](validacion.md)
