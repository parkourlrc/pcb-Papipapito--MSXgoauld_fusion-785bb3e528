# MSXgoauld_fusion

Variantes de la placa **MSX Goa'uld SD** (Tang Nano 20K, diseño de [jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k)) con un conector **ZIF FFC de 40 vías y 0,5 mm** para poder instalar la Goa'uld fuera del zócalo del Z80, unida por cable plano a la extensión [goauldext](https://github.com/leomanes/goauldext) de leomanes.

## Versiones

| Carpeta | Versión | Tamaño | Conexión al MSX | Estado |
|---|---|---|---|---|
| `goauld_1.5_original` | 1.5 SMD de jabadiagm, sin cambios ([repositorio original](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd)) | 26,7 × 55,3 mm | pines DIP-40 | referencia |
| `goauld_1.7_dual` | 1.7-DUAL y 1.7b | 35,9 × 61,8 mm | DIP-40 y ZIF (ala izquierda) | 1.7 fabricada (sep 2026); 1.7b corrige sus dos defectos, sin fabricar |
| `goauld_1.8_norte` | 1.8N | 32,0 × 66,0 mm | DIP-40 y ZIF horizontal en el lado del USB-C | propuesta, sin fabricar |
| `goauld_1.8_sur` | 1.8S | 34,0 × 68,7 mm | DIP-40 y ZIF horizontal en el lado del HDMI | propuesta, sin fabricar |

**Defectos de la 1.7 fabricada** (corregidos en 1.7b y 1.8):
- El contacto GND del ZIF (pin 29) quedó en una isla del plano de masa: por el cable llega +5 V pero no GND. Arreglo en la placa: un hilo desde la vía del contacto 29 (cara superior, ala izquierda) al pad GND.
- El diodo D1 (MBR130) pierde unos 0,47 V, y el Tang se queda en 4,2 V con el firmware 0.94. En 1.7b y 1.8 se sustituye por un diodo ideal LM66100DCKR (LCSC C2869734) con 1 µF en la entrada. Se mantiene un diodo porque la Tang Nano 20K lleva el USB-C directo a su pin de 5 V: sin él, el USB alimentaría el MSX.

**Consecuencia del diodo ideal** (aviso de jabadiagm): los 74HC reciben las señales del Tang a 3,3 V, y con 4,7-4,9 V de alimentación su nivel alto mínimo pasa de 3,3 V. Por eso en 1.7b y 1.8 U1 y U2 son SN74HCT373PWR (C240801) y U5 es SN74HCT245PWR (C6779), con entradas TTL. U5 va también en HCT para que MREQ, RD y WR no se adelanten respecto a la dirección; el 74AHCT373 no tiene stock en JLCPCB. Además R1, el pull-up de un pin del Tang que no tolera 5 V, va a 3,3 V en lugar de a 5 V.

Las carpetas 1.7 y 1.8 llevan el proyecto KiCad (placa en formato KiCad 10, esquema en formato KiCad 6), el zip de gerbers, la BOM y el CPL para el montaje de JLCPCB (4 capas) y renders de las dos caras (en la 1.7, solo de la 1.7b). La 1.5 es una copia sin cambios de los ficheros KiCad 6 del [proyecto original de jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd), con los renders añadidos; sus gerbers están en el repositorio original. En `goauld_1.7_dual` el proyecto KiCad está en el estado 1.7b; la 1.7 tal como se fabricó queda en `gerbers/`, en `Goauld_1.7_DUAL_gerbers.zip` y en su BOM y CPL.

Las huellas van embebidas en los ficheros de KiCad; las bibliotecas locales `Mis_huellas` y `GoauldExt` no se incluyen, así que KiCad avisará de que faltan al abrir el proyecto. Los esquemas de 1.7b y 1.8 no llevan el ZIF (J2) ni la cabecera J3, que solo existen en la placa: no uses «Actualizar PCB desde el esquema» sin añadirlos antes.

## Renders

La cara superior es donde va el Tang Nano. La cara inferior lleva todos los componentes y mira hacia la placa del MSX; se ve desde abajo, así que aparece espejada.

| Versión | Cara superior (Tang Nano) | Cara inferior (componentes) |
|---|---|---|
| **1.5 original** ([jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd)) | <img src="goauld_1.5_original/render_1.5_top.png" width="200"> | <img src="goauld_1.5_original/render_1.5_bottom.png" width="200"> |
| **1.7b**, DIP-40 y ZIF en el ala | <img src="goauld_1.7_dual/render_1.7b_top.png" width="200"> | <img src="goauld_1.7_dual/render_1.7b_bottom.png" width="200"> |
| **1.8N**, ZIF en el lado del USB-C | <img src="goauld_1.8_norte/render_1.8N_top.png" width="200"> | <img src="goauld_1.8_norte/render_1.8N_bottom.png" width="200"> |
| **1.8S**, ZIF en el lado del HDMI | <img src="goauld_1.8_sur/render_1.8S_top.png" width="200"> | <img src="goauld_1.8_sur/render_1.8S_bottom.png" width="200"> |

## Conexión por cable

1. goauldext en el zócalo del Z80 con el ZIF hacia arriba.
2. Cable FFC 40 vías, paso 0,5 mm, **extremos invertidos (tipo B)**, 20 cm como máximo.
3. El conector de la Goa'uld va en la cara inferior. En la 1.7 el pin 1 del Z80 cae en la letra **B** de la goauldext (JP3 CENTRO+DCHA); las 1.8 llevan el mismo conector girado en el plano, así que la configuración es la misma.
4. **Antes de dar corriente**: continuidad entre el pin 11 del zócalo (+5 V) y el pin 11 de la Goa'uld, y entre el pin 29 (GND) y el pin 29. Si falla, gira la goauldext a la otra orientación y repite.
5. En modo cable conviene alimentar el Tang por los pads +5V/GND (J3 en las 1.8) con un cable directo desde la fuente del MSX.

Los contactos 17 (NMI) y 25 (BUSRQ) no llegan al Tang, como en la 1.5: en la 1.7 pasan del ZIF al DIP-40 y en las 1.8 quedan al aire.

## Montaje en JLCPCB

Todas las piezas van en la cara inferior. Los CPL usan la regla de JLCPCB para esa cara, la misma que los plugins kicad-jlcpcb-tools y Fabrication Toolkit: rotación = 180 − rotación en KiCad + corrección del encapsulado. Las correcciones se contrastaron con la previsualización de JLCPCB de la 1.8N: 270 para los TSSOP, 90 para los arrays de resistencias, 270 para el LM66100 en SC-70 (la base de datos de los plugins dice 180 y sale girado) y 270 para el ZIF, cuyo origen va 1,43 mm por detrás de la fila de contactos.

En la previsualización, el punto de pin 1 del ZIF sale en el extremo contrario al punto de serigrafía. Es correcto: el conector es simétrico y lo que importa es que las patas queden sobre la fila de pads. Revisa de todos modos la previsualización antes de confirmar el pedido.

## Créditos y licencia

- Diseño base: [MSXgoauldSD_tn20k](https://github.com/jabadiagm/MSXgoauldSD_tn20k) de jabadiagm, GPL-3.0. Este repositorio es un trabajo derivado y se publica bajo la misma licencia (ver `LICENSE`).
- Extensión goauldext y su mapeo de orientaciones: [leomanes](https://github.com/leomanes/goauldext). Sus gerbers no se incluyen aquí; descárgalos de su repositorio.
- Conector: Molex 54104-4033 (LCSC C564070), contacto superior; el 54104-4031 es equivalente.

Estas placas se conectan a un MSX real: una orientación incorrecta del cable o de la goauldext puede dañar el MSX o el Tang Nano. Úsalas bajo tu responsabilidad.
