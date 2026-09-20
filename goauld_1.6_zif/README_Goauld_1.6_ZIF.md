# MSX Goa'uld 1.6-ZIF — Fusión Goauld 1.5 + goauldext

Diseño previo, superado por la 1.7-DUAL (ver el README de la raíz del repositorio). Nunca se fabricó; su CPL no está ajustado a la convención de rotación de JLCPCB.

Placa Goa'uld SD (Tang Nano 20K) modificada: se elimina el conector DIP-40 de pines
y se integra en la **cara inferior** un conector **ZIF FFC 40p 0.5mm (Molex 54104-4033, LCSC C564070)**,
100% compatible con la placa de extensión de leomanes ([goauldext](https://github.com/leomanes/goauldext)).

> **Nota conector (corrección):** se usa **Molex 54104-4033 (LCSC C564070) — el mismo que el ext**.
> El `-4031` y el `-4033` son **mecánica y eléctricamente idénticos** (misma huella, 40P 0.5mm,
> **Top-Contact**); solo difieren en el chapado (-4031 oro, -4033 estaño). La descripción antigua
> "contacto inferior" era **incorrecta**: ambos son **Top-Contact**. La huella se validó contra los
> gerbers reales del ext, así que casa 1:1.

La Goa'uld ya no se pincha en el zócalo del Z80: se conecta por **cable plano FFC de 40 vías,
paso 0.5mm, extremos invertidos (tipo B), máx. 20 cm**, a una placa goauldext instalada en el
zócalo del Z80 del MSX.

## Cambios respecto a la 1.5

- **J1**: DIP-40 eliminado → footprint ZIF Molex 54104-4033 (LCSC C564070) en B.Cu (cable sale por el borde izquierdo).
- **Placa ensanchada 9.2mm** por la izquierda (nueva anchura 35.9 × 55.3mm) para alojar el ZIF,
  el abanico de rutado, 2 pads de alimentación directa y 2 taladros de montaje M2.5 (Ø2.7mm).
- 38 señales del Z80 re-rutadas del ZIF a los level-shifters por F.Cu/In1/B.Cu (la zona GND de In2 se conserva).
- Pads **+5V (VCC) y GND** junto al borde izquierdo (THT Ø1.9/1.1mm): se recomienda alimentar
  el Tang Nano por aquí con cable directo, igual que indica leomanes con A+/A-.
- Los 2 anclajes metálicos del ZIF van conectados a GND (sin jumpers: en esta placa la orientación es fija).
- Pines Z80 17 (NMI) y 25 (BUSRQ): sin conexión (igual que en la 1.5 original).

## Mapeo del ZIF

Con el cable de extremos invertidos, el pin 1 del Z80 cae en la letra **B** de la goauldext: así se validó la 1.7-DUAL, que lleva este mismo conector en la misma posición y capa.

La numeración de pads del footprint = número de pin Z80 (el esquemático no cambia).
Posición física del contacto k (desde el punto de pin-1 serigrafiado):

| Pos | Pin Z80 | Señal  | Pos | Pin Z80 | Señal |
|----:|--------:|--------|----:|--------:|-------|
| 1-5 | 1-5     | A11-A15| 21  | 40      | A10   |
| 6   | 6       | CLK    | 22-31| 39-30  | A9…A0 |
| 7-10| 7-10    | D4,D3,D5,D6 | 32 | 29  | GND   |
| 11  | 11      | +5V    | 33  | 28      | RFSH  |
| 12-15| 12-15  | D2,D7,D0,D1 | 34 | 27  | M1    |
| 16  | 16      | INT    | 35  | 26      | RESET |
| 17  | 17      | (NC)   | 36  | 25      | (NC)  |
| 18  | 18      | +5V    | 37  | 24      | WAIT  |
| 19  | 19      | MERQ   | 38  | 23      | +5V   |
| 20  | 20      | IORQ   | 39-40| 22,21  | WR,RD |

## Instalación

1. Placa goauldext en el zócalo del Z80, **ZIF hacia arriba**. Prueba primero con la letra **B**
   (pin 1 del Z80 en B, JP3 CENTRO+DCHA), la orientación validada con la 1.7-DUAL.
2. Cable FFC 40p 0.5mm extremos invertidos entre ambas placas.
3. **Antes de dar tensión** (test de leomanes): continuidad entre pin 11 del zócalo Z80 (+5V)
   y el pad +5V de esta placa, y entre pin 29 (GND) y el pad GND.
   *Si no hay continuidad, gira la placa goauldext a la orientación A (JP1 IZQ+CENTRO, JP3 IZQ+CENTRO) y repite.*
4. Alimenta el Tang Nano por los pads +5V/GND directos.

## Fabricación

- 4 capas (F.Cu / In1.Cu / In2.Cu=GND / B.Cu), 35.9 × 55.3mm.
- Reglas usadas: pista mín. 0.15mm (señales nuevas 0.2mm), clearance mín. 0.089mm (3.5mil),
  vías 0.5/0.25 y 0.6/0.3. Compatible con el servicio estándar de 4 capas de JLCPCB.
- **DRC: 0 errores, 0 nets sin conectar** (quedan avisos cosméticos: serigrafía sobre cobre
  y vías "colgantes" — vías de escape redundantes, eléctricamente inocuas).
- Gerbers listos en `gerbers/`.

## BOM adicional

| Ref | Componente | Nota |
|-----|-----------|------|
| J1  | Molex 54104-4033 · LCSC C564070 (FFC/FPC ZIF 40p 0.5mm, **Top-Contact**) | mismo que usa goauldext; -4031 vale igual (solo cambia chapado) |
| —   | Cable FFC 40p 0.5mm, extremos invertidos (tipo B), ≤20cm | |
| —   | 1× placa goauldext (lado zócalo Z80) | gerbers en el repo de leomanes |

## Advertencia

Diseño derivado de MSXgoauldSD_tn20k (jabadiagm) + goauldext (leomanes). El mapeo del ZIF se
extrajo por ingeniería inversa de los gerbers de goauldext. Verifica la continuidad
(paso 3) antes del primer encendido: una orientación incorrecta puede dañar el MSX o el Tang Nano.
