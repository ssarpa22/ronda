# R43 — servicios técnicos, talleres de reparación y centros autorizados

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria.  
**Decisión:** NO-GO para software genérico de talleres/servicios técnicos y para un módulo aislado de órdenes, seguimiento o garantías.  
**Desarrollo:** bloqueado. No hubo entrevistas, pruebas funcionales, pilotos, clientes ni pagos.

## 1. Pregunta

¿Los talleres independientes, servicios técnicos de electrodomésticos/electrónica, redes de reparación y centros autorizados tienen un problema operativo actual que no esté bien cubierto por software existente?

Se examinó el ciclo ingreso → diagnóstico → presupuesto → reparación → repuestos → notificación → entrega/cobro/factura, además de garantías de fabricantes, documentación técnica, trazabilidad y servicios autorizados.

## 2. Evidencia de tareas y fricciones

### 2.1. El trabajo está claramente definido

La oferta de software describe de manera consistente tareas que un taller debe realizar:
- identificar cliente, equipo, marca/modelo, serie, accesorios y falla declarada;
- documentar diagnóstico, fotografías, repuestos y mano de obra;
- aprobar presupuestos y mantener estados;
- informar al cliente y registrar entrega;
- controlar caja, garantías, inventario y facturación.

SAT Global presenta el flujo completo y segmenta su oferta para pequeños talleres, empresas medianas, redes grandes y servicios técnicos oficiales/autorizados. Es una descripción del proveedor, no una medición independiente de dolor o frecuencia.

Fuente: https://www.sat.com.ar/

### 2.2. Señales de fricción, pero de fuente comercial

SAT Global identifica extravío/demora de equipos, consultas telefónicas repetitivas, repuestos que no se descuentan y reclamos por rayones o accesorios faltantes. La página cuantifica beneficios como “hasta 80%” menos tiempo de atención telefónica y “cero extravíos”; no se encontró metodología pública que valide esas cifras, por lo que no se toman como resultados demostrados.

Fuente: https://www.sat.com.ar/

### 2.3. Garantías y derechos del consumidor

La Ley 24.240 establece una garantía legal mínima de seis meses para bienes muebles no consumibles nuevos y tres meses para usados, con reglas sobre reparación, traslado y constancias. La norma demuestra que garantía y reparación son procesos regulados y documentables; no prueba por sí sola una brecha de software ni demanda de compra.

Fuente: https://www.argentina.gob.ar/normativa/nacional/ley-24240-638/actualizacion

Un directorio consultado publica 41 services oficiales/centros autorizados registrados en categorías de electrodomésticos, climatización y TV y resume reclamos típicos como demoras, falta de repuestos o reparaciones defectuosas. Es un directorio comercial y no una base exhaustiva ni una estadística de reclamos.

Fuente: https://garantias.dir.ar/directorio/electrodomesticos-climatizacion-y-tv/

## 3. Auditoría competitiva

La oferta local es densa, con productos específicos para talleres pequeños y plataformas más amplias para redes autorizadas.

| Proveedor | Oferta publicada | Precio público observado / límite |
|---|---|---|
| SAT Global | +30 años declarados; +1.000 empresas/servicios técnicos declarados; órdenes, recepción con código de barras, diagnóstico, técnicos, stock, múltiples depósitos, visitas, facturación, sucursales, auditoría y contratos; segmento explícito de servicios oficiales con garantías de fabricantes y certificados | No se observó precio en la página principal; prueba de 30 días |
| Mendly | Reparaciones, diagnósticos, fotos, presupuestos versionados, clientes, pagos, estados, seguimiento por enlace, compañías y usuarios ilimitados | ARS 39.999/mes y 30 días de prueba según su web |
| STApp | Órdenes, fotos, señas, seguimiento online, WhatsApp, stock, POS/caja, presupuestos aprobables y factura ARCA | Plan gratuito hasta 30 reparaciones/mes; Profesional ARS 19.999/mes en página consultada |
| SST 2.5 / TS Sistemas | Órdenes, taller y visitas a domicilio, aviso por WhatsApp/email, clientes e historial, repuestos, stock y caja | Demo gratuita; precios no visibles en el resultado consultado |
| Nixora CRM | Reparaciones, presupuestos, comprobantes, WhatsApp, caja, inventario, garantías e historial; orientado a celulares, PC y electrónica | Demo gratuita sin vencimiento; precio no visible |
| Flicty | Flujo de seis etapas, IMEI, fotos, repuestos, WhatsApp, stock, ARCA, Mercado Pago, POS, sucursales y asistente IA | Página comercial; precio no consolidado en esta revisión |
| Fixtrack | Órdenes, clientes/equipos, stock, pagos, presupuestos, seguimiento y multisucursal | Precio no verificado |
| Kontto | Órdenes de servicio integradas a inventario, cuenta corriente y factura ARCA; contempla service de electrónica/electrodomésticos y otros rubros | Prueba gratuita; precio no verificado |
| Líder Gestión | Módulo de servicio técnico conectado con ventas/stock/facturación; proveedor declara +2.500 empresas argentinas en su conjunto de productos | El dato de adopción es claim del proveedor y no equivale a usuarios del módulo |

Fuentes primarias:
- SAT Global: https://www.sat.com.ar/
- Mendly: https://mendly.com.ar/
- STApp: https://stapp.com.ar/
- SST 2.5: https://www.ts-sistemas.com.ar/tecnico/software-servicio-tecnico.html
- Nixora: https://www.nixoralab.com.ar/software-para-servicio-tecnico
- Flicty: https://www.flicty.com/
- Fixtrack: https://fixtrack.ar/
- Kontto: https://stage.kontto.com.ar/ordenes-de-servicio.html
- Líder Gestión: https://wynges.com/serviciotecnico-funcionalidades/

### 3.1. Evidencia comercial y disposición a pagar

- Mendly publica ARS 39.999/mes, con reparaciones, clientes y usuarios ilimitados, prueba de 30 días y seguimiento.
- STApp publica un plan gratuito hasta 30 reparaciones mensuales y un plan Profesional de ARS 19.999/mes, con usuarios y reparaciones ilimitados, WhatsApp, hasta tres sucursales, presupuestos aprobables y factura ARCA.
- SAT Global declara más de 1.000 empresas y servicios técnicos que confiaron en el sistema, además de más de 30 años de evolución. No se verificó independientemente la cifra, su vigencia, ni cuántos clientes siguen activos.
- Mendly afirma que sus fundadores hablaron con cerca de 200 talleres de Mar del Plata para investigar el problema. Es una declaración del propio proveedor; no se publican metodología, muestra, resultados ni tasa de conversión.
- Líder Gestión declara más de 2.500 empresas en Argentina, pero esa cifra corresponde al proveedor en general y no puede atribuirse al módulo de servicio técnico.

Los precios son capturas de páginas consultadas el 29/11/2026; pueden cambiar y no prueban ventas efectivas.

## 4. ¿Existe una brecha específica en centros autorizados?

La hipótesis más interesante parecía ser la coordinación entre fabricante/importador y service autorizado: aprobación de garantías, diagnóstico estandarizado, disponibilidad de repuestos, evidencia fotográfica, liquidación de mano de obra y recupero de costos.

Pero la auditoría encontró que SAT Global declara explícitamente:
- gestión de garantías de proveedores y fabricantes;
- diagnóstico técnico y control de calidad;
- certificados de calibración y medición de sensores;
- expediente digital con fotos, firma y audios;
- trazabilidad de órdenes y sucursales.

Por tanto, ni siquiera la primera formulación del nicho autorizado queda libre de competencia. No se hallaron fuentes independientes que documenten un problema de liquidaciones/rechazos de garantía, un volumen de reclamos o centros que no puedan resolverlo con las plataformas actuales.

**No se debe inferir una oportunidad por el solo hecho de que un proceso sea complejo o regulado.**

## 5. Brechas examinadas y resultado

1. **Seguimiento de equipos y consultas de clientes:** cubierto por Mendly, STApp, SAT Global, SST, Nixora y otros.
2. **Presupuestos, diagnóstico, repuestos y caja:** cubierto por múltiples soluciones, algunas con integración ARCA.
3. **Garantías de reparación:** STApp publica registro de garantía; SAT Global contempla servicios oficiales y garantías de fabricantes.
4. **Operación multisucursal y técnicos móviles:** SAT Global publica rutas, sucursales, depósitos, roles y contratos; otros proveedores cubren una parte sustancial.
5. **Conciliación de garantías entre fabricante y red autorizada:** hipótesis residual sin evidencia independiente de frecuencia, impacto o falta de cobertura.
6. **Abastecimiento y faltantes de repuestos entre talleres:** no se encontró evidencia suficiente de demanda por una capa independiente; los sistemas ya incluyen stock y compras, aunque no necesariamente integraciones con todos los fabricantes.

## 6. Veredicto

**NO-GO para:**
- SaaS genérico de órdenes de reparación;
- agenda y seguimiento de talleres;
- CRM de clientes/equipos;
- presupuestos, stock, caja y facturación para service técnico;
- módulo aislado de garantías;
- software genérico para centros autorizados.

**Motivo:** existen numerosos productos argentinos con cobertura funcional muy parecida y precios accesibles publicados. SAT Global compite incluso en el subsegmento de centros oficiales/autorizados, con garantías de fabricantes, certificados y trazabilidad. Mendly aporta una señal de investigación directa del sector (declaración propia de entrevistas con ~200 talleres) y publica un precio concreto; STApp publica precio, plan gratuito y prueba de 30 días. La categoría está activa y disputada, no vacía.

No se concluye que todos los productos tengan calidad equivalente ni que todos los talleres estén digitalizados. Se concluye que no hay evidencia suficiente para justificar otro producto generalista.

## 7. Qué tendría que aparecer para reabrir

Reabrir la hipótesis de conciliación de garantías solo si se documenta:
- un fabricante/importador y una red de services identificables;
- rechazos o demoras repetidos de liquidación con ejemplos recientes;
- datos de volumen, importe y tiempo aportados por el comprador;
- evidencia de que el software del fabricante y el del service no resuelven el cruce;
- presupuesto o compromiso de piloto/pago.

No estimar TAM, MRR, ROI, ahorros ni pérdidas evitables.

## 8. Límites

Investigación secundaria basada en normativa, directorios y páginas de proveedores. No se hicieron entrevistas propias, llamadas, pruebas funcionales, altas en demos, pilotos ni compras. Las métricas de clientes, beneficios y años de experiencia son claims comerciales. Los precios pueden variar. La Ley 24.240 establece obligaciones para relaciones de consumo, pero no prueba una oportunidad de software. No hubo validación de disposición a pagar.
