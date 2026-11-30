# Ronda 33 — Control de costos eléctricos y eficiencia energética industrial en Argentina

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria completada  
**Decisión:** NO-GO para SaaS genérico de monitoreo energético, auditoría de facturas eléctricas, optimización tarifaria o control de factor de potencia.  
**Desarrollo:** bloqueado.  
**Validación comercial directa:** inexistente; no hubo entrevistas, contactos, pilotos, clientes ni pagos.

## 1. Pregunta investigada

¿Existe una oportunidad comercial para vender a PyMEs industriales argentinas una herramienta o servicio que detecte sobrecostos eléctricos, penalizaciones por potencia/factor de potencia, desvíos de consumo y errores de contratación, y que permita sostener el ahorro mediante monitoreo?

Se separaron cuatro propuestas:

1. **SaaS de monitoreo:** datos de medidores, tableros, alarmas, curvas de carga y reportes.
2. **Auditoría de facturas y contratos:** revisión de potencia contratada, categoría tarifaria, factor de potencia, cargos y condiciones de compra.
3. **Gestión energética integral:** auditoría de planta, instrumentación, recomendaciones, ejecución de mejoras y medición de resultados.
4. **Capa de alertas/conciliación independiente:** software adicional sobre facturas y mediciones ya disponibles, sin hardware ni consultoría.

El criterio no fue encontrar un problema técnico real —eso era previsible— sino una brecha no cubierta, con comprador privado identificable y evidencia independiente de impacto económico y compra.

## 2. Evidencia de costos y problemas reales

### 2.1 Penalizaciones por potencia y energía reactiva

La Guía de Eficiencia Energética para PyMEs publicada por el Estado explica que exceder la potencia contratada puede generar recargos que habitualmente rondan el 50% y pueden llegar al 100% del exceso, según jurisdicción. También explica que el exceso de energía reactiva puede ser penalizado y que la factura permite identificar variables relevantes. La guía recomienda gestionar el consumo mediante facturas, curvas de carga, línea de base, monitoreo y planes de acción.

Fuente:
- Guía de Eficiencia Energética para PyMEs: https://www.argentina.gob.ar/sites/default/files/guia_-_introduccion_a_la_gestion_de_la_energia_en_pymes_06.pdf

La regulación del ENRE para EDENOR y EDESUR establece recargos por apartamiento del factor de potencia y contempla notificación y plazo de normalización. La Resolución 222/2024 modificó el programa de mejora del factor de potencia y reconoce que las distribuidoras debían adecuar su oferta ante una demanda acrecentada de equipos correctores. La aplicación y los umbrales dependen de la tarifa y del régimen aplicable; no corresponde extrapolar un único umbral nacional a todas las distribuidoras.

Fuentes:
- ENRE, Resolución 222/2024: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-222-2024-397994/texto
- ENRE, Resolución 85/2024 actualizada: https://www.argentina.gob.ar/normativa/nacional/norma-396410/actualizacion
- ENRE, Resolución 76/2025: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-76-2025-408811/texto

EDELAR publica una explicación operativa para grandes demandas: la potencia máxima contratada debe ajustarse a la demanda prevista; superar el valor contratado genera transgresiones y puede elevar la potencia considerada para períodos posteriores. También explica los cargos por potencia pico y energía reactiva, y recomienda evitar simultaneidad innecesaria de maquinaria.

Fuente:
- EDELAR, Grandes demandas: https://www.edelar.com.ar/clientes/grandes-demandas

**Interpretación:** existen mecanismos concretos por los que una planta puede pagar de más o sufrir penalizaciones. La regulación y las guías explican cómo detectarlos, pero no prueban por sí solas cuántas empresas los padecen, qué monto dejan de recuperar ni qué parte requiere un software adicional.

### 2.2 Caso publicado de penalización por bajo factor de potencia

EXER Group publicó en LinkedIn que, al revisar doce meses de facturas de una fábrica de plásticos de Lanús, encontró un factor de potencia promedio de 0,82 frente al valor objetivo que comunicaba para ese caso y penalizaciones por ARS 4.596.520 durante el período marzo de 2025-marzo de 2026.

Fuente:
- EXER Group, publicación sobre revisión energética de una fábrica de plásticos: https://es.linkedin.com/posts/exer-group_energia-industriaargentina-gestionindustrial-activity-7470799575340118016-YLb3

**Calidad de evidencia:** caso concreto, pero publicado por el proveedor que ofrece servicios de eficiencia energética. No se encontró una factura, auditoría independiente o confirmación pública de la fábrica. No se generaliza ese importe ni se lo utiliza como estimación de mercado.

### 2.3 Incidencia del gasto eléctrico en empresas

El Observatorio de Tarifas y Subsidios del IIEP (UBA-CONICET) publicó un informe sobre la incidencia del costo eléctrico en sectores productivos. Para 2018-primer semestre de 2024, estimó una incidencia media del gasto eléctrico sobre facturación del 1,59% para GUDIs y relevó 3.710 empresas, con consumo medio de 290 MWh en 2023. Para usuarios no residenciales con demanda menor a 300 kW, el promedio de gasto eléctrico sobre facturación fue 0,77%; para PyMEs, el informe indicó 1,92% en el primer semestre de 2024.

Fuente:
- IIEP UBA-CONICET, Informe especial: incidencia del costo eléctrico: https://www.economicas.uba.ar/iiep/wp-content/uploads/InformeEspecial_IncidenciaCosto-Electrico.pdf

Estos datos son históricos y agregados. No permiten inferir el costo actual de una planta concreta ni que los ahorros posibles justifiquen un nuevo SaaS. También muestran que la electricidad no tiene el mismo peso relativo para todas las industrias: conviene evitar un producto horizontal dirigido a cualquier PyME.

### 2.4 Cambios recientes en contratación y facturación

En septiembre de 2026, Hoy Día Córdoba informó que Industriales Pymes Argentinos (IPA) advirtió sobre facturas que en algunos casos se habrían multiplicado por cuatro y empresas con contratos de abastecimiento cuyos costos finales se acercaban al doble de lo pactado. La nota atribuyó a IPA un relevamiento según el cual unas 6.000 empresas quedaron alcanzadas por el nuevo régimen y 800 habían concretado contratos de abastecimiento.

Fuente:
- Hoy Día Córdoba, 28-09-2026: https://hoydia.com.ar/economia/industriales-pymes-subas-costo-energia/

**Calidad de evidencia:** reporte periodístico de declaraciones de una entidad empresaria. No se accedió a la base primaria del relevamiento, contratos ni facturas. Sirve como señal de fricción de mercado, no como medición auditada de sobrecostos recuperables ni de demanda por software.

## 3. Compradores y señales de compra

Los compradores potenciales serían gerencias de planta, mantenimiento, ingeniería, operaciones, administración/finanzas y responsables de energía en industrias con demanda significativa, varios tableros, turnos o instalaciones.

Se identificó trabajo profesional relacionado con medición, facturación y penalizaciones en avisos de empleo del sector energético. Por ejemplo, un aviso de Suministra SRL solicita análisis de bases masivas de medición y facturación, comportamiento de consumo, multas y digitalización de procesos. Es un aviso de una empresa del sector, no evidencia de que las plantas industriales estén buscando un producto independiente.

Fuente:
- Aviso de Analista de Datos para Sector Energético, Suministra SRL: https://bebee.com/ar/jobs/analista-de-datos-para-sector-energetico-zona-caba-suministra-srl-monserrat--t7xk-946592198

El programa nacional Kit 4.0 incorpora el kit BAS-05 de Eficiencia Energética, cuyo alcance incluye medir y monitorear el consumo eléctrico en 2–3 tableros o equipos y producir información accionable sobre horarios, setpoints, mantenimiento, tarifa y factor de potencia.

El programa Kit 4.0 contempla una cobertura de hasta el 50% del valor neto del kit, con topes publicados de hasta ARS 15 millones para kits básicos, de gestión, comercio y calidad, sujetos a condiciones y disponibilidad. El proceso exige seleccionar un proveedor habilitado, presentar presupuesto, obtener elegibilidad, implementar y rendir el kit.

Fuentes:
- Acceso al Kit 4.0: https://www.argentina.gob.ar/node/486698
- Formulario de proveedores y descripción de BAS-05: https://www.argentina.gob.ar/node/493378
- Proveedores de la Economía del Conocimiento: https://www.argentina.gob.ar/economia/industria-y-economia-del-conocimiento/kit-40/proveedores-de-la-economia-del-conocimiento
- Resolución 8/2026: https://www.argentina.gob.ar/normativa/nacional/norma-430491/texto

**Interpretación:** la existencia de un kit estandarizado y un mecanismo de cofinanciamiento constituye una señal institucional de que se considera una solución comprable. No se encontró información pública suficiente sobre cantidad de kits BAS-05 adjudicados, proveedores activos, tasa de conversión, renovaciones o resultados de clientes. No se presenta el subsidio como ventas ya realizadas.

## 4. Competencia y sustitutos

### 4.1 Auditoría de facturas, contratos y compra de energía

**Suministro y Estrategias SRL** ofrece diagnóstico sin cargo, revisión de facturas y contratos, análisis de categoría tarifaria, potencia contratada y factor de potencia, auditoría y control mensual de facturación, gestión de reclamos, negociación y seguimiento. Publica 30 años de trayectoria del equipo y más de 230 plantas asesoradas. Declara un modelo de abono mensual más porcentaje del ahorro verificado.

Fuente:
- https://gasyenergia.net.ar/

Los números de trayectoria y plantas son declaraciones del proveedor, no una auditoría externa. Aun así, la oferta cubre directamente la hipótesis de auditoría independiente y seguimiento mensual para industrias de distintos rubros.

**Energía Verde Consultora** también ofrece revisión de potencia contratada, categoría tarifaria, penalizaciones por factor de potencia y condiciones de compra. Publica porcentajes de sobrecostos y ahorros potenciales que no se tratan como datos independientes.

Fuente:
- https://energiaverde.com.ar/optimizacion-contratos-electricos-empresas-industriales/

### 4.2 Monitoreo de medidores y SaaS

**Powermeter / Powermate** combina hardware, medidores, plataforma SaaS, auditorías energéticas y optimización de contratos. Publica planes de software de USD 30, USD 72 y USD 181 mensuales según el nivel y alcance, además de dispositivos y servicios.

Fuentes:
- https://www.powermeter.io/
- https://www.powermeter.io/powermate
- Caso Nutralmix: https://www.powermeter.io/blog/blog-de-eficiencia-energetica-e-iot-powermeter-3/caso-de-exito-nutralmix-y-la-transformacion-hacia-la-eficiencia-energetica-con-powermate-9

Powermeter publica el caso Nutralmix, una planta de 9 de Julio, Buenos Aires, donde se desplegaron seis medidores y se realizó auditoría, revisión contractual y análisis de consumos. El proveedor informa una reducción del 24% de costos energéticos. Es un caso de proveedor, no un resultado auditado independientemente.

### 4.3 Monitoreo con hardware incluido

**Smartsen**, desarrollado por Ingertec y Pixsun, combina medidor y plataforma cloud, alertas, reportes, históricos y monitoreo multi-sitio. Publica USD 50 por equipo/mes en el plan Estándar y USD 70 por equipo/mes en el plan Auditor, con hardware incluido en modalidad de membresía.

Fuentes:
- https://www.smartsen.com.ar/
- Precios y segmento industrial: https://www.smartsen.com.ar/

La web presenta ejemplos de uso en logística multi-locatario, oficinas corporativas y monitoreo solar. Son casos narrados por el propio proveedor, no referencias verificadas externamente.

### 4.4 Plataformas de gestión energética y servicios integrales

**Grupo Nabla — SIGER** centraliza consumos, costos, facturas y variables de proceso; ofrece monitoreo, alertas, reportes, instalación de medidores e integración con equipos existentes. Publica proyectos para 260 sucursales de BBVA y monitoreo en La Rural y el Centro de Convenciones de Buenos Aires.

Fuente:
- https://www.gruponabla.com.ar/servicios/software-gestion-energetica-siger/

**AREC — EFIVO** ofrece auditoría, instrumentación, monitoreo diario, indicadores, alarmas, propuestas de mejora, ejecución y verificación de ahorros mediante su plataforma Vision 4.0.

Fuente:
- https://www.arec.com.ar/eficiencia-energetica/

**EXER Group** ofrece un portal industrial con curvas de demanda, potencia contratada, consumo en vivo, auditoría de facturas y control de penalizaciones por coseno phi y picos T3.

Fuente:
- https://exergroup.com.ar/acceso-clientes

**SUMAC** publica una auditoría energética en Hierromas, una fábrica de puertas y portones de hierro, con potencial de ahorro estimado del 20%. Es un cálculo de proyecto divulgado por el proveedor.

Fuente:
- https://sumacinc.com/portfolio/hierromas

### 4.5 Competencia no es solo software

La oferta ya combina:
- consultoras que auditan y negocian contratos;
- ingenierías que instalan capacitores, medidores y sensores;
- plataformas SaaS con hardware;
- integradores de sistemas y automatización industrial;
- equipos internos de mantenimiento, ingeniería y administración;
- planillas, facturas y datos del medidor/distribuidora.

Un producto nuevo competiría contra soluciones que combinan datos con intervención técnica y ejecución física. Un tablero más barato no reemplaza necesariamente el diagnóstico, la instalación ni la negociación contractual.

## 5. ¿Queda un nicho sin cubrir?

### A. SaaS genérico de monitoreo energético

**No pasa.** Powermate, Smartsen, SIGER y EXER ya ofrecen medición, históricos, alarmas, tableros y reportes. El Kit 4.0 reconoce exactamente este tipo de implementación.

### B. Auditoría automática de facturas eléctricas

**No pasa.** Suministro y Estrategias ofrece revisión de facturas y contratos, control mensual, gestión de reclamos y seguimiento; otros proveedores cubren optimización tarifaria y energía. No se encontró evidencia independiente de un grupo de empresas insatisfechas con estas alternativas.

### C. Detector de penalizaciones por factor de potencia y potencia contratada

**No pasa como producto aislado.** Las reglas y cargos son visibles en facturas y medidores; distribuidores publican guías; consultoras e integradores ofrecen diagnóstico y corrección. EXER publica precisamente una oferta que combina análisis de facturas, penalizaciones, curvas de demanda y tablero.

### D. Capa independiente de conciliación de facturas, contratos y mediciones

Es la hipótesis más estrecha que podría investigarse en otra ocasión: una empresa multi-planta que reciba facturas de distintas distribuidoras/proveedores, contratos con condiciones diferentes y datos de medición dispersos, y necesite una auditoría independiente de forma recurrente.

**No está validada.** Suministro y Estrategias ya ofrece control factura contra contrato y seguimiento mensual; SIGER centraliza facturas y mediciones multi-sitio. No se encontró evidencia pública de que estas soluciones fallen en una subcategoría concreta, ni de un volumen de reclamos o recuperos que justifique una capa adicional.

### E. Servicio de auditoría energética basado en honorario variable

Tampoco se aprueba como oportunidad nueva: ya hay consultoras que ofrecen diagnóstico gratuito, honorarios sobre ahorro o abono más porcentaje de ahorro verificado. Sería una actividad técnica con competencia y exigencia de credenciales/experiencia, no una oportunidad clara de SaaS.

## 6. Evaluación comercial

| Criterio | Resultado |
|---|---|
| Costos y penalizaciones eléctricas reales | Sí |
| Normativa y datos públicos para detectar algunos desvíos | Sí |
| Casos empresariales públicos de ahorro o penalizaciones | Sí, pero principalmente publicados por proveedores |
| Evidencia independiente de pérdidas recurrentes atribuibles a falta de software | Insuficiente |
| Comprador privado identificable | Sí: planta, mantenimiento, ingeniería, energía, finanzas |
| Señal institucional de compra | Sí: Kit 4.0 incluye BAS-05 Eficiencia Energética |
| Cantidad de kits BAS-05 efectivamente vendidos/adjudicados | No encontrada |
| Competencia SaaS de monitoreo | Alta |
| Competencia de auditoría/optimización contractual | Alta |
| Competencia de servicios técnicos e integración | Alta |
| Brecha desatendida | No demostrada |
| Disposición a pagar por una alternativa nueva | No demostrada |
| Validación comercial directa | Ninguna |

## 7. Decisión

**NO-GO para:**
- SaaS genérico de monitoreo energético industrial.
- Dashboard de consumo, costos, curvas de carga y alertas.
- Auditoría automática de facturas eléctricas.
- Detector aislado de recargos por factor de potencia o potencia excedida.
- Plataforma genérica de gestión energética multi-sitio.
- Servicio genérico de auditoría de contratos y optimización de tarifas.

**Motivo:** el dolor económico existe y la categoría tiene señales de compra institucional, pero hay proveedores argentinos con ofertas muy próximas y completas. Powermeter/Powermate, Smartsen, SIGER, EXER y otros cubren monitoreo; Suministro y Estrategias y Energía Verde cubren auditoría y optimización contractual; AREC/EFIVO y otros integran medición y ejecución. No se identificó una brecha suficientemente específica y respaldada por evidencia externa.

**Hipótesis residual, no aprobada:** auditoría independiente de facturas y contratos en grupos industriales multi-planta con varios proveedores, cuando no quieran contratar una consultora integral ni desplegar otro sistema de medición. Esta hipótesis se mantiene solo como pregunta de investigación; no hay evidencia de compradores insatisfechos ni de voluntad de pago.

## 8. Próxima ronda sugerida

Cambiar de familia de problemas otra vez. Buscar una categoría B2B donde la pérdida sea verificable por fuentes independientes, el flujo no esté cubierto por un programa público con proveedores ya definidos ni por una combinación madura de consultoras y software, y exista una señal de pago más directa que una obligación o una guía técnica.

## 9. Límites de la investigación

Investigación secundaria con fuentes públicas. No se contactó a industrias, consultoras, distribuidoras, cámaras ni proveedores. No hubo entrevistas, pilotos, clientes, pagos ni acceso a facturas o contratos privados. Las cifras de ahorro, clientes, plantas asesoradas, equipos instalados y resultados de casos se atribuyen a sus propios proveedores y no se tratan como auditorías independientes. Las cifras del informe UBA-CONICET son históricas y no se extrapolan a 2026. La nota sobre IPA reproduce declaraciones de la entidad y no se obtuvo su base primaria. La existencia de Kit 4.0 no demuestra adjudicaciones ni compras efectivas. No se estimó TAM, MRR, ROI, ahorro ni recupero.
