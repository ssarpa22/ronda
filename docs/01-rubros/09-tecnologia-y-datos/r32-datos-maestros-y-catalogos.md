# Ronda 32 — Calidad de datos maestros y catálogos entre fabricantes, distribuidores y canales

**Fecha:** 2026-11-29  
**Estado:** investigación secundaria completada  
**Decisión:** NO-GO para un SaaS genérico de calidad de datos maestros, PIM liviano o sincronización de catálogos en Argentina.  
**Desarrollo:** bloqueado.  
**Validación comercial directa:** inexistente; no hubo entrevistas, contactos, pilotos, clientes ni pagos.

## 1. Pregunta investigada

¿Existe una oportunidad para que fabricantes, importadores y distribuidores argentinos corrijan y sincronicen datos de producto entre ERP, WMS, catálogos GS1, marketplaces y clientes B2B? Se analizaron GTIN/EAN, SKU, descripciones, marcas, contenido neto, unidades de medida, unidades por bulto, dimensiones, pesos, jerarquías de empaque y altas/bajas de artículos.

La hipótesis solo sería comercialmente atractiva si se demostraran errores frecuentes que causan rechazos, demoras, ventas perdidas o trabajo manual costoso; un comprador identificable; y una brecha no cubierta por GS1, PIM/MDM, ERP o integradores.

## 2. Evidencia de que el problema existe

### 2.1 GS1 Argentina: infraestructura directa ya establecida

DATA.COD es un catálogo electrónico certificado y homologado por GDSN. GS1 informa que más de 700 empresas intercambian información de más de 150.000 productos. Permite publicar datos una vez, compartirlos con clientes suscriptores, administrar privacidad, guardar atributos comerciales y logísticos —incluidos bultos y pallets— y sincronizar actualizaciones. GS1 declara como beneficios reducir errores, rechazos de mercadería, quiebres de stock, trabajo logístico y costos de mano de obra.

Fuente: https://www.gs1.org.ar/Site/Servicios_Bootstrap5/Datacod.html

E-Way describe DATA.COD como plataforma de sincronización entre fabricantes, proveedores y supermercados, con altas, bajas y modificaciones en tiempo real, sincronización entre suscriptores y datos de bultos/pallets.

Fuente: https://www.eway.com.ar/catalogoelectronico.html

**Lectura:** la necesidad no es hipotética, pero existe un operador local especializado con red, estándares, catálogo y sincronización. Esto es competencia directa para la propuesta horizontal de catálogo B2B, no un simple sustituto parcial.

### 2.2 Señales históricas de desalineación: útiles, pero no actuales

Un documento histórico de GS1 sobre alineación de bases reportó diferencias entre datos de cadenas y catálogo del orden de 85% en unidades de consumo y 61% en datos logísticos de bultos; para medidas de bultos, 35%. El material es antiguo (más de veinte años según el registro del documento) y no puede usarse como tasa actual ni como estimación del mercado de 2026.

Fuente: https://www.gs1.org.ar/documentos/DBA.pdf

GS1 también publicó que los cambios de altas/bajas no informados y GTIN no actualizados pueden generar pedidos incorrectos, devoluciones, demoras y pérdidas de dinero. Es evidencia cualitativa institucional, no una medición contemporánea de incidencia.

Fuente: https://www.gs1.org.ar/boletinesGS1/62/correcto2.htm

### 2.3 Procedimiento actual de GS1/ARCA

Las preguntas frecuentes de GS1 para ARCA explican que las empresas pueden descargar la base de productos, revisar y modificar datos masivamente mediante Excel, y remitirla para validación. Los atributos mencionados incluyen nombre, variedad, marca, submarca, contenido neto y unidad de medida. GS1 indica que las inconsistencias deben detectarse comparando los datos de catálogo con los usados para facturar; el sistema de emisión/rendición de comprobantes puede observar códigos inconsistentes.

Fuente: https://www.gs1.org.ar/documentos/PreguntasfrecuentesARCA.pdf

Esto prueba que existen tareas de control y actualización, pero también muestra que hay procedimientos masivos establecidos. No prueba que el flujo sea suficientemente doloroso como para comprar un SaaS separado.

### 2.4 Datos maestros como función laboral real

Avisos argentinos recientes describen responsabilidades de administración de maestros de materiales, limpieza de duplicados, control de nomenclaturas, unidades de medida, atributos, códigos de barras, completitud de catálogo, auditorías y coordinación entre Compras, Logística, Producción y Ventas:

- Biogénesis Bagó: administración del maestro de materiales en SAP MM/PP, auditorías de integridad y soporte a plantas/filiales. https://ar.linkedin.com/jobs/view/analista-de-sap-mm-at-biog%C3%A9nesis-bag%C3%B3-4493894926
- MSP Consultora: gobierno de datos maestros SAP, altas/bajas/modificaciones, prevención de duplicados, estandarización y KPIs. https://mspconsultora.hiringroom.com/jobs/get_vacancy/6ac941e42f40380e6968e014
- Yuhmak / logística: catalogación SAP Business One, GTIN/EAN, ITF-14, GS1-128, fichas técnicas, validación para WMS/TMS y reportes de completitud. https://dametrabajo.com/aviso/analista-de-datos-maestros-catalogador-de-articulos-sap-b1-yuhmak-s-a-b96b4e5774a5f379

**Interpretación:** hay trabajo y roles especializados. No es prueba de que esas empresas quieran comprar una herramienta externa; parte importante de la función requiere conocimiento de SAP, gobierno interno y procesos específicos.

## 3. ¿Los errores provocan pérdidas comerciales demostrables?

### 3.1 Retail y marketplaces

Mercado Libre exige que la factura coincida con la orden de compra y la oferta, incluyendo CUIT, GTIN/código universal por línea, precios, cantidades y unidades. Las diferencias pueden demorar pagos y requerir una nueva factura o nota de crédito. También publica un flujo de conciliación que identifica diferencias de unidades, costos y recepción.

Fuentes:
- https://centrodeproveedores.mercadolibre.com.ar/aprender/nota/dudas-frecuentes-sobre-facturacion
- https://centrodeproveedores.mercadolibre.com.ar/aprender/nota/como-evitar-diferencias-en-los-costos-de-tus-facturas

La documentación de desarrolladores de Mercado Libre contempla errores por GTIN/catálogo incorrecto, categoría incompatible o producto inactivo.

Fuente: https://developers.mercadolibre.com.ar/es_ar/publicacion-en-catalogo

**Límite:** estos requisitos demuestran que la calidad de datos importa y que hay consecuencias operativas en un ecosistema concreto. No demuestran que el problema se deba a una brecha general de MDM ni que una herramienta externa pueda resolverlo mejor que el propio portal y el ERP.

### 3.2 Disponibilidad en góndola: no confundir síntomas

El estudio FMG 2026 de GS1 midió 355.403 observaciones en 237 locales, 3.696 SKU y 322 proveedores. Reportó 7,22% de faltantes; asignó 25,72% de los faltantes a “el proveedor no entregó”, mientras que otras causas incluyeron reposición, ajustes de inventario, centro de distribución y compras.

Fuente: https://codigon.gs1.org.ar/index.php/2026/10/29/faltante-mercaderia-gondola-fmg-2026/

El informe no atribuye los faltantes a errores de datos maestros, GTIN o dimensiones. Por tanto, **no se puede presentar el 7,22% como mercado direccionable ni usarlo para justificar una herramienta de catalogación**.

GS1 ya ofrece OSA para monitoreo continuo de disponibilidad, causas de quiebres y alertas accionables, además del estudio FMG.

Fuentes:
- https://www.gs1.org.ar/Site/Servicios_Bootstrap5/OSA.html
- https://www.gs1.org.ar/Site/Servicios_Bootstrap5/FMG.html

## 4. Competencia y sustitutos

| Solución | Cobertura relevante | Implicación |
|---|---|---|
| GS1 DATA.COD / GDSN | Catálogo compartido, atributos comerciales y logísticos, jerarquías de empaque, sincronización, privacidad | Competidor directo principal en retail/proveedores |
| E-Way / DATA.COD | Operación e implementación del catálogo, actualizaciones y sincronización | No es un espacio vacío para un nuevo catálogo |
| SAP MDG / gobierno SAP | Gobierno de datos maestros y procesos de aprobación dentro del ecosistema SAP | Cubre empresas grandes y complejas; implantación especializada |
| PIM/MDM comerciales (Akeneo, Pimcore, Salsify, entre otros) | Gestión, enriquecimiento y distribución de información de producto | Alternativas internacionales disponibles; la presencia local específica y cuota no quedaron cuantificadas |
| ERP/WMS (SAP, SAP Business One y otros) | Maestros de materiales/artículos, códigos, unidades, carga masiva y reglas operativas | Sustituto ya instalado en la fuente de datos del negocio |
| Marketplaces/portales de retail | Validaciones de catálogo, GTIN, orden, factura y publicación | Resuelven parte del problema dentro de cada canal |
| Excel + procedimientos internos | Carga masiva, revisión de campos, conciliación y corrección | Alternativa barata y habitual; puede ser suficiente en empresas pequeñas |

Fuentes adicionales:
- GS1 GDSN: https://www.gs1.org.ar/Site/EstandaresSoluciones_Bootstrap5/GDSN.html
- Directorio de software PIM en Argentina: https://www.comparasoftware.com.ar/catalogo-de-productos
- Verified by GS1: https://codigon.gs1.org.ar/index.php/2026/10/27/verified-by-gs1-verificar-codigos-barras/

No se verificaron precios comparables, cuota de mercado ni tasa de adopción de cada PIM/MDM. No corresponde afirmar que todos compiten por el mismo comprador o que son sustitutos equivalentes. Aun así, la cobertura combinada de DATA.COD, ERP/WMS, PIM y validaciones de canales es suficiente para descartar una propuesta horizontal sin una brecha mucho más precisa.

## 5. Posibles nichos y por qué no pasan el filtro

1. **Distribuidores medianos con ERP + WMS + marketplaces:** plausible necesidad de reconciliar SKU, unidades y atributos entre sistemas. No se encontró evidencia pública independiente de frecuencia de errores, pérdidas atribuibles o insatisfacción con herramientas existentes.
2. **Importadores con catálogos grandes y cambios frecuentes:** plausible trabajo de normalización y fichas técnicas. No se identificó un comprador concreto ni prueba de disposición a pagar por separado.
3. **Proveedores que venden a varias cadenas:** DATA.COD fue diseñado precisamente para publicar y sincronizar datos entre socios comerciales. La hipótesis de una capa adicional no tiene brecha demostrada.
4. **Auditoría de calidad de datos como servicio:** los puestos y procedimientos muestran trabajo especializado, pero no se encontraron casos públicos verificables de empresas que contraten repetidamente un tercero para corregir catálogos ni resultados económicos independientes.

No se debe convertir la plausibilidad técnica de estas ideas en una recomendación de desarrollo.

## 6. Evaluación comercial

| Criterio | Resultado |
|---|---|
| Problema operativo real | Sí |
| Evidencia contemporánea de trabajo de datos maestros | Sí |
| Evidencia de errores que causan consecuencias en algunos canales | Sí |
| Evidencia de pérdidas atribuibles específicamente a errores de datos maestros en un segmento argentino | Insuficiente |
| Comprador privado identificable | Genérico: fabricantes, distribuidores, importadores; sin buyer confirmado |
| Competencia directa | Alta: DATA.COD/GDSN |
| Sustitutos instalados | ERP, WMS, PIM/MDM, Excel y portales de canales |
| Brecha no cubierta | No demostrada |
| Disposición a pagar | No demostrada |
| Validación directa | Ninguna |

## 7. Decisión

**NO-GO para:**
- SaaS genérico de calidad de datos maestros.
- Catálogo de productos B2B o clon de DATA.COD.
- Sincronización genérica de SKU/GTIN entre ERP, WMS, retail y marketplaces.
- PIM liviano horizontal.
- Dashboard genérico de completitud y errores de catálogo.

**Motivo:** el dolor es real, pero el ecosistema ya cuenta con DATA.COD/GDSN, sistemas ERP/WMS, soluciones PIM/MDM y validaciones dentro de los canales. Las señales de trabajo manual y consecuencias operativas no identifican un segmento desatendido ni una pérdida económica atribuible con suficiente precisión.

**Hipótesis residual, no aprobada:** servicio acotado de saneamiento y reconciliación de catálogos para un tipo concreto de distribuidor multicanal que no pueda resolverlo con su ERP/PIM ni con DATA.COD. No hay evidencia suficiente para continuar como oportunidad prioritaria. Solo reabrir si aparecen casos verificables de empresas con errores recurrentes, impacto económico y rechazo o insuficiencia documentada de las herramientas existentes.

## 8. Próxima ronda sugerida

Cambiar de problema y sector. Buscar un proceso B2B donde:
- la pérdida económica esté documentada por una fuente independiente;
- el comprador privado y el presupuesto sean identificables;
- la solución no sea ya un servicio estándar de un incumbente;
- exista recurrencia real, no solo una obligación ocasional;
- el producto pueda probarse manualmente antes de programar.

## 9. Límites de esta investigación

Investigación secundaria con fuentes públicas. No se contactó a GS1, E-Way, empresas proveedoras ni empleadores; no hubo entrevistas, pilotos, pagos ni acceso a bases privadas. Los beneficios de DATA.COD son afirmaciones del proveedor del servicio; los avisos laborales prueban tareas, no intención de compra; los requisitos de Mercado Libre prueban reglas de una plataforma, no el tamaño del problema; las cifras de FMG miden faltantes, no errores de catálogo. Los porcentajes históricos de desalineación no se extrapolan a 2026. No se estimó TAM, MRR, ROI, ahorro ni recuperos.
