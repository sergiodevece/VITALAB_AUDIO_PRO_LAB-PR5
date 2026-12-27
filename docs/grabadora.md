[Nocturno](../README.md) / Grabadora

# Grabar desde el Standalone

La franja **REC · STOP · TOMAS** guarda la salida del sintetizador después de los efectos y de **MASTER**. El volumen de escucha del equipo es independiente. En AU y VST3 se utiliza el sistema de grabación del DAW.

## Conservar la interpretación completa

1. Selecciona la salida de audio y comprueba que el vúmetro responde. Carga el preset y el [mapa MIDI](interpretacion.md) que vayas a utilizar.
2. Cuando aparezca **LISTO**, pulsa **REC** antes de tocar la primera nota. Comprueba el piloto rojo, el contador, el estado **GRABANDO** y las dos barras de pico L/R.
3. Toca. Si ya tenías un acorde retenido, vuelve a pulsarlo después de REC para que sus eventos queden registrados.
4. Al terminar, libera el pedal y las teclas. Desactiva **ARP HOLD** o detén la secuencia con **RUN**. Espera al último eco y a la cola de reverberación.
5. Pulsa **STOP** en la grabadora. El sintetizador sigue disponible. Espera a que **GUARDANDO** cambie a **TOMA GUARDADA**.
6. Pulsa **TOMAS**. Finder seleccionará el WAV final o abrirá la carpeta disponible. Reproduce el archivo para revisar el ataque inicial, los dos canales y el final.

**STOP** termina la captura. El botón **!** también corta las colas del instrumento. Para preservar un final largo conviene dejar que decaiga antes de pulsar STOP.

## Qué contiene una toma

Cada grabación crea una carpeta propia bajo `~/Music/VITALAB/Nocturno/Tomas/` en macOS. El nombre tiene la forma `Nocturno-AAAAMMDD-HHMMSS`. Si coincide con una carpeta existente, se añade un sufijo.

| Archivo | Contenido | Uso |
| --- | --- | --- |
| `.wav` | Estéreo PCM de 24 bits a la frecuencia de la sesión, con el nivel final y los efectos. | Escuchar, mezclar o compartir la interpretación tal como quedó impresa. |
| `.mid` | MIDI de entrada y teclado gráfico. Incluye notas, CC y pitch bend. | Volver a disparar el instrumento y editar los gestos registrados. |
| `.json` | Preset al pulsar REC, con sus 99 parámetros, el patrón y las alturas. | Recuperar el punto de partida desde NOCTURNO. |
| `-M32.json` | Mapa de controles activo al pulsar REC. | Reponer las asignaciones desde MIDI. |

El MIDI conserva las teclas que disparan ARP y SEQ. Las notas generadas dentro del sintetizador quedan en el audio. El archivo MIDI utiliza el tempo inicial y calcula las posiciones de los eventos desde el reloj de muestras. Los movimientos del ratón, los cambios completos de preset y el estado previo de las colas quedan fuera del registro MIDI. Para una revisión técnica conviene conservar la carpeta completa.

## Espacio y cierre de archivos

El WAV usa seis bytes por fotograma estéreo. A 48 kHz, ocho minutos ocupan unos 138 MB de audio. El límite de RIFF está cerca de 4 GiB por archivo. Para tomas largas, comprueba el espacio disponible y evita cambiar de dispositivo o frecuencia de muestreo durante REC.

La grabadora usa archivos temporales `.part` y actualiza la cabecera WAV aproximadamente cada segundo. Un cierre forzado o un error de disco pueden dejar una toma parcial. Espera a la confirmación de guardado antes de mover la carpeta o cerrar la aplicación.

| Aviso | Qué revisar |
| --- | --- |
| **SIN DISPOSITIVO** o **SIN AUDIO** | Comprueba el dispositivo de salida y la actividad del vúmetro. Haz una toma breve. |
| **TOMA CORTADA / AUDIO** | La sesión de audio cambió o se interrumpió. Revisa el tramo guardado y empieza otra toma. |
| **TOMA CORTADA / BUFFER** | El escritor se quedó atrás. Revisa el audio continuo hasta el corte y prueba un disco con más margen. |
| **LÍMITE WAV / FIN** | Se ha alcanzado el límite del archivo. Continúa en una toma nueva. |
| **REVISAR MIDI** o **REVISAR PRESET O MAPA** | Comprueba los auxiliares por separado. El WAV tiene su propio cierre. |
| **REVISAR NIVEL** | Comprueba si hay muestras fuera de rango o valores no finitos. Revisa MASTER antes de repetir. |
| **ERROR DE DISCO** | Comprueba el espacio y los permisos de la carpeta Música. Conserva cualquier archivo parcial. |

[Cómo funciona la captura](arquitectura.md) · [Pruebas de grabación](validacion.md) · [Auditoría de estéreo](auditoria.md)
