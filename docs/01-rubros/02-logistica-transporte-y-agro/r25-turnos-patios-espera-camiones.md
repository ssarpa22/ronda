# Vigésima primera ronda: gestión de turnos, patios y esperas de camiones en Argentina

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria  
**Decisión:** NO-GO provisional para un SaaS genérico de turnos de muelles / YMS. No se identificó una brecha defendible frente a proveedores locales ni evidencia suficiente de disposición a pagar por una capa adicional.

## 1. Hipótesis investigada

Las plantas industriales, centros de distribución, depósitos y operadores logísticos podrían perder dinero por esperas de camiones, descoordinación de turnos, asignación ineficiente de muelles, check-in manual y falta de trazabilidad entre llegada, atención y salida.

El posible comprador sería el responsable de logística, operaciones o centro de distribución de una empresa con volumen frecuente de vehículos. También podrían intervenir operadores 3PL, depósitos y terminales.

La pregunta no era si existen demoras —eso está documentado— sino si queda una necesidad concreta que los sistemas existentes no resuelvan.

## 2. Evidencia de que el problema existe

### 2.1. Demoras y costos de inmovilización

- La Resolución 25-E/2017 que creó el Sistema de Turnos Obligatorio para descarga en puertos (STOP) reconoce que la asignación de cupos presentaba dificultades de control, conflictos y demoras; describe el tiempo de espera del camión como improductivo y con impacto en los costos logísticos y la ganancia del transportista. Fuente: https://www.argentina.gob.ar/normativa/nacional/norma-275081/texto
- La página oficial del área de Transporte informa que, antes del STOP, entre 15% y 20% de los camiones arribaban sin turno y podían esperar hasta tres días; luego de la implementación, la espera dentro de terminales se redujo aproximadamente a la mitad, de 12/14 a 6/7 horas, y las demoras que antes podían superar dos días pasaron a un máximo de un día según el resumen oficial. Es evidencia de un problema real y de una intervención que produjo mejoras; no es una medición actual de todo el mercado. Fuente: https://www.argentina.gob.ar/transporte/transporte-automotor-de-cargas
- Un estudio logístico de la Provincia de Buenos Aires publicado por el Consejo Federal de Inversiones explica que la inmovilización genera costos de personal y costo de oportunidad por no poder capturar otras cargas; señala que esos costos pueden trasladarse a la tarifa. También describe distorsiones potenciales en la asignación de cupos STOP, con testimonios contrapuestos de transportistas y procesadoras. Fuente: https://cfi.org.ar/assets/docs/estrategias_logisticas/PBA-TAC-Servicios-CFI.pdf
- La Confederación Argentina del Transporte Automotor de Cargas publicó en 2026 un caso de largas filas en Brazo Largo, atribuidas por transportistas a una diferencia entre turnos otorgados y capacidad de playas. Es un episodio localizado y sectorial, no evidencia de una falla general de todos los sistemas de turnos. Fuente: https://www.catac.org.ar/noticias/3238/brazo-largo-cosecha-record-y-limitaciones-logisticas-vuelven-a-generar-demoras
- Un relevamiento del CDA sobre Terminales Río de la Plata describió turnos de entrega de contenedores vacíos con más de 30% de inasistencias, costos adicionales por demoras/alquiler de vacíos y problemas de ingreso a terminal. Es un caso portuario concreto, no extrapolable a todos los centros de distribución. Fuente: https://www.cda.org.ar/detalle_noticia.php?id=39493
- Un trabajo académico de la Universidad Torcuato Di Tella sobre tránsito y productividad del puerto de Buenos Aires describe contactos de descarga prolongados: en centros de distribución, promedio aproximado de tres horas y casos superiores a once horas en los puntos relevados. Es evidencia acotada a la muestra estudiada y no una media nacional. Fuente: https://repositorio.utdt.edu/server/api/core/bitstreams/352ecbcd-c852-4085-a7c4-249939091a01/content
- El CEDOL publicó un análisis de costos ocultos que explica cómo los incumplimientos de horarios pactados de carga/descarga producen tiempos improductivos y costos para transportistas, cargadores y destinatarios. Fuente: https://www.cedol.org.ar/_content/downloads/publicaciones/los-costos-ocultos-y-contingentes-2016.pdf

**Lectura:** el dolor económico está respaldado en logística portuaria, transporte y algunos centros de distribución. Sin embargo, no encontramos una cuantificación actual y representativa de cuánto pierde el comprador privado promedio, ni cuánto de esa pérdida es atribuible a una mala herramienta y no a capacidad física, infraestructura, estacionalidad, documentación o coordinación entre empresas.

### 2.2. Datos de desempeño logístico

Una copia indexada de la Encuesta Nacional Logística 2024 de Colombia muestra mejoras en tiempos de espera de carga/descarga, pero no corresponde a Argentina; no se usa para inferir tamaño de mercado argentino. Se excluye como evidencia de demanda local. Referencia consultada: https://es.scribd.com/document/1040913944/ENL-2024-Informe-1

No se encontró en esta ronda una encuesta argentina pública reciente con desglose suficiente por tamaño de empresa, tipo de instalación, costo por hora de espera y disposición a pagar por software YMS.

## 3. Competencia y cobertura funcional

La oferta local es más directa y completa de lo esperado:

### EasyDocking

- Publica Dock Scheduling para que proveedores, transportistas y clientes reserven turnos.
- Ofrece check-in digital, QR, asignación de muelle, seguimiento de etapas, comunicación por WhatsApp/SMS, medición de espera, puntualidad, ocupación y productividad de docks.
- Declara capacidad multipredio, documentación, perfiles, reportes e integraciones API.
- Presenta casos de uso para centros logísticos y plantas industriales.
- Publica un caso de éxito de Arglog SAS (warehouse service), cuyo responsable describe mejoras en check-in, comunicación con choferes, seguimiento de etapas y reportes de permanencia.

Fuentes:
- https://easydockinglatam.com/
- https://easydockinglatam.com/yms/
- https://easydockinglatam.com/arlog-sas/

El caso de Arglog es un testimonio publicado por el propio proveedor: demuestra al menos una implementación presentada públicamente, pero no constituye auditoría independiente de ahorro, retención o retorno de inversión.

### MMCALL Argentina

Publica un sistema de gestión de playas que registra ingreso, llamado a dock, posicionamiento, documentación y egreso; utiliza pagers para avisar al conductor y genera reportes de espera, tiempo neto de operación y cumplimiento de turnos.

Fuente: https://mmcall-arg.com.ar/sistema-de-llamado-de-camiones/

### Silcar Logística

Publica un módulo YMS móvil que registra mediante QR ingreso a planta, llamado a dock, posicionamiento, documentación y egreso, con visibilidad del avance de operaciones. También ofrece WMS y POD, lo que permite cubrir flujos adyacentes.

Fuente: https://silcarlogistica.com.ar/servicios/software/

### Soluciones propias de grandes operadores

- Aceitera General Deheza publica una aplicación propia para solicitar turnos de carga/descarga, organizar colas en acopios o plantas y asignar códigos QR. La ficha de Google Play muestra actualización en agosto de 2026. Esto prueba que un gran operador puede desarrollar/adoptar una solución interna; no es evidencia de producto comercial disponible para terceros. Fuente: https://play.google.com/store/apps/details?id=com.agd.turnero
- STOP constituye una plataforma regulatoria/sectorial para turnos de descarga de granos en puertos y establecimientos adheridos. Su normativa establece que las terminales cargan programación de turnos y que el turno se vincula al CTG. Fuentes: https://www.argentina.gob.ar/normativa/nacional/norma-275081/texto y https://www.argentina.gob.ar/transporte/transporte-automotor-de-cargas

**Conclusión competitiva:** el flujo funcional central —agenda, capacidad, check-in, playa, dock, comunicación, trazabilidad, tiempos y reportes— ya tiene proveedores argentinos. Un producto nuevo que replique estas funciones competiría de frente con EasyDocking, MMCALL y soluciones integradas como Silcar, además de sistemas internos y STOP en el ámbito agroportuario.

## 4. ¿Queda una brecha?

Se consideraron posibles microproblemas:

1. **Conciliación independiente de tiempos y estadías facturables:** cruzar turno prometido, llegada real, inicio/fin de carga, tolerancias contractuales y cargos por demora.
2. **Interoperabilidad entre múltiples plantas y transportistas:** una capa neutral que consolide eventos de sistemas distintos.
3. **Gestión de inasistencias y sobre-reserva:** detectar turnos no utilizados, capacidad perdida y patrones de no-show.
4. **Documentación previa al ingreso:** detectar ART, seguros, habilitaciones y documentación faltante antes de que el camión llegue.
5. **Benchmark de desempeño entre plantas/proveedores:** comparar tiempos y causas de espera.

No se encontró evidencia suficiente para elevar ninguna a oportunidad:

- EasyDocking ya publica métricas de puntualidad, ocupación, utilización, trazabilidad, documentación y comunicación.
- MMCALL publica etapas y reportes de permanencia/espera.
- Silcar registra etapas operativas y ofrece integración con sistemas externos.
- No se halló evidencia independiente de que empresas paguen por una capa neutral de conciliación, benchmark o auditoría por encima de su YMS/WMS.
- Los episodios de inasistencia y demoras pueden originarse en restricciones físicas, planificación, turnos, infraestructura, documentación o decisiones comerciales; no está probado que una nueva capa de software los resuelva.

## 5. Comprador y modelo de negocio

**Comprador potencial:** gerencia de logística, operaciones, supply chain o responsable de centro de distribución/planta con volumen sostenido de camiones y costo alto por espera.

**Usuarios:** portería, planificación de muelles, depósito, expedición, proveedores, transportistas y conductores.

**Modelo probable del mercado existente:** software B2B con implementación e integración por instalación o red de instalaciones. No se encontraron precios públicos comparables suficientes para estimar ticket o margen.

**Falta validar:**
- Qué tipo de empresa compra y quién controla el presupuesto.
- Cuánto paga actualmente por YMS, módulos WMS/TMS o desarrollos internos.
- Qué instalaciones siguen dependiendo de teléfono, WhatsApp y planillas pese a tener volumen suficiente.
- Qué porcentaje de esperas se puede atribuir a una falla de coordinación controlable.
- Si existe un problema de integración entre sistemas que el proveedor actual no resuelva.
- Si el comprador pagaría por una capa independiente y no exigiría reemplazar o integrar su sistema actual.

No se identificaron compromisos de compra ni compradores entrevistados.

## 6. Decisión

**NO-GO provisional para un SaaS genérico de turnos de carga/descarga, dock scheduling o YMS.**

Razones:
1. El problema operativo y económico existe, pero la evidencia más contundente se concentra en logística portuaria y transporte.
2. La categoría tiene competencia local explícita con cobertura funcional amplia.
3. Hay soluciones propias de operadores grandes y plataformas regulatorias/sectoriales.
4. No se identificó una brecha independiente, recurrente y costosa que los proveedores actuales no cubran.
5. No hay evidencia de disposición a pagar por un producto adicional.

No se descarta que exista una oportunidad de servicio especializado en auditoría de estadías o integración multioperador, pero hoy es solo una hipótesis de investigación, no una recomendación de producto.

## 7. Próxima dirección de investigación

Cambiar nuevamente de familia de problemas. Priorizar sectores no explorados donde existan:
- pérdidas económicas o incumplimientos verificables en fuentes primarias;
- comprador privado identificable y presupuesto probable;
- tareas repetidas que hoy se resuelvan con fricción;
- competencia local fragmentada o una brecha funcional verificable;
- señales de compra, no solo publicaciones de proveedores.

No insistir con logística de camiones salvo que aparezca evidencia independiente de una brecha concreta.

## 8. Límites de esta ronda

Investigación secundaria con fuentes públicas. No se contactó a empresas ni proveedores; no hubo entrevistas, pilotos, clientes, pagos ni acceso a datos privados. Los claims comerciales y testimonios publicados por proveedores se identifican como tales. No se estimó TAM, MRR, ahorros potenciales ni retorno de inversión.

**Fuentes principales:** normativa y páginas oficiales de Argentina.gob.ar; CFI; CATAC; CDA; CEDOL; repositorio académico UTDT; páginas oficiales de EasyDocking, MMCALL, Silcar y AGD.
