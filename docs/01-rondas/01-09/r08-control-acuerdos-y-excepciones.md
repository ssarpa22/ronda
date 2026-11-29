# Octava ronda — brecha real en acuerdos de mantenimiento HVAC

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; sin entrevistas ni validación de pago.  
**Decisión:** ITERAR; MVP bloqueado.

## Resumen ejecutivo

Esta ronda aporta evidencia más específica sobre el trabajo administrativo que rodea los acuerdos de mantenimiento. El problema no parece ser simplemente "agendar preventivos": los casos públicos apuntan a tres trabajos separados:

1. **Control de obligación:** saber qué visitas/equipos/servicios prometió cada contrato y cuáles siguen pendientes.
2. **Coordinación de excepciones:** identificar clientes que no respondieron, reprogramaron o no pudieron recibir la visita; asignar el siguiente paso a una persona.
3. **Control de renovación:** detectar contratos próximos a vencer y preparar la renovación después de cumplir el alcance vendido.

La hipótesis de un "ledger de acuerdos" sigue siendo posible, pero ya tiene competidores y sustitutos. No se encontró prueba de una brecha exclusiva en Argentina ni disposición de pago local.

## 1. Evidencia directa de compradores

### Caso A — empresa familiar de cuatro técnicos (EE. UU.)

En r/ProHVACR, una persona de oficina de una empresa familiar de cuatro técnicos explica que usan Service Fusion y están conformes con el CRM general, pero gestionan los acuerdos en Excel porque el módulo de acuerdos no resuelve su estructura de tres niveles, facturación mensual/anual y seguimiento de revisiones, filtros y lámparas UV.

En un comentario posterior, aclara que **no necesita facturación** porque Service Fusion ya emite facturas recurrentes. Necesita saber si se hicieron las dos visitas incluidas, la fecha de renovación, el nivel del plan y la última visita. No quiere cambiar el CRM.

Fuente: https://www.reddit.com/r/ProHVACR/comments/1iti5gy/service_agreement_management/

**Valor para Ronda:** evidencia clara de que una empresa pequeña puede necesitar una herramienta complementaria, no un reemplazo del FSM. El caso es de EE. UU. y no valida demanda argentina.

### Caso B — la coordinación de citas es un problema diferente

En otra discusión de r/ProHVACR, una persona de una empresa que usa Service Fusion dice que, al crecer su cartera, ya no tiene tiempo para llamar a cada cliente con acuerdo y coordinar sus visitas. Probó email y mensajes, pero busca un proceso que no dependa de contactar manualmente a cada cliente.

Fuente: https://www.reddit.com/r/ProHVACR/comments/1ksugsq/scheduling_maintenance_for_service_agreements/

**Valor para Ronda:** no alcanza con mostrar "visitas pendientes". Hay que manejar el estado del contacto y el siguiente paso: pendiente de contactar, mensaje enviado, respondió, cita confirmada, pidió reprogramar, no respondió, visita completada.

### Caso C — empresa de cuatro personas que todavía opera manualmente

Una publicación de r/hvacpeople describe una empresa de cuatro personas que gestiona la operación con WhatsApp, calendarios, cuadernos y Excel. La persona señala información de clientes dispersa, falta de historial de trabajos/equipos, seguimientos olvidados y oportunidades de repetición/mantenimiento perdidas. Un comentario posterior dice usar AireTrac.

Fuente: https://www.reddit.com/r/hvacpeople/comments/1vyqib2/small_hvac_company_growing_fast_what_softwaretech/

**Valor para Ronda:** apoya el dolor general de coordinación en equipos pequeños, pero no prueba que un ledger aislado sea lo que comprarían.

### Caso D — contratista que necesita conservar su propio historial

En r/HVAC, un técnico cuenta que su empresa cambió de aplicación y perdió acceso al historial anterior. Por eso guarda notas y datos técnicos en su teléfono, porque no confía en que el sistema corporativo conserve la información que necesita.

Fuente: https://www.reddit.com/r/HVAC/comments/1sxnm0e/how_do_you_stay_organized_on_large_service_jobs/

**Valor para Ronda:** una necesidad adicional posible es portabilidad/exportación de historial. No debe convertirse en función prioritaria sin comprobar si dueños/administradores pagarían por ella.

## 2. Competidores y sustitutos descubiertos

### UsePact — microproducto casi idéntico a la hipótesis estrecha

Un desarrollador publicó en r/SideProject un producto gratuito para controlar renovaciones de acuerdos HVAC. Dice que su hermano tiene una empresa que pierde clientes cuando los contratos vencen sin que nadie lo note. El producto, UsePact, promete tres funciones: registrar acuerdos, enviar avisos de renovación y detectar clientes anteriores sin plan. Publica gratuidad hasta 15 acuerdos y USD 29/mes después.

En comentarios, el autor reconoce que todavía está intentando conseguir que la encargada de oficina exporte la lista de clientes para probarlo con datos reales. Es decir, incluso el creador del producto describe una fricción de onboarding/activación que aún no resolvió.

Fuente: https://www.reddit.com/r/SideProject/comments/1rut077/built_a_free_tool_for_hvac_contractors_to_track/

**Interpretación:** la idea de un rastreador simple de contratos ya está siendo explorada por otro micro-SaaS. El precio publicado no demuestra ventas ni disposición de pago. La dificultad de obtener datos reales es una señal a investigar, no una validación de fracaso.

### Deepsel — planilla gratis y contenido de captación

Deepsel ofrece una planilla gratis con una fila por acuerdo, cliente, nivel, equipos, visitas debidas/agendadas/realizadas, renovación, pago y descuento. Propone filtros para visitas de temporada, renovaciones próximas y visitas pagas en riesgo. Su propio artículo indica que el producto Deepsel es suyo y que sus afirmaciones deben tomarse con cautela.

Fuentes:
- https://usedeepsel.com/how-to-track-hvac-maintenance-agreements/
- https://usedeepsel.com/maintenance-agreement-tracking-spreadsheet/

**Interpretación:** una hoja de cálculo bien diseñada es un sustituto real y barato. Ronda debe demostrar un retorno superior al costo de seguir usando Excel/Sheets.

### BDEVY — estructura de datos y rentabilidad

Una guía comercial propone separar planes, acuerdos, visitas y equipos, en vez de guardar todo en una única fila por cliente. Incluye campos de costos de mano de obra, repuestos, traslados, administración y descuentos para estimar margen por plan.

Fuente: https://bdevy.com/blog/hvac-agreement-spreadsheet

**Advertencia:** es contenido de un proveedor, no investigación independiente. Sirve como referencia de modelo operativo, no como evidencia de demanda.

### Competencia argentina adicional

- **Ofixio:** anuncia contratos por local, frecuencia, monto y visitas de la semana, además de equipos, historial, órdenes y cobros. https://ofixioapp.app/software-para-tecnicos-refrigeracion
- **Auvo:** anuncia contratos, preventivos automáticos, checklist, informes, SLA e historial por equipo. https://www.auvo.com/es-ar/software-climatizacion-refrigeracion
- **Vektra:** anuncia preventivos, avisos y stock por camioneta. https://erp.vektra.digital/soluciones/climatizacion-y-refrigeracion
- **TService:** software de gestión de service para pymes de climatización, licencia permanente publicada. https://www.custombit.com.ar/tservice/index.html
- **Intway:** órdenes, técnicos, repuestos, informes y app offline. https://intway.com.ar/software-para/software-para-mantenimiento-y-servicio-tecnico
- **AppTécnico:** anuncia clientes, órdenes, equipos e historial para HVAC/refrigeración. https://apptecnico.com.ar/

**Conclusión competitiva:** no hay una función central de la idea estrecha que pueda darse por desatendida. Hay que probar la experiencia real, no deducir carencias leyendo listas de funciones.

## 3. Mapa del trabajo que el comprador realmente necesita

La investigación sugiere modelar el flujo como estados y excepciones, no como una agenda más:

| Etapa | Pregunta operativa | Estado que debe quedar registrado |
|---|---|---|
| Contrato activo | ¿Qué vendimos y hasta cuándo? | Plan, alcance, equipos, frecuencia, renovación |
| Visita debida | ¿Qué le debemos al cliente? | Pendiente de programar |
| Contacto | ¿Pudimos coordinar? | Sin contactar / enviado / respondió / sin respuesta |
| Programación | ¿Cuándo y quién va? | Fecha, técnico, confirmación |
| Ejecución | ¿Se realizó lo prometido? | Hecha / parcial / no realizada / reprogramada |
| Evidencia | ¿Qué se hizo y qué quedó pendiente? | Informe, hallazgos, fotos, firma |
| Renovación | ¿Se cumplió el alcance antes de renovar? | Preparar / enviado / renovado / perdido |

Este flujo es una hipótesis de diseño derivada de testimonios. No implica que Ronda deba desarrollar todos esos módulos.

## 4. Oportunidad y riesgos

### Hipótesis más interesante

**Una bandeja de control de excepciones de acuerdos recurrentes para empresas pequeñas que ya usan un FSM, facturación o CRM y no quieren reemplazarlos.**

La promesa no sería "gestionar tu empresa", sino responder cada mañana:
- ¿Qué visitas incluidas están vencidas o todavía no fueron agendadas?
- ¿A qué clientes intentamos contactar y no respondieron?
- ¿Qué acuerdos vencen pronto?
- ¿Qué contratos se están renovando sin haber cumplido lo prometido?
- ¿Qué visitas se hicieron parcialmente o necesitan una segunda acción?

### Riesgos que pueden matar la idea

1. Ofixio/Auvo ya resuelven buena parte del flujo y podrían ser suficientes.
2. Un Excel con filtros y recordatorios puede ser suficiente para carteras pequeñas.
3. La importación y limpieza de contratos puede costar más que la suscripción.
4. El problema puede ser de disciplina/proceso, no de falta de software.
5. El usuario que sufre el problema (administración) quizá no decide ni paga.
6. Una capa paralela implica doble carga si no se integra con el sistema existente.
7. No hay aún evidencia local de este problema específico.

## 5. Experimento sin desarrollar software

Proponer un piloto de servicio manual, con datos anonimizados o autorización expresa:

1. Recibir una exportación mínima de acuerdos/visitas o una planilla ya existente.
2. Normalizar contratos, equipos cubiertos, visitas incluidas y fechas.
3. Devolver una conciliación: visitas pendientes, no coordinadas, vencimientos próximos y registros incompletos.
4. Medir cuánto tiempo ahorra, cuántas visitas recupera y si detecta renovaciones en riesgo.
5. Preguntar por un segundo ciclo pago, no solo si "les gustó".

No subir nombres, teléfonos, domicilios ni datos de clientes al repositorio público. Para un piloto real, usar almacenamiento privado y consentimiento.

### Criterio de validación sugerido

- 5 empresas pequeñas con contratos preventivos activos describen el mismo problema sin que se les sugiera.
- 3 aceptan probar el proceso con datos reales y autorización.
- 2 pagan por el segundo ciclo o firman un compromiso de piloto pago.
- El trabajo detecta oportunidades/visitas que el proceso actual no detectaba, y el ahorro supera el costo.

Si no se cumplen, no desarrollar Ronda en este nicho.

## 6. Próxima investigación

1. Buscar evidencia argentina de empresas de 2–10 técnicos y contratos preventivos.
2. Revisar reseñas y tutoriales de Ofixio, Auvo, Vektra y AppTécnico para descubrir fricciones verificables.
3. Identificar qué datos pueden exportarse/importarse y cuánto cuesta migrar.
4. Buscar microproductos internacionales de seguimiento de acuerdos y sus señales públicas de tracción.
5. Separar evidencia de dolor, evidencia de uso y evidencia de pago.

## Fuentes consultadas

- Reddit r/ProHVACR — Service Agreement Management: https://www.reddit.com/r/ProHVACR/comments/1iti5gy/service_agreement_management/
- Reddit r/ProHVACR — Scheduling maintenance for service agreements: https://www.reddit.com/r/ProHVACR/comments/1ksugsq/scheduling_maintenance_for_service_agreements/
- Reddit r/hvacpeople — Small HVAC company growing fast: https://www.reddit.com/r/hvacpeople/comments/1vyqib2/small_hvac_company_growing_fast_what_softwaretech/
- Reddit r/HVAC — How do you stay organized on large service jobs?: https://www.reddit.com/r/HVAC/comments/1sxnm0e/how_do_you_stay_organized_on_large_service_jobs/
- Reddit r/SideProject — Built a free tool for HVAC contractors to track maintenance agreement renewals: https://www.reddit.com/r/SideProject/comments/1rut077/built_a_free_tool_for_hvac_contractors_to_track/
- Deepsel — How to track HVAC maintenance agreements: https://usedeepsel.com/how-to-track-hvac-maintenance-agreements/
- Deepsel — Free tracking spreadsheet: https://usedeepsel.com/maintenance-agreement-tracking-spreadsheet/
- BDEVY — HVAC agreement spreadsheet: https://bdevy.com/blog/hvac-agreement-spreadsheet
- Ofixio: https://ofixioapp.app/software-para-tecnicos-refrigeracion
- Auvo: https://www.auvo.com/es-ar/software-climatizacion-refrigeracion
- Vektra: https://erp.vektra.digital/soluciones/climatizacion-y-refrigeracion
- TService: https://www.custombit.com.ar/tservice/index.html
- Intway: https://intway.com.ar/software-para/software-para-mantenimiento-y-servicio-tecnico
- AppTécnico: https://apptecnico.com.ar/

## Conclusión

**ITERAR; MVP bloqueado.** Hay un dolor reconocible en testimonios de contratistas, pero la categoría ya tiene competidores y sustitutos gratuitos. La oportunidad no se valida con una lista de funcionalidades: se valida demostrando que un proceso complementario recupera visitas/renovaciones o ahorra trabajo y que una empresa paga por repetirlo.
