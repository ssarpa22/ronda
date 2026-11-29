# Undécima ronda: evidencia operativa, auditorías y competencia ServiCentral

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria. No hubo entrevistas, contacto comercial, pilotos ni pagos.  
**Decisión:** mantener el MVP bloqueado. La evidencia confirma trabajo administrativo real en control de plagas, pero también revela un competidor argentino especializado con cobertura funcional y precios públicos. La oportunidad no está demostrada.

## 1. Hallazgo nuevo: ServiCentral es competencia directa

ServiCentral se presenta como software para empresas de fumigación/control de plagas, mantenimiento y servicios. Su oferta pública reúne:

- CRM, clientes, presupuestos y oportunidades.
- Contratos y planes.
- Planificación, agendas y rutas.
- App técnica, operarios y órdenes de servicio.
- Productos, documentación y portal.
- Facturación y cobranzas.
- Migración y preparación de datos, configuración y capacitación según propuesta.

En su página de precios consultada publica estos importes mensuales en ARS:

| Plan | Precio publicado | Usuarios incluidos |
|---|---:|---:|
| Standard | ARS 121.000 | 2 |
| Plus | ARS 191.000 | 5 |
| Pro | ARS 281.000 | 7 |

La implementación se cotiza aparte. Los precios son una captura de la web consultada y pueden cambiar; no deben tratarse como cotización vigente garantizada.

**Implicación:** Ronda no puede diferenciarse simplemente con clientes, presupuestos, visitas, rutas, órdenes, documentos o facturación. ServiCentral ya comunica ese conjunto. También demuestra que existe un competidor dispuesto a publicar un precio de software vertical en Argentina, aunque no demuestra cuántos clientes pagan esos planes ni su retención.

Fuentes:
- https://servicentral.tech/planes
- https://servicentral.tech/es_AR
- https://servicentral.tech/software-para-empresas-de-fumigacion

## 2. Señal de adopción: caso Legion PRECO, con cautela

ServiCentral publica un caso de éxito de Legion PRECO S.R.L., empresa de control de plagas de Buenos Aires. Según el proveedor, antes gestionaba órdenes de servicio y presupuestos con Excel, WhatsApp y documentos impresos; después incorporó órdenes, rutas automáticas y CRM. El proveedor afirma una reducción del 50% de tareas administrativas y eliminación de errores por carga duplicada.

**Calidad de evidencia:** es un caso publicado por el vendedor, no una auditoría independiente ni una entrevista propia. No se verificaron facturación, duración del uso, satisfacción, retención ni el porcentaje de ahorro. La información registral pública consultada identifica a Legion PRECO como una SRL activa del rubro, pero no permite validar el resultado comercial del caso.

Fuentes:
- https://www.servicentral.tech/es_AR
- https://indicadores.ar/empresa/33715132449-legion-preco-srl
- https://limpieza.dir.ar/empresa/legion-preco-s-r-l-caba/

## 3. Evidencia independiente: auditoría de la AGCBA sobre control de plagas

La Auditoría General de la Ciudad de Buenos Aires publicó en marzo de 2026 una auditoría de desempeño del Programa 57 — Control de Plagas, período 2024. No es una auditoría de software comercial ni de una pyme contratista: analiza la gestión pública y la fiscalización del servicio. Aun así, documenta con precisión los problemas que aparecen cuando la operación depende de planillas, archivos y formularios mal normalizados.

Hallazgos relevantes del informe:

- No existía un documento formal, consolidado y resguardado con fechas planificadas, establecimientos, tareas, direcciones, zonas y responsables; la dispersión de archivos dificultaba el control y aumentaba riesgo de pérdida, duplicación e incongruencias.
- Los registros en Excel tenían campos libres, sin validaciones ni listas predefinidas, lo que generaba errores e inconsistencias.
- Se detectaron categorías no estandarizadas y carga de tareas en hojas equivocadas.
- No estaba operativo el sistema de fiscalización por geolocalización previsto en los pliegos.
- En los informes semanales de empresas contratistas, la fecha consignada podía coincidir con la orden de provisión y no con la ejecución efectiva, impidiendo verificar cuándo se realizó realmente el trabajo.
- No había un documento que integrara el universo de reclamos; faltaban fechas de ingreso, canal de recepción, identificación de reclamos reiterados y estado de resolución/refuerzo.
- En los formularios de inspección faltaban numeración correlativa, identificación clara de empresa/operador, firmas completas y evidencia fotográfica.

**Interpretación:** hay un problema real de calidad de datos, trazabilidad, programación y cierre de incidentes en un proceso de control de plagas. Pero el comprador potencial de Ronda no sería automáticamente el organismo público: para el producto B2B habría que demostrar que las empresas contratistas padecen esas fricciones internamente y pagarían por resolverlas. El informe por sí solo no valida esa demanda.

Fuente:
- https://www.agcba.gov.ar/docs/inf-20260316_2542---Control-de-Plagas-Resolucion-N%C2%B0-31.pdf

## 4. Los pliegos confirman una cadena de trabajo exigente

Un pliego del IOSFA para fumigación/control de plagas y limpieza de tanques exige documentación previa del personal y de seguridad (incluidos nómina, horarios, protocolo MIP, fichas de seguridad y operadores habilitados). Durante la ejecución requiere coordinar visitas con responsables de cada sede y remitir órdenes de servicio firmadas, informes técnicos mensuales y una factura mensual detallada.

Esto sugiere que los proveedores que atienden contratos institucionales pueden tener que coordinar múltiples sedes y producir evidencia de ejecución para cobrar. Es una señal de complejidad del proceso, no prueba de que hoy lo hagan manualmente ni de que necesiten otro software.

Fuente:
- https://proveedores.iosfa.gob.ar/licitaciones/Licitaciones_Privadas/2026/LP%2003%20-%20Servicio%20de%20Fumigaci%C3%B3n%2C%20Control%20de%20Plagas%20y%20Limpieza%20de%20Tanques/PLIEGO%20DEFINITIVO.pdf

## 5. Requisitos técnicos MIP y registro

Una publicación técnica de Argentina.gob.ar sobre Manejo Integrado de Plagas en el sector agroalimentario describe registros de aplicación y verificación separados, con fecha/hora, ubicación, observaciones, medidas correctivas, responsable y firma. También menciona planos de sectores de riesgo y ubicación de dispositivos de monitoreo.

Esto ayuda a delimitar un flujo de datos posible: dispositivo/sector → lectura o hallazgo → verificación → medida correctiva → responsable → evidencia → cierre. Sin embargo, una guía técnica no demuestra que las empresas estén dispuestas a comprar un sistema: algunas pueden resolverlo con planillas y procedimientos propios.

Fuente:
- https://www.argentina.gob.ar/sites/default/files/manejo_plagas.pdf

## 6. Hipótesis de producto que merece investigación, no desarrollo

La hipótesis más específica que surge no es otro ERP de fumigación. Sería una capa de **control de evidencia y excepciones para contratos multi-sede**:

1. Importar el cronograma, sedes, contratos y dispositivos desde Excel o el sistema existente.
2. Detectar visitas vencidas, no ejecutadas o sin evidencia suficiente.
3. Registrar fecha real, responsable, hallazgo, fotos, firma y documento emitido.
4. Relacionar reclamos/incidentes con una sede, visita y acción correctiva.
5. Señalar reclamos repetidos, vencidos o sin cierre.
6. Preparar un paquete de documentación mensual para el cliente institucional/auditoría.
7. Exportar datos limpios sin obligar a reemplazar el CRM/FSM.

### Por qué esta hipótesis todavía es débil

- ServiCentral ya incluye contratos, rutas, app técnica, documentación y portal.
- Auvo y Emplag también comunican funciones de control operativo y evidencia.
- La auditoría pública refleja fallas de un organismo contratante, no necesariamente de sus proveedores.
- No hay evidencia de que las empresas quieran agregar otra herramienta ni de que puedan importar/exportar sus datos.
- Los precios publicados de ServiCentral muestran que un producto vertical puede requerir implementación y acompañamiento, elevando el costo de competir.

## 7. Nuevas preguntas de validación

Antes de construir nada, la investigación debe responder:

1. ¿Qué empresas argentinas de control de plagas tienen contratos con varias sedes y requisitos de auditoría?
2. ¿Qué usan hoy para cronogramas, reclamos, estaciones, certificados, fotos y reportes: ServiCentral, Auvo, Emplag, planillas, WhatsApp u otro sistema?
3. ¿Qué tareas siguen duplicando fuera de su sistema actual?
4. ¿Qué errores les impiden cobrar, renovar contratos o responder auditorías?
5. ¿Qué parte de esa fricción no resuelve su proveedor actual?
6. ¿Pagarían por una conciliación mensual de visitas, incidentes y evidencias sin migrar de sistema?

## 8. Decisión

**Estado: ITERAR; MVP BLOQUEADO.**

La evidencia mejora la comprensión del trabajo operativo, pero reduce el atractivo de construir un software generalista: ServiCentral tiene una oferta vertical amplia y precios publicados. El informe de AGCBA demuestra problemas de trazabilidad y normalización en un proceso público, pero no acredita demanda SaaS de empresas privadas.

Próximo foco: investigar empresas proveedoras que atienden contratos multi-sede, sus sistemas actuales y los puntos donde siguen recurriendo a planillas/manualidad. No seleccionar el nicho ni desarrollar el MVP hasta obtener:
- 5 empresas que confirmen independientemente el mismo problema.
- 3 pilotos con datos reales autorizados.
- 2 pilotos pagos o compromisos de pago para un segundo ciclo.

## Fuentes y límites

Se priorizaron fuentes primarias (ServiCentral, AGCBA, IOSFA y Argentina.gob.ar). Las afirmaciones de resultados comerciales de ServiCentral son claims del proveedor. Los pliegos describen requisitos contractuales. La auditoría pública describe una gestión estatal. Ninguna de estas fuentes reemplaza entrevistas o pagos de compradores privados.
