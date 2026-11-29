# Decimosexta ronda: microflujos de trazabilidad y dossier industrial

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; hipótesis comercial sin validar.  
**Decisión:** continuar investigando con foco estrecho; MVP bloqueado.

## Pregunta de esta ronda

Dentro de fabricación industrial, piping, montaje y QA/QC, ¿qué flujo documental es suficientemente repetitivo y costoso como para justificar una herramienta pequeña, sin competir como EDMS/ERP ni sustituir la aprobación técnica?

Se compararon tres microflujos: (1) certificados y trazabilidad de materiales; (2) soldadura y ensayos no destructivos (END); (3) dossier final / turnover.

## Evidencia encontrada

### 1. Requisitos contractuales: el dossier puede condicionar recepción

- La normativa de contratación pública nacional indica que la documentación conforme a obra y los manuales de operación/mantenimiento pueden ser condición indispensable para la recepción provisoria; la inspección verifica concordancia con la realidad y solicita correcciones. Fuente: https://www.argentina.gob.ar/normativa/nacional/disposici%C3%B3n-22-2019-326145/actualizacion
- La Resolución 340/2025 del BCRA también contempla documentación conforme a obra y manuales como requisito posible para recepción provisoria. Fuente: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-340-2025-421978/texto
- Un pliego de OPISU/GBA señala que no se efectúa la recepción provisoria sin aprobación previa de la documentación conforme a obra, incluyendo fotos, pruebas, manuales, planos y memorias. Fuente: https://adquisiciones.opisu.gba.gob.ar/files/PLIEG-2025-44716147-GDEBA-DPTYLLOPISU-1.pdf

Esto confirma consecuencias contractuales en obras específicas; no demuestra que un SaaS nuevo sea necesario.

### 2. Empresas argentinas que publican entregables concretos

- **HIMET (Salta):** declara fabricar estructuras, spools, tanques, recipientes y conjuntos metálicos. Enumera Data Book, certificados de materiales/coladas, mapa de soldaduras, trazabilidad, informes END y protocolos de pintura. También ofrece inspecciones y END. Fuentes: https://himet.com.ar/servicios/fabricaciones-metalicas ; https://www.himet.com.ar/servicios/inspecciones-de-calidad-y-end
- **TECHNIA:** declara tener departamento de calidad y entregar un databook por equipo con origen de materiales, documentación técnica, ensayos y controles dimensionales. Fuente: https://www.technia.com.ar/Sp_Calidad.htm
- **SOIME:** publica fabricación de equipos bajo planes de inspección y ensayos, trazabilidad de materiales, procedimientos de soldadura calificados y END. Fuente: https://soime.com.ar/servicios/
- **Indemet:** publica trazabilidad de materiales, ensayos END y procesos de soldadura/calificación para equipos destinados a Oil & Gas, y menciona clientes del sector. Fuente: https://www.indemet.com.ar/
- **Servin Ingeniería (Bahía Blanca):** declara emitir certificados de materiales EN 10204, registros de soldadura y protocolos de calibración; informa más de 400 empresas en cartera, dato corporativo autodeclarado. Fuente: https://www.serviningenieria.com.ar/
- **EIT Group:** fabrica módulos, estructuras, tanques y calderería y cuenta con departamento de calidad e ingeniería. Fuente: https://www.eitgroup.com.ar/fabricacion/
- **AICO (Neuquén):** ofrece inspección y END, con certificados, registros e informes; declara certificación ISO 9001 y condición de proveedor neuquino. Fuente: https://www.aicosa.com.ar/
- **Labtesa:** ofrece inspección, soldadura, END, montaje y dossier de calidad en industrias de energía, minería y metalmecánica. Su perfil corporativo declara 51–200 empleados; verificar en su web. Fuente: https://ar.linkedin.com/company/labtesa

Las páginas corporativas demuestran que estos entregables forman parte de la oferta; no revelan el software interno, el volumen de retrabajo ni el dolor real.

### 3. El microflujo de soldadura/END tiene estructura documental repetible

- La CNEA ofrece END para sectores metalúrgico, siderúrgico, petróleo, gas, minería y construcción; enumera informes, certificación y asistencia técnica. Fuente: https://www.argentina.gob.ar/servicio/solicitud-de-asistencia-tecnologica-en-ensayos-no-destructivos-end
- INTI describe que el empleador debe mantener registros apropiados y verificar vigencia/cualificación del personal END. Fuente: https://www.inti.gob.ar/assets/uploads/files/certificaciones/personal-en-ensayos-no-destructivos-end/ANEXO-V-END.pdf
- Un procedimiento de Camuzzi exige que procedimientos de END sean presentados para aprobación, firmados por personal calificado y acompañados por certificados habilitantes. Fuente: https://www.camuzzigas.com.ar/wp-content/uploads/2023/03/sce-in-301-0005-procedimiento-general-de-soldadura.pdf
- HIMET publica informes END, certificados de personal, registros fotográficos y no conformidades. Fuente arriba.

Esto sugiere un grafo de relaciones: pieza/equipo → material/lote → junta/soldadura → procedimiento y soldador → inspección/ensayo → resultado/reparación/reensayo → aceptación. Un archivo aislado no basta; importa que esté asociado al objeto correcto y a la revisión vigente.

## Comparación de microflujos

| Microflujo | Repetición potencial | Consecuencia de error | Competencia/sustituto | Evaluación |
|---|---|---|---|---|
| Certificados y trazabilidad de materiales | Alta en fabricación seriada y proyectos con múltiples lotes | Rechazo de material, trazabilidad incompleta, retrabajo documental | ERP/MRP, planillas, EDMS, sistemas internos del fabricante | Interesante, pero falta evidencia de fricción independiente |
| Soldadura y END | Alta en piping, recipientes, estructuras y mantenimiento | Juntas sin respaldo, personal/procedimiento no vigente, reparación/reensayo, dossier observado | Software QA/QC/inspección, formularios, planillas, consultoras | **Hipótesis más prometedora para profundizar** por su estructura relacional y registros repetibles |
| Dossier final / turnover | Por proyecto o paquete | Demora de recepción, observaciones, retención/cierre demorado | Aconex, Procore, EDMS, document controllers, consultoras | Consecuencia clara, pero proceso tardío y competidores amplios |

## Hipótesis estrecha a investigar

**Control de integridad y trazabilidad de registros de soldadura/END para pequeños y medianos contratistas de piping, fabricación y montaje.**

No sería un software para decidir si una soldadura cumple ni para emitir certificaciones. Sería una capa de control documental que compruebe, según una matriz de requisitos aprobada por el cliente/ingeniero responsable:

- que cada junta o elemento tenga los registros requeridos;
- que el procedimiento, soldador/operador e inspector asociados estén identificados y vigentes cuando corresponda;
- que los informes END correspondan a la junta/pieza correcta;
- que reparaciones y reensayos queden vinculados;
- que las revisiones, firmas, fechas y referencias no estén incompletas;
- que el índice y el paquete final se puedan exportar con pendientes explícitos.

El cliente y el responsable técnico conservan la aprobación. No inferir cumplimiento técnico desde un PDF ni dar por válida una certificación.

## Qué falta demostrar

1. Cuántos contratistas chicos/medianos ejecutan suficientes juntas/piezas y proyectos al año para tener un problema recurrente.
2. Si gestionan estos datos con papel, Excel, carpetas, SharePoint, Aconex u otra plataforma.
3. Si el dolor está en la captura en campo, la asociación junta-documento, las observaciones/reparaciones o el cierre final.
4. Cuántas horas se consumen y qué costos/demoras produce.
5. Si un contratista pagaría por una herramienta independiente o si el cliente impone su portal/plantilla.
6. Si un proveedor END/inspector sería usuario, comprador, canal o competidor.
7. Qué estándares y reglas varían por cliente, contrato, código y proyecto; el producto no puede universalizar requisitos.

## Decisión y próximos pasos

**Decisión: ITERAR; MVP BLOQUEADO.** Esta ronda mejora la definición del problema, no la validación comercial. Hay empresas y procesos concretos, pero no se encontraron testimonios independientes suficientes de pérdidas, devoluciones o disposición a pagar.

Próxima investigación:
- buscar avisos laborales y licitaciones que describan el flujo de juntas, mapas, END, reparaciones y dossier;
- buscar discusiones de inspectores, soldadores, QA/QC y document controllers sobre errores, duplicación, rechazo o carga manual;
- identificar empresas pequeñas/medianas de piping, recipientes, estructuras y servicios END, separándolas de fabricantes grandes con sistemas propios;
- revisar si herramientas actuales ya resuelven esta trazabilidad de extremo a extremo.

## Criterios de validación

- 5 empresas independientes describen el mismo problema operativo concreto.
- 3 aceptan un piloto manual con datos autorizados y minimizados.
- 2 pagan o se comprometen a pagar por un segundo ciclo.
- Revisión de privacidad, seguridad, responsabilidad técnica y propiedad de documentos.

## Límites de esta investigación

No se contactó a las empresas listadas. No hay entrevistas, pilotos, usuarios, ventas ni pagos. Las webs corporativas son declaraciones de sus propios titulares. Los pliegos prueban requisitos contractuales en proyectos concretos, no el tamaño de un mercado de software. No se calculó TAM ni ingresos potenciales.
