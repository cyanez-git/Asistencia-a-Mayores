# Costos y precio de venta (primera vuelta)
**Fecha:** 2026-12-28
**Base:** [03_Requisitos.md](03_Requisitos.md) · [04_Hardware.md](04_Hardware.md)

**Alcance:** precio calculado **solo desde nuestros costos**, suponiendo que todo funciona. No se compara con la competencia: eso es la segunda vuelta.

Dólar oficial venta: $1.655 (28/12/2026). Precios finales con IVA. **(R)** = precio relevado en tiendas; **(E)** = estimación propia, a confirmar con cotización.

---

## 1. Tres versiones del producto

| | **Esencial** | **Completo** | **Local** |
|---|---|---|---|
| Asistente de voz | 3 ambientes | 3 ambientes | 3 ambientes |
| Caídas sin reloj (radar) | 3 radares | 3 radares | 3 radares |
| Botones SOS y aviso a la familia | Sí | Sí | Sí |
| Reloj, 2 cámaras, sensores, alarma, TV | No | Sí | Sí |
| Dónde se procesa la voz | Nube | Nube | **En la casa** |
| Escucha continua (ánimo, estafas) | No | No | **Sí** |

## 2. Costo por casa

| Componente | Precio | |
|---|---|---|
| **Esencial** | | |
| Mini PC N150, 16 GB | $495.000 | R |
| 3 parlantes con micrófono (USD 69 + 40 % de importación) | $480.000 | E |
| 3 radares Aqara FP2 | $438.000 | R |
| Coordinador Zigbee + 2 botones SOS | $150.000 | E |
| UPS chica | $250.000 | E |
| Módem 4G con voz | $130.000 | E |
| Cables y gabinete | $60.000 | E |
| **Se suma en Completo** | | |
| Reloj Galaxy Watch8 | $480.000 | R |
| 2 cámaras IP PoE | $238.000 | R |
| Switch PoE | $120.000 | E |
| 5 sensores (puertas, agua, gas) | $250.000 | E |
| Placa de relés, 2 sirenas y fuente | $190.000 | E |
| Google TV Streamer | $180.000 | E |
| **Se suma en Local** | | |
| PC con RTX 5060 (reemplaza a la mini PC) | +$1.405.000 | R |
| Estación de energía de 1 kWh (reemplaza a la UPS) | +$1.892.000 | R |

| | Esencial | Completo | Local |
|---|---|---|---|
| Equipo | $2.000.000 | $3.460.000 | $6.760.000 |
| Instalación (E) | $250.000 | $550.000 | $650.000 |
| **Total por casa** | **$2.250.000** | **$4.010.000** | **$7.410.000** |
| En dólares | USD 1.360 | USD 2.420 | USD 4.480 |

## 3. Costo mensual por casa

| Concepto (USD, sin IVA) | Esencial | Completo | Local |
|---|---|---|---|
| IA y voz, con 30 min de charla por día | 20 | 20 | 3 |
| Chip 4G | 5 | 5 | 5 |
| Servidores, app y avisos | 3 | 4 | 4 |
| Soporte técnico | 12 | 16 | 20 |
| **Total** | **40** | **45** | **32** |
| En pesos | $66.000 | $74.500 | $53.000 |

Todos estos valores son estimaciones (E). No incluye una central humana de atención las 24 horas.

## 4. Precios de venta

Con márgenes de 25 % en equipo, 15 % en instalación, 35 % en abono y 25 % en mixta y comodato. Todas las filas incluyen IVA, ingresos brutos y comisión de cobro (8 % entre ambos).

| Modalidad | | Esencial | Completo | Local |
|---|---|---|---|---|
| **A. Compra + abono** | Pago inicial | $3.310.000 | $5.880.000 | $10.930.000 |
| | Por mes | $140.000 | $158.000 | $112.000 |
| **B. Mixta** (alta + abono, el equipo sigue siendo nuestro) | Pago inicial | $1.500.000 | $2.600.000 | $5.000.000 |
| | Por mes | $172.000 | $223.000 | $230.000 |
| **C. Comodato** | Pago inicial | $150.000 | $150.000 | $150.000 |
| | Por mes | $257.000 | $378.000 | $537.000 |
| **D. Compra sin abono** | Pago único | No viable | No viable | $12.520.000 |

**Precio mínimo mensual (sin ganar ni perder):**

| | Esencial | Completo | Local |
|---|---|---|---|
| Mixta | $125.000 | $162.000 | $168.000 |
| Comodato | $187.000 | $275.000 | $391.000 |

**Sobre la modalidad D:** la voz en la nube y el chip tienen costo todos los meses, así que Esencial y Completo no pueden venderse sin abono. En Local el precio incluye 36 meses de chip, avisos y soporte básico. Después de ese plazo, el cliente paga el chip y el soporte, o se queda sin el aviso por red celular.

## 5. Cuánta plata ponemos nosotros por casa

Costo de equipo, instalación y captación del cliente (USD 100) menos el pago inicial:

| | Esencial | Completo | Local |
|---|---|---|---|
| A. Compra | Nada | Nada | Nada |
| B. Mixta | USD 540 | USD 910 | USD 1.500 |
| C. Comodato | USD 1.160 | USD 2.030 | USD 3.730 |
| **100 casas en comodato** | **USD 116.000** | **USD 203.000** | **USD 373.000** |

## 6. Qué mueve más el resultado

1. **Las horas de charla.** Con 1 hora por día en vez de 30 minutos, el costo sube unos USD 21 por mes. El comodato Esencial pasa de $257.000 a **$320.000**. Es el dato más importante que nos falta medir.
2. **El precio del equipo.** Un 30 % menos (compra por cantidad) baja el comodato Esencial a **$223.000**.
3. **Cuánto tiempo se queda el cliente.** Se supone 24 meses. Si se va al año, el comodato Esencial debería costar **$277.000**.
4. **PC con GPU y estación de energía:** casi la mitad del equipo de la versión Local. Además, 1 kWh puede no alcanzar para 8 horas con la PC a 150 W (CONF-02).

## 7. Costos que faltan

- **Equipo de trabajo propio.** No está en ningún precio. Por cada USD 5.000 mensuales de estructura: USD 100 por casa con 50 casas, USD 25 con 200, USD 10 con 500.
- Desarrollo ya invertido, homologación ENACOM, seguro de responsabilidad, gastos legales.
- Acuerdo de socio con Samsung para publicar la app del reloj.
- Equipos que no se recuperen al terminar un comodato.

## 8. Costo objetivo

Si el equipo Esencial bajara a USD 450 sin IVA (hoy USD 1.000), con instalación de USD 60 y costo mensual de USD 22:

| Modalidad | Precio |
|---|---|
| Compra + abono | $1.500.000 + $77.000 por mes |
| Comodato | $150.000 de alta + $131.000 por mes |

**Es la meta de ingeniería:** la mitad del precio, sin quitar compañía por voz ni caídas sin reloj. Los caminos son parlantes propios, radares más económicos, compra por cantidad, instalación simple y voz procesada en la casa.

## 9. Recomendación

1. **Empezar con Esencial en modalidad mixta.** El cliente invierte $1.500.000, menos de la mitad que comprando, y nosotros ponemos la mitad que en comodato.
2. **Ofrecer Completo como ampliación**, para sumar reloj, cámaras y alarma después.
3. **No ofrecer comodato todavía.** Exige capital y todavía no sabemos cuánto dura un cliente ni cuánto conversa.
4. **Dejar Local para casos especiales** hasta bajar su costo.
5. **Medir en la primera casa:** horas de charla por día, costo real de IA, horas de instalación y pedidos de soporte. Con eso se recalcula todo.

## Supuestos

- IA: Claude Sonnet 5.5 (USD 2 / 10 por millón de tokens), 85 % del contexto en caché. Hoy el prototipo usa Opus 5.5, que cuesta alrededor del doble.
- Voz a texto USD 1 por hora y texto a voz USD 16 por millón de caracteres: **no confirmados**.
- El equipo se amortiza en 36 meses, la instalación en 24; financiación al 10 % anual en dólares; reposición del 8 % anual del equipo.
- Se toma IVA del 21 % en todo. Falta validar con un contador.
- La versión con radar supone que el FP2 entrega las caídas sin nube, lo que **sigue sin validarse**.

## Fuentes de los precios relevados

- [Mini PC XoraOne N150](https://www.xoraone.com.ar/productos/mini-pc-xoraone-go-intel-n150-16gb-ram-512gb-ssd-windows-11-pro/)
- [Aqara FP2, Naldo](https://www.naldo.com.ar/sensor-de-presencia-aqara-fp2-46262/p)
- [PC con RTX 5060, Gaming City](https://www.gamingcity.com.ar/computadoras-armadas-pc-gamer-ryzen-5-5500x3d-rtx-5060-32gb-ssd-1tb-rgb--det--17428)
- [Galaxy Watch8, Diggit](https://tiendadiggit.com.ar/shop/smartwatch-samsung-galaxy-watch8-44mm-280640)
- [Cámara Hikvision, Tanyx](https://www.tanyx.com.ar/productos/camara-ip-domo-hikvision-ds-2cd1141g0-i-4mp/)
- [Estación Bluetti, Bluepower](https://bluepower.com.ar/producto/p100v2/)
- [Home Assistant Voice PE](https://smarthomefieldguide.com/blog/home-assistant-voice-pe-review-2026/)
- [Mano de obra, Electro Instalador](https://www.electroinstalador.com/paginas/p148-pais--cmo--cctv)

Los precios de tienda no tienen fecha visible en todos los casos; confirmar antes de comprar.
