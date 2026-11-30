# R48 — mantenimiento y recarga de extintores: software de taller, inspecciones y trazabilidad

**Fecha:** 2026-11-29  
**Segmento:** empresas argentinas habilitadas para fabricar, reparar, mantener y recargar extintores portátiles.  
**Pregunta:** ¿hay una brecha repetida y pagable en la operación de estos talleres que permita construir un SaaS nuevo?

## Veredicto

**NO-GO para un SaaS generalista de gestión de empresas de extintores.**

La necesidad operativa es concreta: identificar cada extintor, registrar servicios, repuestos, pruebas hidráulicas, vencimientos, equipos sustitutos, certificados, controles periódicos y recorridos. Pero existe un proveedor argentino especializado, SIGEX, con más de 15 años declarados en el mercado, dos productos que segmentan empresas pequeñas y medianas/grandes, y testimonios publicados de clientes argentinos. La cobertura funcional coincide directamente con el núcleo de la oportunidad.

También hay productos internacionales especializados con precios publicados y flujos de inspección, activos, QR/barcode, historial y reportes. No se encontró una brecha residual suficientemente demostrada para justificar un competidor nuevo.

## 1. Compradores y demanda del servicio

- **IRAM** informa que su certificación de mantenimiento y recarga se basa en IRAM 3517-2. Describe auditorías de calidad y competencia, inspección del 100% de la producción durante un período mínimo de cuatro meses para otorgar el sello, y controles posteriores no anunciados. Informa presencia de su sello en más de 85 talleres del país. Es una señal de operadores formales, no un censo completo del mercado. Fuente: https://www.iram.org.ar/servicio/certificacion-de-mantenimiento-y-recarga-de-extintores/
- **GCBA** mantiene un dataset público de fabricantes, reparadores y recargadores habilitados, con razón social, actividad, domicilio y disposición. El listado se actualiza y puede descargarse como CSV/XLSX. No se atribuye un total nacional a este registro porteño. Fuente: https://data.buenosaires.gob.ar/dataset/registro-fabricantes-reparadores-recargadores-extintores
- **Ministerio de Justicia de la Nación — Licitación Pública 0005/2026:** servicio anual de provisión, control, mantenimiento y recarga de extintores, publicado el 21 de octubre de 2026. Fuente: https://nuevaweb.boletinoficial.gob.ar/detalleAviso/tercera/2419253/20261021
- **Agencia Nacional de Seguridad Vial — proceso 313-0003-LPR26:** servicio de control, mantenimiento y recarga de extintores e hidrantes por 12 meses. Fuente: https://comprar.gob.ar/
- **Ministerio de Seguridad PBA — Contratación Directa 26/26:** mantenimiento de red de incendios, recarga de extintores y acondicionamiento para el Complejo Policial Juan Vucetich; presupuesto oficial informado de ARS 17.798.714,34. Ese importe es para el servicio contratado, no para software. Fuente: https://dequesetrata.org/boletin-oficial/c36cb2c6-f65d-45d7-b5e8-dd1b853cf0b4
- **Obra Social del Servicio Penitenciario Federal — Licitación Pública 9/2026:** mantenimiento, recarga y prueba hidráulica de extintores, con provisión de equipos y cartelería. Fuente: https://indicadores.ar/contrataciones/llamados/aviso/direccion-de-obra-social-del-servicio-penitenciario-federal-licitacion-publica-9-2026-89fc8c

Las licitaciones prueban demanda institucional por el servicio técnico, no disposición de los talleres a pagar por software.

## 2. Dolor operativo

El trabajo requiere coordinar información vinculada a cada equipo y cliente:

1. Alta del extintor, identificación, tipo de agente, capacidad, ubicación y cliente/sucursal.
2. Ingreso y egreso de taller, estado, rechazo y motivo.
3. Servicios, repuestos, kilos de agente repuesto, pruebas hidráulicas y fechas.
4. Tarjetas, estampillas y certificados.
5. Equipos sustitutos entregados mientras los originales están en taller.
6. Vencimientos y controles periódicos por cliente/sucursal.
7. Planificación de recorridos y visitas.
8. Facturación, remitos, cuenta corriente y comunicaciones de vencimientos.

No es sólo una hipótesis: SIGEX describe estos procesos como funcionalidades de sus productos. La existencia de un flujo complejo no implica que los talleres estén desatendidos.

## 3. Competencia directa argentina: SIGEX

### SIGEX Evolution

SIGEX presenta Evolution como software de escritorio para empresas medianas y grandes. Publica:
- Gestión integral del taller: trazabilidad, repuestos, kilos de agente, pruebas hidráulicas, estampillas y reparaciones.
- Reportes de equipos por cliente, rechazados, certificados, servicios no realizados y repuestos.
- Estadísticas de producción y comparación por períodos.
- Gestión de equipos sustitutos y trazabilidad de movimientos entre clientes.
- Códigos de barras y QR por extintor.
- App para fichado en taller y app para reparaciones mediante escaneo.
- Controles periódicos desde dispositivos móviles.
- Gestión comercial con facturas electrónicas, presupuestos, remitos, pagos y cuentas corrientes; la web declara disponibilidad para Argentina y Chile.
- Gestión logística con armado y visualización de recorridos.
- Gestión de mangueras de incendio.
- Portal de clientes con planillas de servicio, controles y certificados.
- Módulo para generar archivos batch de tarjetas del GCBA.

Fuente primaria: https://sigex.com.ar/sigex-evolution/

### SIGEX Web

SIGEX ofrece un producto online para empresas pequeñas:
- Clientes y sucursales.
- Registro de extintores, agentes, capacidades y vencimientos.
- Registro de servicios, tipo de servicio y pruebas hidráulicas.
- Listados de vencimientos y programación de trabajos.
- Carga desde dispositivos móviles y seguimiento de servicios en tiempo real.
- Estadísticas, reportes PDF y exportación a Excel.
- Suscripción mensual, cancelable sin permanencia, y prueba gratuita limitada a 30 servicios.

Fuentes: https://sigex.com.ar/sigex-web/ · https://sigex.com.ar/productos/

### Evidencia comercial publicada

SIGEX afirma cubrir las necesidades de más de un centenar de empresas de extintores en Latinoamérica y enumera presencia en Argentina, Colombia, Chile, Guatemala, México, Perú y Uruguay. Publica testimonios identificados de DEGAF, MaxiSeguridad Industrial, Matafuegos Torcel y Parpal; describen mejoras en organización de ingresos, pruebas hidráulicas, consultas, reportes, trazabilidad y tiempos administrativos.

**Límite:** son declaraciones y testimonios publicados por el propio proveedor. No equivalen a ventas auditadas, retención, cuota de mercado ni resultados independientes. Aun así, constituyen una señal comercial más fuerte que una landing page sin clientes identificados.

Fuente: https://sigex.com.ar/

### Precio

No se encontró un precio público verificable de SIGEX Web o Evolution; el proveedor invita a consultar. No se inventa una tarifa.

## 4. Competencia internacional

- **FireInspected:** orientado a contratistas de inspección de extintores; anuncia importación de clientes/equipos, recorridos, evidencia fotográfica, reportes y borradores locales cuando no hay señal. Publica USD 49/mes Starter, USD 99/mes Pro y USD 249/mes Growth. Fuente: https://fireinspected.com/fire-extinguisher-inspection-software/
- **FireProof:** gestión de cumplimiento por inventario y sedes, QR/barcode, modo offline, checklists NFPA 10, reportes PDF, historial, alertas y portal. Publica USD 49/mes para hasta 100 extintores y USD 149/mes para hasta 500. Fuente: https://fireproofapp.com/pricing
- **Inspect Point:** software de inspección y operación de contratistas de protección contra incendios; comparativas sectoriales describen QR/barcode, trabajo offline y seguimiento de ciclos de mantenimiento. Precio por cotización. Fuente: https://www.inspectpoint.com/
- **Uptick:** gestión de activos, inspecciones y operaciones de empresas de protección contra incendios. Fuente: https://www.uptick.com/
- **BuildingReports / SafetyScan:** identificación por barcode y registro de equipos, inspecciones y elementos retirados para reparación. Fuente: https://www.buildingreports.com/
- **GaugeRoute:** producto especializado para talleres de servicio de extintores y sistemas de supresión; anuncia carga de activos, inspección offline, historial y facturación, con planes desde USD 59/mes. Fuente: https://gaugeroute.com/

Los precios son declaraciones comerciales internacionales; no prueban ventas, adecuación normativa argentina ni costo total de adopción.

## 5. Brechas residuales examinadas

### A. Modernización cloud para pequeños talleres
Evolution es de escritorio y requiere servidor/instalación; SIGEX Web ya ofrece alternativa online para pequeñas empresas. No existe una brecha simple de “software en la nube” que el proveedor ignore.

### B. Interoperabilidad con registros y tarjetas locales
SIGEX ya publica un módulo para archivos batch de tarjetas del GCBA. Una integración más amplia con otras jurisdicciones podría ser útil, pero no se encontró evidencia de pérdidas de contratos o costos recurrentes por esa carencia.

### C. Móvil offline y sincronización
La conectividad irregular podría afectar el trabajo de campo. SIGEX ofrece apps móviles para controles y operaciones de taller; FireInspected y FireProof anuncian trabajo offline. No se verificó una falla repetida ni una necesidad pagable no cubierta.

### D. Redes de incendio, hidrantes y otros activos
Las licitaciones a veces incluyen redes de incendio, hidrantes y acondicionamiento junto con extintores. Podría investigarse mantenimiento de sistemas fijos, pero es otro segmento y no hay evidencia suficiente para declararlo GO. Existen suites de fire protection que cubren varios tipos de activos.

## 6. Matriz de decisión

| Criterio | Evidencia | Evaluación |
|---|---|---|
| Compradores identificables | Talleres habilitados, licenciatarios IRAM y proveedores con testimonios públicos | Sí |
| Demanda real del servicio | Licitaciones nacionales y provinciales 2026 | Sí, para mantenimiento/recarga |
| Dolor operativo | Trazabilidad por unidad, taller, PH, repuestos, vencimientos y recorridos | Real y documentado |
| Competencia local vertical | SIGEX Evolution y SIGEX Web | Muy fuerte |
| Cobertura de pequeños talleres | SIGEX Web online con suscripción mensual y prueba gratuita | Sí |
| Cobertura de medianos/grandes | SIGEX Evolution con taller, logística, apps, facturación y reportes | Sí |
| Señales de clientes | Más de 100 empresas declaradas en Latinoamérica y testimonios argentinos publicados | Positivas, no auditadas |
| Precio local público | No encontrado | Desconocido |
| Brecha residual no atendida | Ninguna probada | No |
| Pilotos o compromisos de pago para alternativa nueva | Ninguno | No |

## 7. Decisión final

**NO-GO** para construir un nuevo SaaS generalista para empresas de mantenimiento y recarga de extintores.

SIGEX ya ofrece dos productos especializados que cubren tanto pequeños talleres como operaciones medianas y grandes. Su funcionalidad publicada se superpone con casi toda la propuesta que tendría sentido construir: clientes, sucursales, extintores, trazabilidad, taller, PH, repuestos, sustitutos, vencimientos, controles, logística, reportes, certificados y facturación.

La competencia internacional refuerza que es una categoría de software establecida. La oportunidad no puede basarse sólo en modernizar la interfaz, pasar de escritorio a web o agregar QR: SIGEX Web ya es online y SIGEX ya tiene QR, apps y módulos móviles.

No se descarta que existan clientes insatisfechos o subsegmentos mal atendidos, pero no hay evidencia independiente de un dolor residual repetido, impacto cuantificado ni presupuesto específico. No se recomienda construir un MVP ni contactar prospectos bajo una hipótesis no validada.

## 8. Límites

- Investigación secundaria de fuentes públicas y páginas comerciales.
- No se entrevistó ni contactó a talleres, proveedores, IRAM ni compradores públicos.
- No se probó SIGEX ni se verificaron funcionalidades mediante una cuenta real.
- La cifra de más de 100 empresas y los testimonios son claims del proveedor.
- La cifra de más de 85 talleres corresponde a presencia del sello IRAM, no al total nacional.
- Los montos de licitaciones corresponden a servicios, no a software.
- No se verificaron precios de SIGEX, ventas, cuota de mercado, retención ni satisfacción independiente.
- No se estimaron TAM, MRR, ROI, ahorros ni disposición a pagar.
- No se construyó ni se propone construir un MVP.

## Fuentes principales

1. SIGEX — https://sigex.com.ar/
2. SIGEX Evolution — https://sigex.com.ar/sigex-evolution/
3. SIGEX Web — https://sigex.com.ar/sigex-web/
4. Comparativa SIGEX — https://sigex.com.ar/productos/
5. IRAM — https://www.iram.org.ar/servicio/certificacion-de-mantenimiento-y-recarga-de-extintores/
6. Registro GCBA — https://data.buenosaires.gob.ar/dataset/registro-fabricantes-reparadores-recargadores-extintores
7. FireInspected — https://fireinspected.com/fire-extinguisher-inspection-software/
8. FireProof — https://fireproofapp.com/pricing
9. Inspect Point — https://www.inspectpoint.com/
10. Uptick — https://www.uptick.com/
11. BuildingReports — https://www.buildingreports.com/
12. GaugeRoute — https://gaugeroute.com/
13. Boletín Oficial Nación, Ministerio de Justicia LP 0005/2026 — https://nuevaweb.boletinoficial.gob.ar/detalleAviso/tercera/2419253/20261021
14. Ministerio de Seguridad PBA, CD 26/26 — https://dequesetrata.org/boletin-oficial/c36cb2c6-f65d-45d7-b5e8-dd1b853cf0b4
