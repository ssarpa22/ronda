# R37 — conciliación entre distribuidor y transporte tercerizado: prueba de la brecha residual

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria; no se aprueba producto.  
**Continuidad:** R36 dejó abierta una sola pregunta: si la separación entre ERP del distribuidor, sistemas del operador logístico, POD y documentación física crea una conciliación manual y económicamente costosa.  
**Pregunta de esta ronda:** ¿la evidencia independiente confirma esa fricción y existe un hueco que no esté ya cubierto por ERP, TMS o integradores?

## 1. Conclusión ejecutiva

La ronda encuentra evidencia más concreta de que la fricción **sí ha existido en operaciones reales**: remitos físicos que tardan en volver, comprobantes extraviados, rechazos comunicados por canales diferentes, diferencias entre el documento y la mercadería, créditos demorados y cuentas corrientes que quedan vencidas mientras se busca respaldo.

La evidencia más útil para describir esos mecanismos proviene de:
- un relevamiento cualitativo del BID/UNSAM/Gobierno de CABA con 14 operadores logísticos medianos y grandes;
- un trabajo académico de 2014 sobre el circuito de rechazos y devoluciones en el centro de distribución Arcor Arroyito;
- un caso de discusión operativa en Reddit de febrero de 2026, fuera de Argentina.

Pero la segunda parte de la pregunta cambia el veredicto comercial: **la categoría ya tiene oferta que cubre buena parte de la brecha**. Flexxus conecta pedido, remito, stock, entrega, devolución y cobranza incluso con flota propia o tercerizada; Gutrak ofrece TMS, ePOD y un mecanismo Bridge para probar en paralelo sin migrar primero; Mithandir Core se conecta al sistema de gestión existente y declara módulos de pedidos, cobros/conciliación, documentos y control; Cendis y otros operadores declaran TMS, POD y rendición documental.

**Decisión: NO-GO para crear un SaaS genérico de conciliación ERP–transportista–POD.** La necesidad operativa es plausible y hay evidencia histórica directa, pero no se encontró una brecha funcional actual, repetida e independiente que justifique otro producto. La existencia de un problema no equivale a una oportunidad de software desatendida.

La pregunta solo debería reabrirse si aparece evidencia reciente de un tipo concreto de distribuidor/transportista que:
1. ya utiliza ERP/TMS o una app de POD;
2. sigue conciliando manualmente una excepción específica;
3. puede mostrar el impacto en cobros, notas de crédito, disputas, horas o penalidades;
4. no puede resolverlo con una configuración, integración o módulo disponible.

## 2. Evidencia independiente de fricción

### 2.1 BID / UNSAM / Gobierno de CABA — distribución urbana de mercancías (2022)

El informe técnico IDB-TN-2552 se elaboró con trabajo de campo: encuestas y relevamientos con comercios, operadores logísticos pymes y repartidores, además de entrevistas en profundidad con operadores medianos y grandes. En el relevamiento cualitativo se entrevistó a responsables de 14 empresas logísticas; esas empresas sumaban 632 vehículos de carga. En 12 de los 14 casos se utilizaban utilitarios pequeños o furgones. El documento indica que, en la mayoría de los casos relevados, la flota era 100% tercerizada.

Hallazgo especialmente relevante: los transportistas entrevistados tenían aplicaciones móviles para certificar la entrega e informar a sus centrales o remitentes, pero aun así cuestionaban que siguieran usando remitos de papel firmados. El informe describe complicaciones administrativas, papelería a bordo y demoras tanto durante la entrega como en la rendición de cuentas.

El documento también señala que:
- los pequeños supermercados podían generar demoras por la descarga y la gestión administrativa;
- la documentación a bordo era difícil de definir y las respuestas de los entrevistados eran a veces confusas;
- la tercerización hacía menos directa la responsabilidad del dador sobre la documentación;
- existían distintas modalidades de entrega y cobranza.

**Lectura:** es evidencia directa de una fricción entre evidencia digital y documento físico en una operación con flota tercerizada. No es evidencia de que los sistemas actuales sigan fallando en 2026 ni de que las empresas carezcan de soluciones. La muestra cualitativa se concentra en operadores medianos/grandes y en distribución urbana de CABA; no representa a todos los distribuidores regionales ni a microempresas.

Fuente:
- BID / UNSAM / Gobierno de CABA, *Distribución urbana de mercancías en la Ciudad Autónoma de Buenos Aires* (septiembre de 2022): https://buenosaires.gob.ar/sites/default/files/2023-03/Distribucion-urbana-de-mercancias-en-la-Ciudad-Autonoma-de-Buenos-Aires-propuestas-para-la-innovacion-en-politicas-publicas-en-infraestructura-marco-regulatorio-y-procesos-logisticos.pdf

### 2.2 Arcor Arroyito — circuito de rechazos y remitos (trabajo académico, 2014)

Un trabajo final de grado del Instituto Universitario Aeronáutico analiza el circuito de logística inversa del centro de distribución de Arcor en Arroyito. Describe problemas concretos:
- los rechazos se informaban por varios canales informales y no había registro único de llamadas;
- algunos transportistas no informaban el rechazo en el momento y actuaban por cuenta propia;
- los remitos firmados podían quedar retenidos por clientes para controles posteriores;
- documentos podían volver con otros choferes y extraviarse en la empresa de transporte;
- la mercadería rechazada podía no regresar a la base en tiempo y forma;
- el circuito para localizar un remito y tramitar un crédito podía demorar más de 10 días cuando el documento no estaba en el centro de distribución; si ya estaba allí, el caso citado podía resolverse en unas 24 horas;
- la demora en registrar rechazos mantenía saldos vencidos y podía dejar al cliente adeudando mercadería que ya no tenía.

El estudio también describe duplicación de reclamos por canales diferentes y riesgo de acreditar dos veces un faltante. Propone un canal único, plazos de rendición, indicadores y digitalización de remitos.

**Lectura:** es un caso muy útil para comprender el costo de una excepción mal documentada: no se trata solamente de “sacar fotos a los remitos”, sino de coordinar rechazo, devolución física, crédito comercial, cuenta corriente y responsabilidad entre áreas y transportistas.

**Límites:** es un caso de una gran empresa y tiene más de una década. No permite estimar frecuencia, prevalencia ni tamaño de oportunidad actual. Las recomendaciones del trabajo no prueban que el problema siga abierto después de las mejoras propuestas.

Fuente:
- Saluzzo, Alejandro Gabriel, *La logística inversa en el Centro de Distribución de Arcor Arroyito* (Instituto Universitario Aeronáutico, 2014): https://repo.iua.edu.ar/bitstream/123456789/918/1/PG.A%20SALUZZO.pdf

### 2.3 Señal internacional reciente — Reddit, febrero de 2026

En r/SupplyChainLogistics, una persona describe envíos con varios transportistas y socios 3PL que envían comprobantes de entrega en formatos diferentes: fotos, remitos escaneados, correos o mensajes de WhatsApp. La empresa debe vincularlos con órdenes de compra y facturar al cliente; el autor menciona conciliación manual al cierre de mes, faltantes que no se facturan y disputas por POD incompletos o inconsistentes.

Una respuesta describe una adaptación de ERPNext que controla la ejecución por unidad de envío y facilita el cruce con el POD. La persona afirma manejar más de 1.000 cajas diarias con esa configuración durante más de 18 meses.

**Lectura:** el problema sigue apareciendo en conversaciones recientes y el patrón es comparable al planteado en R36. La respuesta también muestra un sustituto viable: adaptar un ERP open source para que el pedido y la ejecución queden vinculados.

**Límites:** es un hilo individual, de baja interacción, fuera de Argentina. No prueba prevalencia ni disposición a pagar por un producto separado. La respuesta de ERPNext es un caso individual no auditado.

Fuente:
- Reddit, “How do you reconcile delivery notes and PODs against invoices without losing your mind?” (26/02/2026): https://www.reddit.com/r/SupplyChainLogistics/comments/1rf5dn2/how_do_you_reconcile_delivery_notes_and_pods/

## 3. Competencia: la brecha ya tiene respuestas comerciales

### 3.1 Flexxus — ERP con logística y reparto

La página actual del módulo describe una operación conectada: pedidos, remitos, stock, cobranza, armado de reparto por zona/vehículo/chofer, hoja de ruta, rendición, entregas parciales, devoluciones y pendientes por cliente. La página dice expresamente que está pensada para empresas con flota propia o tercerizada.

Fuente: https://flexxus.com.ar/modulos/logistica-y-reparto/

**Implicación:** la idea de agregar una capa que una entrega, remito, devolución y cobranza no es diferenciadora por sí sola.

### 3.2 Gutrak — TMS, ePOD y Bridge sin migración inicial

Gutrak presenta un TMS para operadores y distribuidores: planificación, app de transportista, foto/firma, prueba electrónica de entrega, consulta de evidencia y APIs. Su función Bridge propone conectar el sistema actual y probar Gutrak en paralelo, sin mover primero los datos ni detener la operación.

En su página de precios para Argentina, Starter publica USD 23 por licencia mensual y USD 3 por licencia diaria, con límite de hasta 10 vehículos operando simultáneamente. Publica Business por propuesta para más de 10 vehículos y Enterprise a medida. Los precios están expresados sin impuestos y la facturación local se realiza en pesos al tipo de cambio de facturación.

Fuente:
- Producto: https://gutrak.app/ar
- Precios: https://gutrak.app/ar/precios

**Implicación:** la objeción de “no quiero migrar mi ERP” ya está contemplada en la oferta de un TMS que propone operar en paralelo. No basta con prometer integración sin migración.

### 3.3 Mithandir Core — automatización sobre el sistema existente

Mithandir Core se presenta como una capa que se monta sobre el sistema de gestión existente. Declara seis módulos en tres frentes: ingreso de pedidos, conciliación de cobros/proveedores y control. El caso de distribuidora de congelados de Rosario detalla integración por API con el sistema existente para emitir remitos, conservar el catálogo, stock y datos del ERP, y mantener confirmación humana de excepciones.

La empresa declara tres distribuidoras en producción y publica métricas de ahorro y precisión. Son cifras del proveedor/casos propios, no auditorías independientes. Aun así, constituyen evidencia competitiva importante: ya hay un proveedor local que vende automatización modular e integración sin reemplazar el ERP.

Fuentes:
- Producto: https://mithandir.com/productos/mithandir-core
- Caso de distribuidora: https://mithandir.com/projects/distribuidora-alimentos-congelados
- Casos y módulos: https://mithandir.com/projects/distribuidoras-core

**Implicación:** la tesis de “conectar WhatsApp/documentos con el ERP sin reemplazarlo” ya tiene una oferta local visible. Competir con una versión genérica de esa propuesta sería un NO-GO.

### 3.4 Cendis / Transport TMS

Cendis declara flota propia y tercerizada, logística inversa, seguimiento, POD electrónico y rendición de documentación final mediante Transport TMS.

Fuente: https://www.cendis.com.ar/servicios

**Implicación:** la combinación de flota tercerizada, trazabilidad y rendición documental también aparece cubierta por operadores que ofrecen gestión integral.

### 3.5 Contexto adicional: Jumbalay

Jumbalay, distribuidora de alimentos con logística propia y tercerizada, publicó que adoptó TÁCTICA CRM & ERP para pedidos, remitos, facturas y pagos luego de que un sistema a medida quedara corto. El caso señala que la recomendación de otra empresa usuaria ayudó a descubrir la solución.

Fuente: https://www.innovaciondigital360.com/agrotech/es-una-distribuidora-de-alimentos-nacional-y-asi-mejoro-la-administracion-del-negocio/

**Lectura:** la adopción de una solución integral o una recomendación de confianza puede resolver el problema de fragmentación. No es evidencia de insatisfacción actual ni de demanda por una capa adicional.

## 4. Comparación de la hipótesis con la evidencia

| Pregunta | Evidencia | Evaluación |
|---|---|---|
| ¿La flota tercerizada complica la rendición? | BID describe flotas tercerizadas, apps y remitos físicos | Sí, documentado en la muestra entrevistada de 2022 |
| ¿Los remitos pueden demorar créditos y cobranzas? | Caso Arcor 2014 detalla extravíos, rechazos y saldos vencidos | Sí, mecanismo concreto en un caso histórico |
| ¿El problema sigue apareciendo en conversaciones recientes? | Reddit 2026 describe POD heterogéneos y conciliación manual | Señal individual internacional |
| ¿Los ERP/TMS actuales cubren el flujo? | Flexxus, Gutrak, Mithandir Core, Cendis y otros | Sí, cobertura declarada amplia |
| ¿Hay una brecha actual no cubierta? | No se encontró caso reciente e independiente que la pruebe | No demostrado |
| ¿Un producto adicional podría cobrar? | No hay entrevistas, pilotos ni compromisos de pago | No demostrado |

## 5. Qué queda realmente abierto

No queda abierta la oportunidad genérica de “conciliar entregas”. Para reabrir el tema tendría que aparecer un subproceso muy concreto que sobreviva a la oferta actual. Ejemplos de preguntas de investigación, no funcionalidades aprobadas:

1. ¿Existen distribuidores que reciben POD de múltiples transportistas, pero no pueden asociarlos automáticamente a sus remitos porque cada operador entrega un formato diferente?
2. ¿Hay clientes que retienen conformidades o documentos y generan notas de crédito, pagos demorados o penalidades, aun cuando el distribuidor ya usa ERP/TMS?
3. ¿Las devoluciones/rechazos se resuelven por canales paralelos al ERP y causan duplicación de créditos o diferencias de stock?
4. ¿El problema está en el software, en la disciplina contractual/procedimental o en la falta de integración entre empresas?
5. ¿El distribuidor tiene autoridad para exigir una aplicación común al transportista o debe aceptar los sistemas de cada operador?

Una respuesta que apunte a “se arregla con una regla, capacitación o configuración del ERP” no justifica un SaaS nuevo. Tampoco lo justifica una necesidad que un proveedor actual resuelve mediante integración o servicio de implementación.

## 6. Veredicto

**NO-GO — SaaS genérico de conciliación de entregas, remitos, POD y rendición multiempresa.**

Motivos:
- El problema operativo está documentado, pero buena parte de la evidencia directa es histórica o de operadores medianos/grandes.
- La oferta actual ya cubre POD, remitos digitales, devoluciones, flota tercerizada, conciliación y conexión con ERP.
- Gutrak aborda explícitamente la adopción en paralelo sin migración.
- Mithandir Core ofrece integración modular sobre sistemas existentes y automatización de entradas/documentos.
- No se encontró evidencia reciente, independiente y argentina de una excepción recurrente que quede sin resolver por esas herramientas.
- No existen entrevistas propias, pilotos ni compromisos de pago.

**No-GO no significa que la logística no tenga problemas.** Significa que esta formulación no demuestra una oportunidad desatendida para un producto nuevo.

## 7. Próximo paso recomendado

Cerrar esta formulación y pasar a una vertical distinta en la próxima ronda. No seguir agregando módulos hipotéticos a la misma idea. Si en el futuro aparece un comprador concreto con una excepción documentada y un proveedor actual que no la resuelve, reabrir como una hipótesis nueva, no como continuación automática de esta.

## 8. Fuentes y límites

Fuentes principales:
- BID / UNSAM / Gobierno de CABA (2022), estudio de distribución urbana: https://buenosaires.gob.ar/sites/default/files/2023-03/Distribucion-urbana-de-mercancias-en-la-Ciudad-Autonoma-de-Buenos-Aires-propuestas-para-la-innovacion-en-politicas-publicas-en-infraestructura-marco-regulatorio-y-procesos-logisticos.pdf
- Saluzzo (2014), trabajo académico sobre Arcor Arroyito: https://repo.iua.edu.ar/bitstream/123456789/918/1/PG.A%20SALUZZO.pdf
- Reddit (2026), caso individual internacional: https://www.reddit.com/r/SupplyChainLogistics/comments/1rf5dn2/how_do_you_reconcile_delivery_notes_and_pods/
- Flexxus: https://flexxus.com.ar/modulos/logistica-y-reparto/
- Gutrak: https://gutrak.app/ar y https://gutrak.app/ar/precios
- Mithandir Core: https://mithandir.com/productos/mithandir-core
- Cendis: https://www.cendis.com.ar/servicios
- Jumbalay / TÁCTICA: https://www.innovaciondigital360.com/agrotech/es-una-distribuidora-de-alimentos-nacional-y-asi-mejoro-la-administracion-del-negocio/

Investigación secundaria exclusivamente. No se contactó a compradores ni proveedores; no hubo entrevistas propias, pruebas de producto, pilotos, clientes, pagos ni acceso a datos privados. Las métricas de proveedores son declaraciones comerciales. Los casos académicos describen contextos particulares y no permiten estimar prevalencia actual. No se estimó TAM, MRR, ROI, ahorro ni pérdidas evitables. Desarrollo continúa bloqueado.
