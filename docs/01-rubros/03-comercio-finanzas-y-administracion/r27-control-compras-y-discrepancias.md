# Vigésima séptima ronda: control de compras y discrepancias entre pedido, recepción y factura

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; ninguna oportunidad aprobada  
**Hipótesis examinada:** empresas argentinas medianas pierden dinero o tiempo por diferencias entre cotizaciones, órdenes de compra, recepciones/remitos y facturas; una capa independiente podría detectar y gestionar excepciones sin reemplazar el ERP.

## Veredicto ejecutivo

**NO-GO para un SaaS genérico de compras, órdenes de compra o conciliación de tres vías.** La oferta argentina ya incluye ERPs y herramientas especializadas que publicitan el flujo completo o buena parte de él: Flexxus, Tango, Abacus, Corvus ERP, Opei, FEX/Penta & Uno y SMARTFACTU, entre otros.

**La existencia del problema operativo sí está respaldada**, aunque todavía con evidencia secundaria: avisos laborales argentinos asignan a personal de compras y cuentas a pagar el control de facturas, órdenes, remitos, conciliaciones y discrepancias; además, hay un caso comercial publicado por FOMO Labs con diferencias detectadas en una planta de alimentos. Pero el caso es un testimonio comercial del proveedor de la solución, no una auditoría independiente, y los avisos no prueban insatisfacción ni presupuesto de software.

**Hipótesis residual, no aprobada:** una capa de auditoría de excepciones que funcione sobre ERPs ya instalados, especialmente cuando la factura llega por correo/PDF y la orden/recepción está en otro sistema o en formatos no normalizados. La oferta de SMARTFACTU, Opei, FEX y Anexa ya se acerca a este espacio; no se encontró todavía una brecha independiente demostrable. No desarrollar.

## 1. Qué problema se investigó

El proceso de compra empresarial puede dejar cuatro registros distintos:

1. Solicitud o cotización: necesidad, proveedor, precio y condiciones.
2. Orden de compra: lo autorizado y solicitado.
3. Recepción/remito o conformidad del servicio: lo que efectivamente llegó o se prestó.
4. Factura: lo que el proveedor pretende cobrar.

El cotejo de tres vías compara orden, recepción y factura; el control de cotización agrega una referencia comercial previa. Las excepciones pueden ser diferencias de precio, cantidades, unidad de medida, moneda, entregas parciales, duplicados, cargos adicionales o falta de conformidad.

La guía de Anexa describe el control línea por línea y los riesgos de comparar solo totales, pero debe leerse como contenido de un proveedor que comercializa software de cuentas a pagar, no como estudio independiente: https://anexaempresas.io/guias/three-way-match-oc-remito-factura/

La norma argentina también hace relevante conservar y conformar documentación de entrega. La RG 1415 de ARCA, texto actualizado, establece que el traslado y entrega de productos debe documentarse y prevé que, para remitos digitales emitidos por sistemas computarizados, se habilite un medio para que el destinatario conforme la recepción. Esto es contexto normativo, no prueba de demanda por un SaaS adicional:
- https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-1415-2003-81316/actualizacion
- https://www.argentina.gob.ar/normativa/nacional/norma-411918/texto

## 2. Evidencia pública de trabajo y fricción

### Avisos laborales argentinos

- **Grupo Emepa / recolección de residuos:** aviso de Analista de Compras publicado el 23/11/2026. Las tareas incluyen emitir órdenes según necesidades internas, solicitar y comparar cotizaciones, recibir facturas y controlar que coincidan con lo acordado, además de resolver fallas de entregas y servicios con proveedores. Fuente: https://ar.trabajo.org/oferta-2246-b9d7ec8d85b94819cb0a05cf723122c8
- **Farmacias Central Oeste:** aviso de Analista de Cuentas por Pagar. Incluye verificar y registrar facturas, controlar órdenes, remitos y contratos, conciliar cuentas corrientes y analizar diferencias, reclamos y discrepancias de facturación. Fuente: https://farmaciascentraloeste.hiringroom.com/jobs/get_vacancy/6ae0df2ea2045997eaee81a6?source=talent
- **Industria manufacturera / Sebigus SRL:** aviso para cuentas a pagar que menciona control de facturas, documentación respaldatoria, órdenes de compra, remitos, conciliaciones y contacto con proveedores. Fuente: https://ar.linkedin.com/jobs/view/analista-de-cuentas-a-pagar-at-sebigus-srl-4413617699
- **Empresa industrial en Jáuregui/Luján:** aviso de Analista de Cuentas a Pagar SAP que incluye facturas, órdenes, notas de crédito/débito, conciliación documental y circuito de aprobación en SAP. Fuente: https://ar.linkedin.com/jobs/view/analista-de-cuentas-a-pagar-sap-at-gen-staffing-recruiting-4423150791
- **Manage Resources:** aviso de pagos a proveedores que exige verificar facturas, remitos y órdenes, conciliar diferencias con proveedores y coordinar con Compras y Contabilidad. Fuente: https://ar.linkedin.com/jobs/view/analista-de-pagos-a-proveedores-at-manage-resources-4222602380

**Lectura:** se confirma que empresas de distintos rubros dedican trabajo humano a este circuito. No se puede inferir cuántas horas consume, cuánto dinero se pierde, si el ERP falla o si la empresa pagaría por una herramienta adicional. Las vacantes pueden reflejar controles normales y necesarios.

## 3. Caso comercial publicado: señal interesante, pero no independiente

FOMO Labs publica un caso de una planta de alimentos de Buenos Aires con 120 personas, SAP Business One y 1.800 facturas de proveedores por mes. Según el proveedor, antes se controlaba solo el 15% de las facturas; al cruzar el 100% durante el primer mes detectaron 94 facturas con diferencias (5,2%), por un total informado de $11,8 millones: 61 con diferencia de precio, 22 con más cantidad facturada que la indicada en el remito y 11 duplicadas con distinto número. El caso afirma que la conciliación pasó de tres días por mes a cuatro horas y que se reclamó a 14 proveedores.

Fuente: https://www.fomo.com.ar/casos/facturas-vs-ordenes

**Advertencia esencial:** es un caso publicado por quien vende la solución. No se identificó al cliente ni se verificaron independientemente sus cifras, documentos, período, recuperos o ahorro. Sirve para definir qué tipo de excepción podría existir y cómo se mediría; no para proyectar resultados a otras empresas ni calcular un mercado.

## 4. Competencia y cobertura funcional encontrada

| Proveedor | Oferta pública relevante | Implicación |
|---|---|---|
| Flexxus ERP | Requerimientos, cotizaciones, órdenes, remitos, facturas y cuenta corriente integrados. | Cubre el flujo central. |
| Tango / implementadores | Solicitudes, autorizaciones, órdenes, recepción, comprobantes, proveedores y pagos. | Incumbente con cobertura amplia. |
| Abacus | Órdenes, recepción, factura contra orden y recepción, cuenta corriente, pagos y entregas parciales. | Cubre three-way match básico. |
| Corvus ERP | Cotizaciones, órdenes, recepción, cotejo de tres vías, lectura de comprobantes y bloqueo de pagos ante diferencias. | Cubre incluso parte de la automatización. |
| Opei | Lectura de facturas, notas de crédito y remitos desde mail/WhatsApp, validación, duplicados, asociación con OC y control de recepción. | Compite directamente por automatizar documentos. |
| FEX / Penta & Uno | Procesamiento de comprobantes y validación factura–orden–remito, con manejo de excepciones e integración ERP. | Compite por la capa de excepciones. |
| SMARTFACTU / The Automation Studio | Lectura de facturas, conciliación factura–OC, importación/exportación CSV y revisión de observaciones. | Alternativa liviana para empresas con ERP exportable. |
| Anexa | Software de cuentas a pagar y contenido especializado sobre three-way match y duplicados. | Competencia directa en AP automation. |
| Mercado Libre Centro de Proveedores | Herramienta/instrucciones para conciliar oferta, orden y factura, detectar diferencias y bloquear el procesamiento hasta resolverlas en su propio flujo. | Confirma que algunos compradores ya tienen controles integrados en plataformas verticales. |

Fuentes:
- Flexxus: https://flexxus.com.ar/modulos/gestion-de-compras/
- Flexxus módulos: https://flexxus.com.ar/modulos/
- Tango / LEAR: https://www.lear.com.ar/tango/modulos/compras/
- Boero y Asociados / Tango: https://boero.com.ar/soluciones/empresas/compras
- Abacus: https://abacus.net.ar/modulo/compras/
- Corvus ERP: https://www.corvuserp.com.ar/software-de-compras
- Opei: https://opei.io/productos/documentos
- FEX / Penta & Uno: https://pentauno.com.ar/soluciones/automatizacion-comprobantes-fex/
- SMARTFACTU: https://theautomationstudio.com.ar/soluciones/smartfactu/
- Anexa: https://anexaempresas.io/guias/three-way-match-oc-remito-factura/
- Mercado Libre: https://centrodeproveedores.mercadolibre.com.ar/aprender/nota/como-evitar-diferencias-en-los-costos-de-tus-facturas?guideKeyId=GE100

Las páginas prueban que esas capacidades se ofrecen o publicitan; no prueban uso efectivo, satisfacción, cuota de mercado o calidad de las implementaciones. No se verificaron precios comparables ni contratos.

## 5. ¿Dónde podría quedar una brecha?

La única hipótesis que merece seguir bajo observación no es otro ERP. Sería una **auditoría independiente de excepciones sobre datos ya existentes**, sin reemplazar el sistema contable:

- importar facturas PDF y extraer sus líneas;
- relacionarlas con órdenes y recepciones que viven en uno o más sistemas;
- normalizar códigos de producto, unidades, monedas, proveedores y referencias;
- detectar diferencias de precio/cantidad, facturas repetidas, cargos no acordados y facturación sin recepción;
- entregar evidencia y trazabilidad para que Compras o Cuentas a Pagar decida si reclama o acepta.

Pero esta hipótesis está debilitada por la competencia directa: Opei, FEX, SMARTFACTU y Anexa ya anuncian funciones cercanas. La complejidad de integrar ERPs y normalizar maestros de artículos también puede convertir el negocio en consultoría a medida, no en SaaS repetible.

No se encontró evidencia pública independiente de que un segmento concreto de empresas argentinas tenga sistemas instalados que no puedan resolver estas excepciones, ni de que mantengan planillas paralelas por una brecha específica que un proveedor no cubra.

## 6. Comprador y modelo económico: lo que sabemos y lo que no

**Roles potenciales identificados:** gerente de Compras, responsable de Cuentas a Pagar, Administración y Finanzas, Controller o CFO. Los avisos muestran tareas asignadas a esos equipos, pero no quién tendría presupuesto ni autoridad para contratar una solución adicional.

**Valor económico posible:** evitar pagos por cantidades no recibidas, precios no pactados o gastos duplicados; reducir trabajo manual de conciliación y acelerar reclamos/notas de crédito. No se cuantifica porque no hay datos independientes de frecuencia, montos recuperables, horas consumidas ni tasa de aceptación de reclamos.

**No se estima TAM, MRR, ROI, ahorro ni precio.** No hay base suficiente para hacerlo responsablemente.

## 7. Decisión

**NO-GO para:**
- un ERP de compras genérico;
- otro gestor de órdenes de compra y proveedores;
- una herramienta genérica de conciliación de tres vías;
- un lector de facturas aislado que replique funciones anunciadas por proveedores existentes.

**Mantener como hipótesis no aprobada:** auditoría transversal de excepciones en empresas medianas con alto volumen de facturas, varios sistemas/depósitos y procesos de recepción fragmentados. Para reabrirla se necesitaría evidencia pública o validación autorizada de que el problema persiste a pesar del ERP y de las soluciones especializadas.

## 8. Qué falta para cambiar la decisión

1. Encontrar más casos argentinos independientes (no solo casos de éxito publicados por vendedores) con diferencias recurrentes y consecuencias económicas documentadas.
2. Identificar un subsegmento concreto —por ejemplo, distribuidores multi-depósito o plantas industriales con múltiples sociedades— donde la fragmentación sea verificable.
3. Demostrar qué no resuelven Tango, SAP Business One, Flexxus, Odoo u otras herramientas ya instaladas.
4. Obtener confirmación del mismo dolor de cinco empresas, tres pilotos con datos autorizados y dos compromisos de pago, según los gates generales del proyecto.

No se contactó a ninguna empresa ni proveedor. No hubo entrevistas, pilotos, clientes, pagos ni acceso a documentos privados. No se programó ni automatizó nada.

## 9. Próxima ronda sugerida

Cambiar nuevamente de familia de problemas. La hipótesis de compras está muy competida en el flujo básico y la brecha transversal tampoco está demostrada. Buscar un proceso B2B con consecuencias económicas verificables, comprador identificable y menos cobertura de software local.

---
