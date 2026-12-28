# Mercado: dónde estamos parados
**Fecha:** 2026-12-28
**Base:** [01_Premisas.md](01_Premisas.md) · [05_Puesta_en_marcha.md](05_Puesta_en_marcha.md)

Investigación hecha con fuentes públicas (prensa, sitios de empresas, INDEC). Los números de usuarios y resultados son **declarados por cada empresa**, salvo que se indique otra cosa. Conversión: dólar oficial venta $1.655 (28/12/2026).

---

## 1. Conclusión

- **La necesidad es real y ya hay gente pagando por resolverla.** Eso reduce el riesgo de construir algo que nadie quiere.
- **Cada competidor cubre una parte.** Entre los productos relevados no encontramos ninguno que se venda en Argentina y junte compañía por voz, detección de caídas sin depender de algo puesto, y detección de estafas.
- **La ventana se está cerrando desde dos lados:** Ellie Care (caídas y salud) avanza hacia lo emocional, y Ato (compañía) avanza hacia la salud.
- **Nuestra desventaja no es la idea, es el tiempo:** ellos tienen miles de usuarios; nosotros, piezas validadas en un banco de pruebas y ninguna casa funcionando.

## 2. Competidores

### Directos (Argentina y España)

| | **Ellie Care** (Argentina) | **Ato** (Argentina / EE. UU.) | **Welyto** (España) | **PalCare Smart** (Argentina y región) |
|---|---|---|---|---|
| Qué es | Reloj Samsung + central de atención 24 h | Parlante conversacional sin pantalla | Dispositivo conversacional sin pantalla | Reloj 4G provisto + central de atención 24 h |
| Compañía por voz | No figura | **Sí** | **Sí** | No; llamados de acompañamiento hechos por personas |
| Caídas | **Sí, con el reloj puesto** | No figura | No figura | **Sí, con el reloj puesto** |
| Salud | Signos vitales, ánimo | Segunda versión anunciada: cambios en la voz y pulso | Avisa "comportamiento anómalo", sin detallar cómo | Signos vitales; planes aparte para presión, diabetes, corazón y EPOC |
| Cámaras, sensores de ambiente, estafas | No figura | No figura | No figura | No. Se promociona "sin celular ni cámaras" |
| Funciona fuera de casa | Sí (reloj con conexión propia) | No figura | No figura | Sí (4G y ubicación) |
| Usuarios | ~4.000 activos, 7 países | 2.500 equipos enviados | Primera tanda de 500 | No figura |
| Inversión | USD 1 M (2022) + USD 2,3 M (2025) | USD 1,3 M | No figura | No figura |
| Precio | $70.000/mes con reloj incluido (~USD 42) + $120.000 de alta, según su web. Prensa (mayo): $60.000 | USD 179 + USD 29/mes; plan gratis limitado | 30 €/mes | **$49.990/mes** con reloj incluido (~USD 30) |
| Canales | Familias y empresas (OSDE, Prosegur, Global Care) | Venta directa | Venta directa | Familias e instituciones de salud |

**Ellie Care es el competidor más cercano y no lo teníamos relevado.** Usa el mismo tipo de reloj que nosotros. Declara que sus usuarios lo llevan puesto casi 19 horas por día.

**PalCare Smart** ofrece casi lo mismo que Ellie Care y más barato. Ante una emergencia llama a la persona, avisa a la familia, contacta a la cobertura médica y, si hace falta, al 911. Tiene oficinas en Argentina, Ecuador, Colombia, Uruguay y España, y le vende su plataforma a instituciones de salud.

**Dos conclusiones de comparar ambos:**
- **Reloj + central 24 h ya es un servicio estándar**, con precio de referencia de $50.000 a $70.000 por mes. No es donde podemos diferenciarnos.
- **Los relojes con conexión celular propia se venden en Argentina.** Contradice lo registrado en [Aprendizajes_proyecto_anterior.md](Aprendizajes_proyecto_anterior.md) ("LTE descartado: no funciona en Argentina"). Hay que revisarlo si en algún momento se busca cubrir fuera de casa.

### Globales

| Producto | Qué demuestra | Límite |
|---|---|---|
| **ElliQ** (EE. UU.) | La compañía proactiva se usa: 834 hogares en Nueva York a mayo de 2025 y más de 3.500 pedidos. USD 249 + USD 39–59/mes | No detecta caídas ni llama a emergencias. La mejora en soledad sale de encuestas del programa, no de un ensayo clínico |
| **Sensi.AI** (EE. UU.) | Escuchar la casa en forma continua para detectar problemas es un negocio. Ronda de USD 45 M (oct. 2025) | Se vende a agencias de cuidado, no a familias |
| **Inspiren** (EE. UU.) | Cámara con imagen simplificada + radar en baños. Valuada en USD 550 M, 40.000 residentes | Solo residencias |
| **Samsung SmartThings Family Care** | Un gigante apunta a lo mismo: radar, sonido, procesamiento local y aviso a la familia | Depende de equipos Samsung. No informa precio ni países |

**Señal de alerta:** Amazon cerró **Alexa Together** (USD 19,99/mes), su servicio para cuidar familiares mayores a distancia. No publicó los motivos, pero muestra que tener marca y equipos no garantiza que funcione.

## 3. Demanda

- **11,9 % de la población** tenía 65 años o más en el Censo 2022: unos **5,5 millones** de personas.
- **Alrededor de 1 de cada 4 vive sola** (nota de prensa basada en el censo): del orden de **1,4 millones**. Es un orden de magnitud, no un dato oficial.
- **Costo de la alternativa:** una persona de cuidado con retiro, a jornada completa, tiene un mínimo legal de **$571.281/mes** (~USD 345) en diciembre de 2026, sin cargas ni aguinaldo, y cubre solo parte del día.
- **Límite de los relojes y botones:** en un piloto de 2015 con 18 personas y un detector de caídas de uso corporal, hubo 8 caídas con el dispositivo **sin poner** (la mitad, mientras se cargaba, de noche o a primera hora), y 83 de 84 alarmas fueron falsas. Es viejo y chico, pero apoya dos decisiones nuestras: detección sin wearable (SEG-03) y doble validación (SEG-02).

## 4. Dónde estamos

| Pieza | Estado |
|---|---|
| Reloj → Home Assistant, sin nube de Samsung | ✅ Funciona |
| Cámara con detección de personas | ✅ Funciona con una cámara; límite de potencia medido |
| Conversación con personalidad propia | 🟡 Funciona escrita; por voz, no |
| Detección de caídas | ❌ Sin empezar |
| Aviso a la familia | ❌ Sin empezar |
| Radar de baño y dormitorio | ❌ Sin comprar |
| Alarma, placa de relés | ❌ Sin probar |
| App de la familia | ❌ Sin empezar |
| **Personas mayores usándolo** | ❌ **Ninguna** |

## 5. Expectativas de éxito

No hay datos para dar un porcentaje serio. Esta es una **evaluación propia**, por objetivo:

| Objetivo | Expectativa | De qué depende |
|---|---|---|
| Que funcione en una casa real | **Alta** | Cerrar voz, caídas y aviso. La tecnología existe |
| Que una familia lo prefiera a Ellie Care o Ato | **Media** | Que la combinación se note: que converse **y** detecte una caída sin el reloj puesto |
| Un negocio chico y sostenible en Argentina | **Media** | Costo por casa e instalación. Hoy el equipo es caro y requiere técnico |
| Competir a escala | **Baja sin inversión ni socio** | Los competidores tienen capital, canal y usuarios |

**A favor:** la combinación, el procesamiento en la casa, la detección sin wearable y casos reales de donde aprender.

**En contra:**
1. **Costo e instalación.** PC con GPU, cámaras, radares y UPS por casa, contra un reloj o un parlante que llegan por correo.
2. **Alcance.** La v1 completa es mucho para pocas manos. Es el mayor riesgo de llegar tarde.
3. **Confianza.** Cámaras y micrófonos en la casa: la persona mayor puede rechazarlos.
4. **Responsabilidad.** Una caída no detectada tiene consecuencias. Hay que definir qué se promete.
5. **Dentro de casa solamente.** Ellie Care y PalCare también cubren afuera.
6. **Las cámaras son un argumento en contra:** PalCare vende justamente que no las usa.

## 6. Recomendaciones

1. **Diferenciarse por la combinación**, no por cada pieza. Compitiendo solo en compañía o solo en reloj, llegamos tarde.
2. **Construir primero un camino completo:** caída → el asistente pregunta "¿estás bien?" → aviso a la familia. Une las dos mitades que hoy se venden por separado. No recorta la v1: define el orden.
3. **Poner el sistema en una casa real cuanto antes**, con uno de los casos conocidos, aunque falten piezas. Lo que más nos falta es aprendizaje con personas, no funciones.
4. **Evaluar socios desde temprano:** empresas de alarmas, prepagas, residencias. Ellie Care ya vende por ese canal.
5. **Bajar el costo por casa** antes de pensar en escala.

**Para decidir si seguimos o ajustamos**, tres señales de la primera casa:
- La persona conversa por iniciativa propia después del primer mes.
- La familia dice que pagaría, y cuánto.
- Las falsas alarmas quedan en menos de una por mes (DET-01).

## 7. Qué no se pudo confirmar

- Ingresos reales y bajas de clientes de Ellie Care y Ato (solo hay proyecciones y datos propios).
- Precio y disponibilidad en Argentina de Samsung Family Care.
- Cifra oficial del INDEC de personas mayores que viven solas.
- Que no exista otro competidor chico no cubierto por la prensa.

## Fuentes

- Ellie Care: [iProfesional](https://www.iprofesional.com/negocios/454353-renuncio-a-una-multinacional-creo-app-que-usan-4000-personas-y-factura-miles-de-dolares) · [sitio oficial](https://elliecare.com/personas/mayores/)
- PalCare: [plan Smart](https://palcaretelehealth.com/planes/c8287a47-894f-5d0c-ad83-6d874aae09d7) · [preguntas frecuentes](https://palcaretelehealth.com/preguntas-frecuentes) · [instituciones](https://palcaretelehealth.com/instituciones)
- Ato: [Punto Biz](https://puntobiz.com.ar/lo-nuevo/presentan-la-nueva-version-de-ato-la-ia-argentina-para-adultos-mayores-20269711120) · [Diario de Cuyo](https://www.diariodecuyo.com.ar/tecnologia/que-es-ato-la-innovadora-ia-argentina-adultos-mayores-que-conquisto-mario-pergolini-n6582073)
- Welyto: [El Generacional](https://elgeneracionalpost.com/ciencia/2026/1019/287255/welyto-la-voz-que-acompana-a-los-mayores-es-una-via-para-democratizar-el-cuidado.html)
- ElliQ: [NYSOFA, informe 2026](https://aging.ny.gov/system/files/documents/2026/02/nysofa-elliq-project-update-2026.pdf) · [Robotics Progress](https://roboticsprogress.com/robots/elliq)
- Sensi.AI: [NextFin](https://www.nextfin.ai/en/news/sensi-ai-raises-45-million-aging-home-monitoring-cef5ecc026)
- Inspiren: [Forbes Argentina](https://www.forbesargentina.com/negocios/detecto-problema-como-enfermero-creo-una-startup-us-550-millones-monitorea-40000-adultos-mayores-n97844)
- Samsung Family Care: [The Next Web](https://thenextweb.com/news/samsung-smartthings-family-care-elderly-monitoring-ambient-sensing)
- Alexa Together: [Amazon](https://www.aboutamazon.com/news/devices/alexa-together-launches-to-help-customers-remotely-care-for-loved-ones)
- Población: [Argentina.gob.ar, grupos etarios](https://www.argentina.gob.ar/node/214491) · [Infonegocios, hogares unipersonales](https://infonegocios.info/enfoque/y-vos-con-quien-vivis-ya-hay-mas-hogares-unipersonales-que-el-tipico-mama-papa-y-dos-ninos-la-soledad-aumenta-con-la-edad-y-predomina-en-mujeres) · [INDEC, dosier 2026](https://www.indec.gob.ar/ftp/cuadros/poblacion/dosier_personas_mayores_2026.pdf)
- Costo de cuidado: [MD Contadores, escala de diciembre 2026](https://mdcontadores.com.ar/escala-salarial-servicio-domestico-diciembre-2026/)
- Piloto de detector de caídas: [PMC4662041](https://pmc.ncbi.nlm.nih.gov/articles/PMC4662041)
