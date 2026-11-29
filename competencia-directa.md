# Competencia directa: refrigeración y climatización

**Fecha de corte:** 29 de noviembre de 2026  
**Objetivo:** comprobar si Ronda tendría un espacio diferenciable frente a productos ya orientados al mismo comprador.

## 1. Conclusión

La competencia directa es más intensa de lo que sugería el primer análisis. Hay al menos dos productos que apuntan explícitamente a técnicos y empresas de refrigeración en el mercado hispanohablante:

- **Ofixio:** producto con página específica para técnicos de refrigeración y aire acondicionado, con historial por equipo, contratos de mantenimiento, visitas programadas, órdenes, presupuestos y cobros. Publica precios de ARS 14.990/mes (Estándar) y ARS 29.900/mes (Pro), y un plan Business a medida.
- **Auvo:** producto de gestión de servicios de campo con una página específica para climatización y refrigeración. Publicita planes preventivos por equipo, contratos recurrentes, órdenes automáticas, historial, QR, checklist, fotos, mediciones, firma, modo offline, SLA, reportes y portal de cliente. No se verificó un precio público aplicable a una pyme argentina.

**Implicación:** el concepto funcional original de Ronda se superpone de forma importante con productos existentes. Un MVP con equipos + historial + mantenimiento + órdenes + PDF + QR no es diferencial suficiente.

## 2. Ofixio — competidor directo local/idioma y precio

Fuentes:
- Página específica para refrigeración: https://ofixioapp.app/software-para-tecnicos-refrigeracion
- Página específica para aire acondicionado: https://ofixioapp.app/software-para-tecnicos-aire-acondicionado
- Planes: https://ofixioapp.app/planes

Capacidades declaradas:
- Clientes comerciales y múltiples contactos por comercio.
- Historial por equipo comercial (cámaras, exhibidoras y heladeras), con marca, modelo, fecha de service, gas y fotos.
- Contratos de mantenimiento con frecuencia y vista de las visitas que tocan.
- Órdenes técnicas, diagnóstico, repuestos y gas.
- Presupuestos PDF con repuestos, gas, mano de obra y traslado.
- Agenda, recordatorios, cobros y seguimiento de saldos.
- Portal de cliente, branding y exportaciones en planes superiores.
- Facturación electrónica ARCA en plan Pro.
- Business para múltiples usuarios, roles, sucursales, onboarding e integraciones a medida.

Precios publicados en la página consultada:
- Estándar: ARS 14.990/mes, 1 usuario.
- Pro: ARS 29.900/mes, hasta 3 usuarios.
- Business: a medida.
- Prueba Premium de 5 días.

La página de refrigeración también publica resultados como “+55% más contratos cumplidos” y “+40% menos tiempo buscando servicios anteriores”. Son afirmaciones comerciales del proveedor; no se encontró metodología independiente que las valide.

**Lectura:** Ofixio se acerca mucho al perfil de técnico o microempresa que Ronda imaginaba. Competir con el mismo conjunto de funciones a un precio superior sería difícil. Ronda necesitaría encontrar un segmento operativo que Ofixio no atienda bien, o una distribución/servicio que compense la diferencia.

## 3. Auvo — competidor directo más completo

Fuentes:
- Solución climatización y refrigeración: https://www.auvo.com/es-ar/software-climatizacion-refrigeracion
- Solución mantenimiento: https://www.auvo.com/es-ar/software-de-mantenimiento
- Activos y mantenimiento: https://www.auvo.com/es-ar/auvo-ops/activos-y-mantenimiento
- Orden de trabajo digital: https://www.auvo.com/es-ar/orden-de-trabajo-digital

Capacidades declaradas:
- Registro de cada equipo de cliente y su historial.
- Planes preventivos por equipo y contratos que generan órdenes automáticamente.
- Preventivas, correctivas, instalaciones y visitas técnicas en una misma operación.
- Checklist con mediciones obligatorias, fotos, repuestos, gas y firma.
- QR para acceder al historial desde el celular.
- App offline.
- Agenda, rutas, SLA y portal de clientes.
- Indicadores como cumplimiento de preventivas, reincidencia, MTTR, MTBF y costos por activo.
- En la solución OPS, inventario jerárquico de activos, criticidad y mantenimiento por calendario u horas de uso.

Auvo afirma contar con más de 10.000 empresas usuarias y más de 70 millones de órdenes generadas en su página vertical. Son cifras autodeclaradas por el proveedor, no auditadas en esta investigación.

**Lectura:** para empresas medianas o con operaciones complejas, Ronda no debería intentar igualar la amplitud de Auvo. Su complejidad también podría dejar espacio para una solución más simple, pero esa brecha debe demostrarse con compradores, no suponerse.

## 4. Señal de problema pequeño: seguimiento de renovaciones

En Reddit, un desarrollador publicó que creó Pact para un negocio HVAC familiar que perdía clientes porque los acuerdos de mantenimiento vencían sin que nadie lo advirtiera. El producto se limita a rastrear acuerdos, enviar recordatorios de renovación y mostrar clientes anteriores que no están en un plan. Publicó precio de US$29/mes después de un nivel gratuito de hasta 15 acuerdos. En la fecha del post todavía intentaba conseguir que la oficina exportara la lista de clientes para probar el producto con datos reales.

Fuente: https://www.reddit.com/r/SideProject/comments/1rut077/built_a_free_tool_for_hvac_contractors_to_track/

Otra conversación en r/ProHVACR describe insatisfacción con la gestión de acuerdos de mantenimiento dentro de un FSM: un usuario utiliza un pizarrón para marcar clientes por trimestre; otro dice que el módulo de contratos de su software es “abismal”; otro utiliza Excel. Un participante reporta Foundation a unos US$2.700/mes, pero es una experiencia individual y no un benchmark.

Fuente: https://www.reddit.com/r/ProHVACR/comments/1wi04ta/removed/

**Lectura:** puede existir una brecha de usabilidad en gestión de acuerdos/renovaciones incluso cuando hay software instalado. No prueba que una herramienta independiente pueda venderse con éxito. Pact es un experimento de tercero, no evidencia de tracción comercial.

## 5. Comparación resumida

| Necesidad | Ofixio | Auvo | Hipótesis original de Ronda |
|---|---|---|---|
| Clientes y locales | Sí | Sí | Sí |
| Equipos por cliente | Sí | Sí | Sí |
| Historial por equipo | Sí | Sí | Sí |
| Contratos y mantenimiento recurrente | Sí | Sí | Sí |
| Órdenes móviles | Sí | Sí | Sí |
| Fotos y documentación | Sí | Sí | Sí |
| Presupuestos/cobros/facturación | Sí, con alcance por plan | Sí, según producto/plan | No inicial |
| QR de equipos | No confirmado en páginas consultadas | Sí | Idea futura |
| Firma e informes para cliente | PDF y portal; firma no confirmada en fuente consultada | Sí | Sí |
| Offline | No confirmado | Sí | No inicial |
| SLA/rutas/indicadores avanzados | No confirmado en páginas consultadas | Sí | No inicial |
| Precio público local | Sí | No verificado | Hipótesis US$19–69 |

“No confirmado” significa que no se encontró evidencia en las páginas consultadas; no significa necesariamente que la función no exista.

## 6. Dónde podría quedar un espacio para Ronda

No está probado todavía, pero hay tres hipótesis para investigar:

### A. Implementación extremadamente simple para empresas pequeñas

Ofixio ya apunta a técnicos y microempresas. La pregunta es si negocios de 2–10 técnicos que venden abonos a comercios necesitan un flujo distinto al de un técnico individual. La hipótesis solo vale si los compradores describen una carencia concreta y pagan por resolverla.

### B. Control de contratos y renovaciones sin adoptar un FSM completo

Los testimonios sugieren que los acuerdos pueden quedar en Excel o pizarrones aunque exista un sistema de órdenes. Una herramienta de seguimiento podría ser más simple, pero Pact ya prueba una propuesta similar en inglés. Hay que verificar si los compradores argentinos pagarían por separado y si Ofixio/Auvo no lo resuelven suficientemente.

### C. Capa de historial y reportes para clientes comerciales multi-sede

Empresas con varios locales, cámaras o equipos pueden necesitar documentación clara por sede y por activo. Auvo ya cubre buena parte de esto. La oportunidad existiría únicamente si el comprador considera que las alternativas son excesivas, caras, difíciles de implementar o poco adaptadas a su flujo.

## 7. Decisión recomendada

**No desarrollar el MVP original todavía.** La nueva evidencia obliga a ajustar la hipótesis y realizar un análisis de brechas antes de invertir en código.

Próximo experimento:
1. Elegir 5 prospectos argentinos que publiquen abonos preventivos.
2. Para cada uno, investigar únicamente información pública sobre tamaño, sedes, servicios y canales comerciales.
3. Comparar Ofixio y Auvo contra un caso de uso realista de una empresa de 2–15 técnicos.
4. Buscar evidencia de que los compradores consideran esas herramientas demasiado caras, complejas o incompletas.
5. Si no aparece una brecha pagable, descartar Ronda como producto independiente o explorar otro nicho.

## 8. Fuentes y límites

Fuentes consultadas el 29-11-2026:
- Ofixio refrigeración: https://ofixioapp.app/software-para-tecnicos-refrigeracion
- Ofixio planes: https://ofixioapp.app/planes
- Ofixio aire acondicionado: https://ofixioapp.app/software-para-tecnicos-aire-acondicionado
- Auvo climatización: https://www.auvo.com/es-ar/software-climatizacion-refrigeracion
- Auvo mantenimiento: https://www.auvo.com/es-ar/software-de-mantenimiento
- Auvo activos: https://www.auvo.com/es-ar/auvo-ops/activos-y-mantenimiento
- Auvo órdenes: https://www.auvo.com/es-ar/orden-de-trabajo-digital
- Reddit / Pact: https://www.reddit.com/r/SideProject/comments/1rut077/built_a_free_tool_for_hvac_contractors_to_track/
- Reddit / contratos FSM: https://www.reddit.com/r/ProHVACR/comments/1wi04ta/removed/

No se accedió a cuentas de prueba ni se contrató software. La matriz refleja funciones anunciadas públicamente, no pruebas de producto. No se conoce cuota de mercado, número de clientes pagos en Argentina, churn, satisfacción real ni tasa de conversión de estos proveedores.
