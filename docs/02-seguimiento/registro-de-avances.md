# Registro de decisiones y avances

Este archivo es la bitácora de referencia. Cada avance debe incluir fecha, evidencia y efecto sobre la decisión.

## 2026-11-29 — Creación del centro de proyecto

**Decisión:** usar el repositorio `ssarpa22/test1` como centro documental de la investigación y validación de Ronda.

**Motivo:** mantener objetivos, investigación, decisiones y progreso en un lugar verificable, sin abrir todavía un repositorio de producto.

**Estado de la oportunidad:** hipótesis seleccionada, no validada comercialmente.

**Próximo paso:** entrevistas con empresas de refrigeración comercial y climatización.

## 2026-11-29 — Segunda ronda de investigación: compradores y demanda pública

**Trabajo realizado:** revisión de testimonios públicos de propietarios HVAC en Reddit, páginas comerciales de empresas argentinas de refrigeración, planes/precios de software local y productos internacionales especializados.

**Hallazgos principales:**
- Se encontraron testimonios de pequeñas empresas que describen dependencia de WhatsApp, Excel, calendarios y notas dispersas.
- Un negocio familiar con aproximadamente 600 clientes dijo utilizar Housecall Pro y Excel para seguir mantenimientos preventivos porque el flujo no estaba resuelto de manera satisfactoria.
- Un dueño HVAC en crecimiento buscaba programación, historial por equipo, presupuestos, recordatorios y uso móvil.
- Se identificaron prospectos argentinos con oferta pública de abonos preventivos y visitas programadas: AS Clima, MG Zero Ingeniería, ABC Refrigeración, FrigoBaires, SMT Service, ECO COLD, RefriFast, HyAR y Refrigeración del Sur.
- Se revisaron precios publicados de Ordion y STApp, y productos internacionales especializados como Serfy, FieldEx, Qribo, Commusoft y Appello.

**Interpretación:** hay evidencia pública de problemas y una categoría comercial existente. También hay competencia local e internacional. La función genérica de CRM/agenda/órdenes no basta para diferenciar Ronda.

**Decisión:** continuar la investigación y mantener bloqueado el desarrollo completo. Priorizar empresas pequeñas de refrigeración comercial con abonos preventivos, múltiples equipos por cliente y visitas recurrentes.

**Limitaciones:** ningún prospecto fue contactado; no hay entrevistas propias, pilotos, pagos ni confirmación de disposición a comprar. Los testimonios de foros son casos individuales y las webs empresariales no revelan procesos internos.

**Documento de evidencia:** [Investigación de compradores](investigacion-compradores.md).


## 2026-11-29 — Tercera ronda: competidores directos y nuevos prospectos

**Hallazgo crítico:** se identificaron Ofixio y Auvo como competidores directos del concepto original. Ofixio publica funciones para técnicos de refrigeración, historial por equipo, contratos de mantenimiento, visitas, órdenes, presupuestos y cobros, con planes publicados en pesos argentinos. Auvo ofrece una solución más amplia para climatización/refrigeración con planes preventivos por equipo, contratos, órdenes automáticas, QR, informes firmados, modo offline y SLA.

**Consecuencia:** la propuesta inicial de Ronda se superpone con productos existentes. No alcanza con construir CRM + activos + historial + visitas + PDF. La diferenciación debe surgir de una brecha concreta, por ejemplo una operación de menor complejidad/costo o un problema de renovaciones y cumplimiento de acuerdos que las soluciones actuales no resuelvan satisfactoriamente. Ninguna brecha está validada todavía.

**Nuevos prospectos públicos:** Refrigeración de Marco, Aire Rosario, Quatrini, Difatec, Intermec, SN Refrigeraciones, Ozono, Frioxa Industrial, Aire Acondicionado AS, Solvertec, Full Air Service e Instalador Aire. Todos publican servicios recurrentes o preventivos; ninguno fue contactado.

**Decisión actualizada:** mantener bloqueado el desarrollo del MVP. Investigar las brechas reales de Ofixio/Auvo y priorizar empresas pequeñas con contratos preventivos. No asumir que los precios, métricas o claims de los proveedores representan resultados independientes.

**Documentos:** [Investigación de compradores](investigacion-compradores.md) · [Competencia directa](competencia-directa.md).


## 2026-11-29 — Cuarta ronda: reseñas externas y fricciones de adopción

**Hallazgo:** Capterra muestra Auvo con 19 reseñas y 4,5/5 en la ficha consultada. Algunas reseñas positivas mencionan adecuación y soporte; otras señalan dificultades de alta masiva de equipos, falta de modalidad para un solo prestador y soporte no disponible 24/7. La muestra es pequeña, internacional y no específica de refrigeración argentina.

**Ofixio:** no se encontraron reseñas independientes suficientes para evaluar satisfacción o retención. Su web declara planes de ARS 14.990 y ARS 29.900 y posicionamiento mobile-first, con plan Business para equipos.

**Interpretación:** la carga inicial de equipos, adopción móvil, contratos y simplicidad son fricciones para investigar. Una reseña aislada no justifica construir una función.

**Decisión:** investigar brechas concretas de onboarding y seguimiento de contratos; mantener bloqueado el MVP. Documento: [Fricciones y reseñas](fricciones-y-resenas.md).


## 2026-11-29 — Quinta ronda: shortlist comercial con canales públicos

Se creó una shortlist de seis prospectos prioritarios y nueve prospectos secundarios, con evidencia pública de abonos preventivos, cobertura, equipos o servicios, y canales comerciales publicados cuando estaban disponibles.

Los perfiles con mejor señal pública:
- AS Clima: declara 10 técnicos y 50 clientes abonados.
- MG Zero: publica abonos preventivos, visitas programadas y canales de ventas/WhatsApp.
- ABC Refrigeración: publica frecuencia de visitas semanal, mensual o bimestral y contratos preventivos.
- Aire Rosario: comunica abonos preventivos/predictivos y archivo histórico del comportamiento mecánico.
- Refrigeración de Marco: publica abonos mensuales y bimestrales.
- Quatrini: publica cuadrillas, flota, abonos mensuales y más de 45 años de trayectoria.

**Límite:** son señales públicas de encaje, no compradores confirmados. No hubo contacto, entrevistas ni manifestaciones de interés.

Documento: [Prospectos prioritarios](prospectos-prioritarios.md).


## 2026-11-29 — Sexta ronda: contratos HVAC, fricciones de compradores y competencia argentina

**Evidencia de problema:** se encontró una publicación en r/ProHVACR de una empresa familiar de cuatro técnicos que usa Service Fusion, pero mantiene en Excel la gestión de acuerdos de mantenimiento porque el módulo no cubre sus tres niveles de contrato, facturación mensual/anual y revisiones. No quieren cambiar su CRM. Es un caso concreto de EE. UU., no evidencia local.

**Evidencia agregada:** Software Advice publica un análisis de 330 conversaciones con compradores HVAC (enero 2025–julio 2026) y reporta quejas sobre planillas paralelas, UX compleja, precios crecientes y brechas en contratos, campo, facturación y presupuestos. La muestra no es representativa de Argentina.

**Competencia argentina ampliada:** se identificaron Vektra, Intway, MTPlanner y TService, además de Ofixio, Auvo y Ordion. Vektra anuncia preventivos, stock por camioneta y avisos; Intway anuncia preventivo/correctivo, offline, stock e historial; TService ofrece licencia permanente para pymes de climatización; MTPlanner cubre CMMS y activos.

**Interpretación:** el nicho genérico de software de gestión HVAC está saturado en funciones. La única hipótesis nueva que merece más estudio es una capa de control de acuerdos que reconcilie equipos cubiertos, visitas prometidas/realizadas, pendientes y renovaciones, sin obligar a cambiar el FSM existente.

**Objeciones:** Ofixio y Auvo ya anuncian contratos y preventivos; una planilla puede bastar; no hay evidencia local de disposición a pagar. Deepsel muestra que hay un microproducto/planilla orientado a acuerdos en EE. UU., pero es una fuente con interés comercial propio.

**Decisión:** ITERAR la hipótesis, MVP bloqueado. Investigar si empresas argentinas sufren esta brecha y si pagarían por un piloto manual de conciliación de contratos antes de construir software.

**Documento:** [Fricciones de contratos y competencia argentina](fricciones-contratos-y-competencia-argentina.md).

## Registro de decisiones

| Fecha | Decisión | Estado | Evidencia / motivo |
|---|---|---|---|
| 2026-11-29 | Evaluar mantenimiento preventivo vertical | Provisional | Investigación exploratoria y análisis competitivo |
| 2026-11-29 | Empezar por refrigeración comercial/HVAC | Pendiente de validación | Hipótesis de segmento |
| 2026-11-29 | No iniciar desarrollo todavía | Activa | Falta evidencia de compradores y pagos |
| 2026-11-29 | Nombre provisional: Ronda | Provisional | No se comprobó marca ni dominio |
| 2026-11-29 | Priorizar refrigeración comercial con abonos preventivos | Hipótesis reforzada | Testimonios de propietarios y oferta pública de empresas argentinas; falta contacto directo |
| 2026-11-29 | No competir como clon de gestión HVAC | Activa | Ofixio y Auvo cubren gran parte del flujo funcional inicial |

## Historial de experimentos

| ID | Experimento | Fecha | Resultado | Decisión |
|---|---|---|---|---|
| EXP-001 | Investigación secundaria inicial | 2026-11-29 | Hipótesis de oportunidad elegida | Continuar con entrevistas |
| EXP-002 | Investigación secundaria de compradores | 2026-11-29 | Testimonios de dolor, prospectos y referencias de competencia; sin validación directa | Ampliar prospectos y buscar señales de compra |
| EXP-003 | Análisis de competencia directa | 2026-11-29 | Ofixio y Auvo se superponen fuertemente con Ronda; se amplió lista de prospectos | Buscar brecha específica antes de desarrollar |

## Registro de decisiones

| Fecha | Decisión | Estado | Evidencia / motivo |
|---|---|---|---|
| 2026-11-29 | Evaluar mantenimiento preventivo vertical | Provisional | Investigación exploratoria y análisis competitivo |
| 2026-11-29 | Empezar por refrigeración comercial/HVAC | Pendiente de validación | Hipótesis de segmento |
| 2026-11-29 | No iniciar desarrollo todavía | Activa | Falta evidencia de compradores y pagos |
| 2026-11-29 | Nombre provisional: Ronda | Provisional | No se comprobó marca ni dominio |
| 2026-11-29 | Priorizar refrigeración comercial con abonos preventivos | Hipótesis reforzada | Testimonios de propietarios y oferta pública de empresas argentinas; falta contacto directo |

## Historial de experimentos

| ID | Experimento | Fecha | Resultado | Decisión |
|---|---|---|---|---|
| EXP-001 | Investigación secundaria inicial | 2026-11-29 | Hipótesis de oportunidad elegida | Continuar con entrevistas |
| EXP-002 | Investigación secundaria de compradores | 2026-11-29 | Testimonios de dolor, prospectos y referencias de competencia; sin validación directa | Ampliar prospectos y buscar señales de compra |

## Próxima actualización

Añadir:
- Contactos identificados (sin datos sensibles en repositorio público).
- Entrevistas completadas.
- Citas textuales anonimizadas.
- Problemas recurrentes observados.
- Alternativas utilizadas.
- Compromisos de piloto y pagos.
- Cambios de precio, segmento o alcance.
- Decisiones GO / ITERAR / NO-GO.

## Convención de estados

- **Pendiente:** no iniciado.
- **En curso:** trabajo iniciado, sin evidencia suficiente para cerrarlo.
- **Bloqueado:** depende de otra decisión o recurso.
- **Hecho:** existe evidencia verificable.
- **Descartado:** decisión explícita de no continuar.


## 2026-11-29 — Séptima ronda: adopción real de software en empresas argentinas

**Hallazgo principal:** se encontraron dos empresas argentinas del sector que publican su sistema de gestión:
- Deuma confirma en su propia web que utiliza Protecnus para planificar trabajos, conservar historial, gestionar comunicación entre clientes/técnicos/supervisores y habilitar solicitudes de visitas e informes.
- SERMAX declara que Fracttal ya está operativo en sus contratos, con planificación preventiva, trazabilidad, QR e indicadores.

**Caso Deuma:** Protecnus publicó un caso comercial donde describe que Deuma trabajaba con papel, Excel e historiales dispersos antes de adoptar la plataforma. El proveedor afirma 60% menos tareas administrativas y 35% más renovaciones de contrato. Estas métricas son claims comerciales, no resultados auditados independientemente; la adopción de Protecnus sí se confirma en la web de Deuma.

**Escala y referencias:** Grupo Refri publica un contrato de mantenimiento para DIA en más de 700 tiendas, con equipo dedicado de seis técnicos y un ejecutivo de cuentas, pero no revela el software utilizado. Un aviso laboral argentino pide registrar tareas de climatización y mantenimiento en Fracttal One. Se encontraron procesos públicos de contratación estatal para mantenimiento de VRV/VRF y cámaras frigoríficas; esto valida contratación de servicios, no compra de software.

**Interpretación:** ya no es defendible decir que el sector argentino está esperando ser digitalizado. Empresas medianas/grandes ya adoptan Protecnus o Fracttal; las funciones genéricas están cubiertas. La única hipótesis de Ronda que merece continuar es un segmento más pequeño (2–10 técnicos) con abonos recurrentes y una brecha concreta en las alternativas económicas. Todavía no hay evidencia de que esa brecha exista ni de que paguen por resolverla.

**Decisión:** ITERAR; MVP bloqueado. Próximo paso: identificar empresas pequeñas con abonos y documentar su stack real, límites y proceso de conciliación de visitas/renovaciones.

**Documento:** [Séptima ronda: empresas argentinas y adopción de software](empresas-argentinas-y-adopcion-software.md).


### Ampliación de búsqueda de prospectos dentro de la séptima ronda

Se identificaron nuevos candidatos con abonos publicados:
- MG Zero: abonos preventivos de cámaras frigoríficas y refrigeración comercial/industrial; visitas programadas y prioridad ante emergencias.
- RefriFast: abonos empresariales, refrigeración comercial y más de 100 equipos instalados/mantenidos (dato autodeclarado).
- Econex: más de 100 equipos instalados/mantenidos y planes preventivos con cronograma e informes.
- Proclimes: contratos mensuales y distintos niveles de abono para comercios, oficinas, consorcios, clínicas e industrias.
- Se agregaron como candidatos por oferta pública de abonos: Service BGH, Service Goodman, Service Carrier, Service York y Climargentina.

**Calidad de señal:** estas webs demuestran oferta de mantenimiento recurrente, pero no revelan software actual, número de contratos activos ni dolor administrativo. Por tanto, no se cuentan como compradores potenciales validados.

**Actualización de shortlist:** P07 RefriFast, P08 Econex y P09 Proclimes se agregaron a [prospectos prioritarios](prospectos-prioritarios.md).


## 2026-11-29 — Octava ronda: control de acuerdos y excepciones

**Evidencia de comprador:** se amplió el análisis de testimonios públicos. En r/ProHVACR, una empresa familiar de cuatro técnicos explica que utiliza Service Fusion, pero necesita Excel para controlar niveles de acuerdos, visitas incluidas y renovaciones; no quiere cambiar su CRM ni necesita duplicar facturación. En otra discusión, una empresa que usa Service Fusion describe el problema de contactar manualmente a cada cliente para coordinar preventivos cuando crece la cartera. Un negocio de cuatro personas describe el uso de WhatsApp, calendarios, cuadernos y Excel, con datos dispersos y seguimientos omitidos.

**Competencia nueva:** se encontró UsePact, microproducto para acuerdos HVAC que publica seguimiento de acuerdos, avisos de renovación y detección de clientes sin plan; declara gratis hasta 15 acuerdos y USD 29/mes después. Su autor comentó que todavía no había logrado que la encargada de oficina exportara la lista para probarlo con datos reales. El precio no prueba ventas ni disposición de pago. Deepsel ofrece una planilla gratuita que registra acuerdo, equipos, visitas debidas/agendadas/realizadas, pagos y renovaciones. Esto refuerza que Excel/Sheets es un sustituto serio.

**Nueva hipótesis:** el trabajo más específico podría ser una bandeja de excepciones de acuerdos: clientes sin contactar, sin respuesta, visitas no coordinadas, visitas parciales, renovaciones próximas y acuerdos próximos a renovarse sin cumplir alcance. Sería una capa complementaria al FSM/facturación existente, no otro CRM completo.

**Riesgos:** Ofixio y Auvo ya anuncian contratos y preventivos; una planilla puede ser suficiente; la doble carga puede frenar adopción; no hay prueba local de dolor ni de pago; el creador de un microproducto comparable reporta fricción para conseguir datos de prueba.

**Experimento recomendado sin código:** piloto manual con datos autorizados/anonimizados: normalizar acuerdos y visitas, devolver excepciones y medir visitas recuperadas, horas ahorradas y renovaciones en riesgo. Exigir pago por un segundo ciclo para validar valor recurrente.

**Decisión:** ITERAR; MVP bloqueado. No construir un tracker genérico ni confiar en el precio anunciado de competidores como prueba de mercado.

**Documento:** [Octava ronda: control de acuerdos y excepciones](octava-ronda-control-acuerdos-y-excepciones.md).


## 2026-11-29 — Novena ronda: comparación de cinco verticales

**Trabajo realizado:** comparación de control de plagas, limpieza comercial/facility services, protección contra incendios/matafuegos, ascensores y jardinería/espacios verdes. Se revisaron productos argentinos, páginas de precios, funcionalidades, fuentes comunitarias y señales de adopción.

**Hallazgos principales:**
- Control de plagas: Emplag publica planes de ARS 59.000 promocional, ARS 147.500 y ARS 295.000; Auvo publica un flujo vertical de contratos, rutas, productos/dosis, puntos de control y certificados. La evidencia de dolor independiente es limitada; un caso de Reddit describe Excel y tareas administrativas nocturnas, pero el autor del hilo vende software y reconoce casi ningún ingreso de su producto.
- Limpieza comercial: BUCCDESS publica Clean Spot Check para check-in geolocalizado, checklists, fotos y auditoría; Liberes oClock cubre fichaje/turnos y CleanTime publica GPS, horas y ARCA. La oportunidad podría estar en cumplimiento y margen por sede, pero no se verificó disposición a pagar.
- Incendios/matafuegos: Vantik, Emplag y GEMA ya cubren historial, vencimientos, QR, inspecciones y órdenes. La competencia especializada es real; no hay espacio demostrado para un clon.
- Ascensores: Ascento publica ARS 69.000/119.000/169.000 al mes; LiftManager publica ARS 99.000; Elevar App ofrece suite vertical. La competencia funcional es muy alta.
- Jardinería: la búsqueda no produjo evidencia argentina suficiente; no se interpreta como oportunidad sino como laguna de investigación.

**Interpretación:** la categoría amplia de software de mantenimiento/servicios de campo está competida. Control de plagas tiene flujo vertical claro pero varios competidores; limpieza comercial tiene una posible brecha menos definida en control de cumplimiento/margen por sede; ascensores no debe priorizarse. Ninguna alternativa demuestra por sí misma un mercado rentable para Ronda.

**Decisión:** no elegir todavía un nuevo vertical y mantener MVP bloqueado. Próxima investigación: comparar empresas pequeñas (2–20 técnicos/operarios) de control de plagas, limpieza comercial y HVAC, identificando stack real, problema repetido y señales públicas de compra. Exigir cinco empresas con el mismo dolor, tres pilotos con datos autorizados y dos compromisos de pago antes de programar.

**Limitaciones:** investigación secundaria; no se contactó a empresas, no hay entrevistas, pilotos ni pagos confirmados. Los precios son nominales y pueden cambiar. Los claims de proveedores no se tratan como métricas auditadas.

**Documento:** [Novena ronda: comparación de cinco verticales](novena-ronda-comparacion-verticales-2026-11-29.md).


## 2026-11-29 — Décima ronda: compradores argentinos y señales de compra

**Trabajo realizado:** se identificaron canales gremiales y empresas concretas de control de plagas y limpieza comercial, se revisaron procesos públicos de contratación de servicios y se profundizó la hipótesis de cumplimiento documental/MIP.

**Hallazgos:**
- UCABA publica un directorio de asociados de control de plagas, filtrable por provincia y servicio. Entre los nombres visibles aparecen Tecnisan, BIOSERV, Vectoris, NOVO, TERMITEK, Recoleta, Pest Solutions, Abadía, ECO Fumigaciones y otros. Es una fuente de prospectos, no prueba de tamaño ni disposición a pagar.
- Tecnisan publica servicios industriales y documentación de Manejo Integrado de Plagas para auditorías; menciona planillas, cronogramas, aprobaciones de productos y hojas de seguridad.
- PROAM ofrece planes preventivos y un Monitor de Plagas por QR para reportar incidentes; el QR por sí solo no es diferencial.
- GNT publica planes mensuales/bimestrales, estaciones de cebo numeradas y certificados.
- Se encontraron licitaciones públicas de servicios de control de plagas del Hospital Cuenca Alta (apertura prevista 09/12/2026), Ministerio de Seguridad, UNM, UNNOBA y Hospital Garrahan. Validan contratación del servicio, no compra de software.
- CAELMS publica miembros de limpieza/mantenimiento; CAPL declara 30+ personas, 20+ clientes y operación multi-sede. Son señales de empresas reales, no validación de producto.
- En limpieza, la hipótesis más diferenciada sería margen por sede/contrato (horas previstas vs reales, ausencias, extras no cobrados, materiales, retrabajos), no otro sistema de fichaje o checklist.

**Decisión:** continuar priorizando control de plagas B2B con contratos recurrentes y exigencia documental; limpieza comercial queda como alternativa. MVP sigue bloqueado.

**Limitaciones:** investigación secundaria. Ninguna empresa fue contactada; no se conoce su software actual, volumen de contratos, problemas internos ni disposición de pago. Los datos de sitios corporativos son autodeclarados.

**Documento:** [Décima ronda: compradores argentinos y señales de compra](decima-ronda-compradores-argentinos-y-senales-de-compra.md).


## 2026-11-29 — Undécima ronda: evidencia operativa, auditorías y competencia ServiCentral

**Trabajo realizado:** búsqueda de fuentes primarias argentinas sobre operación, documentación y trazabilidad en control de plagas; revisión de un competidor vertical con precios públicos, un caso de implementación publicado por el proveedor, una auditoría oficial de AGCBA y un pliego de IOSFA.

**Hallazgos principales:**
- ServiCentral publica software para fumigación/control de plagas con CRM, contratos, planificación/rutas, app técnica, órdenes, documentación, portal, facturación y cobranzas. Publica planes de ARS 121.000, 191.000 y 281.000 por mes (2, 5 y 7 usuarios incluidos respectivamente); implementación cotizada aparte.
- ServiCentral publica el caso de Legion PRECO: afirma que antes utilizaba Excel, WhatsApp y papel, y que tras la implementación redujo 50% las tareas administrativas. Es un claim del proveedor; no se verificó de forma independiente.
- La auditoría de desempeño de AGCBA sobre Control de Plagas (período 2024, informe aprobado en marzo de 2026) detectó archivos dispersos, registros Excel con campos libres, datos no normalizados, problemas de fiscalización, fechas no verificables en informes de contratistas y falta de trazabilidad de reclamos e inspecciones.
- El pliego de IOSFA requiere coordinación de visitas multi-sede y entrega de órdenes firmadas, informes técnicos y facturación mensual, además de documentación de personal y seguridad.
- Una guía técnica de Argentina.gob.ar describe registros MIP de aplicación y verificación con fecha/hora, ubicación, medidas correctivas y responsable.

**Interpretación:** existe complejidad documental y operativa en el sector, pero la auditoría analiza una gestión pública y no demuestra que las empresas privadas quieran comprar software. ServiCentral ya cubre buena parte del circuito funcional, por lo que un nuevo sistema generalista sería difícil de diferenciar.

**Hipótesis a investigar:** capa de control de evidencia/excepciones para empresas con contratos multi-sede: detectar visitas vencidas o sin prueba, incidentes sin cierre, reclamos repetidos y documentación mensual incompleta, sin reemplazar el CRM/FSM existente. La hipótesis sigue débil porque los competidores ya ofrecen documentación y seguimiento.

**Decisión:** ITERAR; MVP BLOQUEADO. Investigar el stack real y los procesos manuales que sobreviven en empresas argentinas con contratos multi-sede. Exigir cinco empresas que confirmen el mismo problema, tres pilotos con datos autorizados y dos compromisos de pago.

**Documento:** [Undécima ronda: evidencia operativa, auditorías y ServiCentral](undecima-ronda-evidencia-operativa-auditorias-y-servicentral-2026-11-29.md).

**Limitaciones:** no hubo entrevistas, contacto comercial, pilotos ni pagos. Los precios pueden cambiar. Las cifras de ahorro del caso Legion PRECO son afirmaciones comerciales de ServiCentral.


## 2026-11-29 — Duodécima ronda: control documental minero y contratistas

**Trabajo realizado:** investigación de ofertas laborales recientes, plataformas de gestión documental, proveedores de servicios administrativos y software orientado a contratistas de minería/Oil & Gas. También se amplió la comparación de limpieza comercial y se revisó adopción real de software en control de plagas.

**Hallazgos principales:**
- Dos ofertas laborales recientes para Neuquén (ManpowerGroup, 22/11/2026; Halliburton, 19/11/2026) requieren control documental de personal, terceros y vehículos, carga en plataformas como Exactian, Certronic, Auditium, SICOP y Minexus, y seguimiento de documentación pendiente para habilitar ingresos.
- Exactian publica un caso de Pluspetrol con alrededor de 40.000 recursos gestionados y una problemática previa de correos/documentación dispersa. Sus métricas son claims del proveedor.
- Se identificaron competidores enfocados en el lado del contratista: DocuControl (planes publicados de US$149/299 mensuales), AptaDoc (San Juan, prueba de 45 días, precio a medida), 1registro (Oil & Gas/minería, piloto acompañado) y Documenta. Exactian es más fuerte en el lado de las operadoras; XPan, Team South y NeXus ofrecen servicios administrados.
- La posible brecha es un precontrol de habilitación por persona, vehículo, minera, contrato, puesto y fecha, preparando carpetas para distintos portales sin reemplazarlos. Ya hay competencia; no es un mercado vacío.
- En limpieza, CleanOps muestra un caso argentino de una empresa con cientos de operarios que necesitaba conocer cobertura real de puestos y reemplazos; existen productos como Liberes oClock, Clean Spot Check, CleanTime, GEO y Pulsar que cubren parte de la operación.
- En control de plagas, Protegel declara usar Emplag; Control AB declara tener software con portal, mapas e informes; SANAM publica procesos MIP detallados. La hipótesis generalista pierde atractivo por competencia y adopción existente.

**Interpretación:** el precontrol documental para pequeñas contratistas de minería/Oil & Gas es el candidato nuevo más específico. Hay trabajo administrativo recurrente y consecuencias económicas visibles (rechazo de ingreso, turno perdido o demora de cobro), pero la competencia especializada es creciente y los datos implican obligaciones fuertes de privacidad y seguridad.

**Decisión:** ITERAR; MVP BLOQUEADO. Investigar tamaño y perfil de contratistas que trabajan para varias operadoras, sistemas actuales y fricciones no resueltas. No programar ni automatizar todavía.

**Criterios de salida:** 5 contratistas confirman independientemente el mismo problema; 3 pilotos con documentación autorizada y minimizada; 2 compromisos de pago para un segundo ciclo; revisión de privacidad, seguridad y límites de responsabilidad.

**Documento:** [Duodécima ronda: control documental minero y contratistas](duodecima-ronda-control-documental-mineria-y-contratistas-2026-11-29.md).

**Limitaciones:** investigación secundaria; no se contactó a empresas ni se verificaron clientes, ventas o retención de los productos. Los avisos laborales muestran tareas demandadas, no disposición de pago. Los claims de plataformas no son auditorías independientes.


## 2026-11-29 — Decimotercera ronda: tamaño del segmento y competencia documental

**Trabajo realizado:** análisis de una encuesta sectorial de proveedores mineros, registros provinciales, empresas certificadas en Neuquén, una oferta laboral reciente de responsable documental en San Juan y las propuestas actuales de AptaDoc y 1registro.

**Hallazgos principales:**
- La encuesta nacional de proveedores mineros 2024 informa que más del 67% de las empresas encuestadas eran micro y pequeñas; con medianas tramo I, el 92%. El 80% de las empresas interesadas en proveer también eran micro y pequeñas. Servicios representó el 47% de las respuestas.
- El informe regional del Corredor Bioceánico consigna 545 inscripciones vigentes en Salta (agosto 2026) y unas 188 en Jujuy (septiembre 2026). En Neuquén, una publicación de agosto informa más de 1.000 empresas certificadas como neuquinas.
- Estos números no equivalen a contratistas activos ni a compradores potenciales; los registros incluyen personas humanas y rubros diversos.
- Una oferta laboral de una contratista minera en San Juan (10/11/2026) busca responsable de gestión documental para vencimientos, habilitaciones, personal, vehículos, F.931, ART, seguros, portales de clientes y auditorías ISO. Es una señal de trabajo humano dedicado, no de disposición a pagar por software.
- AptaDoc cubre aptitud por minera/persona/vehículo/fecha, reglas por puesto, excepciones, documentos, QR, flota y modalidad gestionada.
- 1registro cubre legajos para minería y Oil & Gas, carpetas por cliente, alertas y carga de archivos desde WhatsApp; además amplió su oferta al dossier de calidad de obra con observaciones, versiones y paquetes TOP.
- La hipótesis de “un legajo único con alertas y carpetas por cliente” ya está atendida por competidores. No se encontró una brecha funcional defendible.

**Decisión:** ITERAR; MVP BLOQUEADO. El próximo estudio debe comparar dos problemas adyacentes: dossier de calidad/cierre de obra y preauditoría documental multi-cliente para consultoras/estudios que administran varias contratistas. Buscar evidencia independiente de tareas manuales y fricciones posteriores a las herramientas actuales.

**Criterios de salida:** sin cambios: 5 empresas confirman el mismo dolor, 3 pilotos con datos autorizados y minimizados, 2 compromisos de pago por un segundo ciclo y revisión de privacidad/seguridad.

**Documento:** [Decimotercera ronda: tamaño del segmento y competencia documental](decimotercera-ronda-tamano-segmento-y-competencia-documental-2026-11-29.md).

**Limitaciones:** investigación secundaria. No hubo contactos, entrevistas, pilotos ni pagos. Los tamaños de registros no deben convertirse en TAM ni en estimaciones de ingresos. Los claims de competidores no se trataron como ventas verificadas.


## 2026-11-29 — Decimocuarta ronda: dossiers de calidad y cierre documental industrial

**Trabajo realizado:** investigación de requisitos contractuales argentinos, avisos laborales QA/QC/document control, servicios profesionales de armado/revisión de dossiers y plataformas EDMS/gestión de obra.

**Hallazgos principales:**
- La normativa/pliegos de contratación pública y documentos de proyectos de gasoductos, infraestructura ferroviaria y obra en San Juan muestran que la documentación conforme a obra, manuales, certificados de materiales, ensayos, inspecciones, trazabilidad y dossiers pueden ser requisitos formales de recepción o certificación.
- Una búsqueda de OCA Global (22/11/2026) asigna a un puesto tareas de registrar/codificar documentos, administrar transmittals, mantener master lists y armar dossiers físicos/digitales.
- Una búsqueda de Trace Group para Bahía Blanca requiere revisar ITP, matrices, certificados, protocolos, Data Books y dossiers de Mechanical Completion/turnover, además de seguir observaciones.
- SER-IND en San Juan ofrece armado y revisión de dossier/MDR para terceros por hora o proyecto, junto con servicios QA/QC y gestión con EPCM. Esto demuestra que el servicio profesional existe, pero no que haya demanda por una suscripción.
- Procore, Oracle Aconex, Calidad Cloud y otras herramientas ya cubren almacenamiento, versiones, transmittals, permisos, documentos y flujos de proyecto. Excel/SharePoint + responsable documental y consultores QA/QC son sustitutos adicionales.

**Hipótesis específica a investigar:** preauditor de integridad de dossier por contrato/proyecto que contraste índice y requisitos, detecte faltantes, versiones, firmas, fechas y referencias inconsistentes, y genere lista de observaciones/paquete ordenado. No certificaría técnicamente materiales, soldaduras, ensayos ni cumplimiento normativo; la aprobación queda en manos de profesionales responsables y del cliente.

**Segmentos a investigar primero:** talleres/fabricantes que entregan equipos a minería/O&G; contratistas de piping, montaje y mantenimiento industrial; consultoras QA/QC que producen dossiers para múltiples clientes.

**Decisión:** ITERAR; MVP BLOQUEADO. La evidencia confirma obligaciones y trabajo especializado, pero no cuantifica el dolor, las demoras, el gasto ni la disposición a pagar por software. La próxima ronda debe buscar empresas que producen dossiers repetidamente y evidencia de devoluciones, aceptación tardía, retenciones o reconstrucción documental.

**Gates:** 5 empresas confirman el mismo problema; 3 pilotos con datos autorizados y minimizados; 2 compromisos de pago por un segundo ciclo; revisión de privacidad, seguridad y responsabilidad técnica.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos ni pagos. Los pliegos prueban requisitos contractuales, no demanda de software. Los claims comerciales se trataron como autodeclaraciones.

**Documento:** [Decimocuarta ronda: dossiers de calidad y cierre documental industrial](decimocuarta-ronda-dossiers-calidad-cierre-documental-industrial-2026-11-29.md).


## 2026-11-29 — Decimoquinta ronda: fabricantes argentinos y trazabilidad de dossiers

**Trabajo realizado:** identificación de fabricantes argentinos de recipientes, tanques, piping, estructuras, skids y equipos industriales; revisión de sus sistemas de calidad publicados; mapeo de prestadores QA/QC, laboratorios, END y servicios de armado de dossiers; revisión de un aviso reciente de revisor QA/QC.

**Empresas identificadas:** MAZZEO (Olavarría), EMU (Rosario), ITT (Quilmes), TECHNIA (Campana), Servicio Ingeniería de Taller (Victoria), ECDSUR (Cipolletti), Grupo Delta Sur (Campana/Zárate/Cipolletti), Industrias Bender (Neuquén), Metallo (Armstrong), SECIN, Barchetta, TORMEC y otras. Los perfiles se basan en directorios y webs corporativas; no son prospectos contactados ni compradores confirmados.

**Hallazgos principales:**
- Los fabricantes más visibles publican ISO/ASME, manuales de calidad, trazabilidad, inspecciones y DataBooks; varios parecen tener procesos internos profesionalizados. No son el primer cliente probable de un SaaS nuevo.
- El ecosistema incluye laboratorios, inspectores, empresas END, QA/QC y consultoras que generan certificados, protocolos e informes que luego deben asociarse a equipos, materiales, juntas y entregables.
- El aviso reciente de Trace Group para Bahía Blanca pide revisar índices Data Book, ITP, certificados, protocolos, integridad/trazabilidad, dossiers de Mechanical Completion y turnover, y mantener matrices de faltantes/observaciones. Confirma trabajo humano especializado, no intención de comprar software.
- SER-IND, NoDTesting y NQA ofrecen servicios que cubren parte de la gestión documental, QA/QC y armado/revisión de dossiers. El competidor puede ser un prestador profesional, además de un EDMS o una planilla.
- La oportunidad más específica para investigar sería el control de evidencias de fabricación de terceros: certificados de materiales, WPS/PQR/WPQ, mapas de juntas, informes END, reparaciones/reensayos y asociación a pieza/lote/tag/ITP.

**Interpretación:** el segmento existe, pero las empresas grandes y certificadas ya tienen estructura y sistemas; las pequeñas podrían tener más fricción, aunque también menor presupuesto y procesos variables. No se encontró evidencia independiente suficiente de devoluciones, retenciones, horas perdidas o disposición a pagar.

**Decisión:** ITERAR; MVP BLOQUEADO. Próxima ronda: comparar tres microflujos (certificados y trazabilidad de materiales; soldadura/END; dossier final/turnover) para encontrar uno repetido, costoso y no resuelto por las herramientas actuales.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos ni pagos. Los datos de directorios y webs son autodeclarados; no se infiere stack ni dolor interno a partir de certificaciones o tamaño.

**Documento:** [Decimoquinta ronda: fabricantes argentinos y trazabilidad de dossiers](decimoquinta-ronda-fabricantes-argentinos-y-trazabilidad-dossiers-2026-11-29.md).


## 2026-11-29 — Decimosexta ronda: microflujos de trazabilidad, soldadura y END

**Trabajo realizado:** comparación de tres microflujos documentales (certificados/trazabilidad de materiales, soldadura/ensayos no destructivos y dossier final/turnover); identificación de fabricantes y prestadores argentinos que publican entregables y requisitos asociados.

**Hallazgos principales:**
- Pliegos y normativa muestran que documentación conforme a obra, manuales, pruebas y registros pueden condicionar la recepción provisoria en proyectos concretos.
- Empresas como HIMET, TECHNIA, SOIME, Indemet, Servin Ingeniería, EIT Group y AICO publican DataBooks, certificados de materiales, trazabilidad, registros de soldadura, informes END, calibraciones y/o dossiers.
- CNEA e INTI documentan servicios y obligaciones de registro/certificación para END; un procedimiento de Camuzzi exige procedimientos de ensayo aprobados y certificados de personal habilitante.
- El flujo soldadura/END tiene una estructura relacional específica: pieza/junta, material/lote, WPS/PQR, soldador, inspector, informe END, reparación/reensayo y aceptación. Un gestor de archivos genérico no necesariamente controla estas relaciones.
- No se encontró evidencia independiente suficiente de devoluciones, horas perdidas, retenciones ni disposición a pagar por software. Las webs corporativas describen capacidades, no sus fricciones internas.

**Hipótesis a profundizar:** control de integridad y trazabilidad de registros de soldadura/END para contratistas pequeños y medianos de piping, fabricación y montaje. La herramienta no aprobaría técnicamente soldaduras ni sustituiría al responsable QA/QC, al cliente ni sus portales; solo comprobaría integridad documental conforme a una matriz aprobada.

**Decisión:** ITERAR; MVP BLOQUEADO. Próxima ronda: buscar evidencia independiente de errores, duplicación, rechazos, reparaciones y trabajo manual; separar contratistas pequeños/medianos de fabricantes grandes con sistemas propios y verificar si los clientes imponen plataformas.

**Gates:** 5 empresas confirman el mismo problema; 3 pilotos con datos autorizados y minimizados; 2 compromisos de pago por un segundo ciclo; revisión de privacidad, seguridad y responsabilidad técnica.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos ni pagos. Requisitos de pliegos no prueban demanda de software; perfiles corporativos son autodeclarados. No se estimó TAM ni facturación potencial.

**Documento:** [Decimosexta ronda: microflujos de trazabilidad, soldadura y END](decimosexta-ronda-microflujos-trazabilidad-soldadura-end-2026-11-29.md).


## 2026-11-29 — Decimoséptima ronda: competencia específica en soldadura y END

**Trabajo realizado:** búsqueda de software especializado en trazabilidad de soldaduras, inspección END y dossier; revisión de precios publicados y señales laborales recientes en QA/QC argentino.

**Hallazgos principales:**
- Weld Intra (Intact Apps) ya describe un registro por soldadura que conecta planos, revisiones, procedimientos, soldadores, materiales, inspecciones, reparaciones/reensayos, mapas, archivos versionados y solicitudes/resultados END. Está en beta privada; precios anunciados para lanzamiento US$29/79/249 por mes según plan.
- e-NDICC-ERP ofrece órdenes de inspección, reportes, fotografías, trazabilidad, libros de soldadura, dossiers y aplicación móvil offline. Publica precios en pesos colombianos (COP), no argentinos.
- WeldCard también anuncia mapas, trazabilidad de materiales, informes END, no conformidades y auditoría.
- Un buyer's guide de noviembre 2026 mapea otros productos NDT internacionales; no encontró una base robusta de reseñas independientes específicas para NDT.
- Avisos recientes de Trace Group, Oilfield Production Services y Eramet confirman demanda laboral para revisar Data Books, ITP, certificados, informes END, trazabilidad, no conformidades y QA/QC. No prueban disposición a pagar por otro software.
- El Instituto Argentino de Siderurgia delimita competencias: el dictamen técnico de END corresponde a personal calificado/certificado. Un software de control documental no debe aprobar ensayos ni soldaduras.

**Interpretación:** el concepto amplio de trazabilidad de soldadura/END ya está cubierto por competidores directos. No se debe construir un clon ni iniciar MVP. Podría existir una fricción residual en captura de campo, intercambio proveedor END-contratista, revisión del cliente, cambios de plano o cierre, pero no se encontró evidencia suficiente.

**Decisión:** una ronda adicional para buscar evidencia independiente de fricciones residuales y adopción local. Si no aparece un dolor repetido, costoso y no resuelto, abandonar esta hipótesis.

**Limitaciones:** investigación secundaria; no se contactó a empresas ni proveedores; no hay compradores argentinos confirmados, entrevistas, pilotos ni ventas. Los precios son publicados por vendedores, no prueba de ventas. Los avisos laborales prueban tareas, no presupuesto.

**Documento:** [Decimoséptima ronda: competencia específica en soldadura y END](decimoseptima-ronda-competencia-soldadura-end-2026-11-29.md).


## 2026-11-29 — Decimoctava ronda: portales END e intercambio de informes

**Trabajo realizado:** revisión de portales de informes y trazabilidad publicados por laboratorios/proveedores argentinos de END y servicios industriales; análisis de pliego ENERFE y oferta laboral QA/QC para identificar consecuencias contractuales y tareas de consolidación.

**Hallazgos principales:**
- CAEFE Connect/NDT Suite organiza informes por cliente, proyecto y activo, con búsquedas, versiones, permisos, trazabilidad, vencimientos y métricas.
- Pro Tools Solutions publica portal de clientes con informes firmados, estados e historial por pozo/yacimiento; también NFC para trazabilidad de herramientas.
- Gamma END ofrece descarga de informes para clientes; SP Inspecciones ofrece verificación/descarga mediante QR y clave; Erloma publica seguimiento de órdenes y documentación. Waiki Service Ops ofrece trazabilidad, custodia, mediciones, informes, firma y portal de cliente sobre Odoo.
- Por lo tanto, la idea de que los proveedores END argentinos carecen de portales o trazabilidad no es defendible como generalización.
- El pliego ENERFE (Plan de Gasoductos para el Desarrollo, Santa Fe, 2024) requiere certificados de materiales, pruebas, inspecciones, END y mapas de soldadura para respaldar certificaciones. No certifica trabajos hasta recibir toda la documentación; prevé pago dentro de 60 días corridos desde la aprobación completa. Es evidencia de consecuencia contractual en ese proyecto, no frecuencia sectorial de demoras.
- Una oferta reciente de revisión QA/QC para Bahía Blanca requiere consolidar observaciones, respuestas, matrices de faltantes, certificados, protocolos y Data Books, usando Excel/Word/PDF/EDMS.
- Un trabajo académico INTI/UNSAM de 2019 describe el proceso comercial y documental de una pequeña empresa END, pero es histórico y de un solo caso.

**Hipótesis residual:** preauditoría multi-proveedor de entregables de calidad desde el lado del contratista: consolidar archivos provenientes de varios laboratorios/inspectores, relacionarlos con activos/juntas/lotes/paquetes y cotejarlos contra el índice contractual. La existencia de portales individuales no demuestra que el contratista tenga una vista unificada; tampoco demuestra que la necesite o pague por ella.

**Decisión:** ITERAR una última ronda específica para comprobar frecuencia, costo y limitaciones de las herramientas actuales en el flujo multi-proveedor. Si no aparece evidencia independiente, abandonar la línea industrial documental y reasignar la investigación.

**Limitaciones:** investigación secundaria; no se contactó a empresas ni se verificaron ventas/adopción de los portales. Los claims son autodeclarados. El pliego ENERFE es un caso contractual particular; no se generaliza a toda la industria. Sin entrevistas, pilotos ni pagos.

**Documento:** [Decimoctava ronda: portales END e intercambio de informes](decimoctava-ronda-portales-end-intercambio-informes-cierre-documental-2026-11-29.md).


## 2026-11-29 — Decimonovena ronda: comprobar el flujo multi-proveedor END

**Trabajo realizado:** revisión de pliegos de GNEA, ENERFE/Litoral Gas y ECOGAS; casos públicos de END en obras argentinas; capacidades de laboratorios y prestadores.

**Hallazgos principales:**
- Los pliegos confirman que los contratistas deben entregar informes END, certificados, mapas de soldadura y otros registros, y que la inspección revisa documentación emitida por proveedores.
- El pliego ENERFE/Litoral Gas 2025 establece que el contratista contrate equipos radiográficos y operadores, y entregue permisos, certificaciones, informes y placas clasificadas.
- El caso del Gasoducto Néstor Kirchner identifica a ENOD como responsable de END y registra 45.378 soldaduras radiografiadas por sus operarios. Esto muestra que una obra de gran escala puede concentrar el trabajo en un proveedor.
- Se identificaron capacidades propias en proveedores como INFA y servicios técnicos del INTI; existe un ecosistema de prestadores, pero no prueba que varios intervengan en cada obra.
- No se encontró evidencia independiente de que contratistas argentinos concilien rutinariamente informes de varios laboratorios/portales, de costos atribuibles a esa tarea, de rechazos por fragmentación ni de disposición a pagar por un agregador.

**Decisión:** NO-GO provisional para construir un agregador/preauditor multi-proveedor END. La línea industrial documental queda en pausa/candidata a descarte. La obligación documental es real, pero la oportunidad de software no está demostrada.

**Próximo paso:** dejar de profundizar esta microhipótesis y volver a comparar sectores con señales más directas de dolor y compradores. No programar, automatizar ni contactar empresas sin autorización explícita.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos ni pagos. La ausencia de testimonios públicos no demuestra inexistencia del problema, pero sí insuficiencia de evidencia para invertir en un MVP.

**Documento:** [Decimonovena ronda: evidencia del flujo multi-proveedor END](decimonovena-ronda-multiproveedor-end-y-validacion-del-dolor-2026-11-29.md).


## 2026-11-29 — Vigésima ronda: comparación de limpieza, estudios contables y consorcios

**Trabajo realizado:** comparación de señales de dolor, compradores y competencia en tres sectores argentinos; revisión de auditorías públicas de servicios de limpieza, lanzamiento de automatización contable de ONVIO y evidencia de quejas/competencia en consorcios.

**Hallazgos principales:**
- Auditoría del Instituto Nacional del Agua (INA) 4/2024: no había un sistema estandarizado entre sedes para controlar asistencia, prestación, cumplimiento normativo y registro de operarios; recomendó registro sistematizado y controles diarios homogéneos.
- Auditoría AFIP CGR 13/2024: encontró criterios disímiles para controlar la ejecución de servicios de limpieza; 27,82% de pagos del ejercicio auditado se efectuó bajo Legítimo Abono; recomendó metodología uniforme para conformidad.
- Auditoría AFIP CGR 25/2020: documentó deficiencias de asistencia y registros incompletos/inconsistentes; el control de limpieza es crítico por su componente intensivo en recursos humanos.
- Limpieza presenta una brecha potencial en la conformidad contractual por sede/turno, pero las auditorías son del lado del cliente público. No prueban que prestadores privados pagarían por software. CleanOps, Liberes oClock, CleanTime, GEO y Pulsar ya compiten en operación/supervisión.
- ONVIO lanzó en febrero de 2026 procesos automáticos multiempresa para estudios contables; Thomson Reuters comunicó cerca de 20.000 usuarios en Argentina. Es señal de demanda por productividad, pero también de un incumbente fuerte y de competidores locales.
- Consorcios muestra quejas por transparencia/rendición y comunicación, pero hay al menos 13 sistemas argentinos y el usuario afectado no siempre es el comprador.

**Decisión:** limpieza tercerizada queda como candidata para una última ronda de investigación secundaria. Estudios contables y consorcios no se priorizan. La pregunta de salida es si empresas privadas medianas de limpieza sufren costos/penalizaciones/horas administrativas por demostrar cobertura y conformidad frente a clientes corporativos, y si las herramientas actuales dejan una brecha concreta.

**Limitaciones:** investigación secundaria. Las auditorías públicas no se extrapolan automáticamente al sector privado; las afirmaciones de proveedores no son resultados independientes; no hubo entrevistas, pilotos ni pagos. No se estimó TAM ni facturación.

**Documento:** [Vigésima ronda: comparación de limpieza, estudios contables y consorcios](vigesima-ronda-comparacion-limpieza-contable-consorcios-2026-11-29.md).


## 2026-11-29 — Vigésima primera ronda: RMA, garantías y devoluciones B2B

**Trabajo realizado:** revisión de procesos RMA publicados por mayoristas/importadores argentinos, ofertas laborales de posventa, normativa de garantía y competencia especializada.

**Hallazgos principales:**
- Mayoristas como ELIT, Ashir Tech y Solution Box publican circuitos RMA con formularios, datos de cliente/factura/serie, autorización previa, diagnóstico y eventual reemplazo o nota de crédito.
- New CIC, Integrados Argentinos, VT Argentina y otros publican pasos, plazos y condiciones de recepción/inspección. Esto confirma que el proceso es real y estructurado, no que sea insatisfactorio.
- Avisos de OMODA & JAECOO, un autopartista de Río Cuarto, una importadora de electrónica y CORESA describen trabajo dedicado a garantías, reclamos, devoluciones, coordinación con fabricantes, indicadores y conciliaciones.
- La Ley 24.240 establece responsabilidad solidaria de productores, importadores, distribuidores y vendedores respecto de la garantía legal; esto crea obligaciones, pero no valida demanda por software adicional.
- Competencia directa importante: Ciberbrain (especialista histórico en postventa y red de servicios), RODAS (redes de concesionarios/talleres/importadores), Flexxus (RMA y reparaciones integrados a ERP), DARPA ERP (RMA clientes/proveedores) y SIVEC (concesionarias/garantías).
- También existen portales propios, ERP, planillas, correo y sistemas de taller como sustitutos.
- No se encontró evidencia independiente de pérdidas cuantificadas, casos RMA extraviados, rechazos por documentación, capital inmovilizado atribuible a sistemas deficientes, fragmentación multi-marca no resuelta ni intención de compra de una herramienta nueva.

**Decisión:** NO-GO provisional para un SaaS genérico de RMA/garantías/devoluciones B2B. El proceso tiene complejidad y compradores identificables, pero la competencia cubre gran parte del flujo y no apareció una brecha diferenciada con evidencia suficiente.

**Próximo paso:** abandonar por ahora la vertical RMA genérica y comparar otra familia de problemas B2B con evidencia más directa de pérdida económica, recurrencia y comprador con presupuesto. MVP continúa bloqueado.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos ni pagos. Las webs de proveedores prueban oferta publicada, no adopción o satisfacción. Los avisos prueban tareas/puestos, no presupuesto de software. No se estimó TAM ni MRR.

**Documento:** [Vigésima primera ronda: RMA, garantías y devoluciones B2B](vigesimosegunda-ronda-rma-garantias-devoluciones-b2b-argentina-2026-11-29.md).


## 2026-11-29 — Vigésima segunda ronda: conciliación de cuentas corrientes y cobranzas B2B

**Trabajo realizado:** revisión de avisos laborales argentinos, un caso académico cualitativo de una distribuidora, instrucciones de imputación de pagos y oferta de ERP para mayoristas/distribuidoras.

**Hallazgos principales:**
- Avisos de Humanset para una distribuidora, Bunge y ManpowerGroup describen conciliación de cuentas corrientes, aplicación de cobranzas, órdenes de pago, retenciones, descuentos por faltantes/roturas/devoluciones, diferencias de precio y coordinación con ventas/facturación.
- Un trabajo académico de UFLO incluye una entrevista a una distribuidora que recibe planillas Excel diarias de vendedores junto con efectivo/cheques, verifica los montos y luego imputa pagos en su sistema; menciona pagos parciales. Es un caso puntual, no una muestra representativa.
- Instrucciones de cuenta corriente publicadas por Iturria piden detallar facturas canceladas, descuentos, devoluciones y pagos a cuenta para que ambas partes concilien con la misma imputación.
- Sistema VS, Manager2, Jazz Gestión, Paikan, Yavu ERP, ALAMO y CONTABILIS publican funciones de cuentas corrientes, cobranzas, imputación, conciliación y/o circuitos integrados para distribuidoras y mayoristas.
- El microproblema potencial restante serían las excepciones complejas originadas por la contraparte: retenciones, descuentos, devoluciones, pagos parciales, transferencias de terceros y órdenes de pago incompletas. El aviso de Manpower confirma tareas relacionadas, pero no su coste, volumen ni insatisfacción con el ERP.

**Decisión:** NO-GO provisional para un SaaS genérico de conciliación de cuentas corrientes/cobranzas B2B. El trabajo existe, pero la oferta local cubre el flujo básico y no se demostró una brecha defendible, daño económico cuantificado ni voluntad de pago por una capa adicional.

**Próximo paso:** cambiar de familia de problemas y buscar procesos con consecuencias económicas observables, comprador claro y menor cobertura por incumbentes. No programar ni iniciar MVP.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, acceso a datos privados, clientes ni pagos. Avisos laborales prueban tareas, no presupuesto ni insatisfacción. Páginas comerciales prueban oferta publicada, no adopción o satisfacción. No se estimó TAM ni MRR.

**Documento:** [Vigésima segunda ronda: conciliación de cuentas corrientes y cobranzas B2B](vigesimotercera-ronda-conciliacion-cuentas-corrientes-cobranzas-b2b-argentina-2026-11-29.md).


## 2026-11-29 — Vigésima tercera ronda: control de liquidaciones, pesajes y mermas de granos

**Trabajo realizado:** revisión de guías de control para productores, normativa y estándares de calidad de granos, oferta de auditoría independiente de liquidaciones y competencia de software vertical para acopios.

**Hallazgos principales:**
- La Sociedad Rural de Rosario recomienda controlar pesajes de destino, calidad por camión, acondicionamiento, mermas, fletes, precio y liquidación final; enumera diferencias entre balanzas y pérdidas de transporte, calidad y acondicionamiento.
- Una nota de El Economista plantea que las diferencias entre precio vendido, liquidado y cobrado pueden pasar inadvertidas durante la cosecha y recomienda revisar kilos, humedad, mermas, fletes, comisiones, almacenaje y gastos.
- Las normas de la Cámara Arbitral de Cereales/BCR y la Resolución 1075/1994 establecen tolerancias, bonificaciones, rebajas, fórmulas y métodos de muestreo específicos por cultivo. El control requiere aplicar la norma y el contrato correcto, no una regla universal.
- SRI ofrece públicamente auditar LPG/1116A, cartas de porte, contratos, certificados de calidad y depósito para detectar mermas, diferencias de peso, fletes y comisiones; cobra un porcentaje sólo sobre dinero recuperado. Es señal de oferta comercial directa, pero no se verificaron clientes, recuperos ni resultados independientes.
- Agrolify, Mantis, Physis, America GIS/AGIS, X-AGRO, Arballon+ y Nodo Granos publican soluciones verticales que cubren partes amplias o el circuito completo de acopio: balanza, calidad, mermas, contratos, certificaciones, liquidaciones, cuentas corrientes y portales.
- La normativa de ARCA estructura las certificaciones y liquidaciones oficiales, pero no demuestra demanda por una capa adicional.

**Decisión:** NO-GO para crear otro ERP de acopios o sistema genérico de liquidaciones. Mantener como hipótesis una herramienta independiente de auditoría preventiva para productores, sin autorizar desarrollo. La oportunidad es más concreta que otras investigadas, pero ya existe al menos un servicio especializado (SRI) y no hay evidencia independiente de frecuencia, recuperos, adopción ni disposición a pagar por software.

**Próximo paso:** investigar la oferta de auditoría independiente: SRI y posibles competidores/asesores; buscar casos verificables, metodología, resultados y si la revisión se puede estandarizar con documentos y reglas o requiere criterio experto caso por caso. No contactar a nadie ni iniciar MVP sin autorización.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a documentos privados. Guías y normas prueban relevancia de controles, no frecuencia estadística de errores. Webs comerciales prueban oferta publicada, no resultados independientes. No se estimó TAM, MRR ni montos recuperables.

**Documento:** [Vigésima tercera ronda: control de liquidaciones, pesajes y mermas de granos](vigesimocuarta-ronda-control-liquidaciones-pesajes-mermas-granos-argentina-2026-11-29.md).

## 2026-11-29 — Vigésima cuarta ronda: auditoría independiente de liquidaciones de granos, competencia y validación

**Trabajo realizado:** revisión de la oferta pública de SRI, servicios profesionales de AZ Group y Globaltecnos, capacitación de Lazos Comerciales/Agroeducación, herramientas técnicas de cámaras arbitrales, fuentes sectoriales sobre controles del productor y documentación oficial de ARCA.

**Hallazgos principales:**
- SRI publica auditoría de LPG/1116A, cartas de porte, contratos, certificados de calidad y depósito; declara un modelo success-fee sobre recuperos y ofrece auditar gratis cinco liquidaciones.
- La web principal de SRI anuncia más de 10.000 camiones auditados y USD 5,40 de recupero por tonelada. Son afirmaciones propias: no se encontraron casos independientes, clientes identificables, período/metodología de cálculo, tasa de éxito ni resultados verificables. Tampoco se pudo verificar equipo, CUIT, referencias o disponibilidad real de la app anunciada.
- AZ Group lista expresamente auditoría de liquidaciones de granos dentro de Administración y Finanzas y dicta talleres de control.
- Globaltecnos ofrece auditoría de liquidaciones de granos y carne, además de auditorías de cultivos, compras/ventas y procesos administrativos.
- Lazos Comerciales y Agroeducación comercializan capacitación sobre liquidaciones parciales/finales, deducciones, retenciones, cobranzas y cierres de campaña. No se confirmó que vendan auditorías individuales.
- BCR/Cámara Arbitral y Bolsa de Cereales de Córdoba ofrecen calculadoras de liquidación y mermas. Las normas oficiales definen tolerancias por cultivo. Una calculadora aislada no sería una diferenciación defendible.
- La Sociedad Rural de Rosario y publicaciones sectoriales describen controles necesarios sobre kilos, calidad, mermas, fletes, comisiones y cobros. Esto respalda relevancia del control, pero no demuestra frecuencia estadística de errores ni compra de auditorías.
- Una primera parte del flujo puede estructurarse mediante conciliación documental y reglas; las excepciones contractuales, calidad controvertida y reclamos requieren interpretación experta. No se probó homogeneidad documental suficiente para automatizar el circuito.
- ARCA permite al productor visualizar certificaciones primarias mediante el servicio fiscal; los web services exigen autenticación y CUIT habilitados. No debe asumirse acceso automático de terceros a documentos de un productor. Una prueba manual necesitaría archivos entregados voluntariamente y autorización.

**Decisión:** NO-GO para desarrollar un SaaS de auditoría de liquidaciones ahora. Mantener en observación una prestación profesional asistida por herramientas, pero tampoco considerarla negocio validado. La competencia de SRI, AZ Group y Globaltecnos muestra que el control ya se ofrece como servicio; no se probó una brecha comercial, recurrencia ni voluntad de pago por software adicional.

**Próximo paso:** cambiar de familia de problemas y buscar oportunidades con señales más directas de compradores, pérdidas económicas observables y menor cobertura competitiva. No programar, automatizar ni contactar empresas sin autorización explícita.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a documentos privados. Las cifras de SRI son claims propios; las páginas de proveedores prueban oferta publicada, no desempeño. Cursos prueban que el conocimiento se comercializa, no que exista demanda por auditoría externa. No se estimó TAM, MRR, ahorro ni recuperos.

**Documento:** [Vigésima cuarta ronda: auditoría independiente de liquidaciones, competencia y validación](vigesimoquinta-ronda-auditoria-liquidaciones-granos-competencia-validacion-2026-11-29.md).


## 2026-11-29 — Vigésima quinta ronda: gestión de turnos, patios y esperas de camiones

**Trabajo realizado:** revisión de normativa STOP, fuentes oficiales y sectoriales sobre demoras, casos portuarios y de centros de distribución, soluciones YMS/Dock Scheduling argentinas y testimonios comerciales publicados.

**Hallazgos principales:**
- La Resolución 25-E/2017 reconoce que la asignación de cupos portuarios era difícil de controlar y generaba conflictos y demoras; considera improductivo el tiempo de espera de los camiones y su impacto en costos y ganancias.
- Argentina.gob.ar informa que, antes de STOP, entre 15% y 20% de los camiones arribaban sin turno y podían esperar hasta tres días; la implementación redujo tiempos de espera en terminales. Esto confirma el dolor portuario y también que una intervención sistémica ya existe.
- CFI, CATAC, CDA, CEDOL y un trabajo académico de UTDT aportan evidencia sobre inmovilización, costos de oportunidad, inasistencias, demoras y tiempos de descarga. Los casos no deben extrapolarse a todas las instalaciones ni prueban cuánto pagaría una empresa por software.
- EasyDocking publica Dock Scheduling, YMS, check-in, QR, asignación de muelles, WhatsApp/SMS, documentación, métricas, multipredio e integraciones; además presenta un caso de Arglog SAS.
- MMCALL publica gestión de playas con etapas, pagers, reportes de espera y tiempos de operación. Silcar ofrece YMS integrado con WMS y POD. AGD mantiene una aplicación propia para turnos de camiones. STOP cubre parte del ámbito agroportuario.
- Se exploraron posibles brechas de conciliación de estadías, interoperabilidad, inasistencias, documentación previa y benchmarking. No se encontró evidencia independiente suficiente de que esas brechas sean frecuentes, costosas y no resueltas por los proveedores existentes.

**Decisión:** NO-GO provisional para un SaaS genérico de turnos, dock scheduling o YMS. El problema es real, pero la competencia local cubre el flujo principal y no se identificó una brecha defendible ni disposición a pagar por una capa adicional.

**Próximo paso:** cambiar de familia de problemas. Buscar sectores no explorados con pérdidas económicas verificables, comprador privado identificable y una brecha competitiva concreta. No desarrollar ni contactar empresas.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a datos privados. Los testimonios y claims de proveedores no son auditorías independientes. No se estimó TAM, MRR ni ROI.

**Documento:** [Vigésima quinta ronda: gestión de turnos, patios y esperas de camiones](vigesimosexta-ronda-gestion-turnos-patios-espera-camiones-argentina-2026-11-29.md).


## 2026-11-29 — Vigésima sexta ronda: RINE, cumplimiento ambiental y valorización de residuos industriales

**Trabajo realizado:** revisión de la Resolución 60/2026 y 181/2026 de PBA, páginas e instructivos oficiales, sistemas públicos de manifiestos, oferta de consultoras ambientales, plataformas de reciclaje industrial y guía nacional de simbiosis industrial.

**Hallazgos principales:**
- La Resolución 60/2026 creó el régimen de Residuos Industriales No Especiales (RINE) en PBA, vigente desde el 15/07/2026. Alcanza a establecimientos industriales bonaerenses que generan residuos no incluidos en regímenes especiales, patogénicos o urbanos.
- El régimen requiere inscripción de generadores, declaraciones juradas y acreditación de gestión mediante certificados de tratamiento, valorización o disposición final. La Resolución 181/2026 complementa el régimen para residuos espejo y uso de RINE como insumo de otro proceso.
- PBA publica registros, instructivos y sistemas digitales; el régimen articula información con el Legajo Único Electrónico. SIMEL y el catálogo de software público muestran que manifiestos y trazabilidad ya tienen infraestructura estatal en otros regímenes.
- HIDECA y EQS Solutions comercializan servicios específicos de RINE que incluyen clasificación, inscripción, DDJJ, control de operadores, manifiestos, certificados y seguimiento. Consa ofrece gestión de inscripción/renovación de residuos industriales no especiales; Econsult ofrece asesoramiento ambiental y boletín normativo.
- La gestión por tonelada, la clasificación incorrecta y la valorización pueden tener impacto económico, pero no se hallaron estudios independientes que cuantifiquen pérdidas, errores, ahorros o disposición a pagar por software.
- La valorización/simbiosis industrial puede reducir costos cuando hay suficiente volumen y valor y la logística es viable; la guía nacional advierte barreras legales, técnicas, culturales y de confianza.
- Scrapy Industrial y MetalHub ya ofrecen plataformas de compraventa de materiales reciclables; Reaquila opera en gestión amplia de residuos y economía circular. No se identificó espacio para otro marketplace genérico.

**Decisión:** NO-GO provisional para un SaaS genérico RINE/trazabilidad o marketplace de residuos. La nueva obligación crea trabajo, pero el Estado ofrece sistemas y las consultoras ya comercializan servicios. Mantener como hipótesis no validada un gestor multi-planta o para consultoras, solo si se demuestra que hay fragmentación real que los sistemas oficiales no resuelven.

**Próximo paso:** cambiar de sector en la siguiente ronda, salvo que aparezca evidencia nueva de dolor multi-planta. Buscar pérdidas económicas verificables, comprador privado y brecha competitiva concreta.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a documentos privados. No se estimó TAM, MRR, ahorro ni ROI.

**Documento:** [Vigésima sexta ronda: RINE, cumplimiento ambiental y valorización de residuos industriales](vigesimoseptima-ronda-rine-cumplimiento-y-valorizacion-residuos-industriales-argentina-2026-11-29.md).

## 2026-11-29 — Vigésima séptima ronda: control de compras y discrepancias entre pedido, recepción y factura

**Trabajo realizado:** revisión de avisos laborales argentinos de Compras y Cuentas a Pagar, normativa ARCA sobre remitos y recepción, casos comerciales de conciliación de facturas y oferta de ERP/AP automation local.

**Hallazgos principales:**
- Avisos de Grupo Emepa, Farmacias Central Oeste, Sebigus SRL, una empresa industrial de Jáuregui/Luján y Manage Resources describen tareas de órdenes de compra, cotizaciones, control de facturas y remitos, conciliación de proveedores, diferencias y reclamos. Esto confirma trabajo humano en el proceso, no que sea ineficiente ni que exista presupuesto para software adicional.
- La RG 1415 actualizada de ARCA, modificada por RG 5678/2025, establece documentación del traslado/entrega y contempla la conformidad de recepción para remitos digitales. Es contexto normativo, no prueba de demanda por una solución independiente.
- FOMO Labs publica un caso de una planta alimenticia con 120 personas y 1.800 facturas mensuales: afirma haber detectado 94 facturas con diferencias por $11,8 millones en un mes, incluyendo diferencias de precio/cantidad y duplicados. Es un caso del propio proveedor, sin verificación independiente del cliente, datos o recuperos; no se extrapola.
- Flexxus, Tango, Abacus y Corvus publican circuitos de compras, órdenes, recepción, factura y proveedores, incluyendo cotejo de tres vías en varios casos.
- Opei, FEX/Penta & Uno, SMARTFACTU y Anexa ofrecen automatización documental, lectura de facturas y/o conciliación contra órdenes y remitos. La capa de excepciones también tiene competencia especializada.
- Mercado Libre publica un flujo propio para comparar oferta, orden y factura y bloquear el pago cuando hay diferencias, señal de que ciertos ecosistemas verticales ya resuelven el problema dentro de su plataforma.
- No se halló evidencia independiente de una brecha persistente entre ERP y documentos externos, frecuencia de discrepancias en un segmento concreto, pérdidas típicas, recuperación real ni voluntad de pago por una capa adicional.

**Decisión:** NO-GO para un SaaS genérico de compras, órdenes de compra, proveedores o conciliación de tres vías. Mantener sin aprobar la hipótesis de una auditoría transversal de excepciones para empresas medianas con múltiples sistemas/depósitos y alto volumen documental; la competencia existente ya ofrece funciones muy cercanas.

**Próximo paso:** cambiar nuevamente de familia de problemas en la Ronda 28. No programar, automatizar ni contactar empresas. Solo reabrir compras si aparece evidencia independiente de una brecha que los ERPs y proveedores de AP automation no cubren.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a documentos privados. Los avisos laborales prueban tareas, no ineficiencia o presupuesto. Los casos de proveedores son claims comerciales, no auditorías independientes. No se estimó TAM, MRR, ROI, ahorro ni recuperos.

**Documento:** [Vigésima séptima ronda: control de compras y discrepancias entre pedido, recepción y factura](vigesimoctava-ronda-control-compras-discrepancias-facturas-proveedores-argentina-2026-11-29.md).

## 2026-11-29 — Vigésima octava ronda: auditoría de gasto en telecomunicaciones, cloud y SaaS

**Trabajo realizado:** revisión de avisos laborales argentinos de telecomunicaciones y FinOps, trámites ENACOM por errores de facturación, proveedores TEM (Nexserver y Aforar), proveedores de SAM/licenciamiento y oferta FinOps/cloud (Cloudbeach).

**Hallazgos principales:**
- Avisos de Qservices, SONDA y Link Solution describen administración de enlaces, líneas móviles, facturas de más de diez carriers, contratos, inventarios, consumos, facturación y gastos IT. Avisos de Manpower, Prex y Urbetrack describen roles FinOps para AWS/Azure/GCP, presupuestos, forecast, etiquetado, control de consumo y optimización cloud.
- ENACOM mantiene trámites por cargos mal facturados en telefonía fija y móvil, pero son procedimientos generales y no cuantifican errores o pérdidas en flotas corporativas.
- Nexserver ofrece auditoría inicial sin costo si no encuentra desvíos y servicio gestionado mensual: recolección de facturas, validación contra contratos/inventario, reclamos a carriers, seguimiento de altas/bajas, inventario, centros de costo y reportes. Publica 25 años de actividad y casos/recuperos, pero son cifras y claims del propio proveedor, no verificados independientemente.
- Aforar ofrece TEM gestionado regional, con facturas, contratos, inventario, optimización y equipo dedicado; declara más de 60 empresas LATAM y 23 años de operación. También incluye licencias SaaS/Microsoft/cloud. Sus métricas de desperdicio y clientes son claims propios.
- Cloudbeach ofrece FinOps y Horizon para cloud, SaaS e IA/Shadow AI; declara más de 150 clientes activos y 28% de ahorro promedio cloud, cifras no auditadas independientemente.
- Consultores en IT publica servicios SAM, auditoría de software legal, inventario, metering y optimización cloud; Software.com.ar ofrece consultoría de licenciamiento.
- La competencia cubre tanto software como servicio gestionado y ejecución de reclamos. No se encontró evidencia de un segmento argentino desatendido ni de disposición a pagar por una herramienta adicional.

**Decisión:** NO-GO para SaaS genérico TEM, auditoría de facturas, inventario de líneas, gestión de licencias SaaS, dashboard FinOps o control genérico de Shadow AI. Mantener solo como hipótesis no aprobada un nicho vertical concreto si aparece evidencia independiente de que los proveedores existentes no lo atienden.

**Próximo paso:** cambiar nuevamente de familia de problemas en Ronda 29. Buscar un servicio profesional recurrente, obligación costosa o pérdida económica verificable con comprador identificable y menor cobertura de proveedores.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a facturas privadas. Los porcentajes de ahorro, cantidad de clientes, años de operación y montos recuperados son claims comerciales. Los avisos laborales prueban tareas, no pérdidas o intención de compra. No se estimó TAM, MRR, ROI ni ahorro.

**Documento:** [Vigésima octava ronda: auditoría de gasto en telecomunicaciones, cloud y SaaS](vigesimonovena-ronda-auditoria-gasto-telecom-cloud-saas-argentina-2026-11-29.md).


## 2026-11-29 — Vigésima novena ronda: inspecciones, certificaciones y mantenimiento periódico

**Trabajo realizado:** comparación de ascensores/elevadores, extintores e instalaciones fijas contra incendio, y calderas/aparatos sometidos a presión. Revisión de normativa oficial, sistemas digitales públicos, licitaciones y oferta privada de software/servicios.

**Hallazgos principales:**
- CABA integra elevadores, instalaciones fijas contra incendio y artefactos térmicos en un sistema oficial de conservación edilicia. Los libros digitales, informes de profesionales, asignación de empresas y registros de visitas ya forman parte del circuito oficial.
- Ascensores: las conservadoras tienen permiso anual y deben mantener los libros digitales al día. Elevar App y Ascento ofrecen software vertical con agenda, equipos, técnicos, remitos, QR, informes y facturación. Ascento publica planes desde ARS 69.000/mes en la consulta realizada; precio comercial sujeto a cambios.
- Extintores: CABA fija vigencia anual de recarga y control conjunto. Se encontraron licitaciones públicas concretas de 2025/2026. SIGEX y GEMA ofrecen software especializado; Isomat y otros prestadores declaran sistemas propios para vencimientos y trazabilidad.
- Calderas/ASP: INTI reconoce la necesidad de inspección y certificación, pero el marco es provincial. PBA tiene Resolución 231/96 y sistema digital de declaraciones juradas. IAS y prestadores privados publican inspección, ensayos y renovación de habilitación.
- La evidencia demuestra obligaciones, oferta de servicios y competencia. No demuestra pérdidas independientes por vencimientos omitidos, errores administrativos, retrasos ni insatisfacción con los sistemas actuales.

**Decisión:** NO-GO para un SaaS horizontal de inspecciones periódicas y NO-GO para un producto genérico en cada una de las tres familias. CABA ya tiene sistema oficial; ascensores y extintores tienen software privado vertical; ASP tiene sistemas provinciales y prestadores especializados. No se identificó brecha defendible ni disposición a pagar no cubierta.

**Próximo paso:** Ronda 30 debe cambiar de dominio. Buscar pérdidas económicas observables en fuentes independientes, comprador privado identificable y menor cobertura competitiva. No reabrir inspección/mantenimiento genérico sin evidencia nueva.

**Limitaciones:** investigación secundaria. No hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a datos privados. Licitaciones prueban contratación pública, no demanda privada general. Precios, clientes y beneficios publicados por proveedores son claims comerciales. No se estimó TAM, MRR, ahorro ni ROI.

**Documento:** [Vigésima novena ronda: inspecciones, certificaciones y mantenimiento periódico](vigesimanovena-ronda-inspecciones-certificaciones-mantenimiento-periodico-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima ronda: calidad de datos maestros y catálogos

**Trabajo realizado:** revisión de DATA.COD/GDSN de GS1 Argentina, documentación de E-Way, preguntas frecuentes GS1/ARCA, avisos laborales argentinos de administración de maestros SAP, requisitos de facturación de Mercado Libre, documentación de errores de catálogo y estudio FMG 2026.

**Hallazgos principales:**
- GS1 DATA.COD informa más de 700 empresas y 150.000 productos, con publicación centralizada, privacidad, datos logísticos/comerciales y sincronización entre suscriptores. Es competencia directa para un catálogo B2B genérico.
- GS1 documenta tareas de actualización masiva de productos y validación de atributos como descripción, marca, contenido neto y unidad de medida.
- Material histórico de GS1 reportó desalineaciones importantes entre bases de cadenas y catálogo, pero es antiguo y no debe tratarse como tasa vigente.
- Avisos de Biogénesis Bagó, MSP Consultora y Yuhmak describen roles reales de datos maestros, limpieza de duplicados, GTIN, unidades, fichas técnicas, completitud y validación para ERP/WMS/TMS. Prueban trabajo especializado, no disposición a pagar por software adicional.
- Mercado Libre exige coincidencia entre factura, orden y oferta, con GTIN y unidades/precios consistentes; las diferencias pueden demorar pagos. Esto es evidencia de reglas de un canal, no de una brecha de mercado independiente.
- El estudio FMG 2026 midió 355.403 observaciones y registró 7,22% de faltantes. No atribuye ese resultado a errores de catálogo; no debe usarse como TAM ni como prueba de pérdidas por datos maestros.
- ERP/WMS, PIM/MDM, portales de marketplaces y procedimientos Excel constituyen sustitutos adicionales.

**Decisión:** NO-GO para SaaS genérico de calidad de datos maestros, catálogo B2B, sincronización SKU/GTIN o PIM liviano. GS1 DATA.COD/GDSN ya cubre el intercambio central de datos de productos en retail; ERP/WMS y PIM/MDM cubren gobierno y gestión interna. No se encontró un segmento desatendido, pérdidas atribuibles con precisión ni disposición a pagar.

**Hipótesis residual:** saneamiento de catálogos para un distribuidor multicanal concreto que no pueda resolver el problema con su ERP/PIM ni DATA.COD. No aprobada; reabrir solo con casos verificables de errores recurrentes, impacto económico y herramientas insuficientes.

**Próximo paso:** cambiar de familia de problemas y sector. Priorizar evidencia independiente de pérdidas económicas, comprador privado identificable y menor cobertura competitiva. Desarrollo continúa bloqueado.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a datos privados. Claims de GS1 son del proveedor; avisos prueban tareas, no intención de compra; datos FMG miden faltantes, no errores de catálogo. No se estimó TAM, MRR, ROI ni ahorro.

**Documento:** [Trigésima ronda: calidad de datos maestros y catálogos](trigesimosegunda-ronda-calidad-datos-maestros-catalogos-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima primera ronda: débitos, rechazos y recupero de prestaciones médicas

**Trabajo realizado:** revisión de Fundación Favaloro, AMR Gestión, procedimiento de débitos del Hospital de la Baxada, normativa SSS 1743/2024 y mecanismos de integración; revisión de NexiaSalud, Nexa, Geclisa, RP Sistemas, SIDIS, Data.Salud, Logimed, Medical Care SaaS y comparativas de HIS/ERP.

**Hallazgos principales:**
- Fundación Favaloro publicó en 2020 que los débitos podían representar entre 5% y 10% de la facturación de un prestador. Dato histórico, no extrapolable a 2026 ni a todos los prestadores.
- AMR Gestión documenta un circuito de facturación, cobranza, análisis de débitos, reclamos, corrección documental y refacturación.
- El Hospital de la Baxada tiene un procedimiento formal que involucra auditoría médica, comparación con convenios e historia clínica y reclamo ante la obra social cuando un débito es erróneo.
- La normativa SSS exige trazabilidad de beneficiario, prestación, facturación y documentación; el importe reconocido descuenta débitos. La SSS informó en noviembre de 2026 un plazo máximo de 20 días corridos para que las obras sociales paguen luego de recibir los fondos del mecanismo de integración.
- La presión financiera general de clínicas y sanatorios está documentada en prensa, pero no se atribuye automáticamente a débitos ni a fallas de software.
- Competencia directa: NexiaSalud HisMe/CoreMe conecta prestadores y financiadores y ofrece autorizaciones, facturación auditable, auditoría y liquidación; Nexa incluye cuenta corriente con débitos y refacturación; Geclisa, RP Sistemas, SIDIS, Data.Salud y otros sistemas incluyen funcionalidades cercanas. AMR Gestión también demuestra oferta de servicio administrativo.

**Decisión:** NO-GO para SaaS genérico de gestión de débitos, refacturación, conciliación de prestaciones y recupero de obras sociales/prepagas. El problema es real y potencialmente material, pero ya hay cobertura vertical relevante y no se encontró un hueco concreto ni disposición a pagar demostrada.

**Hipótesis residual:** auditoría independiente de débitos complejos que exigen revisar convenio, autorización, historia clínica y liquidación. No aprobada; no hay casos públicos verificables de recupero, recurrencia o pago por un servicio nuevo.

**Próximo paso:** cambiar de sector y familia de problemas; priorizar pérdidas económicas medidas por fuentes independientes, comprador privado identificable y competencia menos directa. Desarrollo continúa bloqueado.

**Limitaciones:** investigación secundaria; no hubo entrevistas, contactos, pilotos, clientes, pagos ni acceso a datos privados. El 5–10% de Favaloro es de 2020. Funcionalidades de competidores se tomaron de sus páginas comerciales. No se estimó TAM, MRR, ROI, ahorro ni recupero.

**Documento:** [Trigésima primera ronda: débitos, rechazos y recupero de prestaciones médicas](trigesimotercera-ronda-debitos-rechazos-recupero-prestaciones-medicas-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima segunda ronda: siniestros y recupero de pérdidas empresariales

**Trabajo realizado:** revisión de la Ley de Seguros, normativa de transporte, instrucciones documentales de aseguradoras, avisos laborales de siniestros y oferta de plataformas/servicios para empresas, brokers y aseguradoras.

**Hallazgos principales:**
- Los siniestros de transporte requieren acciones documentales urgentes: observaciones al recibir la carga, preservación de evidencia, inspecciones y reclamos a transportistas/aseguradoras dentro de plazos específicos. La Ley 17.418, la Ley 24.653, el Código Civil y Comercial y las instrucciones publicadas por aseguradoras describen el marco. Esto prueba complejidad y plazos, no pérdidas agregadas ni demanda de software.
- Avisos de National Brokers, Aon y Evolución Seguros describen tareas profesionales de análisis, control documental, reclamos, liquidaciones, pagos y recuperos. Prueban que existe trabajo especializado, no una brecha comercial independiente.
- InsurHub Empresas ofrece una plataforma argentina que centraliza pólizas, activos, coberturas, vencimientos, documentos, predenuncias y seguimiento de siniestros, incluso con múltiples brokers y aseguradoras. Es un competidor directo para el concepto de software corporativo.
- ARM ofrece gestión técnica de reclamos y recuperos logísticos para exportadores, importadores, freight forwarders, aseguradoras y brokers. Publica USD 110 millones reclamados y 8.000 casos; son cifras del propio proveedor, no verificadas independientemente.
- Claims Argentina combina gestión de siniestros, cuantificación de daños, flotas, peritos, repuestos y seguimiento de reparaciones. Grant ofrece plataforma y gestión tercerizada para aseguradoras, con legajos, trazabilidad, auditoría y métricas; sus cifras de volumen también son claims propios.
- AdminSE, Abs​​anet y SiniestrosPro cubren partes de la gestión de cartera/siniestros para brokers y productores; estudios jurídicos y liquidadores son sustitutos para casos complejos.
- No se encontró evidencia independiente de pérdidas no recuperadas, frecuencia de fallas documentales, valor recuperable ni disposición a pagar por una alternativa nueva.

**Decisión:** NO-GO para SaaS genérico de gestión de siniestros empresariales, centro de control de pólizas/activos, portal documental de reclamos, CRM de siniestros para brokers o plataforma genérica de recupero de daños de transporte. InsurHub cubre la capa corporativa; ARM, Grant y Claims Argentina cubren gestión especializada/tercerizada. No se identificó una brecha defendible.

**Hipótesis residual:** auditoría técnica independiente de reclamos de carga de alto valor con múltiples responsables. No aprobada: ARM ya es un competidor directo y no hay evidencia independiente de un subsegmento desatendido.

**Próximo paso:** cambiar de familia de problemas. Priorizar pérdidas económicas verificables, comprador privado identificable y menor cobertura de plataformas/servicios especializados. Desarrollo continúa bloqueado.

**Limitaciones:** investigación secundaria; no hubo contactos, entrevistas, pilotos, clientes, pagos ni acceso a expedientes privados. Los datos de escala de ARM, Grant e InsurHub son declaraciones comerciales de sus propios proveedores. La normativa demuestra obligaciones, no pérdidas agregadas ni disposición a pagar. No se estimó TAM, MRR, ROI, ahorro ni recupero.

**Documento:** [Trigésima segunda ronda: siniestros y recupero de pérdidas empresariales](trigesimocuarta-ronda-siniestros-y-recupero-perdidas-empresariales-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima tercera ronda: control de costos eléctricos y eficiencia energética industrial

**Trabajo realizado:** revisión de la Guía de Eficiencia Energética para PyMEs, regulación ENRE sobre factor de potencia, información de distribuidoras sobre grandes demandas, estudio UBA-CONICET sobre incidencia del gasto eléctrico, declaraciones de IPA sobre cambios de contratación y oferta de plataformas/consultoras argentinas.

**Hallazgos principales:**
- La guía oficial explica penalizaciones por exceso de potencia contratada y energía reactiva; EDELAR publica transgresiones de potencia, cargos pico y recomendaciones para evitar simultaneidad de maquinaria. El ENRE regula recargos por factor de potencia en EDENOR/EDESUR.
- EXER Group publicó un caso de una fábrica de plásticos de Lanús que habría pagado ARS 4.596.520 en penalizaciones por coseno phi durante doce meses. Es un caso del proveedor, no una auditoría independiente.
- El IIEP UBA-CONICET estimó una incidencia media del gasto eléctrico de 1,59% sobre facturación para GUDIs entre 2018 y primer semestre de 2024, con 3.710 empresas relevadas y consumo medio de 290 MWh en 2023. Para PyMEs no residenciales menores a 300 kW informó 1,92% en el primer semestre de 2024. Son datos históricos agregados, no una estimación actual ni evidencia de que un software adicional ahorre esos montos.
- Hoy Día Córdoba reprodujo declaraciones de IPA sobre facturas que en algunos casos se habrían cuadruplicado y empresas con costos cercanos al doble de lo pactado tras cambios de contratación. No se obtuvo la base primaria del relevamiento.
- Kit 4.0 incluye BAS-05 Eficiencia Energética para medir y monitorear 2–3 tableros/equipos y el programa contempla cobertura de hasta 50% del valor neto bajo condiciones. No se encontró número público de kits BAS-05 adjudicados o implementados.
- Competencia: Suministro y Estrategias ofrece auditoría de facturas, contratos, potencia, factor de potencia, seguimiento mensual y honorarios vinculados al ahorro; Powermeter/Powermate ofrece medidores, SaaS y auditoría; Smartsen ofrece hardware + plataforma desde USD 50–70 por equipo/mes; Grupo Nabla/SIGER, AREC/EFIVO y EXER ofrecen monitoreo, análisis e implementación.
- Los resultados de Nutralmix publicados por Powermeter y los clientes/casos publicados por otros proveedores son claims comerciales; no se tratan como resultados independientes.

**Decisión:** NO-GO para SaaS genérico de monitoreo energético, auditoría automática de facturas, detector aislado de penalizaciones, plataforma multi-sitio de gestión energética o servicio genérico de optimización tarifaria. El dolor económico existe, pero la categoría ya tiene software, hardware, consultoras e integradores con ofertas próximas. No se demostró una brecha ni disposición a pagar por una alternativa nueva.

**Hipótesis residual:** auditoría independiente de facturas y contratos para grupos industriales multi-planta con varios proveedores y mediciones dispersas. No aprobada; Suministro y Estrategias y SIGER ya cubren parte sustancial del flujo y no se encontró evidencia de compradores insatisfechos.

**Próximo paso:** cambiar otra vez de familia de problemas en la Ronda 34. Buscar pérdidas verificables por fuentes independientes, comprador privado identificable, señales de pago y menor cobertura de incumbentes. No programar, automatizar ni contactar empresas.

**Limitaciones:** investigación secundaria; no hubo entrevistas, contactos, pilotos, clientes, pagos ni acceso a facturas/contratos privados. Cifras de ahorro y clientes de proveedores son claims propios; los datos UBA-CONICET son históricos; la nota de IPA reproduce declaraciones de la entidad; la existencia de Kit 4.0 no prueba adjudicaciones ni compras efectivas. No se estimó TAM, MRR, ROI ni ahorro.

**Documento:** [Trigésima tercera ronda: control de costos eléctricos y eficiencia energética industrial](trigesimoquinta-ronda-control-costos-electricos-eficiencia-energetica-industrial-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima cuarta ronda: adicionales, certificados y claims en construcción

**Trabajo realizado:** revisión de auditorías AGN sobre certificados y documentación de obra; encuesta INDEC de junio de 2026; Ley 13.064 y reglas de pliegos; trámite TAD; CONTRAT.AR y sistemas provinciales; oferta de Lummo y servicios jurídicos de Conti Abogados y Nicholson y Cano.

**Hallazgos principales:**
- AGN encontró incumplimiento de plazo de pago en 23 de 27 expedientes de certificados analizados (85,18%); una demora llegó a 143 días. Es una muestra auditada, no tasa nacional.
- INDEC junio 2026 reportó atrasos de la cadena de pagos como causa de posible caída de actividad para 18,7% de empresas orientadas a obra pública y 11,8% de obra privada.
- Ley 13.064 art. 48 contempla intereses por mora; pliegos y Disposición ONC 97/2019 fijan formalidades y plazos para notas de pedido y observaciones de órdenes de servicio.
- AGN observó en una obra que el contratista no llevaba correctamente el libro de notas de pedido y enviaba comunicaciones por canales inadecuados. Es un caso, no una tasa.
- Lummo ofrece contratos, certificados, subcontratos, adendas, adicionales, ajustes por índices, retenciones, caja y seguimiento de cobros.
- CONTRAT.AR cubre ejecución, medición, certificaciones, solicitudes de pago, órdenes de servicio y notas de pedido en obra pública nacional. Córdoba tiene POP y Buenos Aires publicó un manual SAP-ERP para certificaciones.
- Conti Abogados ofrece reclamos por certificados impagos, intereses, mayores costos, gastos improductivos, ampliaciones y paralizaciones; Nicholson y Cano publica gestión de claims y riesgos contractuales.

**Decisión:** NO-GO para ERP de obras, certificados, mediciones, adicionales, libro de obra digital universal, seguimiento de certificados impagos, recupero automático de intereses y SaaS genérico de claims. El dolor financiero y documental existe, pero el flujo operativo está cubierto por sistemas de gestión y plataformas públicas; la interpretación y recuperación de reclamos está cubierta por profesionales especializados. No se demostró una brecha con compradores dispuestos a pagar.

**Hipótesis residual no aprobada:** capa de evidencia contractual y control de vencimientos para subcontratistas medianos con varios comitentes y sistemas. No se halló evidencia de pérdidas por falta de herramienta, compradores insatisfechos ni disposición a pagar.

**Próximo paso:** cambiar de sector en R35. Buscar pérdidas repetidas verificadas por fuentes independientes, comprador privado claro, evidencia de gasto y brecha no cubierta por ERP, consultoría o servicios profesionales. No seguir en construcción solo porque el problema sea importante.

**Limitaciones:** investigación secundaria; no hubo entrevistas, contactos, pilotos, clientes, pagos ni acceso a contratos, certificados o expedientes privados. La auditoría AGN cubre una muestra concreta; los porcentajes INDEC reflejan expectativas de caída de actividad, no mora específica de certificados. Las descripciones de Lummo y estudios jurídicos son ofertas publicadas por proveedores, no resultados independientes. No se estimó TAM, MRR, ROI, ahorro ni recupero.

**Documento:** [Trigésima cuarta ronda: adicionales, certificados y claims en construcción](trigesimo%20sexta-ronda-adicionales-certificados-claims-construccion-argentina-2026-11-29.md).


## 2026-11-29 — Trigésima quinta ronda: cadena de frío y calidad de ejecución

**Cambio metodológico:** la competencia no es un motivo automático de NO-GO. Las webs y documentos de proveedores prueban capacidades declaradas, no calidad real, satisfacción ni resultados. Se buscarán fricciones de uso, fallas de soporte, brechas de implementación y segmentos ignorados.

**Trabajo realizado:** revisión de disposiciones e inspecciones ANMAT, auditoría pública de bajas de medicamentos en Tierra del Fuego, tablero oficial de mermas alimentarias y proveedores argentinos de monitoreo.

**Hallazgos principales:**
- ANMAT suspendió preventivamente en marzo de 2026 el certificado de tránsito interjurisdiccional de Química Córdoba S.A. tras detectar, entre otras fallas, falta de validación de envíos refrigerados. En el acta se describen problemas para acceder al monitoreo, visualizar alarmas e históricos y acreditar calibraciones.
- Otras inspecciones ANMAT de 2023 y 2024 describieron fallas en registros continuos, alarmas, calibración y calificación de envíos refrigerados; una simulación no mantuvo 2–8 °C.
- Una auditoría de Tierra del Fuego informó ARS 39,1 millones en bajas de medicamentos por pérdida de cadena de frío en la Farmacia de Río Grande; dato de un caso concreto, no extrapolable.
- El tablero oficial de mermas de alimentos reportó vencimientos, devoluciones y desperdicios como causas importantes; la merma operativa de refrigerados fue 5,5%, pero no toda esa merma se atribuye a temperatura.
- Se identificaron ofertas argentinas de HITRO, TECSCI Cloud, Datasense, SIXCAN, MALFF Digital, Energy Vision, USS, Michelin Connected Fleet y Biocorp Inveco. La oferta existente descarta la novedad de un simple sensor + dashboard, pero no prueba satisfacción ni cobertura efectiva.

**Hipótesis abierta:** oportunidad en respuesta operativa y evidencia, no en otro datalogger genérico: alarmas no atendidas, escalamiento entre turnos/sedes/transportistas, registros difíciles de recuperar, calibraciones no trazables, incidentes sin causa ni cierre. Los casos regulatorios justifican investigar, pero no prueban que los competidores fallen sistemáticamente.

**Decisión:** CONTINUAR INVESTIGANDO, sin aprobar producto. Buscar reseñas y quejas independientes, flujos manuales que persisten pese a tener sistemas, gasto real, comprador concreto y segmentos donde la ejecución actual sea insuficiente. La competencia se evaluará por calidad y resultados, no solo por existencia.

**Limitaciones:** investigación secundaria; no hubo entrevistas, contactos, pilotos, clientes, pagos ni acceso a registros privados. Las capacidades de proveedores proceden de sus propias páginas. Los casos de ANMAT y Tierra del Fuego son específicos; no se estimó incidencia nacional, TAM, MRR, ROI ni ahorro. Desarrollo continúa bloqueado.

**Documento:** [Trigésima quinta ronda: cadena de frío, pérdidas operativas y calidad de ejecución](trigesimoseptima-ronda-cadena-frio-perdidas-operativas-argentina-2026-11-29.md).


## 2026-11-29 — R35 ampliación: brecha de adopción en PyMEs y flotas regionales

**Observación metodológica:** no limitar el análisis a soluciones enterprise ni asumir que la existencia de un proveedor significa que el dueño de una flota pequeña, una distribuidora regional o un frigorífico familiar lo conozca, pueda pagarlo o esté bien atendido.

**Evidencia nueva:**
- La revista oficial Alimentos Argentinos N.º 85 (diciembre de 2025) afirma que el 99% de la estructura productiva de alimentos y bebidas está compuesta por micro, pequeñas y medianas empresas. Propone para ellas soluciones prácticas como sensores/dataloggers con alertas por email/WhatsApp, termómetros Bluetooth con reportes semanales, Excel/Sheets, calendarios compartidos y Google Maps. Enumera barreras de costo inicial, talento digital, conectividad y cultura organizacional. El dato 99% describe la composición productiva, no adopción tecnológica ni mercado accesible.
- El IDT 2026 de Avancargo recoge 378 respuestas del transporte de cargas argentino. En asignación de viajes, 31% manual y 51% Excel/WhatsApp; solo 13,5% TMS/SaaS. Reporta barreras de costo (40,6%) y conocimiento (35,7%). Avancargo es proveedor comercial del sector y la muestra no debe tratarse como censo ni como representativa sin reservas.
- La encuesta de Avancargo no permite inferir que esas empresas transporten productos refrigerados; la brecha de adopción general del transporte debe mantenerse separada de la hipótesis de cadena de frío.

**Decisión:** ampliar la investigación de R35 a transportistas pequeños/medianos, distribuidores regionales, PyMEs alimentarias, frigoríficos y cámaras de frío, además de droguerías. Buscar dolor específico, presupuesto, comprador, accesibilidad y canales de llegada. No suponer que todos necesitan la misma solución.

**Interpretación:** la existencia de SaaS especializados no cierra la oportunidad. La pregunta comercial pasa a ser si una solución sencilla, accesible y enfocada puede servir mejor a una empresa que hoy resuelve procesos con chat, planillas y llamadas.

**Documento:** [R35 ampliada: cadena de frío, pérdidas y brecha de adopción](../01-rubros/02-logistica-transporte-y-agro/r35-cadena-de-frio-y-perdidas-operativas.md).


## 2026-11-29 — R35 ampliación: contraste competitivo, precios y fricciones de flotas

**Trabajo realizado:** contraste de precios públicos y condiciones de entrada de Bitácora, Flotio, Viaria, ThorusGo, Lomva DataTrack y AUXILI.AR; búsqueda de señales de experiencia de usuarios en Reddit y G2; revisión del IDT 2026 de Avancargo.

**Hallazgos principales:**
- Hay soluciones con entrada accesible para flotas pequeñas: Viaria publica cinco vehículos gratis; Bitácora publica planes por unidad desde ARS 15.000; Flotio publica planes desde ARS 50.000/mes; ThorusGo ofrece GPS desde USD 10/vehículo/mes con mínimo de cinco; Lomva DataTrack publica monitoreo refrigerado desde USD 25/vehículo/mes. AUXILI.AR publica ARS 180.000 netos/mes para hasta cinco vehículos. Los planes no son comparables directamente y los importes son precios declarados por proveedores.
- Por tanto, pierde fuerza la hipótesis genérica de que no hay software accesible para flotas chicas. La brecha, si existe, debe ser más específica: adopción, hardware, conectividad, implementación, integración, soporte, disciplina de carga o retorno percibido.
- El IDT 2026 mantiene una señal de uso extendido de Excel/WhatsApp en asignación y seguimiento de viajes; la muestra es de Avancargo, actor comercial, y no debe considerarse censo.
- Un hilo aislado de Reddit cuestiona la sustitución de GPS dedicado por ubicación de celular; su baja interacción y el perfil del autor impiden tratarlo como evidencia de comprador.
- Resúmenes de G2 recogen quejas internacionales sobre lentitud, soporte, interfaz, alertas y precio de plataformas de flotas. No se atribuyen esos defectos a proveedores argentinos sin reseñas específicas.

**Decisión:** CONTINUAR INVESTIGANDO, estrechando la pregunta. No aprobar un gestor genérico de flotas ni asumir que el segmento pequeño está desatendido por precio. Investigar qué proceso concreto sigue mal resuelto y por qué los compradores no adoptan las alternativas disponibles.

**Próximo paso:** investigar tareas y compradores diferenciados: transportistas regionales de 2–20 unidades; distribuidores de alimentos con flota propia; y transportistas refrigerados. Buscar experiencias independientes de uso/abandono, costos totales, calidad de soporte, conectividad, instalación, y flujos que persisten en Excel/WhatsApp. No contactar ni programar.

**Límites:** precios tomados de páginas públicas, sujetos a cambios y sin cotización; claims de proveedores no verificados; Reddit aislado; G2 internacional; IDT de Avancargo con potencial sesgo comercial. No hubo entrevistas, pilotos, clientes ni pagos; no se estimó TAM, MRR, ROI ni ahorro.

**Documento:** [R35 — contraste competitivo, precios y fricciones para flotas pequeñas y medianas](../01-rubros/02-logistica-transporte-y-agro/r35-ampliacion-competencia-y-precios-flotas.md).


## 2026-11-29 — R35 ampliación: compradores, operación real y saturación de bolsas de cargas

**Trabajo realizado:** revisión del informe CFI 2024 sobre transporte automotor de cargas en PBA; estudio BID/UNSAM/GCBA sobre distribución urbana; informe oficial de servicios logísticos digitales 2019; IDT 2025/2026 de Avancargo; términos y ofertas de marketplaces argentinos de cargas.

**Hallazgos principales:**
- CFI identifica transportistas independientes y familias con 1–5 camiones con dificultades para conseguir cargas de retorno, equilibrar viajes y obtener tarifas que cubran costos. Describe el impacto de la bodega vacía y testimonios sobre pagos por debajo de tarifas acordadas. Es evidencia sectorial cualitativa, no una muestra representativa de todas las pequeñas flotas.
- El informe oficial de 2019 ya señalaba que la confianza favorece contratar transportistas locales, que la estacionalidad y la compatibilidad entre equipos limitan el retorno, y que las bolsas digitales argentinas tenían entonces una porción muy pequeña de las operaciones. El problema de adopción no es nuevo.
- El estudio BID/UNSAM/GCBA de 2022 encontró que los transportistas entrevistados usaban aplicaciones móviles para certificar entregas, pero seguían dependiendo de remitos físicos firmados que complicaban la operación y la rendición. También encontró demoras en pequeños supermercados y problemas de responsabilidad documental con flotas tercerizadas. Las entrevistas cualitativas principales fueron a operadores medianos y grandes; no se extrapolan a todas las PyMEs.
- El IDT 2026 de Avancargo reporta viajes vacíos como dolor principal (49,7%), confiabilidad del dador (34,8%) y cobros/pagos (34,2%). La muestra de 378 respuestas es del propio proveedor y no equivale a un censo.
- Se identificaron numerosas plataformas que ya ofrecen cargas de retorno, marketplace, validación, reputación, documentación o seguimiento: Avancargo, Ruteo, VUELTA, CargaYa, Cargalo, PasoCarga, MetaCargas, Gazapo, FleteYa, Tracción Argentina, NuncaVacío y CarryWay. Sus páginas prueban oferta declarada, no liquidez ni tracción real.
- Varias plataformas dejan el pago del flete fuera del sistema; otras promocionan PIN, pago garantizado o servicios de confianza. No se verificaron contratos, condiciones, cumplimiento ni alcance real de estas garantías.

**Decisión:** NO-GO para otra bolsa genérica de cargas o marketplace de retornos. El problema existe, pero la competencia y las barreras de liquidez/confianza son importantes. CONTINUAR INVESTIGANDO dos problemas residuales: (A) confianza, cobro y resolución de disputas; (B) rendición de entregas y documentación en distribuidoras regionales. Cadena de frío sigue abierta, pero con menor evidencia independiente sobre compradores pequeños.

**Próximo paso:** priorizar rendición de entregas/documentación en distribuidores regionales de alimentos; separar flota propia, tercerizada y mixta; investigar remitos, devoluciones, rechazos, faltantes, cobranza contra entrega y cierre de rendiciones. Buscar consecuencias económicas observables y comprobar qué cubren ERP/TMS actuales.

**Límites:** investigación secundaria; no hubo entrevistas propias, contactos, pilotos, clientes, pagos ni acceso a datos privados. CFI y BID/UNSAM/GCBA aportan evidencia documental, pero tienen alcance y antigüedad específicos. IDT es de un actor comercial. Claims de plataformas no verificados. No se estimó TAM, MRR, ROI, ahorro ni disposición a pagar. Desarrollo continúa bloqueado.

**Documento:** [R35 — compradores, operación real y saturación de bolsas de cargas](../01-rubros/02-logistica-transporte-y-agro/r35-ampliacion-compradores-y-bolsas-de-cargas.md).


## 2026-11-29 — R36: rendición de entregas y documentación en distribuidores regionales

**Trabajo realizado:** revisión de avisos laborales de administración de reparto y cobranzas, estudio académico de una distribuidora regional en Misiones, casos de adopción ERP y oferta de ERP/TMS/apps locales.

**Hallazgos principales:**
- Avisos de Luvik S.A., Distribuidora Correa, Innova Recursos Humanos, Potenzial y GYS Logística describen control de remitos, facturas, devoluciones, comprobantes de entrega, cobranzas, liquidación de repartos, rendiciones y detección de diferencias. Prueban tareas asignadas, no ineficiencia ni disposición a pagar.
- Un estudio de la Universidad Nacional de Misiones sobre NEA+ describe 79 trabajadores, 350–450 pedidos diarios, más de diez vehículos y controles cruzados de picking, despacho, entrega y devoluciones. En esa empresa las devoluciones eran inferiores al 1% de pedidos; no es una tasa sectorial.
- El mismo estudio midió una brecha de 0,39 puntos en el ítem de entrega completa y sin errores. La hipótesis del autor sobre falta de trazabilidad automática no prueba causalidad.
- Jumbalay declaró combinar logística propia y tercerizada y adoptar TÁCTICA CRM & ERP para pedidos, remitos, facturas, pagos y reportes. Cimar SRL buscó unificar dos sistemas para sucursales, administración y distribución.
- Flexxus, Softland, Matrix ERP, Abacus, SEN, SUBAN, DistribuApp, RQL, Pracsys, Bluemmerce y Cristal+ publican funciones que cubren partes sustanciales del circuito. Cendis declara flota propia/tercerizada, POD y rendición documental.

**Decisión:** NO-GO para software genérico de rendición de reparto, remitos, prueba de entrega, devoluciones o cobranza contra entrega. Mantener abierta solo la pregunta de conciliación entre ERP del distribuidor, transportista tercerizado y sistemas/documentos separados. No se confirmó que esa fricción exista ni que genere pérdidas.

**Próximo paso:** buscar casos documentados de distribuidores que tercerizan transporte y usan sistemas diferentes; comprobar remitos no conformados, facturas retenidas, cobros sin imputar, diferencias de stock o demoras de cierre. Contrastar con módulos de integración existentes. No contactar, programar ni crear MVP.

**Limitaciones:** investigación secundaria; sin contactos, entrevistas, pilotos, clientes, pagos ni datos privados. Los avisos prueban tareas, no ineficiencia. Los casos comerciales son claims. El estudio NEA+ es una sola empresa. No se estimó TAM, MRR, ROI, ahorro ni pérdidas evitables.

**Documento:** [R36 — rendición y documentación en distribuidores](../01-rubros/02-logistica-transporte-y-agro/r36-rendicion-entregas-documentacion-distribuidores.md).


## 2026-11-29 — Apertura de oportunidad independiente: agenda docente institucional

Se abrió una carpeta separada en `docs/oportunidades/agenda-docente-institucional/` para investigar una herramienta de organización del trabajo docente no áulico: calendario oficial contextualizado, solicitudes institucionales, reuniones, acuerdos, normativa, actas, informes y seguimiento.

**Investigación inicial:** se revisaron el Decreto PBA 2299/11, la Resolución Conjunta 275/2026 (Calendario de Actividades Docentes), la Resolución 1664/17 (inclusión/DEI/PPI) y la Ley 25.326; también se relevaron ProfePanel, BRB Educa, Aulix, SInIDE, REDES, PAIDOS, SIGES y otras soluciones.

**Hallazgo competitivo:** existe competencia directa. ProfePanel declara agenda, eventos, contactos, documentos, actas e informes; BRB Asesor de Dirección ofrece documentos institucionales y agenda; Aulix y SInIDE cubren funciones institucionales; REDES publica calendarios y agendas. NO-GO para agenda aislada, generador genérico de informes o sistema escolar integral.

**Decisión:** CONTINUAR INVESTIGANDO, sin construir. La única hipótesis diferenciadora a comprobar es un workflow institucional personal que conecte requerimiento → norma/calendario → reunión → acta/acuerdos → tarea → seguimiento, sin duplicar sistemas oficiales.

**Riesgo crítico:** DEI/PPI y documentos EOE pueden contener datos personales/sensibles de menores. No utilizar datos reales en demos ni almacenar expedientes sin revisión legal, autorización, controles de seguridad y finalidad definida. DEI en el marco PBA consultado refiere a Dispositivo Educativo de Inclusión; no es un formulario genérico ni debe automatizarse sin criterio profesional.

**Pendiente prioritario:** confirmar jurisdicción, nivel, modalidad, gestión y rol de la docente que originó la idea. La investigación PBA es preliminar hasta esa confirmación.

**Documentación:** [carpeta de oportunidad](../oportunidades/agenda-docente-institucional/README.md).


## 2026-11-29 — Auditoría funcional de competencia y brecha de descubrimiento en agenda docente

**Trabajo realizado:** revisión de los sitios de producto de ProfePanel, BRB Educa, Aulix, SInIDE y REDES, sus enlaces a aplicaciones, capturas, tutoriales, manuales, acceso/prueba y precios públicos visibles.

**Hallazgos:**
- ProfePanel es el competidor directo más concreto para organización docente individual: publica capturas, videos/tutoriales, prueba gratuita de 30 días y plan mensual de ARS 9.499 en la fecha consultada. Declara agenda/eventos, documentos, actas e informes, además de funciones áulicas. Requiere prueba real antes de afirmar calidad.
- BRB Educa declara once plataformas (diez en producción), con herramientas enlazadas y licencias. No se verificó que compartan identidad, datos, historial o experiencia unificada. La cantidad de plataformas no se toma como indicador de valor.
- Aulix es una plataforma de gestión institucional con app móvil declarada y propuesta de convenios para escuelas públicas; no se verificó uso interno ni adopción independiente.
- SInIDE es sustituto público en registros escolares oficiales; REDES es principalmente repositorio/calendario.
- La observación de que una docente de gestión estatal no conocía estas herramientas abre una hipótesis de brecha de descubrimiento: conocimiento espontáneo, canales de recomendación, confianza y barreras de adopción. Es una señal anecdótica, no evidencia de mercado ni de disposición a pagar.

**Decisión:** CONTINUAR INVESTIGANDO — NO-GO para construir. Probar funcionalmente ProfePanel y herramientas BRB antes de afirmar brechas. Separar calidad de marketing, producto, distribución y adopción. Investigar la brecha de descubrimiento por separado de la brecha funcional.

**Privacidad:** calendario, resoluciones y normas públicas pueden referenciarse; eso no convierte en públicos los legajos, informes identificables ni datos sensibles de menores.

**Documento:** [Auditoría funcional de competencia y brecha de descubrimiento](../oportunidades/agenda-docente-institucional/06-auditoria-competencia-y-descubrimiento.md).


## 2026-11-29 — Nuevo criterio transversal: informalidad operativa y brecha de adopción

**Cambio de enfoque:** se incorpora a Ronda la investigación de personas y microoperadores que resuelven procesos recurrentes mediante WhatsApp, llamadas, papel, Excel, carpetas y memoria. La competencia relevante incluye sustitutos informales y no solo SaaS/ERP/TMS. Se evaluará por separado producto real, descubrimiento, confianza, onboarding, adopción y pago.

**Evidencia nueva:**
- IDT 2026 de Avancargo: 378 respuestas; Excel/WhatsApp domina cuatro procesos analizados. En asignación de viajes, 51,0% declara Excel/WhatsApp y 13,5% TMS/SaaS; en documentación de choferes/flota, 46,5% Excel/WhatsApp; en cobros/pagos, 38,7%. Costos (40,6%) y conocimiento (35,7%) aparecen como barreras. Fuente con interés comercial y muestra no presentada como censo; interpretar con cautela.
- IDT 2023 difundido por El Cronista: 335 empresas; 54% dependía de teléfono/WhatsApp para ubicación de camiones, 37% usaba documentos físicos y 41% no tenía registración contable adecuada.
- Estudio de apropiación tecnológica docente en PBA: muestra de 59 docentes; 86,4% tenía grupos de WhatsApp con colegas y 7 de cada 10 organizaba actividades con pares por ese canal. No mide conocimiento de SaaS docentes ni es representativo nacional.
- UNNE/FAEDPYME 2025 para Chaco y Corrientes: adopción ERP reportada de 44% en microempresas, 62% pequeñas y 88% medianas; el uso de redes sociales comerciales es mucho más extendido. No equivale a medir uso de WhatsApp para gestión interna.
- Estudio cualitativo de cinco PyMEs comerciales de Posadas documenta casos de gestión manual, cuadernos, planillas y WhatsApp; no permite generalizar.
- Informe UNC sobre 98 industrias de Córdoba identifica barreras de conocimiento, capacitación, recursos humanos y cultura empresarial.

**Casos del investigador:** una flota familiar de 3–4 camiones coordinada por WhatsApp y una docente estatal que desconocía las soluciones docentes identificadas. Se documentan como observaciones/casos aportados, no como entrevistas, clientes ni pilotos.

**Decisión:** dar más peso a microtransportistas de 1–5 camiones y mantener la agenda docente como línea independiente de investigación. No aprobar ninguna vertical ni producto. Investigar el proceso exacto, sus consecuencias y el canal de confianza; no asumir que WhatsApp implica dolor ni que desconocimiento implica demanda.

**Documentos nuevos:**
- [Criterio transversal de informalidad y distribución](../00-marco/criterio-oportunidades-informalidad-y-distribucion.md).
- [Investigación transversal: brecha digital y distribución](../investigacion-transversal-brecha-digital-y-distribucion.md).

**Reglas:** no construir hasta validar un dolor repetido, uso sostenido y compromisos de pago. No publicar conversaciones, patentes, nombres ni documentación privada de familiares, docentes, estudiantes o empleados.


## 2026-11-29 — R37: prueba de la hipótesis residual de conciliación multiempresa

**Pregunta:** ¿la separación entre ERP del distribuidor, sistemas del transportista tercerizado, POD y remitos físicos deja una conciliación manual y costosa que no esté resuelta por la oferta actual?

**Evidencia incorporada:**
- BID / UNSAM / Gobierno de CABA (2022): entrevistas cualitativas con operadores medianos y grandes; en 14 empresas relevadas se registraron 632 vehículos y la mayoría de los casos tenía flota 100% tercerizada. Los transportistas entrevistados ya usaban aplicaciones móviles para certificar entregas, pero cuestionaban los remitos físicos firmados por las complicaciones y demoras en entrega y rendición. Fuente: https://buenosaires.gob.ar/sites/default/files/2023-03/Distribucion-urbana-de-mercancias-en-la-Ciudad-Autonoma-de-Buenos-Aires-propuestas-para-la-innovacion-en-politicas-publicas-en-infraestructura-marco-regulatorio-y-procesos-logisticos.pdf
- Trabajo académico IUA (2014) sobre Arcor Arroyito: documenta rechazos comunicados por varios canales, remitos retenidos o extraviados, demoras para tramitar créditos y saldos vencidos. En el caso descrito, localizar documentación podía llevar más de 10 días. Es un caso histórico y empresarial, no una tasa sectorial. Fuente: https://repo.iua.edu.ar/bitstream/123456789/918/1/PG.A%20SALUZZO.pdf
- Reddit (26/02/2026): caso individual internacional de POD de varios transportistas recibidos como fotos, escaneos, correos y WhatsApp, con conciliación manual y disputas de facturación. Una respuesta describe una adaptación de ERPNext como alternativa. Fuente: https://www.reddit.com/r/SupplyChainLogistics/comments/1rf5dn2/how_do_you_reconcile_delivery_notes_and_pods/

**Auditoría competitiva actual:**
- Flexxus publica integración de pedidos, remitos, stock, reparto, entregas parciales, devoluciones y cobranza, también con flota tercerizada.
- Gutrak publica TMS, app de transportista, ePOD y Bridge para probar en paralelo con el sistema actual sin migración inicial; Starter publica USD 23/licencia mensual y USD 3/licencia diaria para hasta 10 vehículos simultáneos.
- Mithandir Core publica automatización modular sobre el ERP existente, incluyendo pedidos, cobros/conciliación y control documental; declara tres distribuidoras en producción, cifras no auditadas independientemente.
- Cendis declara flota propia/tercerizada, logística inversa, POD y rendición documental.

**Decisión:** NO-GO para SaaS genérico de conciliación ERP–transportista–POD. Hay evidencia histórica de fricción real, pero no de una brecha actual, repetida e independiente que sobreviva a la oferta existente. No se encontró prueba de disposición a pagar por un producto adicional.

**Siguiente paso:** cerrar esta formulación y cambiar de vertical en R38. Reabrir solo si aparece un comprador concreto con excepción recurrente, impacto económico demostrable y falta de solución en su ERP/TMS actual.

**Límites:** investigación secundaria; sin entrevistas propias, pruebas, pilotos, clientes ni pagos. Los casos históricos no prueban prevalencia actual; Reddit es anecdótico; las capacidades y métricas de proveedores son declaraciones comerciales. No se estimó mercado, ingresos, ROI ni ahorro.

**Documento:** [R37 — conciliación multiempresa y brecha residual](../01-rubros/02-logistica-transporte-y-agro/r37-conciliacion-multiempresa-y-brecha-residual.md).


## 2026-11-29 — R38: operación de guardias y seguridad privada

**Pregunta:** ¿las empresas pequeñas/medianas de seguridad privada tienen una brecha operativa desatendida al coordinar guardias, turnos, reemplazos, asistencia, novedades y evidencia de cobertura?

**Evidencia del proceso comprador:**
- Auditoría General de la Ciudad de Buenos Aires, informe aprobado el 18/03/2026 sobre el ejercicio 2024: describe planificación de inspecciones, registro de novedades, control de pliegos, verificación física de dotación/puesto/persona y actas. El organismo informó 30 verificadores distribuidos en seis turnos y alrededor de 90 inspecciones diarias. El informe indica que en la muestra de contratación examinada no se habían aplicado multas durante 2024 al momento de la respuesta administrativa. Fuente: https://www.agcba.gov.ar/docs/inf-20260320_2548---Custodia-y-Seguridad-de-Edificios-Publicos-RESOLUCION-N%C2%B0-40.pdf
- Resolución 732/2007 homologatoria del CCT 507/07: el convenio contempla jornada, turnos y descanso entre jornadas, y casos excepcionales de falta de reemplazo. El encuadre laboral debe verificarse por jurisdicción y convenio aplicable; no se generaliza una regla única. Fuente: https://www.argentina.gob.ar/normativa/nacional/norma-131475/texto
- Nota de CEMARA (07/07/2025), basada en un informe de Claves 360 no revisado directamente, menciona 2.104 empresas y casi 140.000 trabajadores formales. El dato se conserva como contexto secundario, no como conteo validado ni TAM. Fuente: https://www.cemara.org.ar/blog/novedades-2/el-monitoreo-de-alarmas-en-el-centro-del-mapa-de-la-seguridad-privada-en-argentina-122

**Auditoría competitiva:**
- Softnik publica RRHH/legajo, fichaje facial/GPS, biometría, habilitaciones por jurisdicción, turnos, alertas de cobertura, rondas, novedades, activos y portal de clientes.
- Guarnic publica jornadas/asistencia, comparación planificado/ejecutado, rondas QR/NFC/GPS, novedades, cronogramas, órdenes de trabajo y emergencias.
- CGuardPro publica objetivos, vigiladores, francos, rotaciones, coberturas, asistencia, rondas, bitácora, pase de turno, SOS y portal de cliente.
- Rondas Pro publica tablero por objetivo, rondas, novedades, reportes, alertas, fichadas y turnos.
- Trackforce/TrackTik y QR-Patrol publican funciones comparables a nivel internacional. QR-Patrol lista precios desde USD 3,20 por guardia/mes (Base), USD 6,15 (Pro) y USD 11,10 (Gold), sujetos a plan/cantidad.

**Decisión:** NO-GO para software genérico de operación de guardias, turnos, asistencia, rondas o novedades. La necesidad contractual está documentada, pero la competencia vertical es amplia y no se encontró una brecha actual, repetida e independiente que justifique otro sistema.

**Pregunta residual:** auditoría del lado del cliente contratante que administra varias sedes y proveedores de seguridad. No está validada y debe competir con portales de clientes ya ofrecidos por Softnik y CGuardPro.

**Siguiente paso:** cerrar la formulación genérica y cambiar de vertical en R39.

**Límites:** investigación secundaria; sin entrevistas propias, pruebas de producto, pilotos, clientes, pagos ni acceso a datos privados. La auditoría pública corresponde a CABA y al ejercicio 2024; la cifra sectorial procede de una nota secundaria; los módulos y problemas mencionados por proveedores son claims comerciales. No se estimó TAM, MRR, ROI, ahorro ni pérdidas evitables.

**Documento:** [R38 — operación de guardias y seguridad privada](../01-rubros/07-servicios-operativos-y-profesionales/r38-operacion-guardias-seguridad-privada.md).


## 2026-11-29 — R39: lavanderías industriales y trazabilidad textil

**Pregunta:** ¿existe una brecha desatendida para lavanderías industriales y hospitales en inventario, movimientos, pérdidas, cargas y conciliación de ropa hospitalaria?

**Evidencia:** un pliego del Hospital del Bicentenario de Esteban Echeverría incluyó inventario por sector, movimientos, vida útil, envíos a lavandería externa, control de cargas y alertas por demoras. Lavadero Berazategui publica trazabilidad RFID prenda por prenda; SMG Laundry describe un sistema RFID propio para inventario, consumos y localización de prendas perdidas. HID Acuity, Asis Idtrak y Tecnoimagen/Ibernex publican soluciones de gestión y trazabilidad.

**Interpretación:** la necesidad operativa existe, pero hay oferta especializada y desarrollos internos. Los pliegos documentan requisitos, no fallas; los proveedores publican claims, no resultados independientes.

**Decisión:** NO-GO para software genérico de lavandería industrial, inventario textil o RFID. La posible conciliación entre hospitales y lavanderías con sistemas incompatibles queda como hipótesis residual, sin evidencia de frecuencia, impacto económico o disposición a pagar.

**Límites:** investigación secundaria; sin entrevistas, contactos, pilotos, clientes ni pagos. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables. Desarrollo bloqueado.

**Documento:** [R39 — lavanderías industriales y trazabilidad textil](../01-rubros/07-servicios-operativos-y-profesionales/r39-lavanderias-industriales-trazabilidad-textil.md).


## 2026-11-29 — R40: servicios funerarios, cocherías y gestión de cementerios

**Pregunta:** ¿hay una brecha operativa repetida y desatendida en cocherías, funerarias, empresas de previsión, mutuales, cooperativas o administradores de cementerios?

**Evidencia revisada:**
- La Resolución SRT 1195/2004 describe diligencias de servicios funerarios cubiertos por ART/empleadores autoasegurados, incluidos trámites ante Registro Civil, municipalidad y cementerio.
- Beneficios publicados por SEC y ASIMRA muestran requisitos documentales y coordinación entre entidad, beneficiario y cochería; son ejemplos de esos programas, no reglas universales.
- El pliego del Cementerio Loma de Paz de Olavarría exige gestión documental, administrativa, inhumaciones/exhumaciones y compatibilidad con sistemas municipales; es de 2020.
- El Boletín Municipal de Catamarca 30/2025 describe registros de inhumaciones, exhumaciones, traslados, disponibilidad de nichos, expedientes y estadísticas.

**Competencia:** JKMATE publica ERP vertical para funerarias, cementerios y previsión; GEFU/LogTech publica expediente único con atención, servicio, salas, traslados, documentación, planes, parcelas, cobranzas y roles; SFUN publica servicios, previsión, cartera, cobranza, cementerio y agentes IA; FuneDev y Kindred publican SaaS/casos funerarios. SAIP, CiviTEC y SIGeMi cubren cementerios privados o municipales. Cementerios App ofrece una alternativa municipal extranjera.

**Señales comerciales:** SFUN publica desde USD 130/mes en su comparativa argentina; FuneDev aparece con ARS 70.000 y ARS 110.000/mes según la comparación publicada por SFUN. ComparaSoftware lista once productos de servicios funerarios en Argentina, pero la ficha consultada no mostraba reseñas/calificaciones. Los precios de terceros son orientativos y deben confirmarse.

**Brechas examinadas:** intercambio documental con mutuales/obras sociales/aseguradoras; conciliación de prestaciones y pagos; interoperabilidad con cementerios municipales; digitalización de cementerios pequeños. No se encontró evidencia independiente suficiente de frecuencia, impacto, insatisfacción con las soluciones actuales o disposición a pagar.

**Decisión:** NO-GO para SaaS genérico de gestión funeraria, expediente, coordinación de salas/traslados o administración de cementerios. La competencia vertical cubre gran parte de los flujos centrales. No se identificó una brecha actual y repetida que justifique otro producto.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Claims de proveedores no equivalen a resultados independientes; la comparación de SFUN tiene interés comercial explícito. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables.

**Documento:** [R40 — servicios funerarios y gestión de cementerios](../01-rubros/07-servicios-operativos-y-profesionales/r40-servicios-funerarios-y-gestion-cementerios.md).


## 2026-11-29 — R41: servicios técnicos y talleres de reparación

**Pregunta:** ¿los talleres de reparación, servicios técnicos de electrónica/electrodomésticos y centros autorizados tienen una brecha operativa actual que no esté bien cubierta por software?

**Evidencia de proceso:** la Ley 24.240 establece garantías legales y reglas de reparación/documentación. Un directorio comercial consultado lista 41 services oficiales/centros autorizados en categorías de electrodomésticos, climatización y TV; no es una estadística exhaustiva ni una medición de reclamos. SAT Global describe un flujo de recepción, diagnóstico, presupuesto, reparación, repuestos, seguimiento, entrega y cobro, y declara problemas como equipos demorados/extraviados, consultas repetitivas y diferencias de stock. Sus porcentajes de beneficio no tienen metodología pública y no se toman como evidencia independiente.

**Auditoría competitiva:** SAT Global publica módulos para pequeños talleres, empresas medianas, redes multisucursal y centros oficiales/autorizados, incluyendo garantías de fabricantes, certificados, diagnóstico y expediente digital. Mendly publica reparaciones, presupuestos, fotos, seguimiento y plan de ARS 39.999/mes; declara haber hablado con cerca de 200 talleres de Mar del Plata, sin publicar metodología/resultados. STApp publica plan gratuito hasta 30 reparaciones y plan Profesional de ARS 19.999/mes con WhatsApp, stock, presupuestos y ARCA. SST 2.5, Nixora, Flicty, Fixtrack, Kontto y Líder Gestión completan una oferta local amplia.

**Brechas examinadas:** órdenes y seguimiento, presupuestos/diagnóstico/repuestos/caja, garantías, operación multisucursal y conciliación de garantías fabricante–service. Los primeros cuatro flujos están cubiertos por productos existentes; la conciliación de garantías queda como hipótesis, pero no se encontraron fuentes independientes que demuestren frecuencia, impacto económico o falta de cobertura.

**Decisión:** NO-GO para software genérico de talleres/servicios técnicos, órdenes de reparación, seguimiento, stock, caja, garantías o centros autorizados. La competencia es amplia y SAT Global cubre explícitamente el subsegmento autorizado. No se identificó una brecha demostrada que justifique otro producto.

**Límites:** investigación secundaria; sin entrevistas, pruebas funcionales, altas en demos, pilotos, clientes ni pagos. Métricas y beneficios de proveedores son claims comerciales. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables.

**Documento:** [R41 — servicios técnicos y talleres de reparación](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r41-servicios-tecnicos-y-talleres-reparacion.md).


## 2026-11-29 — R42: autoescuelas y academias de conducción

**Pregunta:** ¿las escuelas de manejo tienen un proceso operativo repetido que no esté bien cubierto por software?

**Contexto normativo:** el Código de Tránsito y Transporte de CABA (Ley 2148, Anexo I) incluye requisitos de libros de actas de alumnos/uso de pistas y altas/bajas de vehículos e instructores, seguro y dotación mínima. La fuente consultada contiene modificaciones; no se extrapola a otras jurisdicciones.

**Competencia:** Drivia publica agenda, alumnos, instructores, pagos, web, reservas, CRM de leads, reportes y sucursales; declara 40+ autoescuelas activas. Volante by Kopia ofrece agenda, portales, GPS/foto para validación de clase, rendición de cobros y flota, con ARS 59.000/mes primeros dos meses y luego ARS 80.000. 4driving publica asignación sin choques, packs descontados por minutos reales, instructores habilitados y vencimientos de VTV/seguro. Vialsys ofrece agenda, legajos, flota, cobros, Mercado Pago y bot de WhatsApp. Digital Nexo publica gestión integral desde ARS 69.900/mes. También se identificaron Mi Escuela de Manejo Digital, ManejoTotal, ConduceMax y CEACloud.

**Brechas examinadas:** asignación alumno–instructor–vehículo; packs por minutos dictados; validación de clases; vencimientos de flota; cobros/liquidación de instructores; registros regulatorios. La oferta actual cubre ampliamente los primeros cinco. No se encontró evidencia independiente de una falla repetida en registros regulatorios o de una demanda no cubierta por jurisdicción.

**Decisión:** NO-GO para SaaS generalista de autoescuelas, agenda, packs, cobros, portales, flota, vencimientos, validación GPS o CRM. Al menos nueve proveedores publican soluciones especializadas/adaptadas. No se identificó una brecha actual, independiente y con comprador dispuesto a pagar.

**Hipótesis residual:** formación profesional y flotas especiales (camiones, colectivos, maquinaria agrícola, categorías avanzadas). No se encontraron compradores ni evidencia de que las herramientas existentes fallen en ese segmento; queda sin aprobación.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Logos, adopción y testimonios son claims comerciales. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R42 — autoescuelas y academias de conducción](../01-rubros/07-servicios-operativos-y-profesionales/r42-autoescuelas-y-academias-conduccion.md).


## 2026-11-29 — R43: empresas de control de plagas y fumigación

**Pregunta:** ¿las empresas de control de plagas, fumigación y desinfección tienen una brecha operativa/documental no cubierta?

**Contexto normativo:** ANMAT indica que productos domisanitarios de desinfestación/control de plagas están sujetos a registro según clasificación. Cuando se importan o comercializan/distribuyen con tránsito interjurisdiccional, deben registrarse los establecimientos y productos alcanzados. Esto se refiere a productos/establecimientos de fabricación, importación y comercialización, no a una habilitación universal de aplicadores. Fuentes: ANMAT FAQ y Resolución MERCOSUR 36/2022.

**Evidencia de proceso:** Auvo describe contratos recurrentes, rutas, registro de producto/dosis/lote/puntos tratados, fotos, firma y certificado. Sus ejemplos de problemas (certificados tardíos, papel, rutas WhatsApp, contratos vencidos) son claims comerciales, no mediciones independientes.

**Auditoría competitiva:** PlagasApp publica clientes, agenda, recurrencias, certificados PDF, informes técnicos, productos, vencimientos, remitos y QR de cebaderos. Emplag publica ERP vertical con visitas recurrentes, rutas, certificados bromatológicos, factura, QR, stock, CRM y técnicos móviles. Auvo cubre checklist, producto/dosis/lote, evidencia, firma, certificados, contratos y portal. AteneaSoft publica agenda, órdenes recurrentes, vencimientos, certificados y reportes; BCentral.tech, FumControl, Central MIP y FumiSYS amplían la oferta. BCentral publica plan Plus ARS 191.000/mes; no se verificó volumen de ventas del módulo.

**Brechas examinadas:** certificados, registro de productos/lotes/dosis, contratos recurrentes, rutas y ejecución, portal corporativo, conciliación de monitoreo/consumo/reincidencias. Los primeros cinco están cubiertos por proveedores. La conciliación avanzada queda como hipótesis, pero no hay casos independientes ni compradores identificados.

**Decisión:** NO-GO para SaaS genérico de control de plagas/fumigación, certificados, agenda, rutas, app de técnicos, trazabilidad de dosis o portal de clientes. Hay competencia vertical profunda y no se encontró una brecha actual, repetida e independiente.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas, pilotos, clientes ni pagos. Claims de proveedores no auditados. La normativa de productos no se confunde con requisitos locales de prestación del servicio. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R43 — control de plagas y fumigación](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r43-control-plagas-y-fumigacion.md).


## 2026-11-29 — R44: alquiler y operación de baños químicos/sanitarios portátiles

**Pregunta:** ¿los operadores argentinos de baños químicos para obras, industrias y eventos tienen una brecha de coordinación, mantenimiento, rutas, unidades, disposición de residuos y facturación?

**Evidencia de compra en Argentina:** la Policía Federal publicó la Licitación Pública 0013/2026 para alquiler de baños químicos con desagote, bombeo de desechos, bactericida, reposición de producto y servicios eventuales (publicación 17/07/2026). La UNLaM publicó en abril de 2026 una contratación directa para dos baños químicos con limpieza semanal. Argentina Portátiles y ECO CANNING publican servicios de alquiler, entrega, mantenimiento, limpieza y retiro. Estas fuentes prueban compra/oferta del servicio, no brecha de software.

**Competencia especializada:** ServiceCore ofrece software para portable restroom rental, septic y grease; programación, despacho, rutas, inventario, facturación y app de conductores. PJR Software es vertical y una comparativa secundaria publica USD 65/admin y USD 45/mobile por mes (verificar). PortaPro ofrece unidades, flota, rutas, app y modo offline. CRO/RapidWorks, MCS Rental Software, Routeware y Tank Track cubren operaciones de alquiler, hauling, rutas, prueba de servicio y facturación.

**Brechas examinadas:** inventario/ubicación de unidades; frecuencias de limpieza y rutas; prueba de servicio y disposición; facturación recurrente; documentación y cumplimiento local; operadores pequeños sin software. Los flujos principales están cubiertos por suites especializadas. La localización argentina (ARCA, documentación de disposición final, contratos, soporte y conectividad) queda como hipótesis, pero no hay evidencia de que sea un bloqueo real de adopción ni de disposición a pagar.

**Decisión:** NO-GO para SaaS genérico de alquiler de baños químicos, inventario, rutas, limpieza, tickets y facturación. Hay software especializado profundo; la demanda del servicio no equivale a demanda de un nuevo sistema.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Licitaciones prueban compras de servicios, no problemas de software. Claims de proveedores no auditados; precios comparativos secundarios. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R44 — baños químicos y sanitarios portátiles](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r44-banos-quimicos-y-sanitarios-portatiles.md).


## 2026-11-29 — R45: cooperativas de agua potable

**Pregunta:** ¿las cooperativas argentinas de agua potable tienen una brecha operativa recurrente y desatendida en padrón, medidores, lecturas, facturación, cobranza, mantenimiento o atención al socio?

**Evidencia de segmento:** UNLP/SEDICI (2022) informa 157 cooperativas proveedoras de agua en la provincia de Buenos Aires y visitas a 50 localidades. La OCDE registra 1.407 cooperativas a nivel nacional en una tabla basada en SIPH 2016. Son cifras históricas, no conteo actual ni TAM.

**Auditoría competitiva:** SIA Coop, AquaGest, SINAP-ARG, Ñandutí/DeltaTec, CDS Cooperativas, Elim, GestBit SLME, CoopInfo, ADCP y Todosoft ofrecen módulos verticales para administración de socios, medidores, lecturas, facturación, cobranzas, contabilidad, reclamos, portales y/o lectura offline. Todosoft publica ARS 40.000/mes por razón social y ARS 10.000 por dispositivo extra; no hay ventas verificadas. HydroVision aborda específicamente la lectura de medidores desde fotos/OCR para cooperativas que ya tienen facturación.

**Brechas examinadas:** lectura de campo y conectividad; gestión administrativa/facturación; autogestión y reclamos; mantenimiento de red y calidad del agua. Los primeros tres flujos están cubiertos por proveedores especializados. El último es una necesidad del servicio documentada por UNLP, pero no se demostró que falte software ni que exista comprador con presupuesto para una solución.

**Decisión:** NO-GO para ERP generalista de cooperativas de agua, padrón/lecturas/facturación/cobranza, app genérica de lectura o portal del socio. La oferta local es amplia y no se encontró una brecha independiente, repetida y con disposición a pagar.

**Brechas residuales sin validar:** integración neutral entre apps de lectura y ERPs heredados; migración desde sistemas antiguos; mantenimiento predictivo/calidad del agua. No se encontró evidencia de frecuencia, impacto económico, bloqueo de adopción o presupuesto.

**Límites:** investigación secundaria; UNLP 2022 y OCDE/SIPH 2016 son referencias históricas. Claims de proveedores no auditados; precio de Todosoft publicado pero sin ventas verificadas. Sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R45 — cooperativas de agua potable](../01-rubros/06-ambiente-servicios-publicos-y-energia/r45-cooperativas-agua-potable.md).


## 2026-11-29 — R46: operadores de residuos patogénicos y peligrosos

**Pregunta:** ¿generadores, transportistas y plantas de tratamiento tienen una brecha digital recurrente en manifiestos, cadena de custodia, logística, certificados y documentación?

**Demanda de servicio:** Hospital Garrahan LP 93/2026, San Isidro LP 34/2026, Hospital Posadas LP 85/2025, SENASA LP 0010/2026 y Municipalidad de Azul LP 6/2026 compraron/convocaron servicios de recolección, transporte, tratamiento y disposición final. San Isidro publicó presupuesto oficial de ARS 2.953.680.000; Posadas publicó adjudicación por ARS 366.000.000 para un renglón. Son importes de servicios, no software.

**Sistemas públicos:** Ley 24.051 arts. 12-13 exige manifiesto dentro de su ámbito. SIMEL permite manifiesto electrónico nacional. En Provincia de Buenos Aires, el catálogo oficial de Software Público describe Manifiestos Electrónicos con generación, validación/rechazo/aprobación/cierre, certificados, búsquedas y manifiestos patogénicos por lotes; el instructivo 2026 detalla intercambio batch por archivos. Resolución 85/2012 establece uso obligatorio de manifiestos patogénicos y Resolución 553/2019 conservación documental por diez años.

**Competencia privada:** SERPA/Flowcore publica app web para generadores con historial, manifiestos de recolección y disposición final, cancelación de visitas, perfiles y SLA. INERTECH publica recolección, trazabilidad y tratamiento certificado. GESTIONAR ofrece coordinación de retiros, selección/verificación de operadores, manifiestos y archivo de certificados.

**Brechas examinadas:** emisión/cadena de custodia, coordinación/SLA, interoperabilidad jurisdiccional, diferencias de pesaje/contenedores y certificados tardíos. El flujo documental central ya está cubierto por sistemas públicos en GBA y SIMEL en el ámbito nacional; existen soluciones privadas para operación y generadores. No se encontraron pruebas independientes de fallas repetidas, impacto medible ni compradores dispuestos a pagar por una capa adicional.

**Decisión:** NO-GO para SaaS generalista de manifiestos, certificados, trazabilidad documental, portal de generadores o coordinación básica de retiros. No se descarta todo el sector: reabrir solo ante evidencia concreta de un problema residual repetido, cuantificable, no resuelto por sistemas oficiales/privados y con presupuesto o piloto pago.

**Límites:** investigación secundaria. Las licitaciones prueban compra del servicio, no software; montos no atribuibles a tecnología. Claims privados no auditados; registros GBA no son censo nacional; SIMEL tiene alcance condicionado por Ley 24.051. Sin entrevistas, pruebas, pilotos ni pagos. Sin TAM/MRR/ROI.

**Documento:** [R46 — residuos patogénicos y trazabilidad](../01-rubros/06-ambiente-servicios-publicos-y-energia/r46-residuos-patogenicos-trazabilidad.md).


## 2026-11-29 — R47: alquiler de equipamiento médico domiciliario

**Segmento:** empresas argentinas que alquilan concentradores de oxígeno, CPAP/BiPAP, ventiladores, aspiradores, camas ortopédicas y equipamiento médico para domicilio/instituciones.

**Demanda del servicio:** se identificaron operadores como Labelec, Soporte Vital, ATEMED, RESPIRAR, Seamed, Casa Libra y Oxy Net. Labelec declara más de 1.000 terapias regionales. Boletines oficiales del GCBA documentan compras de alquiler de concentradores en 2025 y 2026. Esto prueba actividad en el servicio, no compra de software.

**Hallazgo competitivo decisivo:** FLAP Alquileres publica una solución argentina específica para equipamiento médico: disponibilidad por período, unidades identificadas, reservas, entregas, devoluciones efectivas y parciales, daños/faltantes, clientes y cobros. La plataforma declara fuera de alcance el mantenimiento, la trazabilidad sanitaria y las certificaciones. También se identificaron suites internacionales DME/HME como Brightree, NikoHealth, WellSky CareTend, ARM, RUX, TrackDME y Rentablez.

**Decisión:** NO-GO para un SaaS generalista de alquiler médico. Las brechas de mantenimiento/sanitización y conciliación con financiadores quedan como hipótesis no validadas; no justifican desarrollo.

**Límites:** investigación secundaria. Sin entrevistas, contactos, pruebas, pilotos, clientes ni pagos. No se estimaron TAM, MRR, ROI ni ahorros. Los montos de compras públicas corresponden al alquiler de equipos, no a software.

**Documento:** [R47 — alquiler de equipamiento médico domiciliario](../01-rubros/05-salud-y-ciencias-de-vida/r47-alquiler-equipamiento-medico-domiciliario.md).


## 2026-11-29 — R48: mantenimiento y recarga de extintores

**Segmento:** talleres argentinos de mantenimiento, reparación y recarga de extintores, para clientes comerciales, industriales, institucionales y flotas.

**Demanda del servicio:** IRAM informa más de 85 talleres con su sello de certificación; el GCBA mantiene un registro público de habilitados. Se identificaron procesos de compra 2026 del Ministerio de Justicia, ANSV, Ministerio de Seguridad PBA y Obra Social del SPF para mantenimiento, control, recarga y pruebas hidráulicas. Los montos públicos son gasto del servicio, no presupuesto de software.

**Hallazgo competitivo decisivo:** SIGEX declara más de 15 años en el mercado y ofrece dos productos: Evolution (medianas/grandes) y Web (pequeñas, cloud). Las páginas del proveedor documentan taller, trazabilidad, repuestos, pruebas hidráulicas, sustitutos, QR/barcode, vencimientos, controles móviles, logística, certificados, reportes, portal y facturación. SIGEX publica testimonios de empresas argentinas y afirma cubrir más de 100 empresas en Latinoamérica; estas cifras y testimonios son claims propios, no auditados.

**Competencia internacional:** FireInspected, FireProof, Inspect Point, Uptick, BuildingReports y GaugeRoute. Algunos publican precios desde USD 49–59/mes, pero no se asume adecuación normativa argentina.

**Decisión:** NO-GO para SaaS generalista de mantenimiento/recarga de extintores. La competencia argentina ya cubre los procesos centrales y ofrece una versión online para talleres pequeños. No se probó una brecha repetida y pagable en offline, interoperabilidad o gestión de sistemas de incendio más amplios.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas, pilotos, clientes ni pagos. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R48 — mantenimiento y recarga de extintores](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r48-mantenimiento-recarga-extintores.md).


## 2026-11-29 — R49: laboratorios de calibración metrológica

**Segmento:** laboratorios argentinos que prestan servicios de calibración o realizan calibraciones bajo ISO/IEC 17025.

**Compradores y actividad:** se identificaron CNEA/LCIM, CIPEM, WIKA Argentina, Testo Argentina y FAdeA. El OAA mantiene registro público de entidades acreditadas, pero el total general de 336 resultados incluye varios esquemas y no debe confundirse con laboratorios de calibración. El Plan Nacional de Calidad contiene una referencia histórica de 25 laboratorios acreditados y 46 de la antigua Red SAC; no es un conteo vigente. En enero de 2026 el Gobierno informó 58 laboratorios incorporados/reconocidos tras la disolución de la Red SAC, cifra que no corresponde exclusivamente a calibración.

**Competencia:** Axiospec publica gestión cloud en español, captura offline, incertidumbre, certificados, trazabilidad y precios de USD 59–399/mes, además de un plan gratuito de 50 instrumentos. Calibra Fácil publica software open source MIT con GUM, flujo ISO/IEC 17025, certificados, firma, portal y desktop offline; su repositorio declara uso previo como SaaS en laboratorios brasileños, sin verificación independiente. Calibix y las suites GAGEtrak, IndySoft, Fluke MET/CAL, Beamex CMX, GageList y Qualer amplían la oferta.

**Brechas examinadas:** adaptación a OAA/trazabilidad local, transición institucional 2026, integración de instrumentos y sistemas heredados. No se halló evidencia independiente de repetición, impacto, falta de cobertura ni disposición a pagar.

**Decisión:** NO-GO para SaaS generalista de gestión de laboratorios de calibración. La oferta existente cubre los flujos técnicos principales y el tamaño actual del segmento comprador argentino no está demostrado. Ninguna brecha residual alcanzó evidencia suficiente para GO.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Los precios y capacidades de proveedores son declaraciones publicadas, no ventas verificadas. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R49 — laboratorios de calibración metrológica](../01-rubros/01-industria-manufactura-y-calidad/r49-laboratorios-calibracion-metrologica.md).


## 2026-11-29 — R50: laboratorios de análisis clínicos y bioquímicos

**Pregunta:** ¿los laboratorios clínicos argentinos tienen una brecha repetida y pagable en LIS, integración de analizadores, resultados, facturación y relación con pacientes/obras sociales?

**Demanda:** FBA informa alrededor de 900 laboratorios acreditados por su PAL en 18 provincias, tras más de 9.000 auditorías desde 1994. No es censo de todos los laboratorios. Cómo lo Mido lista 6.255 registros y advierte que algunos no están verificados o actualizados. CABA y PBA publican trámites y requisitos de habilitación.

**Competencia local:** HÉLIX publica integración HL7/ASTM, analizadores, ManLab/Qualium, FABA/PAMI/IOMA, migración, portal y operación local. BioData/LabWin declara desarrollar software para laboratorios desde 1977 y ofrece flujos administrativos, técnicos, interfaces bidireccionales, control de calidad y productividad. SisLab publica planes anuales de ARS 31.500–37.000/mes y ficha externa de precios mensuales de ARS 34.000–40.000 (03/11/2026), con protocolos, resultados, prácticas, cálculos, informes, WhatsApp y turnos. Control Salud publica un precio histórico de ARS 110.000 válido hasta 31/01/2026, no vigente a la fecha de esta ronda.

**Anatomía patológica:** PathoFlow publica ARS 250.000/mes por laboratorio y cubre ingreso, macroscopía, técnica, diagnóstico, informe, cobranza y estadísticas. Pathology Assistant, Juno y Citorush también publican soluciones específicas.

**Brechas examinadas:** conectividad con analizadores, financiadores, migración, operación offline, seguridad y doble carga. Los proveedores existentes ya cubren las capacidades centrales. No se encontró evidencia independiente de fallas repetidas no resueltas ni disposición a pagar por una alternativa.

**Decisión:** NO-GO para un nuevo LIS/SaaS generalista de laboratorios clínicos argentinos. Hay proveedores locales especializados y opciones económicas para laboratorios pequeños. La existencia de mercado y de acreditaciones no demuestra una brecha de software desatendida.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. El dato de FBA no es censo total; el directorio privado no es registro oficial. Precios y capacidades de proveedores no equivalen a ventas verificadas. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R50 — laboratorios de análisis clínicos y bioquímicos](../01-rubros/05-salud-y-ciencias-de-vida/r50-laboratorios-analisis-clinicos.md).


## 2026-11-29 — R51: profesionales y consultoras de Higiene y Seguridad laboral

**Pregunta:** ¿los profesionales independientes y consultoras argentinas que prestan servicios externos de Higiene y Seguridad tienen una brecha operativa repetida, no cubierta y con presupuesto para un nuevo SaaS?

**Demanda y normativa:** la Resolución SRT 905/2015 define funciones y registros para los Servicios de Higiene y Seguridad y Medicina del Trabajo: relevamientos, mapa y evaluación de riesgos, capacitaciones documentadas, informes periódicos y mantenimiento de registros. La normativa demuestra trabajo documental y operativo, no disposición a comprar software. No se halló un censo público actual fiable del número de profesionales/consultoras que componen el mercado comprador.

**Competencia local:** Favax publica ARS 100.000/mes hasta 10 clientes y ARS 130.000/mes para 11–25; otra sección mostró ARS 99.000 promocional. SIGMETRÍA publica ARS 30.000 para profesional, ARS 143.750 para consultora chica y ARS 285.000 para consultora media. Inditia Safe publica ARS 34.900/mes profesional y ARS 79.900/mes estudio. Gister publica ARS 15.900/mes Pro y ARS 29.900/mes Premium. Safety Panel publica planes de USD 120, 300 y 750/mes para consultoras. INTELI Gestión publica desde ARS 129.900/mes. SystemIdea SeH ofrece una suite SaaS para consultoras sin precio público consultado.

**Cobertura:** los productos publican módulos para cartera multiempresa/establecimiento, agenda, visitas, inspecciones, riesgos, mediciones, capacitaciones, EPP, informes, vencimientos, contratos, honorarios, facturación, permisos por profesional, portales de cliente y/o IA. La competencia cubre prácticamente todas las brechas inicialmente consideradas.

**Decisión:** NO-GO para otro SaaS generalista de profesionales y consultoras de Higiene y Seguridad. Hay oferta local profunda con precios publicados y propuestas específicas. No se encontró evidencia independiente de una brecha repetida, no resuelta y pagable. Los precios son señales de monetización intentada, no ventas ni adopción comprobadas.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Claims de producto, clientes y resultados no auditados. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R51 — software para profesionales y consultoras de Higiene y Seguridad laboral](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r51-consultoras-higiene-seguridad.md).


## 2026-11-29 — R52: empresas conservadoras de ascensores

**Pregunta:** ¿existe una brecha operativa repetida, no cubierta y con presupuesto para un nuevo SaaS de mantenimiento y gestión de conservadoras argentinas?

**Demanda y regulación:** el Código de Edificación de CABA exige servicio de mantenimiento y asistencia técnica para medios mecánicos de elevación. El GCBA requiere permiso anual para empresas conservadoras, aceptación/rechazo de equipos asignados y actualización de informes de conservación en el sistema digital. La Cámara de Ascensores y Afines lista 44 empresas asociadas de varias categorías; no es un censo de conservadoras ni del mercado nacional.

**Competencia directa:** Elevar App ofrece ERP cloud para conservadoras con edificios/equipos, rondas, técnicos, remitos QR con geolocalización/firma, facturación masiva ARCA multi-CUIT, stock, compras, gastos y asistente IA; prueba gratuita de 15 días, sin precio público consultado. LiftManager publica ARS 99.000/mes con app de técnicos, panel, historial por edificio/equipo, QR, portal del consorcio, alertas y soporte. Ascento publica ARS 69.000/119.000/169.000 por mes, según cantidad de máquinas y técnicos; cubre edificios, equipos, mantenimientos, órdenes, remitos, QR, presupuestos e informes.

**Sistemas públicos:** CABA ofrece un sistema oficial de conservación edilicia que registra elevadores, empresas, estados y códigos QR. No sustituye la gestión interna completa, pero cubre parte de la documentación jurisdiccional.

**Brechas examinadas:** rondas, técnicos, órdenes, historial, QR, remitos, portales, abonos, facturación y stock. La oferta local cubre los procesos centrales. La interoperabilidad multi-jurisdicción queda como hipótesis sin evidencia independiente de repetición, impacto ni presupuesto.

**Decisión:** NO-GO para otro SaaS generalista de empresas conservadoras de ascensores. Hay al menos tres productos argentinos especializados con precios públicos en dos de ellos. No se probó una brecha residual pagable.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas, pilotos, clientes ni pagos. Precios y capacidades son declaraciones comerciales no auditadas. La lista de CAA no es censo; la regulación de CABA no se extrapola automáticamente al país. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R52 — software para empresas conservadoras de ascensores](../01-rubros/04-servicios-tecnicos-y-mantenimiento/r52-empresas-conservadoras-ascensores.md).


## 2026-11-29 — R53: mandatarios y gestorías del automotor

**Pregunta:** ¿existe una brecha operativa repetida, no cubierta y con presupuesto para otro software argentino de gestión de mandatarios y gestorías automotoras?

**Compradores:** mandatarios matriculados independientes, gestorías con varios operadores y agencias que gestionan trámites registrales. No se encontró un censo nacional actualizado y fiable de compradores potenciales.

**Canal oficial:** la DNRPA mantiene un portal para mandatarios y el Sistema Integral de Trámites Electrónicos (SITE), además de Registro de Mandatarios, consulta por CUIT, normativa y notificaciones. Desde el 15/05/2025 las solicitudes de inscripción y renovación/reválida de matrícula se tramitan por TAD.

**Competencia:** Argestor publica planes mensuales de ARS 24.900 (mandatario), ARS 39.900 (gestoría, hasta 10 miembros) y ARS 49.900 (agencia), con presupuestos, vehículos, clientes, liquidaciones, caja, formularios, sellados por jurisdicción y reportes. Gestor AR publica ARS 39.900/mes o ARS 379.900/año, con trámites ilimitados, formularios, cuentas corrientes, caja, delegaciones y recordatorios. Gestoría Automotor publica ARS 15.999, 25.999 y 49.999/mes según plan, con trámites, clientes, cobros, checklist, portal, WhatsApp y auditoría de equipo. Autoforms publica licencias anuales por volumen de trámites. Multita publica desde ARS 49.000/mes para consultas/cotización de multas en 44 jurisdicciones y declara más de 100 gestores/estudios usuarios; este último dato es claim del proveedor no auditado.

**Brechas examinadas:** seguimiento, documentación, formularios, presupuestos, sellados, liquidaciones, caja, delegación, WhatsApp, portal y multijurisdicción. La oferta revisada cubre las funciones centrales. Una posible brecha en integración SITE, observaciones/subsanaciones o sincronización de estados no se pudo demostrar con evidencia independiente.

**Decisión:** NO-GO para otro SaaS generalista de gestión de mandatarios y gestorías del automotor. Los precios publicados muestran monetización intentada, no ventas verificadas, y no apareció un problema residual con evidencia de repetición y disposición a pagar.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Precios, funciones y claims de uso no auditados. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R53 — mandatarios y gestorías del automotor](../01-rubros/03-comercio-finanzas-y-administracion/r53-mandatarios-gestorias-automotor.md).


## 2026-11-29 — R54: software para clínicas y consultorios veterinarios

**Segmento:** consultorios independientes, clínicas y hospitales veterinarios argentinos.

**Demanda y compradores:** veterinarios independientes, clínicas con recepción/equipos y hospitales con internación, cirugía y laboratorio. El Consejo Profesional de Médicos Veterinarios informó 407 locales auditados en CABA entre enero y abril de 2025, incluidos 174 consultorios y 6 clínicas; no es un censo nacional. Una base comercial basada en Google Maps lista 4.166 registros veterinarios, pero puede estar incompleta/desactualizada y no es fuente oficial.

**Competencia:** comparador sectorial actualizado en octubre/noviembre de 2026 releva 11 sistemas argentinos y nueve con precios publicados. Entre ellos GVET (ARS 15.000–20.000/mes), Aturna VET (gratis–ARS 120.000), MASCOTia (ARS 20.000–30.000), NALIX (ARS 20.000), Vet 360iA (gratis–ARS 49.000), VetApp (ARS 29.999–119.000), VetPanel (ARS 50.000–80.000), IMATEC Vet, SimpleTurno, Veteris y VetSoft. Se identificaron además VetFlow y EasyVet. Funciones declaradas: agenda, historia clínica, vacunas, recetas, inventario, caja, facturación ARCA, recordatorios, portales, multi-sucursal e IA.

**Fricciones públicas:** Reddit contiene testimonios internacionales sobre integración de laboratorios, reportes, inventario, migración y usabilidad de sistemas veterinarios. Un hilo sobre inventario describe conteos manuales en un hospital con varios departamentos; otro sobre documentación menciona carga administrativa y uso de dictado. Son casos y opiniones extranjeras, no prueba de frecuencia ni disposición a pagar en Argentina.

**Brecha hipotética:** documentación clínica asistida por voz integrada al PIMS existente. No se verificó frecuencia local, compatibilidad técnica, demanda ni compromiso de pago. Inventario por departamento e interoperabilidad tampoco se validaron como brechas locales.

**Decisión:** NO-GO para otro SaaS generalista veterinario. Competencia local intensa y cobertura funcional amplia. No desarrollar agenda/HC/stock/caja ni un asistente IA genérico. La herramienta de documentación por voz queda como hipótesis a validar, no como oportunidad GO.

**Límites:** investigación secundaria; sin entrevistas, pruebas, contactos, pilotos, clientes ni pagos. Precios y funciones son declaraciones públicas; claims de usuarios/calificaciones no auditados. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R54 — software para clínicas y consultorios veterinarios](../01-rubros/05-salud-y-ciencias-de-vida/r54-software-veterinarias.md).


## 2026-11-29 — R55: administración de alquileres para inmobiliarias argentinas

**Pregunta:** ¿existe una brecha operativa repetida, no cubierta y con presupuesto para otro SaaS de administración de alquileres?

**Compradores:** corredores matriculados, titulares de inmobiliarias, administradores profesionales y equipos que liquidan contratos de terceros. CUCICBA mantiene un directorio de matriculados/oficinas con advertencia de datos incompletos. Una nota periodística cita unos 40.000 corredores matriculados agrupados en COFECI, pero no se usa como censo de inmobiliarias ni de compradores activos.

**Dolor reportado:** ajustes por índices, pagos parciales, mora, comprobantes dispersos, gastos/arreglos y liquidaciones a propietarios. Las fuentes principales son publicaciones de proveedores y un testimonio en Reddit de un participante de una inmobiliaria familiar; se clasifican como señales cualitativas, no como evidencia representativa.

**Competencia:** FORUX, Llavego, Krenta, Rentaloop, Ubiquo, Renteric, Rentik, Habita, Inmu, Inmosoft y otros productos argentinos. Los sitios publican planes gratuitos y suscripciones mensuales, con precios observados desde ARS 14.900 hasta más de ARS 140.000 según producto, cartera y condiciones. La oferta incluye contratos, índices, cobranzas, pagos parciales, recibos, liquidaciones, portales, ARCA, IA para importar contratos y, en productos recientes, mantenimiento y conciliación.

**Brecha residual:** no se encontró evidencia independiente de que conciliación de pagos, arreglos, liquidaciones, permisos multiempresa o mensajería permanezcan desatendidos. Productos existentes ya anuncian varias de estas capacidades.

**Decisión:** NO-GO para SaaS generalista de administración de alquileres. El dolor es verosímil, pero la competencia local es extensa y la evidencia no demuestra una brecha repetida y pagable. Continuar con otra vertical en R56.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Precios y funcionalidades son declaraciones públicas; no se verificaron ventas, retención ni adopción. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R55 — administración de alquileres para inmobiliarias](../01-rubros/10-inmobiliario-y-administracion-de-alquileres/r55-administracion-alquileres-inmobiliarias-argentina.md).


## 2026-11-29 — R56: software para residencias geriátricas y hogares de adultos mayores

**Pregunta:** ¿existe una brecha operativa repetida, desatendida y con presupuesto para un nuevo software argentino para residencias de larga estadía?

**Compradores:** titulares y directores de residencias, administradores de grupos, responsables de enfermería y dirección médica. Un cruce secundario de BienCuidar sobre padrones de PAMI, REFES, CABA y listados municipales/provinciales informa 3.195 residencias activas al 08/10/2026 y reconoce que no existe un registro único y completo. Orbi publica 6.125 establecimientos, pero incluye categorías diferentes (centros de jubilados, hogares y centros de día), por lo que no se comparan ambas cifras ni se usa la cifra mayor como mercado comprador.

**Dolores reportados:** medicación, conciliación y registro de administración; traspaso entre turnos; ocupación de camas; dotación y turnos; stock de medicamentos/insumos; comunicación familiar; cuotas, financiadores, facturación y documentación de auditoría. Parte de estas descripciones procede de proveedores que comercializan software, por lo que se clasifican como señales cualitativas y no como evidencia independiente de frecuencia.

**Marco:** la Resolución 3315/2023 promueve mejora continua y calidad centrada en la persona, pero el proceso oficial de reconocimiento no fiscaliza ni controla. La Resolución 2724/2023 describe comités de calidad y seguridad en establecimientos sociosanitarios y destaca polimedicación y conciliación; no se interpreta como prueba de demanda pagable de software.

**Competencia:** Geriapp publica desde ARS 140.000/mes para hasta 10 residentes; Gentrix ARS 120.000/mes por residencia; PERTS ARS 120.000–420.000/mes según plazas; GERIGES USD 40–120/mes; MedIT Care Enterprise desde ARS 290.000/mes + IVA. También se identificaron InReside, Inforint AM, Intway y SGG Software. La cobertura anunciada incluye residentes, historia clínica, medicación, enfermería, turnos, camas, stock, familias, facturación ARCA, financiadores, documentación, permisos y multi-sede.

**Brechas examinadas:** medicación, continuidad de turnos, dotación, auditorías, financiadores, familias e interrupciones de conectividad. No se encontró una brecha residual con evidencia independiente de repetición, falta de cobertura, comprador y presupuesto.

**Decisión:** NO-GO para otro SaaS generalista de gestión geriátrica. La oferta especializada local es extensa y algunos proveedores ofrecen precios públicos, prueba, contratación o módulos a medida. No desarrollar esta formulación. Continuar con R57 en otra vertical.

**Límites:** investigación secundaria; sin entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Los precios y funcionalidades son declaraciones públicas. El recuento de BienCuidar es un cruce secundario de registros, no censo oficial nacional; el dato de Orbi incluye categorías distintas. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R56 — software para residencias geriátricas](../01-rubros/05-salud-y-ciencias-de-vida/r56-software-residencias-geriatricas-argentina.md).


## R57 — Catering, viandas y comedores corporativos en Argentina (2026-11-29)
**Veredicto: NO-GO** para otro SaaS generalista. Se identificaron compradores operativos y demanda por servicios de alimentación, pero la oferta de software vertical ya cubre pedidos multicanal, menús, producción, compras, stock, despacho, conciliación, comedores, copagos y reportes. Competidores con precios públicos: Cookep (desde USD 100/mes), Punto Viandas (desde ARS 46.900/mes), Nexo Impulsa (ARS 39.990–79.990/mes) y Meal Track Hub (ARS 30.000–69.000/mes), además de SPA Lunch, HiFood, gesti.ar y Brinden. Cookep publica +145.000 comidas en tres meses y +80 empresas en una plataforma; Punto Viandas publica +60 empresas y más de 2,1 millones de pedidos a marzo de 2026. Son datos propios de proveedores, no auditorías independientes. La normativa de trazabilidad alimentaria no demuestra una brecha comercial desatendida. No se encontró un flujo residual con repetición independiente, comprador y presupuesto verificables. Investigación secundaria sin entrevistas, pilotos ni pagos propios. Documento: [R57](../01-rubros/11-alimentos-gastronomia-y-catering/r57-software-catering-viandas-comedores-argentina.md).


## R58 — Software de gestión para clubes deportivos en Argentina (2026-11-29)
**Veredicto: NO-GO** para otro SaaS generalista. Compradores identificados: comisiones directivas, tesorerías, secretarías, administradores y coordinadores deportivos. Dolores observados: morosidad, conciliación de pagos, padrones, becas, comunicación, acceso, aptos médicos, reservas, torneos y contabilidad. Infobae publicó cifras de CuotaQ sobre 400 clubes usuarios: mora media del 48% en 2025 y 52% en agosto de 2026; no son estadísticas oficiales. CuotaQ también cita encuesta Táctica de 325 respuestas autoseleccionadas. Competencia local numerosa: Clubin (gratis hasta 50; planes ARS 69.000–189.000), Clubbi (gratis hasta 60; ARS 25.000–120.000), GestiónClub (gratis hasta 65), Klub (ARS 14.990–54.990), CuotaQ (desde ARS 50.000 + IVA), Clubify (USD 20–100), Lila, GoClub, SIGCLU, BRIO y otros. Los flujos centrales están cubiertos por varios productos; no apareció una brecha residual pagable y repetida. Investigación secundaria sin entrevistas, pruebas, pilotos ni pagos propios. Documento: [R58](../01-rubros/12-deportes-y-clubes/r58-software-gestion-clubes-deportivos-argentina.md).


## 2026-11-29 — R59: operadores de turismo estudiantil y viajes de egresados

**Veredicto: NO-GO** para otro ERP/SaaS generalista. La regulación argentina implica contratos, pólizas, prestadores, destinos y carga documental; sin embargo, existen competidores verticales directos. Pupil/Softur cubre contratos por colegio, pasajeros, liberados, cuotas, chequeras, cobranzas, reportes, autogestión, manifiestos y seguros. Pax Manager declara contratos, CRM, recaudación, conciliación bancaria, ARCA, portal de pasajeros y automatización de pólizas. iEVT cubre planes de cuotas por familia, ajustes, cobros y recordatorios; sus planes generales publicados son ARS 78.000/112.000 mensuales con pago trimestral, no precio confirmado del módulo estudiantil. GTOUR cubre contratos, chequeras, contingentes, recaudación, proveedores, logística y reporting. No se encontró evidencia independiente de una brecha residual repetida y pagable. Investigación secundaria, sin entrevistas, pruebas, pilotos ni pagos. Documento: [R59](../01-rubros/13-turismo-y-viajes/r59-software-turismo-estudiantil-argentina.md).


## 2026-11-29 — R60: software para playas de estacionamiento y cocheras

**Veredicto: NO-GO** para otro SaaS generalista. Compradores identificables: dueños/administradores de playas, garages y operadores multi-sede. Necesidades: registro por patente, tickets, tarifas, caja por turno, abonados, ocupación, reservas, facturación ARCA, QR, cámaras y barreras. Competencia: Staciona (ARS 9.900–39.900/mes), FAMA (ARS 30.000/mes), ParkOS, ParkGO, AdminParking (USD 99/mes hasta 50 espacios + USD 50 por bloque adicional), FacilParking, ADDPark, E-PARKING, TicketControl, Yrix Park, Parqueadero.app, Sintesys, Grandi y Asociados, JR-Parking, Kaelco, ParkingNube, ZonaPark, uParking, Adiasoft y Partrax. La oferta cubre los flujos principales, desde soluciones mobile-first económicas hasta sistemas integrados con hardware. No se halló brecha residual con evidencia independiente de repetición y presupuesto. Investigación secundaria sin entrevistas, pruebas, pilotos ni pagos. Documento: [R60](../01-rubros/14-comercio-minorista-y-estacionamientos/r60-software-estacionamientos-cocheras-argentina.md).


## 2026-11-29 — R61: software de gestión para ópticas en Argentina

**Pregunta:** ¿hay una brecha operativa repetida y pagable para un nuevo software integral dirigido a ópticas independientes y cadenas pequeñas/medianas?

**Hallazgos:** la operación especializada comprende recetas, órdenes/sobres, seguimiento de laboratorio, stock, compras, señas/saldos, obras sociales y liquidaciones, caja, ARCA y multi-sucursal. Se identificaron OptiGest, Optix, Medical Care Ópticas, Óptica Simple, OptiABI, Visionsoft, SIVO, Optia, Softic, Optodata/Moebius/Optolab, NexHub y Vektra ERP. Varios publican precios y pruebas gratuitas; sus funciones y claims de uso no se auditaron. COPBA publica convenios, documentación y planillas de obras sociales para ópticas habilitadas en PBA.

**Brechas examinadas:** liquidaciones de obras sociales, diferencias entre presentado y cobrado, seguimiento de laboratorio, inventario y conexiones con prestadores. Los productos existentes ya anuncian cobertura de los flujos principales. No se encontró evidencia independiente de un problema residual repetido, desatendido y con presupuesto.

**Decisión:** NO-GO para otro SaaS generalista de ópticas. Los precios publicados prueban monetización intentada, no ventas ni retención.

**Límites:** investigación secundaria; sin entrevistas, contactos, demos, pruebas, pilotos, clientes ni pagos. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R61 — software de gestión para ópticas](../01-rubros/15-salud-visual-y-opticas/r61-software-gestion-opticas-argentina.md).


## 2026-11-29 — R62: software para laboratorios dentales en Argentina

**Pregunta:** ¿existe una brecha operativa repetida y pagable para un nuevo SaaS B2B dirigido a laboratorios dentales/protésicos?

**Evidencia de problemas:** documentos académicos públicos de UdeSA contienen entrevistas y análisis cualitativos que describen pedidos recibidos por WhatsApp, órdenes con información incompleta, cambios de último momento, planillas caseras, demoras logísticas y retrasos de cobranza. La muestra es acotada y no representativa; no permite estimar prevalencia ni disposición de pago.

**Competencia identificada:** AlGest, Soluciones FE, ROMA, Denteo Lab, MOLAB, CinloLabs, Fabrikdent y LabPocket. Sus sitios publican cobertura de órdenes, portales, trazabilidad, producción por etapas, técnicos internos/externos, materiales, costos, cuentas corrientes, cobranza y archivos digitales. Precios visibles desde ARS 25.000/mes y USD 49/mes en algunos productos. Son declaraciones de proveedores, no ventas verificadas.

**Decisión:** NO-GO para otro sistema integral. Las brechas detectadas ya aparecen cubiertas por proveedores verticales; no se halló una brecha residual repetida con presupuesto verificable.

**Límites:** investigación secundaria, sin contactos ni entrevistas propias, demos, pruebas, pilotos, clientes o pagos. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R62 — laboratorios dentales](../01-rubros/05-salud-y-ciencias-de-vida/r62-software-laboratorios-dentales-argentina.md).


## 2026-11-29 — R63: software para distribuidoras de gas envasado

**Pregunta:** ¿hay una brecha operativa repetida y pagable para un nuevo SaaS dirigido a distribuidoras argentinas de GLP envasado?

**Compradores y universo:** titulares y administradores de distribuidoras, responsables de depósito, despacho, caja y reparto. Un informe de Jefatura de Gabinete ante Diputados, con datos RNIGLP, registra 376 distribuidores de envases de hasta 45 kg. Es un universo de operadores inscriptos, no un censo de compradores SaaS activos.

**Flujos:** pedidos, rutas, choferes, envases llenos/vacíos por cliente/camión/depósito, precios por zona, cobros en ruta, rendiciones, cuentas corrientes, ARCA y reportes.

**Competencia:** AppDeliveryGas ofrece plan gratuito para un vehículo y plan Empresa a cotizar; Reparto.cloud publica planes ARS 39.999/74.999/99.999 al mes y anuncia trazabilidad, rutas, cobros y pedidos automáticos; Adiasoft ofrece ERP multirrubro configurado para distribuidoras, aunque su página de precios aclara que en Argentina la facturación aún no es fiscal ARCA; XpertoGas y ERPgas muestran cobertura vertical adicional. CualSistema relevó ocho sistemas para distribuidoras en general, cinco con precios verificados, pero no todos son específicos de GLP.

**Brecha examinada:** conciliación de envases, rendición de choferes, offline e integración ARCA. Los proveedores directos ya anuncian cobertura de gran parte de esos flujos. No se halló evidencia independiente de un problema residual repetido y presupuestado.

**Decisión:** NO-GO para otro SaaS integral de distribuidoras de gas envasado. El universo de compradores existe y la categoría tiene oferta comercial, pero no se demostró una brecha desatendida con presupuesto verificable.

**Límites:** investigación secundaria; sin entrevistas, contactos, demos, pruebas, pilotos, clientes ni pagos. Los precios y claims son declaraciones de proveedores, no ventas verificadas. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R63 — software para distribuidoras de gas envasado](../01-rubros/02-logistica-transporte-y-agro/r63-software-distribuidoras-gas-envasado-argentina.md).


## 2026-11-29 — R64: software para empresas de transporte escolar en Argentina

**Pregunta:** ¿existe una brecha operativa repetida, desatendida y con presupuesto para un nuevo software dirigido a transportistas escolares independientes y empresas con flotas y rutas recurrentes?

**Compradores:** titulares de empresas, coordinadores de flota y responsables administrativos. No se encontró un padrón nacional público y consolidado de empresas activas que permita estimar compradores de software.

**Marco:** la Provincia de Buenos Aires define el servicio escolar como traslado de educandos mediante abonos mensuales y regula habilitaciones y fiscalización, con participación municipal según convenios. La AGCBA auditó el circuito porteño de transporte escolar de 2024: en una muestra de 85 partes de recepción definitiva encontró omisiones en remitos y facturas y falta de validación CAE/CAI en 66 legajos; también observó limitaciones de trazabilidad y control operacional. Es evidencia independiente de problemas en contrataciones públicas porteñas, no una muestra representativa de transportistas privados.

**Competencia:** Tu Combi publica ARS 99.900–599.900+/mes según cantidad de combis y ofrece seguimiento, asistencia, app para familias, abonos y pagos; CombiGo publica ARS 87.000–250.000/mes según flota y ofrece alumnos, recorridos, asistencia, calendario escolar, cobranzas, facturación y liquidaciones; miRuta School publica planes de ARS 79.000–115.000/mes con GPS, avisos e historial. También se identificaron ServisX, Busbanz y GeoEscolar, con funciones de rutas, seguimiento, asistencia y comunicación.

**Brechas examinadas:** habilitaciones/documentación, asistencia y trazabilidad, abonos/cobranzas, contratos institucionales y protección de datos de menores. Los competidores directos ya anuncian cobertura de la mayor parte de los procesos. La auditoría pública no demuestra que las empresas privadas tengan una necesidad desatendida ni presupuesto para otro producto.

**Decisión:** NO-GO para otro SaaS integral de transporte escolar. Hay compradores y proveedores comerciales, pero no se encontró una brecha residual repetida con presupuesto verificable.

**Límites:** investigación secundaria; sin entrevistas, contactos, demos, pruebas, pilotos, clientes ni pagos. Los precios y funciones son declaraciones de proveedores, no ventas verificadas. La auditoría AGCBA se limita a una muestra de contrataciones públicas de CABA. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R64 — software para empresas de transporte escolar](../01-rubros/16-transporte-escolar-y-movilidad-escolar/r64-software-transporte-escolar-argentina.md).


## 2026-11-29 — R65: alquiler de mobiliario y equipamiento para eventos

**Segmento:** empresas argentinas que alquilan sillas, mesas, vajilla, mantelería, livings, carpas, gazebos y equipamiento para eventos sociales y corporativos.

**Compradores:** titulares y administradores, responsables comerciales, encargados de depósito y coordinadores de entregas/retiros.

**Evidencia de mercado:** directorios sectoriales publican proveedores de alquiler de mobiliario y vajilla en varias ciudades. Loqal informa estimaciones de búsquedas relacionadas con alquiler de mobiliario, pero esos datos no son un censo ni una medida de compras de software.

**Competencia argentina:** RentalFlow publica setup ARS 300.000 y ARS 40.000/mes, y muestra Chaina Rental, Ikono Utilleria y Ekeka Rental como clientes; gesti.ar publica ARS 60.000/mes básico y ARS 80.000/mes para Combo Alquiler; FLAP ofrece una solución específica con stock por cantidad, reservas por rango, entregas, devoluciones parciales y faltantes. Goodshuffle Pro y otras suites internacionales amplían la competencia.

**Decisión:** NO-GO para otro sistema generalista. Los procesos centrales están cubiertos y no se encontró una brecha residual repetida con presupuesto verificable.

**Límites:** investigación secundaria; sin entrevistas, demos, pruebas, pilotos, clientes ni pagos. Los precios y testimonios son claims de proveedores. No se estimaron TAM, MRR, ROI ni ahorros.

**Documento:** [R65 — alquiler de mobiliario y equipamiento para eventos](../01-rubros/17-alquileres-y-equipamiento-para-eventos/r65-software-alquiler-equipamiento-eventos-argentina.md).
