# Notas técnicas

Detalles de diseño, decisiones y verificaciones de las placas de este repositorio. Para pedirlas y usarlas basta con el [README](../README.md).

## Cambios respecto a la Goa'uld 1.5

La base es la [1.5 SMD de jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/fc77ae5/kicad/v1_smd), con su rutado original. Sobre ella:

- **ZIF J2** en la cara inferior, en paralelo con el DIP-40 (J1): Molex 54104-4031 (LCSC C164172). La numeración de sus pads es el número de pin del Z80, así que J2.k lleva la misma señal que J1.k. Los contactos 17 (NMI) y 25 (BUSRQ) no llegan al Tang, como en la 1.5, y quedan al aire. Las dos pestañas metálicas van a GND y llevan pasta de soldadura.
- **Diodo ideal U7** (LM66100DCKR, C2869734) en lugar del MBR130, con C7 de 1 µF en la entrada. /CE va unido a la salida, que es el modo de bloqueo permanente de corriente inversa. El pin ST va a GND, como pide el datasheet.
- **U1 y U2 SN74HCT373PWR (C240801) y U5 SN74HCT245PWR (C6779)** en lugar de los 74HC.
- **R1**, el pull-up de 10k de DATADIR, va a 3,3 V en lugar de a la salida del diodo.
- **Pads de alimentación directa**: J3 (+5V/GND).
- **Zócalo para un ESP-01S** (ver más abajo).

## Por qué un diodo ideal y por qué 74HCT

El MBR130 pierde unos 0,47 V. En una placa real el Tang recibía 4,27 V y, con el firmware 0.94, se reiniciaba cada pocos segundos. El LM66100 tiene unos 79 mΩ de resistencia: con el consumo del Tang pierde unos 20-30 mV.

No se quita el diodo del todo porque la Tang Nano 20K lleva el VBUS del USB-C directo a su pin de 5 V, con solo un fusible rearmable (FU1, 6 V 2 A, en el esquema de Sipeed). Sin diodo, al enchufar el USB con la placa en el MSX, el USB intentaría alimentar todo el MSX.

Sin la caída del diodo, los 74HC quedan fuera de especificación, como advirtió jabadiagm. Su nivel alto mínimo de entrada es el 70 % de la alimentación: unos 3,0 V con 4,27 V, pero 3,3-3,4 V con 4,7-4,9 V. Eso es justo el nivel alto que dan las salidas de 3,3 V del Tang, sin ningún margen. Los 74HCT piden 2,0 V. A cambio exigen al menos 4,5 V de alimentación, que el diodo ideal sí deja.

U5 también va en HCT y no en AHCT. En valores típicos a 4,5 V, un AHCT245 es unos 10 ns más rápido y el HCT373 unos 10 ns más lento que sus equivalentes HC, así que juntos adelantarían MREQ, RD y WR unos 20 ns respecto a la dirección. Con HCT en los tres se conserva la temporización del diseño original. Es el mismo reparto que la BOM de producción de la Rev 4.1 (Chandler, en jabadiagm/MSXgoauld_tn20k, `kicad/v4.1/production/bom.csv`): 74HCT373 en U1 y U2 y 74HC245 en U5, cuyo retardo es prácticamente el del HCT245. El 74AHCT373 no tiene stock en JLCPCB.

## USB con el MSX apagado

El diodo ideal corta el camino directo del VBUS del Tang hacia el +5 V del MSX, pero no el que pasa por la lógica. U1, U2 y U5 (alimentados desde la salida del diodo), U3 (a 3,3 V) y las redes de pull-up RN1/RN2 siguen excitando el bus de un MSX apagado. Por eso el README pide no enchufar el USB del Tang con la placa en un MSX apagado.

Un arreglo de hardware barato sería llevar los /OE de U1, U2, U3 y U5 a una red con pull-up a 3,3 V y un 2N7002 cuya puerta tome el +5 V del MSX: sin MSX encendido, los buffers quedan en alta impedancia. No se ha aplicado porque obliga a cortar las uniones a GND de esos /OE y a rutar una red nueva por la zona del bus heredada de la 1.5. No sirve alimentar los 74HCT desde el +5 V del MSX: entonces sería la FPGA la que alimentaría el MSX a través de los diodos de entrada.

## ESP-01S

El zócalo J4 (hembra recta 2x4, en la cara superior) recibe un ESP-01S tumbado, a unos 11 mm de la placa, con la antena fuera. Va en el extremo libre, el contrario al ZIF, en la esquina que no estorba al enchufe del Tang (HDMI en la 1.8N, USB-C y microSD en la 1.8S). Por eso el módulo sale hacia la derecha en la 1.8N y hacia la izquierda en la 1.8S.

| Pad de J4 | Señal del ESP-01S | Conexión |
|---|---|---|
| 1 | GND | plano de masa |
| 2 | IO2 | pull-up de 10k (RN3) |
| 3 | IO0 | pull-up de 10k (RN3): arranca desde la flash |
| 4 | RXD | R3 de 1k → pin 79 de la FPGA (uart_tx; en el Tang también va al LED WS2812) |
| 5 | TXD | R2 de 1k → pin 77 de la FPGA (uart_rx) |
| 6 | EN | pull-up de 10k (RN3) y C11 de 100 nF a GND (arranque retardado unos 0,5-1 ms) |
| 7 | RST | pull-up de 10k (RN3) |
| 8 | VCC | 3,3 V propios del ESP |

La numeración es la de RF_Module:ESP-01 de KiCad y la del dibujo de la ESP-01S. La hoja del ESP-01 V1.0 de Ai-Thinker numera de otra forma (5 VCC, 8 TXD); la posición física de cada señal es la misma.

- **Regulador U8**: ME6211C33M5G-N (C82942, SOT-23-5, 500 mA, estable con cerámicos), alimentado desde la salida del diodo ideal, con CE a VIN. C8 de 10 µF en su entrada, pegado también a la salida de U7, que antes no tenía ningún condensador cerca. C9 de 22 µF en su salida, y C10 de 100 nF y C12 de 10 µF junto al zócalo. No se usa el 3,3 V del Tang para no cargarlo con los picos del ESP. El AMS1117 de la placa portadora del MSXnano se descartó: pierde 1,1 V y pide tántalo.
- **UART**: los pines 77 y 79 son los que el firmware de jabadiagm ya asigna a `uart_rx` y `uart_tx`, y la velocidad es la del firmware ESP8266-UNAPI de ducasp (unos 859 kbit/s). Las resistencias de 1k limitan la corriente si el ESP y la FPGA arrancan en estados distintos.
- **Consumo**: el ESP-01S hace picos de unos 0,4 A. En el peor caso documentado, con 4,74 V en el pin 11 del zócalo del Z80 y un pico del ESP, quedan unos 4,56 V en el pin de 5 V del Tang: dentro del mínimo de 4,5 V de los 74HCT, pero con poco margen.
- **Contorno**: la 1.8N mide 35,4 × 66,0 mm y la 1.8S 35,0 × 68,7 mm, con una franja lateral para el zócalo. J3 queda fuera del receptáculo HDMI del Tang en la 1.8N y fuera del paso del enchufe USB-C en la 1.8S.

## R1 a 3,3 V

DATADIR_33 es un pin del GW2AR, que no tolera 5 V (máximo absoluto 3,75 V). Con el pull-up en la salida del diodo (4,3-4,9 V), antes de que la FPGA se configure el pin queda en alta impedancia y su tensión sube hasta que conduce el diodo de protección. A 3,3 V eso desaparece. El sentido por defecto de U3 no cambia: con DIR a nivel alto va del MSX a la FPGA, así que al arrancar no se excita el bus de datos del MSX.

La conexión nueva no tenía paso por la cara inferior ni por la superior. Va por la cara inferior hasta una vía de 0,55/0,3 mm y baja por In2, la capa del plano de masa, hasta una vía de 3,3 V existente. El plano de masa sigue siendo una sola pieza, más una isla pequeña unida a GND por vía.

## Reglas de diseño

- Clase Power (GND, VCC_5V, VCC_4V7, VCC_3V3) con pista de 0,5 mm. Su holgura se queda en 0,0889 mm porque el rutado heredado de la 1.5 no cumple más.
- Cobre nuevo del ESP y de la UART a 0,15 mm o más de otras redes, con pistas de 0,25 mm (señales) y 0,4-0,5 mm (alimentación).
- Cobre a 0,3 mm o más del borde; textos de serigrafía de 1 mm de alto y 0,15 mm de trazo como mínimo.
- Courtyards comprobados como error, con una excepción solo para la pareja Tang/DIP-40, que se solapan a propósito.
- Vías de GND junto a los condensadores de desacoplo C1, C2, C3 y C5, para acortar su retorno.

## Ficheros KiCad

- Las placas de las 1.8 están en formato KiCad 10 y sus esquemas en formato KiCad 6. La 1.5 es toda KiCad 6, tal como está en el repositorio original.
- El esquema de las 1.8 coincide con la placa: incluye el ZIF (J2), J3 y el bloque del ESP-01S, y el DRC de KiCad no da ninguna diferencia de paridad.
- Las huellas y los símbolos van embebidos en la placa y el esquema. De las bibliotecas locales solo se incluye la huella del zócalo del ESP (`librerias/Mis_huellas.pretty` en cada carpeta), así que KiCad avisará de que faltan las demás.
- `libs/3d` guarda los modelos 3D del zócalo y del módulo ESP-01S (simplificados, solo para los renders) y el de la tira de pines DIP-40 del proyecto original.

## CPL para JLCPCB

Todas las piezas que monta JLCPCB van en la cara inferior. La rotación del CPL sigue la regla de JLCPCB para esa cara, la misma que usan los plugins kicad-jlcpcb-tools y Fabrication Toolkit: rotación = 180 − rotación en KiCad + corrección del encapsulado. La posición es la de KiCad con la Y cambiada de signo.

| Encapsulado | Corrección |
|---|---|
| TSSOP-20 (U1 a U5) | 270 |
| Red de resistencias 4×0603 | 270, para que el punto de pin 1 coincida (la red es simétrica: 90 también sería eléctricamente igual) |
| LM66100 en SC-70-6 | 270 (la base de datos de los plugins dice 180 y sale girado) |
| ME6211 en SOT-23-5 (U8) | 270 |
| ZIF C164172 | 90, con el origen 1,57 mm por detrás de la fila de contactos |
| Condensadores y resistencias | 0 |

Las correcciones de los TSSOP, la red de resistencias y el LM66100 se contrastaron con la previsualización de montaje de JLCPCB. Las del ME6211 y el ZIF C164172 se dedujeron superponiendo pad a pad las huellas de JLCPCB (EasyEDA) sobre las de KiCad: los 40 contactos del ZIF caen con un error de 0,002 mm. Falta verlas en la previsualización.

## Orientación del cable

El ZIF de la Goa'uld está en la cara inferior y el de la goauldext en la superior, y los dos son de contacto superior. Con cable de extremos invertidos (tipo B), el pin 1 del Z80 cae en la letra B de la goauldext. Así se comprobó con una placa anterior que llevaba el mismo conector en la misma cara, solo girado en el plano, así que la configuración es la misma.

## Pendiente

- Probar el ESP-01S en una placa real. Antes de pedirla, conviene comprobar con un módulo en la mano que, con los chips hacia arriba y la antena hacia fuera, su pin VCC cae en el pad 8 del zócalo.
- El arranque del ESP8266 pide su TXD a nivel alto, y ese pin llega a la FPGA antes de que esta se configure. El ESP lo excita él mismo y el pin de la FPGA no tiene pull-down, así que no se espera problema, pero no se ha medido.
- El control de /OE de los buffers para el caso del USB con el MSX apagado.
- Ver en la previsualización de JLCPCB la rotación de U8 y la del ZIF C164172.

## Verificación

Antes de publicar cada versión se comprobó:

- que cada red conecta todos sus pads en un solo bloque de cobre, con las zonas rellenas;
- que el DRC de KiCad da 0 errores y 0 elementos sin conectar;
- que la única diferencia eléctrica con la 1.5, en las huellas comunes, es R1, más los pines 5 y 27 del Tang (UART del ESP) y el pin ST de U7.

Las 1.8 se verificaron además con revisores independientes: pinout del ESP-01 contra cinco fuentes, colocación respecto al Tang y sus conectores, red a red frente a la 1.5, CPL simulado pieza a pieza con las huellas de JLCPCB y paridad entre el esquema y la placa.
