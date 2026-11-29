# Cuarta y quinta ronda: fricciones de compra, contratos y competencia argentina

**Fecha:** 29 de noviembre de 2026  
**Tipo:** investigación secundaria pública. No hubo entrevistas ni contactos comerciales.

## 1. Hallazgo más fuerte: el seguimiento de contratos es un problema específico y operativo

En r/ProHVACR, una persona que trabaja en la oficina de una empresa familiar de cuatro técnicos explica que usan Service Fusion y están satisfechos con el resto, pero el módulo de acuerdos de servicio no cubre su programa. La empresa tiene tres niveles de contrato, facturación recurrente mensual/anual, y mantiene en Excel tier, renovaciones y revisiones (calefacción, aire, filtros, lámparas UV). Antes usaban una carpeta física. La persona pregunta por una herramienta dedicada porque no quieren cambiar su CRM/FSM.

Fuente: https://www.reddit.com/r/ProHVACR/comments/1iti5gy/service_agreement_management/

**Por qué importa:** no es un pedido de CRM. Es un comprador que ya paga un sistema y busca una capa específica para administrar acuerdos sin migrar toda su operación. Es la señal de problema más concreta encontrada hasta ahora.

**Límite:** es un solo caso de Estados Unidos, de febrero de 2025. No demuestra que empresas argentinas tengan el mismo problema ni que pagarían por un producto independiente.

## 2. Evidencia agregada de compradores HVAC

Software Advice publicó en noviembre de 2026 un análisis de conversaciones de asesores con compradores:
- 330 conversaciones sobre software HVAC entre enero de 2025 y julio de 2026.
- 288 conversaciones usadas para identificar quejas comunes.
- Compradores mencionan que siguen usando planillas o procesos manuales junto al software.
- Se repiten quejas de UX compleja/lenta, costos crecientes, carencias en contratos de mantenimiento, funciones de campo, facturación, presupuestos, datos de clientes, repuestos y activos.
- Los equipos pequeños se preocupan por el precio total y por que la app móvil sea realmente utilizable.

Fuente: https://www.softwareadvice.com/field-service/hvac-comparison/

**Interpretación:** existe una brecha general entre “tener software” y que el software resuelva el proceso real de la empresa. Esto apoya investigar un producto complementario y simple, no necesariamente otro sistema integral.

**Límite:** las conversaciones son principalmente del mercado atendido por Software Advice, con fuerte sesgo hacia Norteamérica. No son entrevistas representativas de Argentina. La empresa puede monetizar referencias de proveedores.

## 3. Un microproducto está intentando resolver exactamente la capa de acuerdos

Deepsel publica una guía de seguimiento de acuerdos HVAC y una planilla gratuita. Su propuesta organiza cada acuerdo como registro separado, con:
- nivel/plan;
- equipos cubiertos;
- visitas comprometidas frente a visitas realizadas;
- fecha de renovación;
- medio de pago y descuentos.

La planilla separa el registro del contrato del historial de mantenimiento del equipo. También distingue visitas adeudadas, reservadas y realizadas.

Fuentes:
- https://usedeepsel.com/how-to-track-hvac-maintenance-agreements/
- https://usedeepsel.com/maintenance-agreement-tracking-spreadsheet/

**Sesgo importante:** el propio autor declara que Deepsel es su producto y pide tomar con cautela esa sección. Sus artículos son fuentes de hipótesis y de estructura del problema, no validación independiente de demanda ni de las cifras que publica.

**Señal útil:** el diseño del ledger de acuerdos revela una entidad operativa que no es idéntica al cliente, al equipo ni a la orden de trabajo. El problema puede estar en reconciliar promesa contractual y ejecución real.

## 4. Competencia argentina ampliada

La búsqueda encontró varios productos locales o dirigidos al mercado argentino que cubren partes importantes del concepto original de Ronda.

### 4.1 Vektra ERP

Fuente: https://erp.vektra.digital/soluciones/climatizacion-y-refrigeracion

Publica un módulo específico para climatización/refrigeración:
- presupuestos y órdenes;
- stock por camioneta;
- preventivos por fecha y avisos al cliente;
- agenda según zona y carga;
- WhatsApp Business y mapas;
- migración de datos.
La página muestra un precio de ARS 49.900/mes por el complemento de servicio técnico y ARS 89.800/mes + IVA para el plan sugerido completo, sujeto a condiciones de la página.

**Implicación:** no basta con afirmar que las empresas argentinas necesitan una herramienta local para preventivos y órdenes. Ya hay una oferta integrada con ERP y stock móvil.

### 4.2 Intway

Fuente: https://intway.com.ar/software-para/software-para-mantenimiento-y-servicio-tecnico

Publica un sistema para mantenimiento y servicio técnico con:
- preventivo y correctivo por calendario;
- órdenes móviles offline;
- repuestos y horas descontados del stock;
- informe firmado e historial por equipo;
- agenda y asignación de técnicos;
- integración con sistemas existentes por API o intercambio.

**Implicación:** el flujo de órdenes e historial por equipo también está cubierto por una solución local orientada a mantenimiento.

### 4.3 MTPlanner

Fuente: https://www.mtplanner.com/

CMMS argentino de Grupo Portada. Publica solicitudes, órdenes, activos, equipamiento, rutinas preventivas, técnicos, evidencias, indicadores, historial y auditoría.

**Implicación:** es más cercano al mantenimiento industrial/activos que al microcontratista HVAC, pero compite por empresas con parques de activos y rutinas.

### 4.4 TService (Custombit)

Fuente: https://www.custombit.com.ar/tservice/index.html

Software Windows para pequeñas y medianas empresas de climatización con administración reducida, vendedores y técnicos de campo. Publica 30 días de prueba y licencia permanente de USD 200 (o ARS 300.000 en Argentina según la página consultada).

**Implicación:** hay alternativas de compra única y escritorio para el segmento pyme, no solo SaaS mensual.

### 4.5 Ordion

Fuente: https://app.ordion.com.ar/

Servicio técnico generalista con órdenes, calendario, clientes, técnicos, sucursales y planes publicados desde ARS 25.000/mes. No se confirmó en la página consultada un ledger detallado de acuerdos preventivos por equipos.

### 4.6 Ofixio

Fuentes:
- https://ofixioapp.app/software-para-tecnicos-refrigeracion
- https://ofixioapp.app/planes
- https://ofixioapp.app/faq

Ofixio declara explícitamente contratos de mantenimiento con frecuencia y aviso de qué visita toca; historial por equipo, órdenes técnicas, agenda, presupuestos y cobros. Sus precios publicados son ARS 14.990/mes (Estándar) y ARS 29.900/mes (Pro), con Business a medida.

**Implicación:** la hipótesis de una herramienta argentina simple para contratos y mantenimiento preventivo tiene un competidor directo de bajo precio. Ronda no debe asumir que Ofixio deja ese problema sin resolver.

### 4.7 Auvo

Fuentes:
- https://www.auvo.com/es-ar/software-climatizacion-refrigeracion
- https://www.auvo.com/es-ar/auvo-service
- https://www.auvo.com/es-ar/software-de-mantenimiento

Auvo publica planes preventivos por equipo, contratos recurrentes, generación automática de órdenes, QR, historial, checklist, fotos, mediciones, firma, app offline, SLA, portal de cliente e implementación asistida/importación de clientes y equipos.

**Implicación:** Auvo cubre la propuesta original y funciones más avanzadas. No se conoce el precio aplicable a una pyme argentina.

### 4.8 Otros sistemas de servicios técnicos

- TecniControl: https://tecnicontrol.com.ar/ — clientes, equipos, órdenes, diagnósticos, presupuestos, cobros y Android.
- Tecno Estructuras: https://www.tecestructuras.com/servicio-tecnico.html — planes desde ARS 10.364,80/mes para un usuario y ARS 19.434/mes para hasta tres, según página consultada; órdenes, clientes, inventario, presupuestos y app según plan.
- AppTec: https://www.apptec.com.ar/ — SaaS argentino para servicios técnicos, órdenes, técnicos, clientes, stock y hoja de ruta.
- SAT Global: https://www.sat.com.ar/articulo1.php — contratos de mantenimiento, planes preventivos, garantías, trabajos de técnicos y gestión de talleres.

## 5. Matriz de cobertura: ¿qué queda libre?

| Necesidad | Ofixio | Auvo | Vektra | Intway | TService |
|---|---|---|---|---|---|
| Clientes y órdenes | Sí | Sí | Sí | Sí | Sí |
| Preventivos por fecha/equipo | Sí, contratos y frecuencia | Sí, planes y contratos | Sí | Sí | No confirmado en detalle público |
| Historial por equipo | Sí | Sí | No confirmado | Sí | No confirmado |
| App móvil/offline | Uso móvil; offline no confirmado | Sí, offline | No confirmado | Sí, offline | Software Windows |
| Stock por técnico/vehículo | No confirmado | Funciones según módulo | Sí, por camioneta | Sí, repuestos | No confirmado |
| Informes firmados | No confirmado | Sí | No confirmado | Sí | No confirmado |
| Contratos recurrentes | Sí, según landing | Sí | Preventivos y avisos | Preventivos planificados | No confirmado |
| Precio público | ARS 14.990–29.900/mes | No verificado | ARS 89.800/mes + IVA plan sugerido | Cotización | USD 200 licencia |
| Implementación/migración | Exportación; Business con onboarding | Importación y capacitación | Migración declarada | Relevamiento | Instalación local |

“ No confirmado” significa que no se encontró información suficiente en las páginas públicas revisadas, no que el producto carezca de la función.

## 6. ¿Existe una oportunidad para Ronda?

La oportunidad genérica de “software para empresas de refrigeración” se debilita. La categoría ya tiene varias alternativas argentinas y regionales.

La oportunidad más interesante que emerge de las comunidades es más estrecha:

**Una capa de control de acuerdos de mantenimiento que conviva con el software que la empresa ya utiliza.**

El problema se puede formular así:
- qué promete cada contrato (nivel, alcance, equipos cubiertos);
- cuántas visitas incluye;
- cuántas se programaron;
- cuántas se realizaron y documentaron;
- cuáles quedan pendientes;
- qué repuestos, filtros o tareas tienen vencimiento;
- cuándo renovar y cuánto cobrar;
- qué contratos generan margen y cuáles consumen demasiadas visitas.

Pero existen objeciones importantes:
1. Ofixio ya anuncia contratos y recordatorios.
2. Auvo ya anuncia contratos, planes, generación automática de preventivas y métricas.
3. Deepsel ya ofrece una solución especializada en inglés y una planilla gratuita.
4. Una empresa podría resolver el problema con una planilla bien diseñada sin pagar otra suscripción.
5. En Argentina falta confirmar que el problema sea suficientemente frecuente y caro.

Por tanto, no se recomienda construir todavía ni un FSM completo ni una herramienta de acuerdos aislada.

## 7. Próxima hipótesis a probar

En vez de vender “otro sistema”, probar un resultado:

> “En una sola vista podés saber qué mantenimiento prometiste, qué visitas ya cumpliste, qué te falta entregar y qué contratos tenés que renovar, sin cambiar el sistema con el que ya trabajás.”

Posible prototipo manual:
- importar un Excel existente;
- normalizar acuerdos, clientes, equipos y visitas;
- generar un reporte de visitas pendientes y renovaciones;
- comparar el resultado con lo que hoy calcula la oficina;
- cobrar por una implementación/piloto de prueba si el problema es real.

Este experimento podría hacerse primero como servicio asistido, sin desarrollar SaaS. Si nadie paga por el resultado manual, no hay razón para construir el software.

## 8. Decisión actualizada

**Estado: ITERAR LA HIPÓTESIS; MVP BLOQUEADO.**

- La categoría general tiene competencia local suficiente.
- Hay evidencia pública concreta de una oficina HVAC que no logra gestionar acuerdos en su FSM y recurre a Excel.
- Hay señales agregadas de compradores HVAC que se quejan de planillas paralelas, costos y complejidad.
- No hay evidencia directa de que el mismo problema sea común en empresas argentinas de refrigeración.
- No se encontró una brecha funcional demostrada frente a Ofixio/Auvo en Argentina.

La siguiente investigación debe centrarse en acuerdos recurrentes, conciliación de visitas prometidas/realizadas, renovación y migración desde planillas. Si no aparece evidencia local, se debe abandonar este nicho antes de programar.

## 9. Fuentes principales

- Reddit / acuerdo de servicio y Excel: https://www.reddit.com/r/ProHVACR/comments/1iti5gy/service_agreement_management/
- Software Advice / compradores HVAC 2026: https://www.softwareadvice.com/field-service/hvac-comparison/
- Deepsel / guía y planilla de acuerdos: https://usedeepsel.com/how-to-track-hvac-maintenance-agreements/ · https://usedeepsel.com/maintenance-agreement-tracking-spreadsheet/
- Ofixio: https://ofixioapp.app/software-para-tecnicos-refrigeracion · https://ofixioapp.app/planes
- Auvo: https://www.auvo.com/es-ar/software-climatizacion-refrigeracion · https://www.auvo.com/es-ar/auvo-service
- Vektra: https://erp.vektra.digital/soluciones/climatizacion-y-refrigeracion
- Intway: https://intway.com.ar/software-para/software-para-mantenimiento-y-servicio-tecnico
- MTPlanner: https://www.mtplanner.com/
- TService: https://www.custombit.com.ar/tservice/index.html
- Ordion: https://app.ordion.com.ar/
- TecniControl: https://tecnicontrol.com.ar/
- Tecno Estructuras: https://www.tecestructuras.com/servicio-tecnico.html
- AppTec: https://www.apptec.com.ar/
- SAT Global: https://www.sat.com.ar/articulo1.php

**Límites:** páginas comerciales describen capacidades anunciadas, no pruebas de calidad. Precios sujetos a cambios. No se accedió a demos privadas, no se contactó a proveedores y no se entrevistó a compradores argentinos.
