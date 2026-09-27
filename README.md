# MSXgoauld_fusion

Placas **MSX Goa'uld SD** (Tang Nano 20K, proyecto de [jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k)) que, además de pincharse en el zócalo del Z80, llevan un **conector ZIF FFC de 40 vías y 0,5 mm**. Con él la Goa'uld puede ir fuera del zócalo, unida por cable plano a la extensión [goauldext](https://github.com/leomanes/goauldext) de leomanes.

<p align="center"><img src="docs/portada.png" width="760" alt="Cara inferior (componentes) de las placas 1.7b, 1.8N y 1.8S, a la misma escala"></p>

## Qué placa elegir

Las tres se usan igual: pinchadas en el zócalo del Z80 con sus pines DIP-40, o fuera de él con el cable. Solo cambia por dónde sale el cable.

- **1.8N**: el ZIF está en el extremo del USB-C del Tang. Es la más estrecha.
- **1.8S**: el ZIF está en el extremo del HDMI.
- **1.7b**: el ZIF está en un ala lateral. Es la más ancha y la más corta.

| Carpeta | Placa | Tamaño | Estado |
|---|---|---|---|
| `goauld_1.8_norte` | 1.8N | 32,0 × 66,0 mm | sin fabricar |
| `goauld_1.8_sur` | 1.8S | 34,0 × 68,7 mm | sin fabricar |
| `goauld_1.7_dual` | 1.7b | 35,9 × 61,7 mm | sin fabricar; corrige la 1.7, que sí se fabricó |
| `goauld_1.5_original` | 1.5 de jabadiagm ([repositorio original](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd)) | 26,7 × 55,2 mm | referencia, copia sin cambios |

Las carpetas de la 1.7b y de las 1.8 llevan el proyecto KiCad, el zip de gerbers, la BOM y el CPL para JLCPCB, y los renders. La de la 1.5 solo trae el proyecto KiCad y los renders; sus gerbers están en el repositorio original.

En `goauld_1.7_dual`, para pedir la 1.7b usa los ficheros `Goauld_1.7b_DUAL_*`; el proyecto KiCad también está en el estado 1.7b. Los `Goauld_1.7_DUAL_*` y la carpeta `gerbers/` son de la 1.7 ya fabricada y se guardan solo como registro: no los pidas, porque su ZIF no lleva GND.

## Renders

La cara superior es donde va el Tang Nano. La cara inferior lleva todos los componentes y mira hacia la placa del MSX; se ve desde abajo, así que aparece espejada.

| Placa | Cara superior (Tang Nano) | Cara inferior (componentes) |
|---|---|---|
| **1.8N**, ZIF en el lado del USB-C | <img src="goauld_1.8_norte/render_1.8N_top.png" width="200" alt="1.8N, cara superior"> | <img src="goauld_1.8_norte/render_1.8N_bottom.png" width="200" alt="1.8N, cara inferior"> |
| **1.8S**, ZIF en el lado del HDMI | <img src="goauld_1.8_sur/render_1.8S_top.png" width="200" alt="1.8S, cara superior"> | <img src="goauld_1.8_sur/render_1.8S_bottom.png" width="200" alt="1.8S, cara inferior"> |
| **1.7b**, ZIF en un ala lateral | <img src="goauld_1.7_dual/render_1.7b_top.png" width="200" alt="1.7b, cara superior"> | <img src="goauld_1.7_dual/render_1.7b_bottom.png" width="200" alt="1.7b, cara inferior"> |
| **1.5 original** ([jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd)) | <img src="goauld_1.5_original/render_1.5_top.png" width="200" alt="1.5, cara superior"> | <img src="goauld_1.5_original/render_1.5_bottom.png" width="200" alt="1.5, cara inferior"> |

## Cómo pedirla en JLCPCB

1. Sube el zip de gerbers de la carpeta de la placa, por ejemplo `goauld_1.8_norte/Goauld_1.8N_gerbers.zip`. Es una placa de 4 capas.
2. Activa el montaje (*PCB Assembly*) con *Assembly Side* = *Bottom Side* y *Confirm Parts Placement* = *Yes*.
3. Sube la BOM y el CPL de la misma carpeta y revisa la previsualización. El punto de pin 1 del ZIF sale en el extremo contrario al de la serigrafía: es correcto, porque sus 40 contactos son iguales. Comprueba que las patas quedan sobre la fila de pads y que la boca del conector mira hacia el borde de la placa.

La [guía de montaje del proyecto original](https://github.com/jabadiagm/MSXgoauldSD_tn20k/blob/main/pcba/pcba.md) muestra cada paso con capturas.

JLCPCB monta los componentes de la cara inferior. A mano se sueldan el Tang Nano 20K (mejor con tira de pines de perfil bajo), los pines DIP-40 si la vas a pinchar en el zócalo y, si quieres, dos cables a los pads +5V/GND (J3 en las 1.8) para alimentarla directamente.

## Conexión por cable

Necesitas una goauldext, cuyos gerbers están en el [repositorio de leomanes](https://github.com/leomanes/goauldext), y un cable FFC de 40 vías, 0,5 mm de paso y **extremos invertidos (tipo B)**, de 20 cm como máximo. El ZIF de estas placas es un Molex 54104-4033 (LCSC C564070), de contacto superior; el 54104-4031 es equivalente.

1. Pincha la goauldext en el zócalo del Z80 con su ZIF hacia arriba, de forma que el pin 1 del Z80 quede en su letra **B**.
2. En la goauldext, cierra JP1 en el lado GLD (IZDA+CENTRO) y JP3 en CENTRO+DCHA, que es la posición de la letra B.
3. Conecta el cable entre los dos ZIF.
4. **Antes de dar corriente**, comprueba con el polímetro que hay continuidad entre el pin 11 del zócalo (+5 V) y el pin 11 de la Goa'uld, y entre los pines 29 (GND). Si alguna falla, no des corriente: revisa que el pin 1 del Z80 cae en la B, los puentes y el tipo de cable.
5. Conviene alimentar el Tang con dos cables desde los pads B+ y B- de la goauldext hasta los pads +5V/GND de la Goa'uld, en lugar de fiarlo todo al cable plano.

## Notas técnicas

Qué se cambió respecto a la 1.5 y por qué, los defectos de la 1.7 y su arreglo, y cómo se generó el CPL: [docs/notas-tecnicas.md](docs/notas-tecnicas.md).

## Créditos y licencia

- Proyecto base: [MSXgoauldSD_tn20k](https://github.com/jabadiagm/MSXgoauldSD_tn20k) de jabadiagm, GPL-3.0. La placa 1.5 es la versión para montaje en línea de la línea 1.4 de Palver.
- Extensión goauldext y su mapeo de orientaciones: [leomanes](https://github.com/leomanes/goauldext). Sus gerbers no se incluyen aquí.
- Este repositorio es un trabajo derivado y se publica bajo la misma licencia GPL-3.0 (ver [LICENSE](LICENSE)).

Estas placas se conectan a un MSX real: una orientación incorrecta del cable o de la goauldext puede dañar el MSX o el Tang Nano. Úsalas bajo tu responsabilidad.
