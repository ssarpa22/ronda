# R47 — cooperativas de agua potable y saneamiento

**Fecha:** 2026-11-29  
**Pregunta:** ¿las cooperativas argentinas de agua potable tienen una brecha operativa recurrente y desatendida en padrón, medidores, lecturas, facturación, cobranza, mantenimiento o atención al socio?

## Veredicto

**NO-GO para un sistema generalista de gestión de cooperativas de agua.**

El segmento existe y tiene dimensión: un trabajo académico de la Universidad Nacional de La Plata (2022) informa que en la provincia de Buenos Aires había 157 cooperativas proveedoras de agua y que se visitaron 50 localidades para relevar fuente, infraestructura, operación, mantenimiento, calidad y saneamiento. Es evidencia de un universo de prestadores, no un conteo actualizado a 2026 ni prueba de demanda de software.

La oferta argentina encontrada es específica y extensa. Hay sistemas que ya cubren socios, conexiones, medidores, lecturas, facturación, cobranzas, contabilidad, inventario, auditoría, portales de usuarios y lectura móvil offline. No apareció una brecha suficientemente demostrada como para justificar otro producto horizontal.

## Evidencia de compradores y contexto

- **UNLP / SEDICI (2022):** el relevamiento de cooperativas de agua de la provincia de Buenos Aires informa 157 cooperativas proveedoras y trabajo de campo en 50 localidades. El estudio se concentra en condiciones técnicas y operativas del servicio, no en compras de tecnología ni disposición a pagar.  
  https://sedici.unlp.edu.ar/handle/10915/156273
- **OCDE (2019):** una tabla basada en SIPH 2016 registra 1.407 cooperativas como prestadoras de agua y saneamiento a escala nacional. Es una referencia histórica y de alcance nacional, no una cifra actual ni un mercado direccionable de software.  
  https://www.oecd.org/en/publications/2019/10/water-governance-in-argentina_5f24cc63/full-report/component-9.html
- La existencia de prestadores y sus necesidades de operación no demuestra que estén buscando un nuevo sistema, que estén insatisfechos con el actual o que tengan presupuesto disponible.

## Auditoría competitiva argentina

| Proveedor / producto | Cobertura declarada relevante | Precio público encontrado |
|---|---|---|
| SIA Coop — Sistemas & Soluciones Informáticas | Sistema cooperativo modular para agua y otros servicios; socios/capital, facturación, consumos, caja, cobranza, reclamos, proveedores, contabilidad y auditoría | No publicado en la página consultada |
| AquaGest | SaaS web específico para cooperativas de agua; socios, lecturas, anomalías, facturación, cobranza, mora y reportes; ofrece migración y capacitación | Demo; precio no publicado |
| SINAP-ARG / TriadeSoft | Plataforma de operadores de agua; padrón, lecturas, facturación, pagos, morosidad, reclamos, portal, mapas de deuda y avisos de cortes | Se presenta como económica, sin tarifa visible |
| Ñandutí — DeltaTec | Gestión integral para cooperativas de agua: socios, conexiones, facturación, cobranza, medidores, tesorería y producción; producto relacionado de autogestión | Demo; precio no publicado |
| CDS Cooperativas / Creadores de Soft | Cooperativas pequeñas y medianas; lecturas desde celular, facturación por lote, avisos por WhatsApp/mail y reportes | Presupuesto a medida; no publicado |
| Elim | ERP argentino para cooperativas: padrón, medición, ARCA/WSFEv1, LSP, cobranzas, partida doble, inventario, roles y auditoría; despliegue on-premise | Sin cuota SaaS declarada; implementación/precio no publicado |
| GestBit SLME | App de lectura móvil para agua y energía, funciona offline, valida consumos, adjunta fotos e importa al ERP | Acceso por invitación y demo |
| CoopInfo | Gestión integral para cooperativas de servicios públicos, toma de estados móvil, georreferenciación, WhatsApp, cobros, facturas y recibos | No publicado |
| ADCP | Módulo comercial para cooperativas: padrón, lecturas, facturación periódica y deuda; personalización y hosting | Demo; precio no publicado |
| Todosoft Misiones | Sistema para cooperativas de agua, luz y cable; plan publicado de ARS 40.000/mes por razón social y ARS 10.000/mes por dispositivo adicional | ARS 40.000/mes + adicionales, IVA incluido según proveedor |

Fuentes primarias:
- https://www.sysoluciones.com.ar/Productos/SIACoop/
- https://www.aquagest.com.ar/
- https://sina-arg.com.ar/
- https://deltatec.com.ar/paginas/productos.php
- https://cdscooperativas.com.ar/
- https://elim.com.ar/
- https://slme.gestbit.com/
- https://www.coopinfo.com.ar/
- https://www.adcp.com.ar/es/soluciones/servicios-publicos-y-cooperativas
- https://www.todosoftmisiones.com/servicios.html

## Dolor y brechas examinadas

### 1. Lectura de medidores en campo, conectividad y errores
Es un flujo real y especializado. GestBit SLME declara operación offline, validaciones de consumo y respaldo fotográfico; AquaGest declara carga manual/masiva y detección de anomalías; otros ERP ofrecen toma de estados. HydroVision también apunta a cooperativas que ya facturan con otro sistema pero siguen leyendo en papel, con OCR/fotos y una integración pendiente de evaluar con el sistema existente.  
Fuente: https://hydrovision.com.ar/

**Conclusión:** no alcanza para GO. Ya hay productos dedicados y no se encontraron testimonios independientes de errores, tasas de rechazo, costos o pérdida económica que persistan después de esas soluciones.

### 2. Gestión administrativa, facturación y cobranza
SIA Coop, AquaGest, SINAP, Ñandutí, Elim, CDS, ADCP y Todosoft cubren los flujos básicos con distintos grados de profundidad. Elim publica incluso integración ARCA, LSP, contabilidad de partida doble, inventario y auditoría inmutable.

**Conclusión:** NO-GO para un ERP o SaaS generalista de cooperativas de agua.

### 3. Atención al socio y transparencia de consumo
SINAP publica portal del vecino, facturas, consumos, reclamos y avisos de cortes; Ñandutí/DeltaTec ofrece autogestión y pagos online; AquaGest y otros incluyen comprobantes digitales.

**Conclusión:** el portal y los reclamos no constituyen una brecha evidente.

### 4. Calidad del agua, mantenimiento de red y continuidad operativa
El relevamiento de UNLP documenta que el sector enfrenta problemas de cobertura, mantenimiento de infraestructura, crecimiento de demanda y búsqueda de fuentes, según región. Sin embargo, el estudio no demuestra que el problema sea falta de software ni que un producto digital pueda resolverlo. No se identificó en esta ronda una brecha de software específica respaldada por compradores, presupuestos o procesos de compra.

**Conclusión:** problema importante del servicio, pero no oportunidad de software demostrada.

## Señales de precio y disposición a pagar

- Todosoft publica ARS 40.000/mes por razón social, con tres dispositivos incluidos, y ARS 10.000/mes por dispositivo extra. Es un precio de lista visible, no evidencia de transacciones o cantidad de clientes.
- El resto de los proveedores revisados invita a pedir demo o presupuesto, sin publicar tarifas comparables.
- No se encontraron compromisos de piloto, órdenes de compra de software, contratos identificables ni testimonios verificables de compradores que expresen voluntad de cambiar de sistema.

## Brechas residuales que no superan el umbral

- Integración neutral entre una app de lectura y ERPs heredados: GestBit permite intercambio de archivos y analiza integraciones con otros sistemas; HydroVision también plantea compatibilidad con el software de facturación. No se encontró prueba de que la integración sea un bloqueo repetido y costoso.
- Migración de datos desde sistemas antiguos: AquaGest declara que realiza importación del padrón, medidores y tarifas. Otros proveedores ofrecen implementación o soporte.
- Mantenimiento predictivo y calidad del agua: necesidad potencial, pero no se identificó comprador ni flujo de software concreto con presupuesto.
- Cumplimiento contable/cooperativo: Elim y SIA Coop publican módulos contables y de auditoría; no se probó un hueco normativo no cubierto.

## Decisión y condiciones para reabrir

**NO-GO** para:
- ERP generalista de cooperativas de agua.
- Padrón, medidores, lecturas, facturación, cobranza y morosidad.
- App genérica de lectura de medidores.
- Portal del socio, reclamos y avisos de corte.

Reabrir únicamente si aparece evidencia independiente de un grupo de cooperativas que:
1. comparta un problema operativo específico que no resuelvan sus sistemas actuales;
2. pueda cuantificar frecuencia e impacto con registros reales;
3. haya evaluado alternativas y explique por qué fallan;
4. disponga de presupuesto o acepte un piloto con compromiso de pago.

## Límites de la investigación

Investigación secundaria de fuentes públicas. Las funcionalidades y claims de proveedores son declaraciones comerciales, no pruebas independientes de calidad, adopción o resultados. El relevamiento de UNLP es de 2022; el dato OCDE procede de 2016. El precio de Todosoft es una tarifa publicada, no ventas verificadas. No se realizaron entrevistas, contactos comerciales, pruebas funcionales, pilotos ni ventas. No se estimaron TAM, MRR, ROI, ahorros ni disposición a pagar.

## Fuentes principales

- UNLP / SEDICI, relevamiento provincial (2022): https://sedici.unlp.edu.ar/handle/10915/156273
- OCDE, Water Governance in Argentina (tabla basada en SIPH 2016): https://www.oecd.org/en/publications/2019/10/water-governance-in-argentina_5f24cc63/full-report/component-9.html
- SIA Coop: https://www.sysoluciones.com.ar/Productos/SIACoop/
- AquaGest: https://www.aquagest.com.ar/
- SINAP-ARG: https://sina-arg.com.ar/
- DeltaTec / Ñandutí: https://deltatec.com.ar/paginas/productos.php
- CDS Cooperativas: https://cdscooperativas.com.ar/
- Elim: https://elim.com.ar/
- GestBit SLME: https://slme.gestbit.com/
- HydroVision: https://hydrovision.com.ar/
- CoopInfo: https://www.coopinfo.com.ar/
- ADCP: https://www.adcp.com.ar/es/soluciones/servicios-publicos-y-cooperativas
- Todosoft: https://www.todosoftmisiones.com/servicios.html
