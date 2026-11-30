# R42 — autoescuelas y academias de conducción

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria.  
**Decisión:** NO-GO para software genérico de gestión de autoescuelas.  
**Desarrollo:** bloqueado. No hubo entrevistas, pruebas funcionales, pilotos, clientes ni pagos.

## 1. Pregunta

¿Las escuelas de manejo y academias de conducción tienen un proceso administrativo u operativo repetido que no esté bien cubierto por la oferta existente?

Se examinó agenda de clases, asignación alumno–instructor–vehículo, packs de horas, cobros, ausencias, progreso, flota, vencimientos y requisitos de habilitación.

## 2. Procesos y señales de necesidad

### 2.1. Requisitos administrativos y de flota

El Código de Tránsito y Transporte de CABA (Ley 2148, Anexo I) incluye exigencias para propietarios de escuelas de conductores: libros de actas para alumnos/uso de pistas y altas/bajas de vehículos e instructores, seguro y dotación mínima de instructores y vehículos. La fuente consultada contiene modificaciones y debe leerse con su texto vigente y reglamentación aplicable. No extrapolar automáticamente estos requisitos a todas las jurisdicciones.

Fuente: https://www.cedom.gob.ar/legislacion/normas/leyes/RepoLeyes/anexos/al2148Ib.html

### 2.2. Fricciones descritas por proveedores

Las webs comerciales repiten problemas de superposición de turnos, cancelaciones, paquetes de clases mal controlados, cobros dispersos, coordinación por WhatsApp/Excel, disponibilidad de instructores y vencimientos de vehículos. Son señales de cómo los proveedores posicionan sus productos, no evidencia independiente de prevalencia ni impacto.

## 3. Auditoría competitiva

| Proveedor | Cobertura publicada | Precio / límites |
|---|---|---|
| Drivia | Agenda, alumnos, instructores, pagos, página pública, reservas, CRM de leads, reportes, sucursales y automatizaciones | Lite ARS 49.999/mes; Crecimiento ARS 89.999; Escala ARS 109.999. Declara 40+ autoescuelas activas y muestra logos/casos; claims propios |
| Volante by Kopia | Agenda, portales de instructor y alumno, GPS/foto para validar clase, registro de km/nafta/desperfectos, cuotas, rendición de cobros, mantenimiento y análisis por alumno/instructor | ARS 59.000/mes primeros dos meses y luego ARS 80.000/mes, según página con valores vigentes a septiembre de 2026 |
| 4driving | Turnos con validación de alumno/instructor/auto, packs descontados por minutos reales, habilitación por clase, ausencias, VTV, seguro y mantenimiento | Precios por plan; no se consolidó valor en la página consultada. No tiene portal de alumno ni notificaciones a alumnos, según FAQ |
| Vialsys | Software argentino específico: agenda, legajos, instructores, flota, VTV/seguro/service, cobranzas, Mercado Pago y bot de WhatsApp | Precios a medida; no se publican importes |
| Digital Nexo | Gestión integral, teoría, simuladores, turnos, instructores, finanzas, Mercado Pago, reservas y paneles | Desde ARS 69.900/mes según página |
| Mi Escuela de Manejo Digital | Alumnos, clases, horas contratadas/usadas, instructores, vehículos, mantenimiento, cursos, cobros y caja | Precio no verificado |
| ManejoTotal | Agenda, paquetes, pagos, recordatorios WhatsApp/email, flota, Google Calendar y portal de alumnos | Precio no verificado |
| ConduceMax | Agenda sin choques, progreso, evaluaciones, teoría online, facturación, cobros, sucursales y recordatorios | Precio no verificado |
| CEACloud | Matrículas, agenda, cursos virtuales, finanzas, liquidación de instructores, certificación y GPS opcional | Precio no verificado |

Fuentes:
- Drivia: https://www.drivia.com.ar/
- Volante by Kopia: https://kopia.com.ar/volante
- 4driving: https://4driving.net/ar
- Vialsys: https://vialsys.com.ar/
- Digital Nexo: https://digitalnexo.com.ar/plataforma-escuelas-manejo
- Mi Escuela de Manejo Digital: https://miescueladigital.app/
- ManejoTotal: https://www.manejototal.com/
- ConduceMax: https://conducemax.com/
- CEACloud: https://ceacloud.app/

### 3.1. Señales de adopción y precios

- Drivia declara 40+ autoescuelas activas y publica logos de academias y testimonios en su web. No se auditó la relación comercial ni la retención.
- Volante publica un precio mensual y prueba de 30 días; también describe validación GPS/foto de clases, control de cobros e historial de flota.
- 4driving documenta reglas operativas detalladas para packs de minutos, clases habilitadas y disponibilidad de autos; su FAQ reconoce que no ofrece mensajes ni portal de alumno.
- Vialsys ofrece implementación SaaS o hosting dedicado y precios por volumen, pero no publica importes.
- Digital Nexo publica un plan Esencial de ARS 69.900/mes.

Los precios son valores visibles en las páginas consultadas el 29/11/2026; pueden variar. No equivalen a transacciones verificadas.

## 4. Brechas examinadas

1. **Asignación sin superposición de alumno, instructor y vehículo:** cubierta por varios proveedores, con reglas incluso de habilitación por clase.
2. **Control de packs y minutos realmente dictados:** 4driving publica descuento por duración real y reversión de clases anuladas; otros proveedores ofrecen paquetes/cuotas.
3. **Validación de que la clase ocurrió:** Volante publica sello de hora, GPS y foto; no hay prueba independiente de su eficacia, pero la función ya está ofrecida.
4. **Vencimientos y disponibilidad de flota:** Vialsys, 4driving, Volante y otros cubren VTV, seguro y mantenimiento.
5. **Cobros y liquidación de instructores:** Drivia, Volante, CEACloud y otras plataformas publican pagos, cuotas o liquidación.
6. **Registros regulatorios y documentación por jurisdicción:** se observan requisitos normativos, pero no se encontró evidencia independiente de que las herramientas existentes fallen sistemáticamente ni de una demanda no atendida por jurisdicción.

## 5. Veredicto

**NO-GO para:**
- SaaS generalista para autoescuelas;
- agenda de clases y disponibilidad;
- portal de alumnos e instructores;
- packs de horas y cobros;
- control de flota y vencimientos;
- validación GPS de clases;
- CRM de consultas y ventas para academias.

**Motivo:** se identificaron al menos nueve ofertas especializadas o adaptadas al sector. La cobertura competitiva alcanza precisamente los flujos que inicialmente parecían diferenciales: agenda triádica, packs por minutos, flota, GPS, cobros, portales y CRM. Hay precios publicados y al menos un proveedor declara decenas de academias activas. No se encontró una brecha independiente, repetida y con comprador dispuesto a pagar.

## 6. Hipótesis residual, no aprobada

Podría investigarse la gestión de escuelas de conducción con flotas especiales o formación profesional (camiones, colectivos, maquinaria agrícola, motocicletas de categorías avanzadas), donde la habilitación de instructores/vehículos, prácticas, documentación y coordinación de recursos podría diferir de una autoescuela B convencional.

Pero todavía no se encontraron compradores identificables con problemas concretos, testimonios recientes, frecuencia, impacto o evidencia de que los productos existentes no cubran esas operaciones. No se eleva a oportunidad.

## 7. Qué tendría que aparecer para reabrir

- escuelas o centros de formación profesional identificables;
- proceso particular por clase de licencia/vehículo que no pueda resolverse con sistemas actuales;
- casos recientes de clases no registradas, cobros discutidos, habilitaciones vencidas, utilización deficiente o documentación rechazada;
- datos operativos y consecuencias aportados por compradores;
- presupuesto o compromiso de piloto/pago.

No estimar TAM, MRR, ROI, ahorro ni pérdidas evitables.

## 8. Límites

Investigación secundaria sobre normativa de CABA y páginas comerciales. No se realizaron entrevistas, contactos, pruebas funcionales, pilotos, clientes ni pagos. Los logos, métricas y casos publicados son declaraciones de proveedores. La oferta comercial puede cambiar. No se extrapolan los requisitos de CABA a todo el país. No se estimaron TAM, MRR, ROI ni ahorros.
