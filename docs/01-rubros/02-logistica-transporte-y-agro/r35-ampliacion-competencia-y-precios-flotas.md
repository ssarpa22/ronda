# R35 — contraste competitivo y accesibilidad para flotas pequeñas y medianas

**Fecha:** 2026-11-29  
**Estado:** ampliación exploratoria de R35; ninguna oportunidad aprobada.  
**Pregunta:** ¿las soluciones existentes son realmente accesibles y satisfactorias para operadores pequeños, o persisten fricciones que abren espacio para una oferta más simple y mejor ejecutada?

## 1. Hallazgo central: existe una oferta de entrada, no solo software enterprise

La revisión encontró varios proveedores con precios públicos y propuestas para flotas pequeñas. Esto corrige una hipótesis demasiado amplia: no es correcto afirmar que el software de flotas argentino sea necesariamente caro o inaccesible para una empresa pequeña.

Ejemplos de precios publicados (captura de páginas consultadas el 29/11/2026; importes sujetos a cambios y condiciones):

- **Bitácora:** GPS ARS 15.000 por vehículo; GPS + ARM ARS 30.000 por vehículo; Distribución ARS 40.000/mes + ARS 15.000 por vehículo. Declara módulos de vencimientos, viajes, cotizaciones, gastos y cuentas corrientes. https://bitacora.ar/
- **Flotio:** Control ARS 50.000/mes; Operación ARS 80.000/mes; Empresa desde ARS 200.000/mes y orientado a flotas de 40+ unidades o integraciones. Publica importación Excel/CSV, alertas por email/WhatsApp, choferes ilimitados y mantenimiento. https://flotio.app/
- **Viaria:** primeros cinco vehículos gratis; desde el sexto, US$8 por unidad para las unidades 6–10, US$4 para 11–25 y US$3 desde 26. https://viaria.app/
- **ThorusGo:** USD 10 + IVA por vehículo/mes si el cliente ya tiene GPS (mínimo cinco); USD 14 + IVA con dispositivo OBD de USD 80; comodato USD 22 + IVA por vehículo/mes durante los primeros 12 meses, con mínimo diez unidades. https://thorusgo.com/
- **Lomva DataTrack:** monitoreo refrigerado publicado a USD 25/mes por unidad en plan básico y USD 40 en profesional; declara dispositivo sin costo e instalación técnica. https://lomvadatatrack.com/
- **AUXILI.AR:** publica plan Pyme ARS 180.000 netos/mes hasta cinco vehículos y Empresa ARS 360.000 netos/mes hasta diez, con módulos de combustible, viajes, neumáticos, mantenimiento y costo por kilómetro. https://app.auxili.ar/precios

Los precios no son perfectamente comparables: algunos son por unidad, otros mínimos mensuales, algunos requieren GPS existente, hardware, instalación o permanencia; los planes cubren procesos diferentes. Las páginas comerciales prueban precios y condiciones declarados, no adopción, satisfacción ni costo total real.

## 2. La brecha no puede describirse simplemente como “no hay software barato”

La oferta observada incluye:
- planes gratuitos o de entrada para flotas de hasta cinco vehículos;
- software con precios públicos en pesos;
- opciones por unidad y alternativas sin hardware propio;
- importación desde Excel, alertas por WhatsApp y puesta en marcha asistida;
- monitoreo de temperatura con dispositivo e instalación incluidos según el proveedor.

Por lo tanto, una hipótesis de “los transportistas chicos no tienen una solución porque todo es enterprise” pierde fuerza. La investigación debe identificar una fricción más concreta: desconocimiento, confianza, complejidad, integración, conectividad, disciplina de carga, soporte local, hardware, contratos, o falta de retorno percibido. No se puede elegir una de estas causas sin evidencia.

## 3. Señales de dolor y fricción encontradas

### 3.1 Asignación de viajes y tareas operativas

El IDT 2026 de Avancargo reporta, entre 378 respuestas de empresas vinculadas al transporte terrestre:
- asignación de viajes: 31% manual y 51% Excel/WhatsApp; 13,5% TMS/SaaS;
- seguimiento de viajes: 20,6% manual y 40% Excel/WhatsApp; 32,3% TMS/SaaS;
- documentación de choferes/flota: 25,8% manual y 46,5% Excel/WhatsApp;
- barreras declaradas: costo 40,6%, conocimiento 35,7%.

Fuente: https://reportes.avancargo.com/idt-2026

Es una señal sectorial útil, pero la encuesta es de un actor comercial del mercado y no se debe tratar como censo ni como representación estadística de todas las empresas. Tampoco demuestra que cada respondente sea una micro o pequeña flota.

### 3.2 Fricción física del GPS frente a una app de celular

Una discusión pública de Reddit en r/startupsArgentina, iniciada por una persona que estaba desarrollando una herramienta de flotas, recibió una respuesta que cuestionó la idea de sustituir el GPS instalado por la ubicación del teléfono del chofer: el comentarista consideró que el dueño de flota necesita un dispositivo dedicado y que la instalación física importa. El hilo tiene muy poca interacción y el autor es vendedor/desarrollador de la solución; no es una muestra de compradores ni una validación de mercado.

Fuente: https://www.reddit.com/r/startupsArgentina/comments/1x9m1vr/c%C3%B3mo_gestionan_la_flota_en_pymes_de/

Interpretación prudente: la fricción de hardware y la confianza en la ubicación del vehículo merecen investigación; un hilo aislado no permite concluir que una app móvil no sirva.

### 3.3 Calidad de soporte y experiencia de usuario

Resúmenes recientes de reseñas de G2 para plataformas internacionales de seguimiento de flotas muestran quejas recurrentes sobre lentitud, soporte difícil de alcanzar, interfaz confusa, alertas inexactas y precio alto para empresas pequeñas. También hay usuarios que valoran ahorro de tiempo, seguridad y fiabilidad.

Fuentes:
- https://www.g2.com/es/categories/fleet-tracking
- https://www.g2.com/es/categories/trucking

Estos comentarios se refieren a proveedores y mercados internacionales, no a los productos argentinos enumerados aquí. Sirven como lista de riesgos a comprobar, no como evidencia de que Bitácora, Flotio, Viaria, ThorusGo o los proveedores de frío tengan esos defectos.

## 4. Qué dicen los precios sobre el segmento

La oferta publicada sugiere tres modelos de entrada distintos:

1. **Gestión administrativa liviana:** importación Excel, vencimientos, gastos, órdenes de trabajo y mantenimiento con un abono en pesos.
2. **GPS/telemetría por vehículo:** precio por unidad, a veces con hardware adicional o requisito de tener dispositivo compatible.
3. **Cadena de frío:** precio en dólares por unidad, sensor/instalación y alertas; el costo crece con cada vehículo y puede incluir servicio técnico.

La diferencia importante no es solo el precio de lista. Para una flota chica, el costo total incluye hardware, instalación, conectividad, calibración, soporte, tiempo de capacitación, permanencia mínima y trabajo de cargar datos. La investigación pública todavía no encontró suficiente evidencia independiente para calcular esos costos totales ni para saber cuántos potenciales compradores los consideran aceptables.

## 5. Hipótesis que sobreviven y preguntas que faltan

### Hipótesis A — operación de flotas pequeñas de carga general
Podría existir una brecha en la coordinación cotidiana de viajes, costos por viaje, kilómetros vacíos, documentación y cobranza. El IDT muestra procesos manuales/Excel/WhatsApp, pero ya existen productos de bajo costo que cubren parte de estos flujos. Falta demostrar qué proceso queda mal resuelto y si el comprador pagaría por mejorarlo.

### Hipótesis B — transporte refrigerado regional
Podría haber un problema específico en la evidencia por viaje, gestión de alarmas y respuesta fuera de horario. Hay ofertas locales que publican monitoreo, instalación y soporte. Falta verificar calidad real, disponibilidad territorial de técnicos, calibración, conectividad en ruta, falsos positivos, continuidad de registros y tratamiento de incidentes.

### Hipótesis C — distribuidoras y PyMEs alimentarias con flota propia
Pueden tener tanto operaciones de depósito como reparto y cadena de frío, pero no deben agruparse automáticamente con transportistas profesionales. Falta identificar quién decide, qué pérdidas mide, qué herramientas usa y si ya cuenta con ERP, GPS o sensores.

## 6. Veredicto de esta ampliación

**CONTINUAR INVESTIGANDO, pero estrechar la pregunta.**

La investigación encontró soluciones de entrada y precios públicos; por eso no hay base para sostener que las pequeñas flotas estén desatendidas solo por precio. A la vez, el IDT muestra uso persistente de procesos manuales y Excel/WhatsApp. La oportunidad, si existe, debe estar en una fricción específica de adopción o ejecución y no en construir otro gestor genérico de flotas.

No hay evidencia independiente suficiente de clientes insatisfechos con los proveedores locales, fallas sistemáticas de soporte, disposición a pagar ni una brecha de producto defendible. No se aprueba ni se descarta la vertical.

## 7. Próxima investigación recomendada

La siguiente ampliación debería abandonar temporalmente la comparación de funcionalidades y concentrarse en **compradores y tareas concretas**:
1. Transportistas regionales de 2–20 unidades: asignación, viajes vacíos, liquidación, gastos, cobranza y documentación.
2. Distribuidores regionales de alimentos con flota propia: despacho, prueba de entrega, devoluciones, temperatura y coordinación con clientes.
3. Transportistas refrigerados: alertas, evidencia por viaje, conectividad, respuesta fuera de horario y costos de hardware/servicio.
4. Revisar reseñas públicas, foros, grupos públicos, reclamos y casos de implementación con foco en proveedores locales; distinguir usuarios reales de publicaciones de vendedores.
5. Identificar qué solución se abandona, qué parte sigue en Excel/WhatsApp y por qué. No atribuir la persistencia de planillas automáticamente a mala calidad del software: puede ser costo, costumbre, volumen, falta de tiempo o una decisión racional.

## Límites de evidencia

Investigación secundaria exclusivamente. No se contactó a empresas ni proveedores; no hubo entrevistas, pilotos, clientes, pagos ni acceso a datos privados. Los precios y capacidades proceden de páginas públicas de proveedores o comparadores; pueden cambiar y no se verificaron mediante cotizaciones. La muestra IDT es de Avancargo. El hilo de Reddit es aislado y de baja interacción. Los resúmenes de G2 son internacionales y no prueban problemas en proveedores argentinos. No se estimó TAM, MRR, ROI, ahorro ni disposición a pagar. Desarrollo continúa bloqueado hasta superar los gates definidos en el proyecto.
