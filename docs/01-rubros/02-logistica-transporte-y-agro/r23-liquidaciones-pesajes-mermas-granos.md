# Vigésima primera ronda: control de liquidaciones, pesajes y mermas en la comercialización de granos

**Fecha:** 2026-11-29  
**Tipo:** investigación secundaria manual  
**Estado:** hipótesis con señales de dolor económico; competencia directa identificada; no se autoriza desarrollo.

## Pregunta

¿Productores, acopios, cooperativas o corredores argentinos tienen un problema recurrente y económicamente relevante al controlar diferencias entre kilos entregados, calidad, mermas, fletes, contratos y liquidaciones? ¿Existe una brecha de software defendible?

## Resumen ejecutivo

Esta ronda encontró una señal más concreta de pérdida económica que varias rondas anteriores: existen guías de entidades rurales que recomiendan al productor controlar pesajes, calidad, mermas, fletes, acondicionamiento y liquidaciones; y existe al menos un proveedor argentino que ofrece auditorías de liquidaciones a resultado, cobrando solo sobre dinero recuperado.

Sin embargo, **no encontramos una oportunidad limpia para otro ERP de acopios**. La oferta local ya es especializada y amplia: Agrolify, Mantis, Physis, AGIS/America GIS, X-AGRO, Arballon+, Nodo Granos y otros cubren balanza, calidad, mermas, contratos, certificados, liquidaciones, cuentas corrientes y/o portal del productor.

La oportunidad residual a estudiar no sería gestionar el acopio, sino una capa independiente de auditoría para el productor que cruce documentación de distintos operadores y detecte inconsistencias antes de aceptar o cerrar una liquidación. Pero ya existe una oferta de servicio muy cercana (SRI), por lo que tampoco puede afirmarse que el espacio esté vacío.

## 1. Evidencia de dolor del lado del productor

### Sociedad Rural de Rosario: controles operativos y económicos

Una guía publicada por la Sociedad Rural de Rosario explica el circuito desde el traslado con Carta de Porte Electrónica hasta la Certificación Electrónica de Granos, la Liquidación Primaria y la Liquidación Final. Recomienda controlar pesadas en destino, calidad por camión, costos de acondicionamiento, mermas, precio y fletes.

La guía enumera diferencias entre balanza propia y de destino, pérdidas durante el transporte, mermas por calidad y por acondicionamiento. También recomienda que el productor tenga datos propios de pesaje o recurra a una balanza pública/controlador de pesadas cuando no dispone de balanza propia.

Esto constituye evidencia institucional de que el control de la liquidación es relevante para proteger el resultado económico del productor. No demuestra cuántos productores sufren errores, su frecuencia o el monto promedio recuperable.

Fuente: https://ruralrosario.org/detalle/16284/Todo-lo-que-hay-que-saber-para-controlar-una-liquidacion-de-granos.html

### El Economista: diferencias entre vendido, liquidado y cobrado

Una nota de Ruth Remesnitzky, publicada en El Economista el 26/07/2019, plantea preguntas recurrentes para el productor: si el precio vendido coincide con el cobrado, por qué el precio liquidado difiere del pactado y qué deducciones impactan en el cobro. La nota advierte que durante la cosecha las diferencias pueden pasar desapercibidas y recomienda revisar kilos, humedades, mermas, fletes, comisiones, almacenaje, acondicionamiento, tipo de cambio y gastos comerciales.

Es una fuente de asesoramiento/servicios comerciales, no un estudio estadístico ni una encuesta independiente. Sirve para documentar la naturaleza de los controles, no para cuantificar el mercado.

Fuente: https://eleconomista.com.ar/agro/claves-controlar-cobranzas-agricolas-n26659

### Normas y arbitraje

La Cámara Arbitral de Cereales de la Bolsa de Comercio de Rosario publica normas de comercialización con bases, tolerancias, bonificaciones, rebajas y mermas específicas por cultivo. También publica reglas para aplicar mermas de manera secuencial cuando corresponden varios conceptos, con límites para la merma volátil.

La Resolución 1075/1994 y sus actualizaciones establecen estándares de calidad y mecanismos de muestreo, análisis, bonificaciones, rebajas y mermas para diferentes granos. Por tanto, el control no es una simple comparación de dos números: exige aplicar la norma y las condiciones contractuales correctas al cultivo y operación correspondientes.

Fuentes:
- Cámara Arbitral de Cereales / BCR: https://www.cac.bcr.com.ar/es/print/pdf/node/209
- BCR, reglas y cálculo de mermas: https://www.cac.bcr.com.ar/es/buscar/es%20sobre%20bcr%20sobre%20la%20bolsa%20de%20comercio%20de%20rosario%20visita%20virtual?page=1&tab=tc_sss
- Resolución 1075/1994 actualizada: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-1075-1994-28301/actualizacion
- Reglamento de la Cámara Arbitral: https://camarasarbitralesgranos.org.ar/laudos/reglamento.php

## 2. Señal comercial directa: auditoría de liquidaciones a resultado

**Soluciones Rurales Integradas (SRI)** ofrece públicamente auditar liquidaciones de granos cruzando:
- Liquidaciones Primarias de Granos (LPG / 1116A).
- Cartas de porte electrónicas (CTG/CPE).
- Contratos de compraventa.
- Certificados de análisis de calidad.
- Certificados de depósito.

SRI enumera errores que busca detectar: mermas de humedad/volátil/cuerpos extraños mal aplicadas, diferencias de peso entre origen y destino, doble cobro o tarifa incorrecta de flete, comisiones y gastos superiores a lo pactado, y grano entregado que no aparece liquidado.

Su propuesta comercial es cobrar un porcentaje únicamente sobre el dinero efectivamente recuperado; si no hay recupero, no hay costo para el productor. El servicio declara que no requiere cambiar de acopio, corredor o comprador.

**Por qué importa:** es una señal de que alguien identifica un problema suficientemente concreto como para ofrecer un servicio de auditoría con remuneración ligada al resultado. Es más fuerte que una mera idea de software o una descripción abstracta del proceso.

**Límite:** la web del proveedor es evidencia de oferta y posicionamiento comercial, no prueba independiente de clientes activos, montos recuperados, tasa de éxito, volumen de casos o rentabilidad del servicio. No se verificaron testimonios de clientes ni datos de resultados.

Fuente: https://solucionesruralesintegradas.com.ar/como-funciona/

## 3. Competencia: los acopios ya tienen software vertical especializado

Se encontraron varios productos que cubren gran parte del circuito de origen a liquidación:

- **Agrolify:** contratos, entregas, órdenes y liquidaciones, contratos a fijar, portal de productor, roles y seguimiento de operaciones. Publica mensajes de menos planillas y mejor trazabilidad; sus testimonios son material comercial y no se toman como evidencia independiente. https://www.agrolify.com.ar/
- **Mantis Acopio:** cartas de porte, romaneo/balanza, calidad, mermas, certificación electrónica, liquidaciones primarias/secundarias, contratos y cuentas corrientes. https://mantis.com.ar/soluciones/acopio/
- **Physis Gestión Acopio:** cartas de porte, balanza, CTG, certificados, liquidaciones, contratos, cuenta corriente cereal, stock y trazabilidad. https://www.physis-acopio.com/soluciones.html
- **America GIS / AGIS Acopios:** compra/venta, liquidaciones primarias/secundarias, certificados, contabilidad, cuentas corrientes, logística, pesadas, merma y calidad. https://americagis.com.ar/gestion-de-acopios
- **X-AGRO:** gestión integral de acopios y corretaje, contratos, tickets de balanza, liquidaciones, stock, fletes, posiciones y trazabilidad. https://xagro.com.ar/soluciones-x-agro
- **Arballon+:** operaciones con productores/acopiadores/corredores, precios y mermas, documentación CPE, certificaciones, LPG/LSG e integraciones oficiales. https://ardison.com/industrias/software-cereales/
- **Nodo Granos:** solución basada en Odoo para balanza, calidad, mermas, certificaciones, liquidación, cuenta corriente y portal de productor. Su sitio declara que la integración con ARCA está en homologación y convoca acopios a un piloto 2026/27. https://nodolab.com.ar/granos/
- **AGIS y otros ERP agropecuarios** ofrecen además integración contable, tesorería, compras y ventas.

La cantidad y amplitud de la oferta es suficiente para descartar, por ahora, la hipótesis de crear otro sistema integral para acopios sin una brecha demostrada.

## 4. Normativa documental

La Resolución General 3691/2014, actualizada por ARCA en 2025, regula certificaciones primarias de depósito, retiro y transferencia de granos. Establece la emisión a través del servicio de certificación y liquidación, la validez fiscal de los comprobantes y plazos de emisión. La RG 3419/2012, también actualizada, regula la Liquidación Primaria de Granos.

Estas reglas dan estructura documental al proceso, pero no equivalen a demanda por un producto adicional: ARCA ya provee el canal oficial de emisión y los ERP verticales se integran con él.

Fuentes:
- RG 3691/2014 actualizada: https://www.argentina.gob.ar/normativa/nacional/norma-236821/actualizacion
- RG 3419/2012 actualizada: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-3419-2012-206484/actualizacion

## 5. Posible brecha residual (hipótesis, no validación)

La hipótesis más interesante sería un **control independiente del lado del productor**, sin reemplazar el sistema del acopio:
1. Reunir contrato, cartas de porte, tickets de balanza, certificados de calidad/depósito y liquidaciones.
2. Reconstruir kilos de origen, destino y netos liquidados.
3. Aplicar las normas de calidad y condiciones pactadas por cultivo y operación.
4. Revisar fletes, comisiones, secada, almacenaje y demás deducciones contra lo acordado.
5. Identificar diferencias, explicar el cálculo y generar un expediente documental para revisión humana.

No debe confundirse con una calculadora simple ni con un ERP. La complejidad está en normalizar documentos de distintos operadores, interpretar contratos y reglas variables, y producir evidencia suficientemente sólida para que el productor pueda reclamar.

Pero SRI ya ofrece auditoría con un alcance parecido como servicio. La pregunta pendiente es si hay espacio para una solución repetible y escalable, o si la revisión requiere criterio profesional caso por caso y seguirá siendo un servicio especializado.

## 6. Evaluación

| Criterio | Evaluación |
|---|---|
| Dolor económico plausible | Señal positiva; hay controles concretos y potenciales deducciones indebidas |
| Evidencia institucional | Positiva: Sociedad Rural, BCR, normativa |
| Señal comercial | Positiva pero limitada: proveedor SRI ofrece auditoría a resultado |
| Competencia de ERP de acopios | Alta |
| Competencia en auditoría independiente | Existe al menos una oferta pública (SRI) |
| Daño económico cuantificado en muestra independiente | No encontrado |
| Número de productores afectados / frecuencia | No encontrado |
| Prueba de pago / clientes verificados | No encontrada |
| Brecha defendible de software | No demostrada |

## 7. Decisión

**NO-GO para un ERP genérico de acopios o un sistema de liquidaciones.** El segmento está servido por múltiples productos verticales que cubren la cadena completa.

**Mantener como hipótesis de investigación una herramienta de auditoría independiente para productores**, pero no aprobar desarrollo. La señal de dolor es más concreta que en varias rondas anteriores y existe una oferta de servicio con cobro a resultado; a la vez, ya hay un competidor que presta auditoría y no conocemos sus resultados, adopción ni capacidad.

Antes de considerar un producto, la próxima investigación debería verificar:
- si SRI tiene casos públicos verificables, testimonios identificables, metodología y resultados;
- si hay otros auditores, estudios contables o asesores que hacen este control manualmente;
- qué documentos puede descargar y compartir el productor desde ARCA y sus operadores;
- qué porcentaje de casos revisados termina en un reclamo aceptado y dinero recuperado;
- si el servicio es repetible por reglas y documentos o depende de juicio experto;
- si productores medianos/grandes pagarían por control preventivo o sólo aceptarían success fee.

No estimar TAM, MRR ni recuperos potenciales sin datos de casos reales.

## Límites de esta ronda

Investigación secundaria pública. No se contactó a productores, acopios, corredores, SRI ni proveedores. No hubo entrevistas, pilotos, clientes, pagos ni acceso a documentación privada. Las páginas comerciales describen ofertas, no resultados independientes. La guía de Sociedad Rural y las normas prueban la relevancia de los controles, no la frecuencia de errores. No se encontró una muestra estadística de liquidaciones con diferencias verificadas.

## Fuentes principales

- Sociedad Rural de Rosario, control de liquidación: https://ruralrosario.org/detalle/16284/Todo-lo-que-hay-que-saber-para-controlar-una-liquidacion-de-granos.html
- El Economista, control de cobranzas agrícolas: https://eleconomista.com.ar/agro/claves-controlar-cobranzas-agricolas-n26659
- SRI, auditoría de liquidaciones: https://solucionesruralesintegradas.com.ar/como-funciona/
- Cámara Arbitral de Cereales / BCR: https://www.cac.bcr.com.ar/es/print/pdf/node/209
- Resolución 1075/1994: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-1075-1994-28301/actualizacion
- RG 3691/2014: https://www.argentina.gob.ar/normativa/nacional/norma-236821/actualizacion
- Agrolify: https://www.agrolify.com.ar/
- Mantis: https://mantis.com.ar/soluciones/acopio/
- Physis: https://www.physis-acopio.com/soluciones.html
- America GIS: https://americagis.com.ar/gestion-de-acopios
- X-AGRO: https://xagro.com.ar/soluciones-x-agro
- Arballon+: https://ardison.com/industrias/software-cereales/
- Nodo Granos: https://nodolab.com.ar/granos/
