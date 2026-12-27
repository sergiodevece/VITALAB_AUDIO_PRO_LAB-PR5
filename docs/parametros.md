[Nocturno](../README.md) / Referencia de parámetros

# Los 99 parámetros de UI05.1

Cada fila sigue el orden del catálogo de Nocturno. El índice parte de cero. El identificador se conserva en los presets. Los valores iniciales proceden del instrumento recién inicializado, antes de cargar un sonido.

- En controles continuos, el intervalo de 0 a 1 expresa la posición del mando. El resultado físico depende del control. En INPUT y OUTPUT, 0,5 equivale a 0 dB. En CUTOFF, 0,5 no designa una frecuencia fija.
- En selectores, las opciones aparecen en el orden de sus índices, desde el límite inferior. Por ejemplo, el valor 3 de `preamp` selecciona TUBE II. Los números decimales se muestran con el punto que usa JSON.
- El selector `pattern` usa índices de 0 a 24 para los [patrones 01 a 25](interpretacion.md). Las alturas y los datos de cada paso se almacenan aparte. El mapa MIDI y la captura también tienen estado propio.
- Desde UI03, `seq_hold` ocupa el índice 98 y usa la versión de automatización 2. Los 98 identificadores previos conservan la versión 1. Los presets de UI02 se abren con SEQ HOLD desactivado.

## Revisión, previo y variación

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 0 | `rev` | REVISIÓN | 0–2 | 1 | REV 1 · REV 2 · REV 3 |
| 1 | `preamp` | PREVIO | 0–3 | 3 | DIRECT · IRON · TUBE I · TUBE II |
| 2 | `age` | AGE | 0–1 | 0.32 | Continuo |
| 3 | `drift` | DRIFT | 0–1 | 0.23 | Continuo |
| 4 | `variation` | VARIATION | 0–1 | 0.46 | Continuo |
| 5 | `drive` | DRIVE | 0–1 | 0.41 | Continuo |

## Poly-Mod

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 6 | `poly_filter_env` | POLY · FILTER ENV | 0–1 | 0.17 | Continuo |
| 7 | `poly_osc_b` | POLY · OSC B | 0–1 | 0 | Continuo |
| 8 | `pm_freq_a` | PM FREQ A | 0–1 | 0 | OFF · ON |
| 9 | `pm_pw_a` | PM PW A | 0–1 | 0 | OFF · ON |
| 10 | `pm_filter` | PM FILTER | 0–1 | 1 | OFF · ON |

## Oscilador A

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 11 | `freq_a` | FREQ | 0–1 | 0.5 | Continuo |
| 12 | `pw_a` | PULSE WIDTH | 0–1 | 0.5 | Continuo |
| 13 | `a_saw` | A SAW | 0–1 | 1 | OFF · ON |
| 14 | `a_pulse` | A PULSE | 0–1 | 0 | OFF · ON |
| 15 | `a_sync_b` | A SYNC B | 0–1 | 0 | OFF · ON |

## Oscilador B

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 16 | `osc_b_freq` | OSC B · FREQ | 0–1 | 0.5 | Continuo |
| 17 | `osc_b_fine` | OSC B · FINE | 0–1 | 0.5 | Continuo |
| 18 | `osc_b_pw` | OSC B · PW | 0–1 | 0.43 | Continuo |
| 19 | `b_saw` | B SAW | 0–1 | 0 | OFF · ON |
| 20 | `b_triangle` | B TRIANGLE | 0–1 | 1 | OFF · ON |
| 21 | `b_pulse` | B PULSE | 0–1 | 0 | OFF · ON |
| 22 | `b_low` | B LOW | 0–1 | 0 | OFF · ON |
| 23 | `b_key` | B KEY | 0–1 | 1 | OFF · ON |

## Mezclador y filtro

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 24 | `mix_a` | OSC A | 0–1 | 0.78 | Continuo |
| 25 | `mix_b` | OSC B | 0–1 | 0.61 | Continuo |
| 26 | `mix_noise` | NOISE | 0–1 | 0.05 | Continuo |
| 27 | `cutoff` | CUTOFF | 0–1 | 0.62 | Continuo |
| 28 | `res` | RESONANCE | 0–1 | 0.27 | Continuo |
| 29 | `filter_env` | ENV AMT | 0–1 | 0.51 | Continuo |
| 30 | `key_track` | KEY TRACK | 0–2 | 1 | OFF · HALF · FULL |

## LFO

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 31 | `lfo_rate` | LFO RATE | 0–1 | 0.27 | Continuo |
| 32 | `lfo_saw` | LFO SAW | 0–1 | 0 | OFF · ON |
| 33 | `lfo_tri` | LFO TRI | 0–1 | 1 | OFF · ON |
| 34 | `lfo_square` | LFO SQUARE | 0–1 | 0 | OFF · ON |

## Envolventes de filtro y amplitud

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 35 | `vcf_attack` | VCF · ATTACK | 0–1 | 0.08 | Continuo |
| 36 | `vcf_decay` | VCF · DECAY | 0–1 | 0.51 | Continuo |
| 37 | `vcf_sustain` | VCF · SUSTAIN | 0–1 | 0.39 | Continuo |
| 38 | `vcf_release` | VCF · RELEASE | 0–1 | 0.47 | Continuo |
| 39 | `vca_attack` | VCA · ATTACK | 0–1 | 0.18 | Continuo |
| 40 | `vca_decay` | VCA · DECAY | 0–1 | 0.39 | Continuo |
| 41 | `vca_sustain` | VCA · SUSTAIN | 0–1 | 0.73 | Continuo |
| 42 | `vca_release` | VCA · RELEASE | 0–1 | 0.55 | Continuo |

## Voces y rueda de modulación

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 43 | `unison` | UNISON | 0–1 | 0 | OFF · ON |
| 44 | `glide` | GLIDE | 0–1 | 0.1 | Continuo |
| 45 | `spread` | SPREAD | 0–1 | 0.38 | Continuo |
| 46 | `source_mix` | LFO / NOISE | 0–1 | 0 | Continuo |
| 47 | `wm_freq_a` | WM FREQ A | 0–1 | 1 | OFF · ON |
| 48 | `wm_freq_b` | WM FREQ B | 0–1 | 1 | OFF · ON |
| 49 | `wm_pw_a` | WM PW A | 0–1 | 0 | OFF · ON |
| 50 | `wm_pw_b` | WM PW B | 0–1 | 0 | OFF · ON |
| 51 | `wm_filter` | WM FILTER | 0–1 | 0 | OFF · ON |

## Expresión

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 52 | `expr_vel_filter` | EXPR · VEL / FILTER | 0–1 | 0.33 | Continuo |
| 53 | `expr_vel_amp` | EXPR · VEL / AMP | 0–1 | 0.48 | Continuo |
| 54 | `expr_aftertouch` | EXPR · AFTERTOUCH | 0–1 | 0.2 | Continuo |
| 55 | `at_dest` | AT DEST | 0–1 | 0 | CUTOFF · VIBRATO |
| 56 | `cc11` | PEDAL | 0–1 | 1 | Continuo |

## Arpegiador

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 57 | `arp_mode` | ARP · Mode | 0–4 | 0 | UP · DOWN · UP-DOWN · RANDOM · AS PLAYED |
| 58 | `arp_rate` | ARP · Rate | 0–7 | 3 | 1/2 · 1/4 · 1/8 · 1/16 · 1/32 · 1/4T · 1/8T · 1/16T |
| 59 | `octaves` | OCTAVES | 0–3 | 0 | 1 · 2 · 3 · 4 |
| 60 | `arp_gate` | ARP · GATE | 0–1 | 0.49 | Continuo |
| 61 | `arp_swing` | ARP · SWING | 0–1 | 0 | Continuo |
| 62 | `arp_sync` | ARP SYNC | 0–1 | 1 | OFF · ON |
| 63 | `arp_hold` | ARP HOLD | 0–1 | 0 | OFF · ON |

## Ganancia y posición del previo

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 64 | `pre_input` | PRE · INPUT | 0–1 | 0.5 | Continuo |
| 65 | `pre_iron_amt` | PRE · IRON AMT | 0–1 | 0.32 | Continuo |
| 66 | `pre_bias` | PRE · BIAS | 0–1 | 0.5 | Continuo |
| 67 | `pre_output` | PRE · OUTPUT | 0–1 | 0.5 | Continuo |
| 68 | `auto_gain` | AUTO GAIN | 0–1 | 1 | OFF · ON |
| 69 | `fx_pos` | FX POS | 0–1 | 0 | PRE FX · POST FX |
| 70 | `pre_bypass` | PRE BYPASS | 0–1 | 0 | OFF · ON |

## Reverberación, chorus y phaser

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 71 | `reverb` | REVERB | 0–1 | 0 | OFF · ON |
| 72 | `reverb_type` | REVERB TYPE | 0–2 | 1 | SPRING · PLATE · HALL |
| 73 | `verb_decay` | VERB · DECAY | 0–1 | 0.44 | Continuo |
| 74 | `verb_mix` | VERB · MIX | 0–1 | 0.2 | Continuo |
| 75 | `chorus` | CHORUS | 0–1 | 0 | OFF · ON |
| 76 | `bbd_rate` | BBD · RATE | 0–1 | 0.26 | Continuo |
| 77 | `bbd_depth` | BBD · DEPTH | 0–1 | 0.37 | Continuo |
| 78 | `bbd_mix` | BBD · MIX | 0–1 | 0.29 | Continuo |
| 79 | `phaser` | PHASER | 0–1 | 0 | OFF · ON |
| 80 | `phaser_rate` | PHASER · RATE | 0–1 | 0.22 | Continuo |
| 81 | `phaser_depth` | PHASER · DEPTH | 0–1 | 0.36 | Continuo |
| 82 | `phaser_mix` | PHASER · MIX | 0–1 | 0.26 | Continuo |

## Delay de cinta

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 83 | `delay` | DELAY | 0–1 | 0 | OFF · ON |
| 84 | `dly_sync` | DLY SYNC | 0–1 | 1 | OFF · ON |
| 85 | `ping_pong` | PING PONG | 0–1 | 0 | OFF · ON |
| 86 | `tape_time` | TAPE · TIME | 0–1 | 0.39 | Continuo |
| 87 | `tape_feedback` | TAPE · FEEDBACK | 0–1 | 0.31 | Continuo |
| 88 | `tape_sat` | TAPE · SAT | 0–1 | 0.16 | Continuo |
| 89 | `tape_wow` | TAPE · WOW | 0–1 | 0.14 | Continuo |
| 90 | `tape_flutter` | TAPE · FLUTTER | 0–1 | 0.09 | Continuo |
| 91 | `tape_mix` | TAPE · MIX | 0–1 | 0.24 | Continuo |

## Fuente, salida, reloj y secuenciador

| Índice | ID | Control | Rango | Inicial | Opciones |
| ---: | --- | --- | --- | ---: | --- |
| 92 | `source` | SOURCE | 0–2 | 0 | KEYS · ARP · SEQ |
| 93 | `master` | MASTER | 0–1 | 0.65 | Continuo |
| 94 | `extended` | Extended | 0–1 | 0 | Original · Extended |
| 95 | `tempo` | Tempo interno | 30–300 | 120 | Continuo |
| 96 | `host_sync` | Reloj | 0–1 | 1 | Internal · Host |
| 97 | `pattern` | SEQ · Patrón | 0–24 | 0 | [25 patrones](interpretacion.md) |
| 98 | `seq_hold` | SEQ · HOLD | 0–1 | 0 | OFF · ON |

[Arquitectura de audio](arquitectura.md) · [Guía de interpretación](interpretacion.md) · [Volver a la portada](../README.md)
