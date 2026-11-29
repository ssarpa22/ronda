# Investigación de mercado y selección de oportunidad

**Fecha de corte declarada:** 29 de noviembre de 2026  
**Estado:** investigación exploratoria inicial; no equivale a due diligence completa ni a validación de clientes.

## 1. Resumen ejecutivo

La oportunidad seleccionada para validar es un software vertical de mantenimiento preventivo y gestión de servicios para pequeñas empresas de refrigeración comercial y climatización.

La decisión se basa en:
- Problema operativo recurrente: administrar equipos de clientes, visitas, historial, contratos y próximas revisiones.
- Existencia de compradores de software de gestión de servicios y mantenimiento.
- Empresas competidoras que validan la categoría, aunque también elevan la exigencia de diferenciación.
- Posibilidad de construir un MVP con stack conocido: Next.js, TypeScript, Supabase y Vercel.
- Posibilidad de vender primero en Argentina y ampliar después.

**No está demostrado todavía** que las empresas de refrigeración comercial argentinas estén desatendidas, que paguen los precios propuestos o que prefieran Ronda a las alternativas. Esa es la pregunta principal de validación.

## 2. Contexto macro y digitalización

La investigación preliminar consultó proyecciones de organismos internacionales y datos sectoriales publicados en 2026. Las proyecciones económicas son escenarios, no hechos futuros confirmados.

Señales recogidas:
- FMI: crecimiento mundial proyectado para 2027 en torno al 3,4% en la publicación consultada.
- OCDE: proyección mundial de alrededor del 3,0% en su publicación consultada.
- Gartner proyectó gasto tecnológico mundial de aproximadamente US$7,35 billones para 2027.
- Un relevamiento argentino de 402 empresas industriales y de software mostró adopción y pago por distintas herramientas digitales; la muestra no representa automáticamente a todas las pymes argentinas.
- La estructura empresarial argentina está muy concentrada en micro y pequeñas empresas, lo que favorece productos simples y de precio accesible, pero también implica sensibilidad al precio.

Estas señales apoyan la búsqueda de software operativo, pero no prueban demanda específica para Ronda.

## 3. Señales de empresas cotizadas

Se revisaron resultados y comunicaciones corporativas recientes como indicadores estructurales de categorías de software:
- ServiceTitan: software vertical para empresas de servicios técnicos.
- Samsara: software conectado con flotas, activos y operaciones físicas.
- Procore: software especializado en construcción.
- Datadog: observabilidad de infraestructura.
- CrowdStrike: ciberseguridad por suscripción.
- monday.com: gestión de trabajo y operaciones.

La lectura estratégica es que el software vertical y el software conectado a operaciones físicas pueden sostener modelos recurrentes. Los resultados de grandes compañías **no prueban** que una microempresa nueva pueda capturar ese mercado.

## 4. Diez oportunidades consideradas

Puntuaciones estratégicas preliminares sobre 100; no son probabilidades de éxito ni métricas de mercado.

| Puesto | Oportunidad | Puntuación | Observación |
|---:|---|---:|---|
| 1 | Mantenimiento preventivo vertical | 86 | Mejor combinación preliminar |
| 2 | Gestión de servicios técnicos | 82 | Mercado validado, competencia fuerte |
| 3 | Gestión documental y vencimientos | 78 | Problema real, posible baja frecuencia de uso |
| 4 | Gestión de activos y garantías | 76 | Fácil de entender, retención por validar |
| 5 | Monitor de infraestructura para agencias | 74 | Buen encaje técnico, categoría madura |
| 6 | Presupuestos y seguimiento comercial | 72 | Venta sencilla, diferenciación difícil |
| 7 | Procesamiento documental mediante API | 70 | Potencial B2B, competencia y costos técnicos |
| 8 | Conciliación y control de pagos | 68 | Dolor económico, integraciones y regulación |
| 9 | Gestión de proveedores | 66 | Venta más lenta y múltiples actores |
| 10 | Observabilidad/auditoría de agentes IA | 62 | Mercado especializado y competitivo |

## 5. Competencia observada

### MaintainX
Plataforma de mantenimiento y gestión de activos. En la página de precios consultada se publicaban planes gratuitos y pagos por usuario. Competidor fuerte en CMMS y operaciones.

### Fiix
CMMS con gestión de activos, órdenes de trabajo y mantenimiento preventivo. Competidor fuerte, con orientación industrial.

### Ordion
Producto argentino de gestión de servicios técnicos. Es competidor directo relevante y requiere análisis funcional detallado.

### STApp
Producto argentino para servicios técnicos, reparaciones, clientes, técnicos, presupuestos y comunicaciones. Su precio publicado en la investigación era bajo frente a productos internacionales. Es una referencia crítica para el posicionamiento.

### Jobber
Software internacional para empresas de servicios: presupuestos, trabajos, clientes y operaciones. Competidor generalista de servicios de campo.

**Conclusión competitiva:** no se encontró un espacio vacío. No debemos construir una copia genérica. La hipótesis es especializarnos en el ciclo de mantenimiento recurrente de equipos de refrigeración comercial, con historial por activo, contratos, visitas y reportes para el cliente final.

## 6. Hipótesis de diferenciación

Ronda debería ser mejor para un segmento específico en:
1. Alta y organización rápida de equipos por cliente y ubicación.
2. Mantenimiento recurrente y agenda de próximas visitas.
3. Historial técnico individual por equipo.
4. Orden de trabajo móvil y registro de fotos/materiales/observaciones.
5. Informe profesional para el comercio atendido.
6. QR para acceder a la ficha del equipo o registrar una visita.
7. Portal de consulta simple para el cliente final, sin obligarlo a crear una cuenta.

Estas funciones no son exclusivas ni necesariamente únicas. El diferencial debe probarse mediante menor tiempo administrativo, menos visitas perdidas, mejor seguimiento y mayor retención de contratos.

## 7. Modelo de precios a probar

Precios hipotéticos iniciales:
- Solo: US$19/mes.
- Equipo: US$39/mes.
- Pro: US$69/mes.

ARPA ponderado estimado para el modelo: US$32/mes, asumiendo mezcla de 50% Solo, 35% Equipo y 15% Pro.

No son precios validados. En Argentina se debe probar facturación local en pesos, costos de cobro e inflación. Los precios finales dependerán de entrevistas y pilotos.

## 8. Modelo económico preliminar

Con ARPA hipotético de US$32:

| Clientes | MRR bruto |
|---:|---:|
| 10 | US$320 |
| 25 | US$800 |
| 32 | US$1.024 |
| 50 | US$1.600 |
| 100 | US$3.200 |
| 200 | US$6.400 |

MRR es facturación recurrente bruta, no ganancia neta.

Costos de infraestructura iniciales estimados: US$30–100/mes para un MVP pequeño, excluyendo salarios, tiempo del fundador, impuestos, marketing, comisiones de pago y soporte.

Supuestos de economía unitaria para modelar, no datos observados:
- ARPA: US$32.
- Margen bruto objetivo: 85%.
- Churn mensual hipotético: 3%.
- CAC objetivo: US$60–100.

No utilizar LTV calculado con churn supuesto como evidencia de rentabilidad. Reemplazar supuestos por cohortes reales cuando existan clientes.

## 9. Riesgos principales

- Competidores argentinos ya ofrecen herramientas económicas.
- Los usuarios pueden considerar suficiente WhatsApp + Excel.
- El técnico puede no querer registrar datos durante una visita.
- El dueño puede no pagar por un sistema que no le genere ingresos visibles.
- El negocio puede requerir onboarding y soporte manual.
- Un producto demasiado amplio puede volverse un ERP difícil de mantener.
- Integraciones con WhatsApp y pagos pueden añadir costos y dependencia de terceros.
- La expansión internacional requiere adaptación de idioma, moneda, fiscalidad y hábitos de trabajo.

## 10. Qué falta investigar

- Entrevistas primarias con empresas argentinas de refrigeración comercial.
- Tamaño real del segmento accesible, no TAM genérico.
- Frecuencia de mantenimiento y tipo de contratos en el nicho.
- Software que usan actualmente y motivos de satisfacción/abandono.
- Precios reales aceptables y disposición a pagar.
- Comparación funcional de Ordion y STApp con un caso de uso concreto.
- Canales y costo de adquisición de los primeros diez clientes.
- Requisitos legales, fiscales y de protección de datos aplicables.

## 11. Fuentes consultadas en la investigación inicial

Los enlaces siguientes son puntos de partida que deben reabrirse y verificarse antes de utilizar cifras en decisiones financieras o comerciales.

- Gartner — previsión de gasto tecnológico 2027: https://www.gartner.com/en/newsroom
- FMI — World Economic Outlook: https://www.imf.org/en/Publications/WEO
- OCDE — Economic Outlook: https://www.oecd.org/en/publications/oecd-economic-outlook
- ServiceTitan — Investor Relations: https://investors.servicetitan.com/
- Samsara — Investor Relations: https://investors.samsara.com/
- Procore — Investor Relations: https://investors.procore.com/
- Datadog — Investor Relations: https://investors.datadoghq.com/
- CrowdStrike — Investor Relations: https://ir.crowdstrike.com/
- MaintainX — Pricing: https://www.getmaintainx.com/pricing
- Fiix — Pricing: https://fiixsoftware.com/pricing/
- Jobber — Pricing: https://www.getjobber.com/pricing/
- Ordion: https://ordion.com.ar/
- STApp: https://stapp.com.ar/

**Nota de rigor:** algunas cifras y precios fueron recogidos en la investigación conversacional inicial y deben verificarse en las páginas originales, con fecha y moneda, antes de publicarse o usarse como base de una decisión. No considerar esta lista una auditoría de fuentes.


## 12. Séptima ronda: adopción de software en empresas argentinas (2026-11-29)

Se identificaron dos empresas del rubro que declaran utilizar software especializado:
- Deuma confirma en su web el uso de Protecnus para planificación de trabajos preventivos/correctivos, historial, registros y portal de clientes. https://www.deumasrl.com/
- SERMAX anuncia Fracttal operativo en sus contratos de servicio y publica métricas de 140 clientes, 14.900 toneladas de refrigeración y 514.000 m² mantenidos. https://www.sermax.com.ar/

Un caso comercial de Protecnus sobre Deuma describe su situación anterior con órdenes en papel, Excel e historiales dispersos; el proveedor afirma reducción de 60% de tareas administrativas y 35% más renovaciones. Son cifras autodeclaradas en un caso de éxito, no auditadas independientemente. https://www.protecnus.com/deuma-con-protecnus-caso-de-exito/

Grupo Refri publica mantenimiento para DIA Argentina en más de 700 tiendas, con seis técnicos y un ejecutivo de cuentas dedicados, pero no se encontró qué software utiliza. https://gruporefri.com/dia-mantenimiento-integral/

También se encontró un aviso laboral argentino que exige usar Fracttal One para registrar tareas de climatización y mantenimiento edilicio. Esto corrobora adopción de software en operaciones locales, no demanda para Ronda.

**Impacto sobre la hipótesis:** la digitalización de mantenimiento ya está adoptada por empresas medianas/grandes y los flujos genéricos están cubiertos. La hipótesis debe enfocarse en contratistas pequeños (2–10 técnicos) que administren abonos preventivos y no estén satisfechos con las alternativas accesibles. Esto sigue sin validación primaria.

**Decisión:** ITERAR; MVP bloqueado. No posicionar Ronda como otra solución general de órdenes, activos, historial y preventivos. Buscar una brecha de gestión de acuerdos que los sistemas existentes no resuelvan y comprobar disposición a pagar.

Ver [séptima ronda: empresas argentinas y adopción de software](empresas-argentinas-y-adopcion-software.md).
