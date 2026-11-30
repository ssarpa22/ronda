# R43 — empresas de control de plagas y fumigación

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria.  
**Decisión:** NO-GO para software genérico de control de plagas/fumigación y certificados digitales.  
**Desarrollo:** bloqueado. No hubo entrevistas, pruebas funcionales, pilotos, clientes ni pagos.

## 1. Pregunta

¿Las empresas de control de plagas urbanas, fumigación, desinfección y servicios relacionados tienen una brecha operativa o documental no cubierta por las soluciones actuales?

Se examinó la gestión de contratos recurrentes, visitas, rutas, técnicos aplicadores, productos/dosis/lotes, evidencia fotográfica, certificados, auditorías de clientes, stock y facturación.

## 2. Contexto normativo y operativo

### 2.1. Productos domisanitarios

ANMAT indica que los productos domisanitarios destinados a desinfestación/control de plagas, entre otros usos, están sujetos a registro según tipo y clasificación. Cuando son importados o se comercializan/distribuyen con tránsito interjurisdiccional, los establecimientos y productos deben estar registrados ante la Administración. La regla citada se refiere al registro de productos y establecimientos que intervienen en su fabricación, importación o comercialización; no debe confundirse con la habilitación local de una empresa aplicadora.

Fuentes:
- https://www.argentina.gob.ar/anmat/regulados/productos-de-uso-domestico/preguntas-frecuentes-sobre-productos-domisanitarios
- https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-36-2022-425586/texto

### 2.2. Evidencia de visitas y certificados

Auvo describe el circuito sectorial como contrato recurrente → visita → ruta del aplicador → registro de producto, dosis y puntos tratados → fotos y firma → certificado para el cliente. También expone fricciones típicas: certificados tardíos, registros en papel, rutas por WhatsApp, contratos no renovados y reclamos de clientes que niegan haber recibido el servicio. Son problemas relatados por un proveedor de software que vende al sector; no se consideran mediciones independientes.

Fuente: https://www.auvo.com/es-ar/software-control-de-plagas

## 3. Auditoría competitiva

| Proveedor | Cobertura publicada | Observación |
|---|---|---|
| PlagasApp (Argentina) | Clientes, agenda, servicios recurrentes, certificados PDF, informes técnicos, productos utilizados, vencimientos, remitos, QR de estaciones de cebado, envío por WhatsApp/email | Competidor local directamente enfocado en certificados y gestión |
| Emplag | ERP vertical: visitas recurrentes, rutas por zona, certificados para bromatología, factura electrónica, cobro QR, CRM, tickets, stock, presupuestos y técnicos móviles | Publica demo de 20 minutos, migración de Excel y automatizaciones de ciclo completo |
| Auvo | Contratos recurrentes, generación de visitas, rutas, app offline, producto/dosis/lote/puntos tratados, checklist, fotos, firma, certificado, portal de clientes, tickets y presupuestos | Competidor internacional con página específica para Argentina |
| AteneaSoft | Agenda, órdenes, recurrencias, productos usados, vencimientos de certificados, reportes por técnico/cliente/zona, avisos GCBA, caja, compras, stock y facturación | Software argentino modular con módulo específico de control de plagas |
| BCentral.tech | Órdenes, servicios recurrentes, rutas, presupuestos, contratos, inventario, certificados, ARCA, CRM, personal y portal de clientes | Publica plan Plus de ARS 191.000/mes; precio de proveedor, alcance a confirmar |
| FumControl | Clientes, cotizaciones, agenda, certificados, productos/stock, caja, reportes y recordatorios | Oferta enfocada en empresas de fumigación |
| Central MIP | Portal de clientes, certificados, órdenes, fichas técnicas/HDS, registros de visita y GPS para clientes | Cubre el lado de evidencia y auditoría de clientes corporativos |
| FumiSYS | Agenda, app de técnicos, productos/lotes/dosis, QR verificable, fotos, firma, contratos, CRM y portal de clientes | Plataforma paraguaya; evidencia de oferta regional, no prueba de disponibilidad comercial argentina |

Fuentes primarias:
- PlagasApp: https://plagasapp.com.ar/
- Emplag: https://emplag.com/software-para-fumigacion
- Auvo: https://www.auvo.com/es-ar/software-control-de-plagas
- AteneaSoft: https://ateneasoft.com.ar/control-de-plagas/
- BCentral.tech: https://www.bcentral.tech/software-para-empresas-de-fumigacion-y-control-de-plagas
- FumControl: https://fumcontrol.com/
- Central MIP: https://www.centralmip.com/funciones/portal-clientes/
- FumiSYS: https://www.fumisys.com/

## 4. Brechas examinadas

1. **Certificados de fumigación y documentación para municipios/clientes:** PlagasApp ofrece certificados, informes y modelos de presentación municipal; Emplag, Auvo y AteneaSoft cubren certificados y vencimientos.
2. **Registro de productos, lotes y dosis:** Auvo registra producto/dosis/lote y puntos tratados; FumiSYS declara trazabilidad; otros sistemas incluyen productos aplicados.
3. **Contratos y visitas recurrentes:** Emplag, Auvo, PlagasApp y AteneaSoft generan o controlan recurrencias.
4. **Rutas y ejecución en campo:** Emplag, Auvo y BCentral ofrecen rutas/visitas/técnicos móviles.
5. **Portal de clientes y auditoría corporativa:** Auvo y Central MIP ofrecen historial, certificados y evidencia para clientes; PlagasApp facilita compartir documentos.
6. **Conciliación entre producto aplicado, inventario, consumo y rentabilidad por servicio:** hay módulos de stock y reportes en varios productos, pero no se encontró evidencia independiente de un problema persistente que sobreviva a las funciones existentes.

## 5. Señales comerciales y límites

- BCentral.tech publica un plan Plus de ARS 191.000/mes con facturación/cobranza, CRM, formularios/certificados, empleados, gastos, viáticos y portal de clientes. No se verificó si ese plan se vende de forma regular a empresas de control de plagas ni cuántas cuentas están activas.
- Emplag muestra una demo de 20 minutos y declara ayudar a migrar clientes/frecuencias desde Excel. Su página ilustra un cálculo de 15 minutos por certificado × 40 servicios = 10 horas mensuales; es un ejemplo de marketing, no un dato de muestra o estudio.
- PlagasApp ofrece acceso a demo y un producto específico para certificados y visitas recurrentes.
- Auvo publica un flujo y una página comercial específica para el sector, sin precio público visible en la página revisada.

No se hallaron cifras independientes de cantidad de empresas compradoras, adopción, churn, volumen de certificados, incumplimientos o disposición a pagar.

## 6. Veredicto

**NO-GO para:**
- SaaS genérico de fumigación/control de plagas;
- agenda y órdenes recurrentes;
- certificados digitales;
- app de técnicos y rutas;
- trazabilidad de producto/dosis como módulo aislado;
- portal de certificados para clientes corporativos.

**Motivo:** la categoría ya cuenta con varias soluciones verticales y módulos especializados en Argentina y la región. PlagasApp cubre certificados/servicios recurrentes; Emplag integra ruta, certificados, factura, cobro, stock y CRM; Auvo cubre trazabilidad en campo, lote/dosis, fotos, firma y portal; AteneaSoft ofrece recurrencias, vencimientos y reportes. No se encontró una brecha actual y repetida que no esté cubierta por esas opciones.

## 7. Hipótesis residual, no aprobada

La conciliación técnica entre plan de manejo integrado de plagas, monitoreo de dispositivos, consumo de producto, hallazgos, reincidencia por sitio y acciones correctivas del cliente corporativo podría ser más compleja que emitir un certificado. Sin embargo, Central MIP ya publica monitoreo y reportes para clientes, y Auvo ofrece checklist, evidencia, historial y portal. No hay testimonios independientes ni compradores identificados que prueben una brecha. No se aprueba.

## 8. Qué tendría que aparecer para reabrir

- un comprador corporativo identificable (cadena de alimentos, salud, hotelería, logística) y su proveedor de control de plagas;
- un caso actual donde los datos de monitoreo/visita no se puedan cruzar entre proveedor y cliente;
- ejemplos de auditoría, reincidencia, incumplimiento o reclamo con impacto documentado;
- evidencia de que los portales/sistemas actuales no resuelven el flujo;
- presupuesto o compromiso de piloto/pago.

No estimar TAM, MRR, ROI, ahorro ni pérdidas evitables.

## 9. Límites

Investigación secundaria basada en normativa y páginas comerciales. No se realizaron entrevistas, contactos, pruebas de producto, pilotos, clientes ni pagos. Los beneficios y problemas expuestos por proveedores son claims comerciales. La regulación ANMAT citada no reemplaza requisitos provinciales/municipales para aplicadores y servicios. No se estimaron TAM, MRR, ROI ni ahorros.
