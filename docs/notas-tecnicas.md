# Notas técnicas

Detalles de diseño, decisiones y verificaciones de las placas de este repositorio. Para pedirlas y usarlas basta con el [README](../README.md).

## Cambios respecto a la Goa'uld 1.5

La base es la [1.5 SMD de jabadiagm](https://github.com/jabadiagm/MSXgoauldSD_tn20k/tree/main/kicad/v1_smd), con su rutado original. Sobre ella:

- **ZIF J2** (Molex 54104-4033, LCSC C564070) en la cara inferior, en paralelo con el DIP-40 (J1). La numeración de sus pads es el número de pin del Z80, así que J2.k lleva la misma señal que J1.k. Los contactos 17 (NMI) y 25 (BUSRQ) no llegan al Tang, como en la 1.5: en la 1.7b pasan del ZIF al DIP-40 y en las 1.8 quedan al aire. Las dos pestañas metálicas van a GND y llevan pasta de soldadura.
- **Diodo ideal U7** (LM66100DCKR, C2869734) en lugar del MBR130, con C7 de 1 µF en la entrada. /CE va unido a la salida, que es el modo de bloqueo permanente de corriente inversa.
- **U1 y U2 SN74HCT373PWR (C240801) y U5 SN74HCT245PWR (C6779)** en lugar de los 74HC.
- **R1**, el pull-up de 10k de DATADIR, va a 3,3 V en lugar de a la salida del diodo.
- **Pads de alimentación directa**: J3 (+5V/GND) en las 1.8. En la 1.7b son dos pads pasantes junto al ZIF, marcados +5V y GND, que ya estaban en la 1.7.

## Por qué un diodo ideal y por qué 74HCT

El MBR130 pierde unos 0,47 V. En una placa real el Tang recibía 4,27 V y, con el firmware 0.94, se reiniciaba cada pocos segundos. El LM66100 tiene unos 79 mΩ de resistencia: con el consumo del Tang pierde unos 20-30 mV.

No se quita el diodo del todo porque la Tang Nano 20K lleva el VBUS del USB-C directo a su pin de 5 V, con solo un fusible rearmable (FU1, 6 V 2 A, en el esquema de Sipeed). Sin diodo, al enchufar el USB con la placa en el MSX, el USB intentaría alimentar todo el MSX.

Sin la caída del diodo, los 74HC quedan fuera de especificación, como advirtió jabadiagm. Su nivel alto mínimo de entrada es el 70 % de la alimentación: unos 3,0 V con 4,27 V, pero 3,3-3,4 V con 4,7-4,9 V. Eso es justo el nivel alto que dan las salidas de 3,3 V del Tang, sin ningún margen. Los 74HCT piden 2,0 V. A cambio exigen al menos 4,5 V de alimentación, que el diodo ideal sí deja.

U5 también va en HCT y no en AHCT. En valores típicos a 4,5 V, un AHCT245 es unos 10 ns más rápido y el HCT373 unos 10 ns más lento que sus equivalentes HC, así que juntos adelantarían MREQ, RD y WR unos 20 ns respecto a la dirección. Con HCT en los tres se conserva la temporización del diseño original. Es el mismo reparto que la BOM de producción de la Rev 4.1 (Chandler, en jabadiagm/MSXgoauld_tn20k, `kicad/v4.1/production/bom.csv`): 74HCT373 en U1 y U2 y 74HC245 en U5, cuyo retardo es prácticamente el del HCT245. El 74AHCT373 no tiene stock en JLCPCB.

## R1 a 3,3 V

DATADIR_33 es un pin del GW2AR, que no tolera 5 V (máximo absoluto 3,75 V). Con el pull-up en la salida del diodo (4,3-4,9 V), antes de que la FPGA se configure el pin queda en alta impedancia y su tensión sube hasta que conduce el diodo de protección. A 3,3 V eso desaparece. El sentido por defecto de U3 no cambia: con DIR a nivel alto va del MSX a la FPGA, así que al arrancar no se excita el bus de datos del MSX.

La conexión nueva no tenía paso por la cara inferior ni por la superior. Va por la cara inferior hasta una vía de 0,55/0,3 mm y baja por In2, la capa del plano de masa, hasta una vía de 3,3 V existente. En las 1.8 el plano de masa sigue siendo una sola pieza. En la 1.7b conserva las islas que ya tenía la 1.7, todas unidas a GND por vías.

## Defectos de la 1.7 fabricada

- **El contacto GND del ZIF quedó aislado.** Su vía cae en una isla del plano de masa de In2, así que por el cable llega +5 V pero no GND. Arreglo en las placas ya hechas: un hilo desde la vía del contacto 29 (cara superior, ala izquierda) hasta el pad GND.
- **La caída del MBR130.** Se puede puentear, pero entonces hay que cambiar también U1, U2 y U5 por HCT, y no enchufar el USB del Tang con la placa en el MSX.

La 1.7b corrige los dos, y las 1.8 nacen ya corregidas.

## Ficheros KiCad

- Las placas de la 1.7b y de las 1.8 están en formato KiCad 10 y sus esquemas en formato KiCad 6. La 1.5 es toda KiCad 6, tal como está en el repositorio original.
- Las huellas y los símbolos van embebidos en la placa y el esquema. Las bibliotecas locales `Mis_huellas`, `GoauldExt` y `Mi_libreria` no se incluyen, así que KiCad avisará de que faltan.
- Los esquemas de la 1.7b y las 1.8 no llevan el ZIF (J2) ni J3, que solo existen en la placa. No uses «Actualizar PCB desde el esquema» sin añadirlos antes.
- En `goauld_1.7_dual`, los ficheros de la 1.7 fabricada son `gerbers/`, `Goauld_1.7_DUAL_gerbers.zip` y su BOM. Su CPL se corrigió después con la regla de abajo, así que no es el que se usó en aquel pedido.

## CPL para JLCPCB

Todas las piezas van en la cara inferior. La rotación del CPL sigue la regla de JLCPCB para esa cara, la misma que usan los plugins kicad-jlcpcb-tools y Fabrication Toolkit: rotación = 180 − rotación en KiCad + corrección del encapsulado.

| Encapsulado | Corrección |
|---|---|
| TSSOP-20 (U1 a U5) | 270 |
| Red de resistencias 4×0603 | 90 |
| LM66100 en SC-70-6 | 270 (la base de datos de los plugins dice 180 y sale girado) |
| ZIF | 270, con el origen 1,43 mm por detrás de la fila de contactos |
| Condensadores y resistencias | 0 |

Las correcciones se contrastaron con la previsualización de montaje de JLCPCB de la 1.8N.

## Orientación del cable

El ZIF de la Goa'uld está en la cara inferior y el de la goauldext en la superior, y los dos son de contacto superior. Con cable de extremos invertidos (tipo B), el pin 1 del Z80 cae en la letra B de la goauldext; así se comprobó con la 1.7. La 1.7b y las 1.8 llevan el mismo conector en la misma cara, solo girado en el plano, así que la configuración es la misma.

## Pendiente

- El pin ST (5) del LM66100 queda al aire. El datasheet recomienda llevarlo a GND, pero es una salida en drenador abierto y dejarlo suelto no tiene efecto.
- Algunos textos de serigrafía miden menos de 1 mm de alto y pueden salir poco nítidos.

## Verificación

Antes de publicar cada versión se comprobó:

- que cada red conecta todos sus pads en un solo bloque de cobre, con las zonas rellenas;
- que el DRC de KiCad da 0 errores y 0 elementos sin conectar;
- que la única diferencia eléctrica con la 1.5, en las huellas comunes, es R1.

La versión de septiembre de 2026 pasó además una auditoría independiente de conexiones, piezas, montaje y fabricación.
