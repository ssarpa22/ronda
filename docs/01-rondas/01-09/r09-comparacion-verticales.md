# Novena ronda — comparación de cinco verticales B2B en Argentina

**Fecha de corte:** 2026-11-29  
**Objetivo:** decidir si Ronda debe seguir centrado en HVAC o cambiar a otro rubro de mantenimiento recurrente.  
**Alcance:** investigación secundaria pública. No se contactó a ninguna empresa ni se realizaron entrevistas. Los precios son capturas de páginas públicas y pueden cambiar.

## Resumen ejecutivo

**Conclusión provisional: no aparece un mercado vacío.** Los cinco verticales tienen software especializado o herramientas generalistas que cubren una parte importante del flujo. La oportunidad no puede justificarse con «digitalizar planillas» ni con construir agenda + clientes + órdenes + fotos.

Ranking de interés para seguir investigando (no es ranking de tamaño de mercado):

1. **Control de plagas:** dolor operativo específico y recurrente (contratos, rutas, químicos/dosis, puntos tratados, certificados para clientes/autoridades); compradores B2B identificables; software especializado ya presente. Es el vertical con mejor combinación de repetición y flujo documental, pero la competencia local/internacional es fuerte.
2. **Limpieza comercial / facility services:** problemas de control de calidad y evidencia por sitio, turnos, ausencias, sustituciones y cumplimiento de contratos. En Argentina se halló al menos un producto local de control operativo (Clean Spot Check), además de herramientas de fichaje/turnos. El mercado parece fragmentado, pero falta identificar una brecha y el comprador que decide.
3. **Protección contra incendios / matafuegos:** inspecciones, vencimientos, trazabilidad por equipo, QR y firma generan necesidad real; hay al menos tres soluciones especializadas visibles (Vantik, Emplag, GEMA), por lo que entrar con un gestor de inspecciones sería competir frontalmente.
4. **Ascensores:** problema recurrente y alto valor por cartera de equipos, pero competencia argentina muy madura en funcionalidades y precios publicados (Ascento, LiftManager, Elevar App). Mala elección para un producto nuevo genérico.
5. **Jardinería / espacios verdes:** no se obtuvo evidencia argentina suficientemente sólida en esta ronda. No debe considerarse una oportunidad validada ni compararse como si tuviera menos competencia: la falta de resultados es una laguna de investigación.

**Decisión recomendada:** mantener Ronda como proyecto de investigación, no abrir desarrollo. Hacer una ronda adicional de validación documental sobre control de plagas y limpieza comercial, y compararla contra la hipótesis HVAC de empresas pequeñas. El candidato ganador debe surgir de un dolor que el comprador ya intenta resolver y por el que ya incurre en coste, no de una lista de funciones.

---

## 1. Control de plagas y fumigación

### Flujo de trabajo y dolor

La operación tiene una lógica vertical clara:
- cartera de clientes comerciales y ubicaciones;
- contratos con periodicidad (mensual, bimestral, trimestral u otra);
- agenda y ruteo de aplicadores;
- áreas y puntos de control por cliente;
- registro de producto, lote, dosis, cantidad y puntos tratados;
- checklist, fotos, firma y certificado de servicio;
- historial para inspecciones, reclamos y renovación;
- control de stock y facturación/cobranza.

Auvo describe que los problemas típicos incluyen certificados demorados, registro de productos/dosis en papel, rutas armadas por WhatsApp, contratos que vencen sin renovación y diferencias entre los checklists de los aplicadores. Es una descripción comercial del proveedor, no un estudio independiente, pero permite identificar tareas específicas del rubro.  
Fuente: https://www.auvo.com/es-ar/software-control-de-plagas

### Competidores y precios observados

- **Emplag (Argentina):** producto vertical para fumigación; publica visitas recurrentes, rutas por zona, certificados para bromatología, facturación ARCA, cobro QR, stock y presupuestos. Publica plan gratuito limitado, Inicial ARS 59.000/mes (promoción indicada como 50% OFF), Pro ARS 147.500/mes y Ultra ARS 295.000/mes. Sus términos identifican al prestador y establecen que el alta se realiza con demo asistida; por tanto, el botón «gratis» no equivale necesariamente a una prueba autogestionada. Los datos y ejemplos de resultados en su web son claims del proveedor, no verificación independiente.  
  Fuentes: https://emplag.com/software-para-fumigacion · https://emplag.com/terminos-y-condiciones
- **Auvo:** solución de campo para control de plagas con contratos recurrentes, rutas, aplicación de productos/dosis, puntos de control, checklist, fotos, firma, certificado e historial. No publica precio en la página consultada.  
  Fuente: https://www.auvo.com/es-ar/software-control-de-plagas
- **iGEO:** ficha de Capterra presenta una solución especializada, con más de 800 empresas según el propio proveedor y funciones de contratos, rutas, órdenes, facturación y seguimiento de pesticidas. La cifra es un claim comercial reproducido por el catálogo, no auditoría independiente.  
  Fuente: https://www.capterra.com.ar/directory/30592/pest-control/software
- **PestPac / WorkWave:** competidor internacional consolidado, con 253 reseñas en Capterra en la ficha consultada; la página de comparación describe funciones de rutas, programación, facturación y operación móvil. Disponibilidad y soporte regional deben verificarse antes de considerarlo sustituto local.  
  Fuente: https://www.capterra.com.ar/directory/30592/pest-control/software

### Evidencia de dolor fuera del marketing de proveedores

En Reddit, un desarrollador que construyó FieldSync a partir del negocio unipersonal de su suegro cuenta que este llevaba años usando Excel, calendario de iPhone y aplicaciones desconectadas; dedicaba una o dos horas cada noche a facturación y programación. Es un caso individual y además el autor vende un producto, por lo que no es validación independiente. En otra publicación reconoce que, pese a estar en tiendas y cobrar CAD 9,99/mes, el producto tenía casi ningún ingreso. Este último dato es una advertencia importante: identificar dolor y publicar software no garantiza distribución ni ventas.  
Fuentes: https://www.reddit.com/r/SaaS/comments/1rh93a3/i_watched_my_father_in_law_run_his_pest_control/ · https://www.reddit.com/r/microsaas/comments/1rhdk0m/built_a_saas_for_pest_control_businesses_live_on/

### Oportunidad residual posible

No otro ERP de fumigación. Investigar si empresas chicas que ya usan un facturador/agenda necesitan:
- expediente técnico por cliente y punto de control;
- generación y entrega inmediata del certificado;
- auditoría de aplicaciones y productos por lote/dosis;
- control de certificados pendientes y clientes con habilitación en riesgo;
- evidencia rápida para responder reclamos o inspecciones.

Pero Auvo y Emplag ya publicitan gran parte de esto. La oportunidad solo existe si el segmento pequeño considera esas soluciones demasiado caras, complejas o difíciles de adoptar, y paga por un producto mucho más simple. No hay evidencia suficiente de esa brecha todavía.

**Evaluación:** interés medio-alto; competencia alta; dolor operativo plausible; disposición de pago local no validada.

---

## 2. Limpieza comercial y facility services

### Flujo de trabajo y dolor

Para empresas con múltiples clientes/sedes, el producto no es simplemente «una app para limpiadores». El trabajo real incluye:
- contrato por inmueble, áreas, frecuencia, horarios y nivel de servicio;
- cuadrantes de personal y sustituciones por ausencias;
- fichaje por centro y control de horas reales vs. previstas;
- checklists por zona (baños, oficinas, áreas comunes, cristales);
- evidencia fotográfica, incidencias y auditorías de calidad;
- materiales e insumos por centro;
- reclamos del cliente, retrabajos y cumplimiento del contrato;
- facturación mensual más extras.

El problema económico potencial es demostrar al cliente que el servicio se prestó según contrato, detectar turnos sin cubrir, y evitar pagar horas o enviar supervisores sin evidencia. Es una hipótesis de valor que debe probarse con empresas reales.

### Competidores y señales argentinas

- **Clean Spot Check / BUCCDESS (Argentina):** producto explícito para empresas de limpieza, facility management, consorcios e industria. Publica check-in/out georreferenciado, checklist por sitio, fotos, auditoría y reportes. Modelo declarado: SaaS por operario, licencia mensual, implementación y soporte. No se encontró precio público en la página consultada.  
  Fuente: https://buccdess.com.ar/productos/clean-spot-check
- **Liberes oClock (Argentina):** aplicación para equipos de campo en limpieza, seguridad y construcción; ofrece geolocalización, QR, turnos, supervisión, historial y modo offline. Google Play mostraba 500+ descargas en la ficha consultada. Esto es señal de distribución del producto, no prueba de uso pago ni de adopción en empresas de limpieza específicamente.  
  Fuente: https://play.google.com/store/apps/details?id=com.asdargentina.oclock
- **CleanTime / Grupo Alberdi (Argentina):** publica fichaje GPS, liquidación de sueldos por horas reales, gastos, facturación ARCA y consolas móviles para operarios y administración.  
  Fuente: https://cleantime.grupoalberdi.com.ar/
- **Operia:** producto de limpieza que publica clientes/sedes, áreas, tareas, frecuencias, operarios, checklists, incidencias por QR y reportes de cumplimiento. No se verificó que sea proveedor argentino.  
  Fuente: https://operiasoftware.com/industrias/empresas-de-limpieza
- **Mivare Facility:** software vertical con planes periódicos, cuadrantes, checklist, fotos, verificación de calidad y materiales. No se verificó foco comercial en Argentina.  
  Fuente: https://labs.mivaregroup.com/es/aplicaciones/facility/

### Evidencia externa y límites

Una publicación reciente en r/cleaningbusiness pregunta qué software usan empresas comerciales y enumera la fragmentación entre cotizaciones, contratos recurrentes, asignación de personal, inspecciones, inventario, facturación y rentabilidad por sede. Sin embargo, es una publicación de alguien que desarrolla Pristine Ops y busca investigación; no debe contarse como testimonio independiente de un comprador.  
Fuente: https://www.reddit.com/r/cleaningbusiness/comments/1xsrejo/commercial_cleaning_business_owners_what_software/

La evidencia local hallada demuestra que hay proveedores construyendo soluciones para controlar presencia, tareas y calidad, pero no revela cuántas empresas pagan, qué sistemas usan ni qué problema queda sin resolver.

### Oportunidad residual posible

Investigar empresas chicas/medianas con 5–50 operarios y varios contratos simultáneos que ya usan WhatsApp, planillas o sistemas de fichaje, pero no pueden:
- comparar horas presupuestadas vs. reales por sede;
- detectar automáticamente turnos no cubiertos;
- justificar con evidencia los reclamos del cliente;
- medir retrabajo y margen por contrato;
- producir un informe mensual de cumplimiento para renovar el contrato.

El ángulo «control de cumplimiento y margen por sede» puede ser más valioso que otra app de fichaje. Pero Clean Spot Check y otras herramientas ya cubren evidencia y auditoría, así que hay que descubrir si existe una brecha en rentabilidad/contratos o integración con liquidación.

**Evaluación:** interés medio; competencia local menos visible que ascensores, pero no inexistente; problema plausible; falta prueba de compra.

---

## 3. Protección contra incendios y matafuegos

### Flujo de trabajo y dolor

- cartera de clientes y establecimientos;
- inventario individual de matafuegos y sistemas (detección, hidrantes, etc.);
- identificación por número/QR y ubicación;
- recargas, inspecciones periódicas y vencimientos;
- órdenes de trabajo, rutas, técnico asignado;
- firma de conformidad, fotos y evidencia;
- obleas/tarjetas, informes y avisos;
- presupuestos y facturación.

El riesgo de una inspección vencida o un registro incompleto puede tener impacto operativo y de cumplimiento. No obstante, un SaaS que almacene datos no reemplaza a la inspección profesional ni certifica cumplimiento normativo.

### Competidores argentinos identificados

- **Vantik:** órdenes, firma digital, rutas, historial por sistema, alertas de vencimiento, app de campo y modo offline. Precio por demo según cantidad de sistemas, técnicos y sucursales; no publica tarifa.  
  Fuente: https://vantik.com.ar/
- **Emplag:** página específica para matafuegos, control trimestral IRAM 3517-2, tarjetas QR, vencimientos, rutas, facturación y WhatsApp. Publica los mismos niveles de precio que su producto de fumigación: gratuito limitado, Inicial ARS 59.000/mes promocional, Pro ARS 147.500 y Ultra ARS 295.000. Verificar vigencia y condiciones.  
  Fuente: https://emplag.com/industria/matafuegos
- **GEMA / Geneos:** historial de recargas, alertas de vencimiento, notificación de trabajos, órdenes para facturación, obleas imprimibles y presupuestos. La página mostraba ARS 89.250 + IVA/mes y ARS 349.750 + IVA de implementación, con vigencia de precios indicada para octubre-diciembre en la propia página. No extrapolar ese importe como precio vigente indefinidamente.  
  Fuente: https://geneos.coop.ar/index.php/software-gestion-matafuegos-extintores/

### Evidencia de trabajo manual

Una conversación en r/SafetyProfessionals sobre seguimiento de extintores, escaleras y arneses menciona que una organización utiliza planillas para inventario y fechas de inspección, con mapas y numeración para localizar equipos. Es evidencia de un flujo manual en otro contexto, no de una empresa argentina proveedora de matafuegos.  
Fuente: https://www.reddit.com/r/SafetyProfessionals/comments/1pyrb71/inventory_of_safety_equipment/

### Oportunidad residual posible

La entrada no debería ser «gestionar matafuegos»: Vantik, Emplag y GEMA ya ofrecen ese flujo. Investigar:
- talleres que hacen recarga y necesitan trazabilidad de recepción/entrega por lote;
- empresas que mantienen sistemas mixtos (extintores, detección, hidrantes) y consolidan reportes de varios proveedores;
- portal de documentación para administradores de edificios con vencimientos y evidencia;
- conciliación de inventario del cliente vs. equipos efectivamente inspeccionados.

**Evaluación:** dolor claro y recurrente; competencia especializada visible; oportunidad solo si aparece un subsegmento o flujo que los sistemas actuales no atiendan.

---

## 4. Ascensores y empresas conservadoras

### Flujo de trabajo

Cartera de edificios/consorcios, ascensores por edificio, mantenimiento mensual, guardias, fallas, órdenes correctivas, repuestos, remitos firmados, historial técnico, portal de consorcio y facturación masiva de abonos.

### Competidores argentinos y precios publicados

- **Ascento:** Inicial ARS 69.000/mes (100 máquinas y 3 técnicos), Profesional ARS 119.000 (250 máquinas y 10 técnicos), Empresa ARS 169.000 (450 máquinas y 15 técnicos). Incluye mantenimiento, inspecciones, agenda, órdenes, remitos firmados, informes, QR, historial, stock y cobranzas, con funciones superiores según plan. Prueba gratuita de 30 días y sin permanencia según la página.  
  Fuente: https://ascento.online/precios
- **LiftManager:** ARS 99.000/mes; portal móvil para técnicos, QR, historial por edificio/equipo, portal de consorcio y alertas de mantenimiento vencido.  
  Fuente: https://www.liftmanager.app/
- **Elevar App:** solución argentina para conservadoras de ascensores, con gestión administrativa y técnica, facturación masiva ARCA multi-CUIT, remitos QR/geolocalizados, stock, finanzas y asistentes IA para oficina y técnicos. No se encontró precio público en la página consultada.  
  Fuente: https://elevarapp.ar/

### Conclusión

El mercado demuestra disposición de proveedores a cobrar suscripciones relevantes en ARS, pero no prueba que tengan clientes pagos ni retención. La cobertura funcional es profunda: no alcanza con un historial, calendario o app móvil. Un nuevo producto tendría que competir contra sistemas hechos para la normativa y la operatoria del rubro.

**Evaluación:** descartar como primera apuesta de Ronda salvo que una empresa concreta revele una brecha no cubierta y acepte pagar por un piloto.

---

## 5. Jardinería y mantenimiento de espacios verdes

### Resultado de búsqueda

La búsqueda de esta ronda no encontró evidencia argentina suficientemente sólida sobre:
- cantidad y perfil de pequeñas empresas con contratos recurrentes;
- software local vertical con clientes identificables;
- precios y reseñas independientes;
- problemas repetidos de propietarios en fuentes comunitarias;
- voluntad de pago por software.

Hay software internacional de landscaping y herramientas genéricas de servicios de campo, pero eso no alcanza para evaluar el mercado argentino.

**Decisión:** no asignar una puntuación positiva por ausencia de competidores encontrados. Es una laguna de investigación, no una señal de oportunidad. Requiere búsqueda separada en cámaras, licitaciones, empresas de mantenimiento de parques, barrios privados, municipios y proveedores de espacios verdes.

---

## Comparación resumida

| Vertical | Dolor operativo visible | Competencia local visible | Precio público | Calidad de evidencia de compradores | Estado |
|---|---|---|---|---|---|
| Control de plagas | Alto / específico | Alta | ARS 59k–295k en Emplag; otros por demo | Baja-media; caso individual + claims de proveedores | Investigar |
| Limpieza comercial | Medio-alto / multi-sede | Media / fragmentada | No hallado para producto local específico | Baja; páginas de producto y una discusión sesgada | Investigar |
| Protección contra incendios | Alto / trazabilidad y vencimientos | Alta | ARS 59k–295k Emplag; GEMA ARS 89.250 + IVA (precio publicado con vigencia acotada); Vantik por demo | Baja-media; evidencia manual en otro contexto | Investigar subsegmento |
| Ascensores | Alto / cartera recurrente y guardias | Muy alta | ARS 69k–169k Ascento; ARS 99k LiftManager | Baja sobre pagos/retención; oferta competitiva clara | No priorizar |
| Jardinería | Sin evidencia suficiente | Desconocida | No hallado | Muy baja | Investigación pendiente |

**Advertencia:** los precios argentinos son valores nominales vistos en páginas públicas, sin normalización por IVA, promociones, límites ni fecha efectiva de cobro. No se deben comparar como precios netos ni convertir en dólares sin cotización y fecha.

---

## Qué significa para Ronda

1. La tesis «software simple para empresas de mantenimiento» es demasiado amplia y está ocupada por productos horizontales y verticales.
2. Los rubros con cumplimiento, trazabilidad y visitas recurrentes tienen un motivo más fuerte para registrar evidencia, pero también atraen competidores especializados.
3. Limpieza comercial parece tener un espacio de investigación más abierto, aunque el comprador y la brecha aún están poco definidos.
4. Control de plagas tiene mejor definición de proceso y comprador que limpieza, pero Emplag y Auvo cubren ya una gran parte del flujo.
5. Ascensores tiene precios y productos muy claros: es una señal de mercado, pero también de barrera competitiva.
6. No se encontró evidencia para declarar que cualquiera de estos rubros sea una oportunidad de US$300–1.000 MRR para nosotros.

## Próximos experimentos recomendados

### A. Comparación de tres perfiles de comprador
Investigar empresas de control de plagas, limpieza comercial y refrigeración con 2–20 técnicos/operarios. Para cada una, documentar solo información pública:
- cartera/ubicaciones/contratos publicados;
- tamaño aproximado y cobertura;
- servicios recurrentes;
- herramientas y sistemas que declaran utilizar;
- rol que probablemente decide la compra;
- canal comercial público;
- señal de dolor concreta (no inferida a partir de una web de software).

### B. Evidencia de compra
Buscar reseñas de usuarios, solicitudes de cotización públicas, licitaciones, búsquedas de empleo que nombren sistemas, casos de implementación verificables y testimonios con detalles operativos. Separar siempre:
- proveedor dice que resuelve X;
- cliente confirma que lo usa;
- cliente describe un problema;
- cliente paga/renueva (solo si existe evidencia pública directa).

### C. Validación sin construir
Si aparece un dolor repetido, ofrecer un piloto manual pequeño y consentido: auditoría de contratos, visitas, incidencias o cumplimiento por sede. No almacenar datos personales o sensibles en este repositorio público. Medir tiempo ahorrado, errores evitados y dinero recuperado. El indicador decisivo es que el cliente pague por un segundo ciclo.

## Criterio de decisión

Mantener **MVP BLOQUEADO** hasta cumplir:
- 5 empresas del mismo subsegmento describen espontáneamente el mismo problema;
- 3 aceptan probar con datos reales autorizados;
- 2 pagan o se comprometen por escrito a un piloto pago/segundo ciclo;
- el flujo no está ya resuelto satisfactoriamente por su software actual.

## Fuentes principales

- Auvo, control de plagas: https://www.auvo.com/es-ar/software-control-de-plagas
- Emplag, fumigación: https://emplag.com/software-para-fumigacion
- Emplag, términos: https://emplag.com/terminos-y-condiciones
- Capterra, software de control de plagas: https://www.capterra.com.ar/directory/30592/pest-control/software
- Reddit, negocio familiar de control de plagas: https://www.reddit.com/r/SaaS/comments/1rh93a3/i_watched_my_father_in_law_run_his_pest_control/
- Reddit, FieldSync con casi ningún ingreso: https://www.reddit.com/r/microsaas/comments/1rhdk0m/built_a_saas_for_pest_control_businesses_live_on/
- BUCCDESS, Clean Spot Check: https://buccdess.com.ar/productos/clean-spot-check
- Liberes oClock: https://play.google.com/store/apps/details?id=com.asdargentina.oclock
- CleanTime: https://cleantime.grupoalberdi.com.ar/
- Reddit, limpieza comercial: https://www.reddit.com/r/cleaningbusiness/comments/1xsrejo/commercial_cleaning_business_owners_what_software/
- Vantik: https://vantik.com.ar/
- Emplag, matafuegos: https://emplag.com/industria/matafuegos
- GEMA: https://geneos.coop.ar/index.php/software-gestion-matafuegos-extintores/
- Reddit, seguimiento manual de equipos de seguridad: https://www.reddit.com/r/SafetyProfessionals/comments/1pyrb71/inventory_of_safety_equipment/
- Ascento: https://ascento.online/precios
- LiftManager: https://www.liftmanager.app/
- Elevar App: https://elevarapp.ar/
- Operia, limpieza: https://operiasoftware.com/industrias/empresas-de-limpieza
- Mivare Facility: https://labs.mivaregroup.com/es/aplicaciones/facility/
