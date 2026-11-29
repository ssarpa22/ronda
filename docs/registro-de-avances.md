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
