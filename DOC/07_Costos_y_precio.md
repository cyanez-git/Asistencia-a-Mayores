# Costos y precio de venta
**Fecha:** 2026-12-28 (rev. 2: tres versiones)
**Base:** [03_Requisitos.md](03_Requisitos.md) · [04_Hardware.md](04_Hardware.md)
**Cálculo completo y editable:** [Costos_HW_y_Nube.xlsx](Costos_HW_y_Nube.xlsx)

Precio calculado **solo desde nuestros costos**, suponiendo que todo funciona. La comparación con la competencia queda para la segunda vuelta. Dólar: $1.655. Precios finales con IVA.

---

## 1. Las tres versiones

| | **Low-cost** | **Estándar** | **Premium** |
|---|---|---|---|
| Compañía por voz (Elena) | 2 ambientes | 3 ambientes | 4 ambientes |
| Radares de caídas | Baño y dormitorio | + living | + living y cocina |
| Reloj | Económico, sin temperatura | Completo | Completo |
| Cámaras | 1 WiFi | 2 WiFi | 3 con cable |
| Botones SOS | No (voz y reloj) | 2 | 3 |
| Escucha continua (ánimo, habla, estafas) | No | Sí | Sí |
| Sensores del hogar | No | 3 | 5 |
| Alarma con sirenas, TV | No | No | Sí |
| Aviso sin internet (módem 4G) | **No** | Sí | Sí |
| Funciona sin luz | **No** | ~5 h, a comprobar | ~8 h, a comprobar |

**La voz se procesa en la nube en las tres.** La detección de emergencias y el análisis de cámaras quedan en la casa.

**Low-cost no tiene respaldo, por decisión de producto:** si se corta la luz no detecta, y si se corta internet detecta pero no puede avisar. No cumple CONF-02 ni CONF-03, y hay que decírselo al cliente con claridad. El servidor le avisa a la familia cuando la casa queda sin conexión.

## 2. Costos y precios

| | Low-cost | Estándar | Premium |
|---|---|---|---|
| Equipos | $1.491.000 | $2.937.000 | $4.321.000 |
| Instalación (estimada) | $180.000 | $350.000 | $650.000 |
| **Nuestro costo por casa** | **$1.671.000** | **$3.287.000** | **$4.971.000** |
| Costo por mes, sin IVA | USD 34 | USD 54 | USD 65 |

| Modalidad | Low-cost | Estándar | Premium |
|---|---|---|---|
| **Compra + abono** | $2.460.000 + $101.000/mes | $4.840.000 + $157.000/mes | $7.290.000 + $178.000/mes |
| **Mixta** (alta + abono, el equipo es nuestro) | $1.110.000 + $129.000/mes | $2.180.000 + $204.000/mes | $3.280.000 + $253.000/mes |
| **Comodato** ($150.000 de alta) | $189.000/mes | $333.000/mes | $452.000/mes |
| Lo que ponemos por casa: mixta / comodato | USD 424 / 865 | USD 740 / 1.672 | USD 1.075 / 2.513 |

No hay modalidad sin abono: la voz en la nube tiene costo todos los meses.

## 3. Qué mueve más el resultado

1. **Horas de charla por día.** Se supone media hora. Es lo primero a medir en una casa real.
2. **Precio de los equipos.** La mini PC, los parlantes y el reloj son los que más pesan.
3. **Cuánto se queda el cliente.** Se suponen 24 meses.
4. **Rendimiento de los servidores en la nube.** Sin probar.

## 4. Costos que faltan

- Equipo de trabajo propio: cada USD 5.000 mensuales suman USD 100 por casa con 50 casas, USD 25 con 200 y USD 10 con 500.
- Homologación ENACOM, seguro de responsabilidad, gastos legales, acuerdo con Samsung.
- Equipos que no se recuperen al terminar un comodato.

## 5. Qué falta validar

- Que el radar Aqara FP2 informe las caídas sin la nube de Aqara. Las tres versiones dependen de esto.
- Que el reloj detecte caídas, y que el Galaxy Watch FE funcione con el SDK de Samsung.
- La autonomía real de las baterías.
- Cotizar instalación, botones, sirenas y baterías por ambiente.
