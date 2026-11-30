# R67 — software para empresas de transporte escolar en Argentina

**Fecha:** 2026-11-29  
**Veredicto:** **NO-GO** para desarrollar otro SaaS integral de transporte escolar.

## Pregunta y segmento

¿Existe una brecha operativa repetida, desatendida y con presupuesto para un nuevo software dirigido a transportistas escolares independientes y empresas argentinas que operan flotas, rutas recurrentes y contratos con familias o instituciones?

Compradores posibles: titulares de empresas de transporte escolar, coordinadores de flota, responsables administrativos y prestadores con varias unidades. No se encontró un padrón nacional público y consolidado que permita cuantificar empresas activas como compradores de software.

## Contexto regulatorio y operativo

La Provincia de Buenos Aires define el transporte escolar como el traslado de educandos entre domicilio y establecimiento mediante abonos mensuales. El régimen provincial exige habilitación y contempla delegación de autorizaciones y controles a municipios que hayan celebrado los convenios correspondientes. La página oficial publica formularios y normativa, incluida la Resolución Reglamentaria 82/2025. Esto implica gestión de permisos, vehículos y conductores, pero no demuestra por sí solo una demanda de software.

Fuentes oficiales:
- [Provincia de Buenos Aires — Servicios especializados / escolares](https://www.gba.gob.ar/transporte/transporte_de_pasajeros/servicios_especializados)
- [Boletín Oficial PBA — marco regulatorio del transporte escolar](https://boletinoficial.gba.gob.ar/secciones/7483/descargar)
- [GCBA — requisitos para contratar y habilitar transporte escolar](https://buenosaires.gob.ar/gcba_historico/infraestructura/movilidad/transporte-escolar)

## Problemas operativos y evidencia

Flujos típicos del servicio:
- Alta y renovación de alumnos, domicilios, responsables y autorizaciones.
- Armado de recorridos, paradas, turnos, días de prestación y reemplazos.
- Asignación de choferes, acompañantes y vehículos habilitados.
- Registro de asistencia, ascenso/descenso, demoras e incidencias.
- Avisos a familias y seguimiento en tiempo real.
- Abonos mensuales, pagos parciales, morosidad y facturación.
- Vencimientos de licencias, seguros, VTV y documentación de unidades.

La evidencia independiente más concreta encontrada es una auditoría de cumplimiento de la AGCBA sobre servicios contratados por el Gobierno porteño durante 2024. En una muestra de 85 partes de recepción definitiva:
- 85/85 remitos no detallaban tipo de servicio ni grupo/renglón;
- 48/85 no consignaban orden de compra;
- 50/85 facturas no detallaban los remitos incluidos;
- 66/85 legajos de pago no contenían validación CAE/CAI.
La auditoría también observó que el control operacional dependía en gran medida de información provista por prestadores y que no se obtenía información precisa e inmediata sobre el estado real de los servicios. Se mencionó una línea de WhatsApp entre coordinadores y choferes/celadoras.

**Límite importante:** estos hallazgos corresponden al circuito de contratación y fiscalización de transporte escolar del Gobierno de la Ciudad, no a una muestra representativa de empresas privadas que cobran abonos directamente a familias. No se extrapolan a todo el sector ni se interpretan como prueba de disposición a pagar por un SaaS.

Fuente: [AGCBA — Informe final de auditoría de transporte escolar, período 2024 (octubre 2025)](https://www.agcba.gov.ar/docs/inf-20251009_2478---TRANSPORTE-ESCOLAR.pdf).

## Competencia directa

| Producto | Cobertura pública | Precio publicado |
|---|---|---|
| [Tu Combi](https://tucombi.com.ar/) | Transporte escolar, familias, choferes, rutas, horarios, ubicación en vivo, avisos, asistencia, reservas, abonos y cobros. | ARS 99.900/mes para 1–2 combis; ARS 199.900 para 3–5; 60 días de prueba, IVA incluido. |
| [CombiGo](https://combigo.app/) | Empresas de combis y transporte institucional/escolar: alumnos, recorridos, asistencia, calendario escolar, reemplazos, cobros, facturación y liquidación de choferes. | Desde ARS 87.000/mes para 1–2 vehículos; ARS 150.000 para 3–5; 60 días de prueba, IVA incluido. |
| [miRuta School](https://www.miruta.app/) | Seguimiento GPS, notificaciones, historial de recorridos, reportes y video/fotos en tiempo real. | Gratis limitado; ARS 79.000, 99.000 y 115.000/mes en planes pagos. |
| [ServisX](https://www.bellabinary.com/es/productos/servisx/) | Plataforma de seguimiento escolar, rutas, conductores, documentación, avisos y aplicación para familias. | No visible en la página consultada. |
| [Busbanz](https://apps.apple.com/ar/app/busbanz/id6751303576) | App para colegios, conductores/monitores y familias: GPS, asistencia, notificaciones, incidencias y comunicación. | Descarga gratuita; no se verificó precio de contratación para operadores. |
| [GeoEscolar / GeoTransporte](https://play.google.com/store/apps/details?id=ar.gob.buenosaires.geoescolar) | Aplicación pública de CABA para recorridos, geolocalización y presentismo en servicios escolares vinculados a establecimientos del Ministerio de Educación. | Herramienta pública; no es competidor SaaS comercial equivalente. |

Además, plataformas internacionales como [BatOnRoute](https://batonroute.com/) y los proveedores listados por [Capterra](https://www.capterra.com.ar/directory/31540/school-bus-routing/software) confirman que el software de rutas escolares es una categoría madura fuera de Argentina. No se asume disponibilidad comercial o adopción local sin evidencia.

Los precios y funcionalidades anteriores son declaraciones de los proveedores, no ventas auditadas ni prueba de cantidad de clientes, retención o uso efectivo.

## Brechas examinadas

1. **Control documental y habilitaciones:** el marco provincial/municipal hace relevante el seguimiento de vencimientos; Tu Combi y ServisX anuncian vencimientos/documentos y otros sistemas gestionan flota y conductores.
2. **Asistencia y trazabilidad de cada viaje:** Tu Combi, miRuta School, Busbanz, GeoEscolar y ServisX anuncian asistencia, ubicación o eventos del recorrido.
3. **Abonos, cobranzas y administración:** Tu Combi y CombiGo publican abonos, cobros, facturación y liquidaciones.
4. **Contratos institucionales y facturación compleja:** CombiGo ya anuncia reglas por institución, calendarios, asistencia, pagos parciales, retenciones y vencimientos. La auditoría AGCBA revela problemas en el circuito público, pero no se verificó que un producto nuevo pueda resolverlos mejor ni que las empresas contratistas tengan presupuesto para comprarlo.
5. **Privacidad y seguridad de datos de menores:** es un requisito de diseño y cumplimiento, no una brecha comercial probada.

No se encontró una necesidad residual que aparezca repetidamente en fuentes independientes y que, al mismo tiempo, esté ausente de los productos existentes. La evidencia pública de problemas administrativos es relevante, pero el caso más detallado es institucional y la oferta competitiva ya cubre buena parte de las funciones anunciadas.

## Decisión

**NO-GO** para otro SaaS integral de transporte escolar argentino. Hay compradores identificables, una operación regulada y señales claras de que existen proveedores que cobran por software especializado. Sin embargo, Tu Combi y CombiGo ya combinan operación escolar con flota, choferes, familias, asistencia, pagos y seguimiento; otros productos cubren trazabilidad y seguridad. No se demostró una brecha residual repetida con presupuesto verificable.

No descarto una oportunidad acotada para un tipo de contratista o circuito administrativo específico, pero no hay evidencia suficiente para formularla como producto GO. No iniciar desarrollo.

## Evidencia que faltaría para reconsiderar

- Casos de varias empresas independientes que documenten el mismo flujo crítico no resuelto por sus sistemas actuales.
- Prueba de que el problema tiene consecuencias económicas u operativas relevantes para el comprador.
- Presupuesto, pago o compromiso explícito de piloto para una solución delimitada.
- Validación de compatibilidad con normativa provincial y municipal, y tratamiento adecuado de datos personales de menores.

## Límites

Investigación secundaria sobre fuentes públicas. No se contactó a transportistas, colegios ni proveedores; no se realizaron entrevistas, demos, pruebas funcionales, pilotos ni ventas. Los precios y funcionalidades son declaraciones comerciales. La auditoría AGCBA es una muestra de contratación pública porteña y no representa a todo el mercado privado argentino. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables.

## Fuentes

- [AGCBA — Auditoría de transporte escolar, período 2024](https://www.agcba.gov.ar/docs/inf-20251009_2478---TRANSPORTE-ESCOLAR.pdf)
- [Provincia de Buenos Aires — Servicios especializados y escolares](https://www.gba.gob.ar/transporte/transporte_de_pasajeros/servicios_especializados)
- [Boletín Oficial PBA — marco regulatorio](https://boletinoficial.gba.gob.ar/secciones/7483/descargar)
- [GCBA — Transporte escolar](https://buenosaires.gob.ar/gcba_historico/infraestructura/movilidad/transporte-escolar)
- [Tu Combi — producto](https://tucombi.com.ar/)
- [Tu Combi — precios](https://tucombi.com.ar/empresas/planes)
- [CombiGo — transporte escolar e institucional](https://combigo.app/es/transporte-escolar-e-institucional/)
- [CombiGo — precios](https://combigo.app/precios/)
- [miRuta School — planes](https://www.miruta.app/)
- [ServisX — transporte escolar](https://www.bellabinary.com/es/productos/servisx/)
- [Busbanz — App Store](https://apps.apple.com/ar/app/busbanz/id6751303576)
- [GeoEscolar — Google Play](https://play.google.com/store/apps/details?id=ar.gob.buenosaires.geoescolar)
- [Capterra — software de rutas escolares](https://www.capterra.com.ar/directory/31540/school-bus-routing/software)
