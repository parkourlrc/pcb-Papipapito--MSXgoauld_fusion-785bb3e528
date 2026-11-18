# MSXgoauld_fusion

Placas **MSX Goa'uld SD** (Tang Nano 20K, proyecto de [jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k)) que, además de pincharse en el zócalo del Z80, llevan un **conector ZIF FFC de 40 vías y 0,5 mm**. Con él la Goa'uld puede ir fuera del zócalo, unida por cable plano a la extensión [goauldext](https://github.com/leomanes/goauldext) de leomanes. Llevan además un zócalo para un módulo WiFi **ESP-01S**.

<p align="center"><img src="docs/portada.png" width="560" alt="Cara inferior (componentes) de las placas 1.8N y 1.8S, a la misma escala"></p>

## Qué placa elegir

Las dos se usan igual: pinchadas en el zócalo del Z80 con sus pines DIP-40, o fuera de él con el cable. Solo cambia por dónde sale el cable.

- **1.8N**: el ZIF está en el extremo del USB-C del Tang.
- **1.8S**: el ZIF está en el extremo del HDMI.

| Carpeta | Placa | Tamaño | Estado |
|---|---|---|---|
| `goauld_1.8_norte` | 1.8N | 35,4 × 66,0 mm | sin fabricar |
| `goauld_1.8_sur` | 1.8S | 35,0 × 68,7 mm | sin fabricar |
| `goauld_1.5_original` | 1.5 de jabadiagm ([repositorio original](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/fc77ae5/kicad/v1_smd)) | 26,7 × 55,2 mm | referencia, copia sin cambios |

Las carpetas de las 1.8 llevan el proyecto KiCad, el zip de gerbers, la BOM y el CPL para JLCPCB, y los renders. La de la 1.5 solo trae el proyecto KiCad y los renders; sus gerbers están en el repositorio original.

## Renders

La cara superior es donde va el Tang Nano. La cara inferior lleva todos los componentes y mira hacia la placa del MSX; se ve desde abajo, así que aparece espejada. Se dibuja también el ESP-01S en su zócalo.

| Placa | Cara superior (Tang Nano) | Cara inferior (componentes) |
|---|---|---|
| **1.8N**, ZIF en el lado del USB-C | <img src="goauld_1.8_norte/render_1.8N_top.png" width="200" alt="1.8N, cara superior"> | <img src="goauld_1.8_norte/render_1.8N_bottom.png" width="200" alt="1.8N, cara inferior"> |
| **1.8S**, ZIF en el lado del HDMI | <img src="goauld_1.8_sur/render_1.8S_top.png" width="200" alt="1.8S, cara superior"> | <img src="goauld_1.8_sur/render_1.8S_bottom.png" width="200" alt="1.8S, cara inferior"> |
| **1.5 original** ([jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/fc77ae5/kicad/v1_smd)) | <img src="goauld_1.5_original/render_1.5_top.png" width="200" alt="1.5, cara superior"> | <img src="goauld_1.5_original/render_1.5_bottom.png" width="200" alt="1.5, cara inferior"> |

## Cómo pedirla en JLCPCB

1. Sube el zip de gerbers de la carpeta de la placa, por ejemplo `goauld_1.8_norte/Goauld_1.8N_gerbers.zip`. Es una placa de 4 capas.
2. Activa el montaje (*PCB Assembly*) con *Assembly Side* = *Bottom Side* y *Confirm Parts Placement* = *Yes*.
3. Sube la BOM y el CPL de la misma carpeta y revisa la previsualización:
   - ZIF: el punto de pin 1 sale en el extremo contrario al de la serigrafía. Es correcto, porque sus 40 contactos son iguales. Comprueba que las patas quedan sobre la fila de pads y que la boca del conector mira hacia el borde de la placa. Las pestañas pueden verse desplazadas medio milímetro respecto a sus pads, porque JLCPCB usa una huella genérica para el C164172.
   - Comprueba también que el punto de pin 1 del regulador U8 coincide con el de la serigrafía.

La [guía de montaje del proyecto original](https://github.com/jabadiagm/MSXgoauldSD_tn20k/blob/fc77ae5/pcba/pcba.md) muestra cada paso con capturas.

JLCPCB monta los componentes de la cara inferior. A mano se sueldan:
- el Tang Nano 20K, mejor con tira de pines de perfil bajo;
- los pines DIP-40, si la vas a pinchar en el zócalo;
- el zócalo hembra recto 2x4 de 2,54 mm del ESP-01S (J4; por ejemplo, LCSC C2977588), en la cara superior;
- si quieres, dos cables a los pads +5V/GND (J3) para alimentarla directamente.

## Conexión por cable

Necesitas una goauldext, cuyos gerbers están en el [repositorio de leomanes](https://github.com/leomanes/goauldext), y un cable FFC de 40 vías, 0,5 mm de paso y **extremos invertidos (tipo B)**, de 20 cm como máximo. El ZIF es un Molex 54104-4031 (LCSC C164172), de contacto superior; el 54104-4033 es equivalente.

1. Pincha la goauldext en el zócalo del Z80 con su ZIF hacia arriba, de forma que el pin 1 del Z80 quede en su letra **B**.
2. En la goauldext, cierra JP1 en el lado GLD (IZDA+CENTRO) y JP3 en CENTRO+DCHA, que es la posición de la letra B.
3. Conecta el cable entre los dos ZIF.
4. **Antes de dar corriente**, comprueba con el polímetro que hay continuidad entre el pin 11 del zócalo (+5 V) y el pin 11 de la Goa'uld, y entre los pines 29 (GND). Si alguna falla, no des corriente: revisa que el pin 1 del Z80 cae en la B, los puentes y el tipo de cable.
5. Conviene alimentar el Tang con dos cables desde los pads B+ y B- de la goauldext hasta los pads +5V/GND de la Goa'uld, en lugar de fiarlo todo al cable plano, donde el +5 V y la GND van por un solo contacto cada uno. **Con el ESP-01S puesto, estos dos cables son obligatorios.** En la 1.8N, sácalos hacia arriba o hacia el lado del módulo, nunca hacia el extremo del HDMI, porque estorbarían al enchufe.

## Módulo WiFi ESP-01S

El zócalo J4 admite un **ESP-01S** (1 MB) con el firmware [ESP8266-UNAPI de ducasp](https://github.com/ducasp/ESP8266-UNAPI-Firmware). Su UART va a los pines 77 (RX) y 79 (TX) de la FPGA, los que ya usa el firmware de la Goa'uld con WiFi (`ENABLE_WIFI`). El ESP-01 de 512 KB no se ha probado.

- **Grábale el firmware antes de pincharlo.** La placa no puede poner el ESP en modo de programación.
- **Orientación:** el módulo va tumbado, con los chips hacia arriba y la antena hacia fuera. Mirando la cara superior con el USB-C del Tang arriba, sobresale unos 19 mm por la derecha en la 1.8N y por la izquierda en la 1.8S. Guíate por la serigrafía GND, VCC y ANT: el pad cuadrado del módulo (RXD) **no** coincide con el pad cuadrado del zócalo (GND). Puesto al revés, quedaría encima del Tang y con la alimentación invertida.
- **Altura:** el módulo queda a unos 11 mm sobre la placa. Comprueba que cabe en la caja de tu MSX.
- **Alimentación:** tiene su propio regulador de 3,3 V. Sus picos de unos 0,4 A se suman al consumo del Tang, así que, alimentado solo por el USB del Tang, puede no bastar un puerto USB 2.0 de 500 mA.

## Precauciones

- **No enchufes el USB-C del Tang con la placa puesta en un MSX apagado.** La lógica de la Goa'uld alimentaría en parte el MSX a través del bus. Para programar el Tang, saca la placa o enciende el MSX.
- Corta a ras las patas que asoman por la cara inferior fuera de la zona del zócalo del Z80 (el zócalo del ESP y parte de la tira de pines del Tang): quedan sobre la placa del MSX.

## Notas técnicas

Qué se cambió respecto a la 1.5 y por qué, el circuito del ESP-01S y cómo se generó el CPL: [docs/notas-tecnicas.md](docs/notas-tecnicas.md).

## Créditos y licencia

- Proyecto base: [MSXgoauldSD_tn20k](https://github.com/jabadiagm/MSXgoauldSD_tn20k) de jabadiagm, GPL-3.0. La placa 1.5 es la versión para montaje en línea de la línea 1.4 de Palver.
- Extensión goauldext y su mapeo de orientaciones: [leomanes](https://github.com/leomanes/goauldext). Sus gerbers no se incluyen aquí.
- El modelo 3D de la tira de pines DIP-40 (`libs/3d/Z80_PINHEADER.step`) es del proyecto de jabadiagm.
- Este repositorio es un trabajo derivado y se publica bajo la misma licencia GPL-3.0 (ver [LICENSE](LICENSE)).

Estas placas se conectan a un MSX real: una orientación incorrecta del cable o de la goauldext puede dañar el MSX o el Tang Nano. Úsalas bajo tu responsabilidad.
