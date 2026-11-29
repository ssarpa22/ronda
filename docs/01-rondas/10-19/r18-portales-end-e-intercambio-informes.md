# Decimoctava ronda: portales END, intercambio de informes y cierre documental

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; oportunidad de software horizontal debilitada.  
**Decisión:** no construir portal END ni gestor de informes genérico. Investigar solo si existe una fricción multi-proveedor del lado del contratista que los portales individuales no resuelvan.

## Pregunta

¿El intercambio de informes entre laboratorios END, contratistas y clientes industriales sigue siendo manual y desatendido, o los proveedores argentinos ya ofrecen portales digitales?

## Hallazgo principal: varios proveedores argentinos ya digitalizaron su lado del intercambio

### CAEFE — Connect / NDT Suite

CAEFE, empresa argentina de END con trayectoria declarada de 47 años, ofrece un portal de informes digitales. Organiza documentos por cliente, proyecto y activo; permite búsquedas por técnica, fecha y estado; historial de versiones; permisos por usuario; trazabilidad por activo/SKU; alertas de vencimiento, métricas y consultas con IA sobre los informes. Publica referencias de proyectos con VMOS, Ternium y ciclo combinado El Bracho, y una lista amplia de clientes industriales. Los antecedentes y clientes son declaraciones de la propia empresa.

Fuentes:
- https://www.caefendt.com.ar/
- https://caefendt.com.ar/

### Pro Tools Solutions

Empresa de Mendoza enfocada en inspección y servicios Oil & Gas. Publica portal de clientes con informes firmados digitalmente, estado de inspección e historial por pozo/yacimiento; además de trazabilidad NFC de herramientas e inspecciones. Presenta Audit Agent para revisar integridad de informes como producto en desarrollo. La compañía declara que portal y NFC están en producción desde 2026.

Fuentes:
- https://protoolsoil.com/
- https://protoolsoil.com/nosotros/

### Gamma END

Empresa especializada en END, con clientes industriales publicados y acceso de clientes a un sistema de descargas de informes mediante usuario y contraseña. No se encontró detalle público de sus funcionalidades internas.

Fuente:
- https://www.gammaend.com.ar/docs/clientes.php

### SP Inspecciones

Empresa con cobertura declarada en Cuenca Neuquina. Ofrece verificación y descarga de informes mediante QR o código/clave impresos en la carátula. Es un mecanismo de autenticidad y acceso documental, no evidencia de un gestor multi-proveedor.

Fuente:
- https://www.spinspecciones.com/

### Erloma

Publica portal de seguimiento de órdenes de trabajo y documentación asociada al servicio para clientes. No se encontró información suficiente para evaluar profundidad funcional.

Fuente:
- https://www.erloma.com/

### Waiki Service Ops

Solución basada en Odoo para empresas que prestan servicios sobre material del cliente (END, calibración, reparación y control de calidad). Publica trazabilidad de piezas, custodia, mediciones, informes PDF/XLSX, firmas electrónicas, historial de cambios, portal de cliente y app de planta. Su página describe problemas como datos repartidos entre carpetas, planillas y Word y llamadas frecuentes de clientes para pedir estado. Es una oferta comercial del proveedor; no es testimonio independiente de clientes ni prueba de ventas.

Fuente:
- https://www.waiki.com.ar/service-ops

## Evidencia de que el paquete documental tiene consecuencias económicas

El pliego del Plan de Gasoductos para el Desarrollo de ENERFE (Santa Fe, noviembre de 2024) exige, para respaldar certificaciones de obra, documentación de calidad al día: certificados de materiales, actas de pruebas/ensayos e inspecciones, certificados END y mapas de soldadura. También indica que no se certifican trabajos hasta contar con la documentación requerida. El pago del certificado se prevé dentro de 60 días corridos desde la aprobación completa de la documentación pertinente.

Fuente:
- https://www.santafe.gob.ar/ms/enerfe/wp-content/uploads/sites/45/2024/11/Pliego-de-Condiciones-Generales-y-Especiales-PGPD-EP-G-PE-0001-Rev.-B.pdf

El mismo pliego asigna a la inspección la verificación de trazabilidad de cañerías, máquinas y equipos críticos desde fabricación hasta ejecución y la posibilidad de rechazar entregas/documentación que no se ajuste a especificaciones. Esto prueba consecuencias contractuales para ese proyecto, no que las demoras sean frecuentes ni atribuibles a una falla de software.

## Señales de trabajo humano

Una búsqueda de Trace Group para un proyecto en Bahía Blanca solicita revisar ITP, matrices e índices Data Book, certificados, protocolos e informes de inspección/ensayo, consolidar observaciones, seguir respuestas y mantener matrices de faltantes. Pide manejo avanzado de Excel, Word, PDF y EDMS.

Fuente:
- https://ar.linkedin.com/jobs/view/revisor-a-t%C3%A9cnico-de-documentos-qa-qc-at-clusterciar-4493839601

Un trabajo integrador del repositorio institucional INTI/UNSAM (2019) describe el proceso de una pequeña empresa END: propuesta técnico-comercial, coordinación del servicio, inspección y entrega posterior de un informe con imágenes y conclusiones; luego quedan facturación y cobro. El estudio es académico, histórico y enfocado en una empresa, no una encuesta sectorial ni evidencia de dolor actual. Sirve para mapear el proceso básico, no para afirmar que siga manual.

Fuente:
- https://app.inti.gob.ar/greenstone3/biblio/collection/nuevadc/document/2025CarballalLudmila_pdf

## Qué cambia en nuestra hipótesis

La idea inicial de que los laboratorios pequeños carecen de portales o trazabilidad no se sostiene como generalización: CAEFE, Pro Tools, Gamma END, SP Inspecciones y Erloma muestran distintos niveles de acceso digital a informes y órdenes. Waiki Service Ops ofrece además una solución más amplia para el flujo operativo del proveedor.

Sin embargo, la mayoría de los ejemplos públicos son portales de un proveedor para sus propios clientes. No se encontró evidencia clara de una plataforma neutral que consolide informes de múltiples laboratorios/proveedores y los relacione con los requisitos de un proyecto del contratista. Esto es solo una brecha aparente: no prueba que el mercado la quiera, que los portales no permitan exportaciones ni que el cliente pueda introducir otro sistema.

## Hipótesis residual (no aprobada)

**Preauditoría multi-proveedor de entregables de calidad para contratistas industriales:** recibir archivos de diferentes laboratorios/inspectores/proveedores; relacionarlos con activo, equipo, junta, lote o paquete; cotejarlos con un índice/requisito del proyecto; marcar faltantes, duplicados, revisiones y observaciones abiertas; preparar un paquete de entrega.

El producto no emitiría ni validaría resultados técnicos; no reemplazaría el portal de cada proveedor ni el EDMS del comitente. Antes de considerar esta hipótesis, hay que comprobar:
1. Si un contratista realmente recibe documentos de varios proveedores en un mismo paquete con frecuencia suficiente.
2. Si tiene que volver a cargar datos manualmente porque cada portal es aislado.
3. Si el EDMS/portal del cliente ya resuelve el problema o exige un formato fijo.
4. Cuántas horas se pierden y qué demoras/retenciones ocurren por faltantes o inconsistencias.
5. Quién tiene presupuesto y autoridad para comprar: QA/QC, document control, gerente de proyecto o contratista.
6. Si los documentos pueden compartirse de forma segura y con autorización entre organizaciones.

## Evaluación

- **Proceso y entregables obligatorios:** confirmados en proyectos concretos.
- **Consecuencia económica potencial:** el pliego ENERFE condiciona certificación y pago a documentación completa.
- **Digitalización del lado del proveedor END:** ya existe en varios ejemplos argentinos.
- **Trabajo humano de revisión y observaciones:** confirmado por oferta laboral reciente.
- **Problema multi-proveedor no resuelto:** no demostrado.
- **Disposición a pagar por un producto neutral:** no demostrada.
- **Entrevistas, pilotos y pagos propios:** cero.

**Decisión:** ITERAR una sola ronda adicional para comprobar o descartar el flujo multi-proveedor desde el contratista. Si no aparece evidencia independiente de frecuencia, costo y soluciones insuficientes, abandonar esta línea industrial documental y reasignar la investigación a otra oportunidad.

## Límites

Investigación secundaria. No se contactó a empresas, no se verificaron ventas/adopción de los portales, ni se accedió a sus áreas privadas. Los claims de producto y clientes son autodeclarados. El pliego ENERFE se refiere a un contrato concreto y no permite generalizar el plazo de pago a toda la industria. No se estimó TAM ni ingresos potenciales.
