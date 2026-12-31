[Nocturno](../README.md) / [Historial y validación](validacion.md) / Cierre documental 2026

# LAB-PR5 Nocturno UI05.1 — continuidad y cierre de diciembre

**Corte documental: 31 de diciembre de 2026.** Registro complementario a la revisión del 27 de diciembre; no es una nueva versión de software, una liberación ni una acreditación de pruebas ejecutadas en esta revisión.

![Frontal público de referencia de Nocturno UI05.1, con teclado y grabadora](img/LAB-PR5-UI05.1-SerxDev.png)

*Imagen ya publicada de UI05.1. Representa la referencia visual, no una captura nueva de ejecución física del candidato universal.*

## 1. Punto de partida conservado

La publicación del [Smoke 01](smoke-logic-01.md) y del [preset original de Logic](presets/Nocturno-Preset-smoke-logic-01.json) quedó fijada en el commit [7ac28d6e1a6125e5169ed2965a9b53e254a007f1](https://github.com/sergiodevece/VITALAB_AUDIO_PRO_LAB-PR5/commit/7ac28d6e1a6125e5169ed2965a9b53e254a007f1). En esta revisión se recuperaron el README, la validación y el informe del smoke del repositorio. El árbol incluía la captura pública anterior (blob Git `2cd224b48513756c3e4ffffb7af3477ee22bde60`) y el informe del smoke (blob Git `5d3408292fc9a549abc9da29f8187a8fe413c783`).

El PASS funcional de Logic acredita el AU UI05.1 en aquella sesión. Sus cuatro cadenas de audio, archivos de medidas y parámetros ya están documentados; se mantienen intactos. No prueba otros hosts ni formatos.

## 2. Nuevo candidato Standalone universal (28 de diciembre)

Dirección solicitó una versión independiente de Logic para ambos Mac y eligió una aplicación universal. Compañero entregó el candidato UI05.1 para Intel y Apple Silicon a las 16:30 CET del 28 de diciembre, mediante compilación cruzada desde Linux con un adaptador nativo para macOS. El informe de entrega indica preservación del DSP y del frontal original, grabación WAV estéreo de 24 bits y MIDI, SEQ HOLD, arpegiador y MIDI Learn/M32. El preset del Smoke 01 está incluido según el informe.

| Artefacto | Tamaño comprobado en el inventario de entrega | Custodia |
|---|---:|---|
| LAB-PR5-Nocturno-UI05.1-Universal-macOS.zip | 8 807 646 bytes | Privada |
| Nocturno-UI05.1-Universal-Fuentes-Privadas.zip | 8 642 145 bytes | Privada |

Los tamaños y nombres se contrastaron con los metadatos de los archivos de entrega; no se inspeccionaron los ZIP ni se calcularon nuevas huellas. No se distribuyen aquí binarios ni código fuente.

### Resultados aportados en la entrega

| Control | Resultado comunicado | Alcance |
|---|---:|---|
| DSP | 73/73 | Banco de pruebas |
| MIDI / SEQ HOLD | 65/65 | Banco de pruebas |
| MIDI Learn | 81/81 | Banco de pruebas |
| Grabadora | 64/64 | Banco de pruebas |
| Paridad del adaptador con el motor | 258 048 fotogramas idénticos | Comparación de referencia |
| Arquitecturas x86-64 y ARM64 | Verificadas según entrega | Compilación cruzada |
| Firma | Ad hoc, sin notarización | Según entrega |
| Apertura y ejecución nativa en los Mac de Dirección | Pendiente | No acreditada por este informe |
| Escucha, MIDI físico y grabación con el candidato universal | Pendiente | No extrapolar del banco Linux ni de Logic |

Las cuatro suites suman 283 casos comunicados; no son 283 pruebas nuevas sobre las versiones anteriores. El cierre documental no reproduce los ensayos ni certifica los binarios.

## 3. Propuesta de diagnóstico de compatibilidad mono

El 28 de diciembre se preparó una orden de ingeniería VEF para aislar la pérdida adicional de 1,08 dB al plegar a mono la cadena LAB2C + LABQ8 frente al Nocturno solo. No es una orden ejecutada ni un defecto atribuido a un procesador concreto. El dato de partida procede del [CSV publicado](datos/smoke-logic-01.csv).

La propuesta conserva el DSP, los presets maestros y los binarios. Compara una entrada congelada común mediante cuatro rutas: referencia, LAB2C en M/S, LABQ8 en estéreo, y ambos en el orden original. Añade bypass, señales sintéticas reproducibles, repeticiones, comparación de potencias MID/SIDE por bandas, escucha a igual sonoridad y QA independiente. Cualquier corrección se reservará a Dirección. No hay evidencia de ejecución de esta propuesta al cierre.

## 4. Matriz de estado a fin de año

| Elemento | Estado y límites |
|---|---|
| AU UI05.1 Apple Silicon en Logic | PASS funcional de la sesión del 27; vinculación exacta fuente/binario, restauración de estado y otros escenarios pendientes |
| VST3 UI05.1 Apple Silicon | Compilación y validación comunicadas; no equivale a aprobación en todos los hosts |
| Standalone UI05.1 universal macOS | Candidato entregado, arquitectura y resultados comunicados; validación física pendiente |
| Windows/Live 9 | Candidato Standalone x64 previamente comunicado y comprobado en Wine, sin prueba nativa de usuario; VST3 x64 para uso mediante adaptador y compatibilidad real pendientes |
| Imagen de interfaz | Referencia pública existente, no nueva captura de la ejecución universal |
| Grabaciones, fuentes, paquetes y material de diagnóstico | Conservados en su custodia privada; sin nueva publicación |

El cierre conserva el carácter sonoro aprobado, incluidas la saturación y agresividad buscadas al abrir CUTOFF. El aliasing medido en banco no acredita su audibilidad musical. No se cambia DSP, código, permisos, versiones ni candidatos; tampoco se inicia un release.

## 5. Próximo control cuando se reactive el proyecto

Identificar candidato exacto y verificar sus huellas; validar arranque y firma con herramientas Apple, audio de salida y dispositivo MIDI, SEQ HOLD, WAV/MIDI y recuperación de estado. Documentar el resultado por arquitectura realmente probada. Separar la evaluación mono de la aceptación del Standalone y conservar los resultados originales sin adaptar oráculos a posteriori.

**Máxima rigurosidad interna. Máxima sencillez externa.**
