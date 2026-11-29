# Decimoséptima ronda: competencia específica en soldadura y END

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; hipótesis de producto debilitada.  
**Decisión:** no avanzar con un SaaS genérico de trazabilidad de soldaduras/END; buscar fricciones residuales y evidencia independiente de dolor.

## Pregunta

¿La trazabilidad de soldaduras, inspecciones END y dossier de calidad está desatendida, o ya existen productos específicos que cubren el flujo?

## Hallazgo principal: competencia directa más completa de lo esperado

### Weld Intra — Intact Apps

Weld Intra describe un registro por soldadura vinculado a planos y revisiones, procedimientos, cualificaciones de soldadores, coladas/lotes de materiales y consumibles, inspecciones, reparaciones y reinspecciones. Incluye mapas de soldadura clicables, historial, almacenamiento versionado y conexión con NDT Intact para solicitar ensayos y registrar el informe emitido. Se dirige expresamente a QA/QC de fabricación, coordinadores de soldadura y contratistas. Está en beta privada con empresas invitadas.

Precios anunciados para el lanzamiento público: US$29/mes Individual, US$79/mes Team y US$249/mes Business, con límites por personas y almacenamiento. Durante beta privada el acceso se anuncia gratuito. Son precios publicados por el proveedor, no ventas ni adopción verificadas.

Fuentes:
- https://intactapps.com/es/weld-intra
- https://intactapps.com/es/pricing

### e-NDICC-ERP — Nichterlein Consulting

Plataforma SaaS para empresas/inspectores que gestiona órdenes y proyectos de inspección, plantillas configurables, reportes de campo, fotografías, trazabilidad, libros de soldadura y dossiers. Complementa con aplicaciones móviles que permiten trabajar sin conectividad y sincronizar posteriormente. Publica un plan Basic de COP 100.000 mensuales y Basic Plus de COP 150.000 mensuales; moneda colombiana. El plan avanzado con planificación, planes de inspección y generación de dossiers figura en pruebas en los términos consultados.

Fuentes:
- https://endicc.nichterleinconsulting.com/
- https://endicc.nichterleinconsulting.com/site/pricing
- https://endicc.nichterleinconsulting.com/site/terms_condition

### WeldCard

Publica gestión de soldadura, trazabilidad de materiales, informes END, formularios de inspección, mapas de soldadura, no conformidades y auditoría. Sus afirmaciones son comerciales y no se encontraron métricas independientes de adopción.

Fuente:
- https://weldcard.com/es/

### Otros productos NDT

Un buyer's guide de noviembre de 2026 describe herramientas como Sonatest UTLity/Xpair, Eddyfi SONYKS, Dürr DRIVE NDT, TWI NDTspec, Agile NDT y Welders Log. El artículo advierte que no hay una categoría de reseñas independiente bien establecida para software NDT específico y que muchas herramientas están ligadas a equipos o métodos concretos. Es una fuente editorial sectorial, no un estudio de compradores argentinos.

Fuente:
- https://www.onestopndt.com/ndt-articles/ndt-reporting-inspection-management-software-buyers-guide

## Señales de demanda laboral y proceso operativo

- Trace Group publicó una búsqueda para revisar Planes de Calidad, ITP, matrices e índices de Data Books, certificados, protocolos e informes END, trazabilidad, dossiers de Mechanical Completion/turnover y seguimiento de observaciones. Fuente: https://clusterciar.hiringroom.com/jobs/get_vacancy/6b086be209cafc862075eeb4
- Oilfield Production Services publicó una búsqueda de inspector QA/QC de piping con control de soldaduras, END, trazabilidad de materiales, documentación técnica, no conformidades y Data Books. Fuente: https://ar.linkedin.com/jobs/view/control-de-calidad-qa-qc-at-oilfield-production-services-srl-4473567866
- Eramet publicó una búsqueda de Analista de Datos QA/QC responsable de integridad, trazabilidad y control documental/datos de ingeniería y gestión de cambios. Fuente: https://jobs.eramet.com/job/Salta-Analista-de-Datos-QAQC/1461164533/

Estos avisos demuestran que las tareas existen y que se contrata personal para realizarlas. No demuestran insatisfacción con las herramientas actuales, presupuesto para otro software ni disposición de pago.

## Límites técnicos y de responsabilidad

El Instituto Argentino de Siderurgia explica que la evaluación y aceptación técnica de END corresponde a personal calificado/certificado según el método y la competencia aplicable. El inspector de soldadura verifica procedimientos y documentación y acepta informes dentro de su responsabilidad; no debe confundirse el control documental con el dictamen técnico del ensayo.

Fuente:
- https://www.siderurgia.org.ar/preguntas-frecuentes.php

Cualquier producto documental debería limitarse a registrar, relacionar y verificar integridad de datos contra requisitos aprobados por el cliente/responsable. No aprobar soldaduras, interpretar placas ni emitir certificaciones técnicas.

## Qué queda por investigar

La competencia directa debilita el concepto amplio, pero no prueba que todos los microsegmentos estén satisfechos. Preguntas pendientes:

1. ¿Qué empresas argentinas pequeñas/medianas usan Weld Intra, e-NDICC, WeldCard, Excel o sistemas propios? No se encontró evidencia pública verificable de clientes/usuarios locales de los productos específicos.
2. ¿Qué parte del flujo sigue siendo manual incluso cuando ya usan esas herramientas: carga desde campo, conciliación entre proveedor END y contratista, cambios de plano, revisión del cliente, no conformidades o entrega final?
3. ¿Las empresas END necesitan un sistema multi-cliente para preparar y entregar informes y paquetes al contratista, o ya resuelven con software de sus equipos y plantillas?
4. ¿Hay rechazos documentales, reensayos, esperas de aceptación o costos administrativos repetidos que los compradores atribuyan a ese flujo?
5. ¿Los clientes imponen un EDMS/portal que limita la posibilidad de introducir una herramienta externa?

## Evaluación

- **Problema operativo:** confirmado por requisitos, procesos y avisos laborales.
- **Competencia específica:** más fuerte de lo que se suponía; Weld Intra y e-NDICC se acercan mucho al concepto, y hay otros productos.
- **Dolor no resuelto:** no demostrado.
- **Disposición a pagar:** no demostrada, aunque hay precios publicados por competidores.
- **Compradores argentinos confirmados:** ninguno.
- **Entrevistas/pilotos/ventas propias:** cero.

**Decisión:** no construir un clon ni iniciar un MVP de trazabilidad de soldaduras/END. Hacer una ronda adicional para investigar fricciones residuales con evidencia independiente y adopción local. Si no aparece una brecha repetida y costosa, abandonar esta hipótesis y reasignar la búsqueda.

## Límites de la investigación

Investigación secundaria realizada con fuentes públicas. No se contactó a proveedores ni compradores. Los precios son publicados por vendedores y pueden cambiar; no son prueba de ventas. Las ofertas laborales indican trabajo requerido, no presupuesto de software. No se estimó TAM ni ingresos potenciales.
