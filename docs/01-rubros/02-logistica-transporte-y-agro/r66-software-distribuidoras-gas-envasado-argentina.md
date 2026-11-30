# R66 — software para distribuidoras de gas envasado en Argentina

**Fecha:** 2026-11-29  
**Veredicto:** **NO-GO** para desarrollar otro sistema integral de gestión y reparto de garrafas.

## Pregunta y comprador

¿Existe una brecha operativa repetida, desatendida y con presupuesto para un nuevo SaaS dirigido a distribuidoras argentinas de GLP envasado?

Compradores posibles: titulares y administradores de distribuidoras, responsables de depósito, despacho, caja y supervisión de repartidores. El Registro Nacional de la Industria del Gas Licuado de Petróleo (RNIGLP), citado en un informe de Jefatura de Gabinete presentado ante Diputados, contabiliza **376 distribuidores** de envases de hasta 45 kg. Es una referencia registral oficial y una aproximación del universo de operadores inscriptos, no un censo de compradores SaaS activos ni una estimación de mercado.

## Problemas y flujos del negocio

La operación combina:
- Pedidos telefónicos, WhatsApp y clientes recurrentes.
- Asignación de pedidos a vehículos, choferes y zonas.
- Control de garrafas/cilindros llenos y vacíos por tipo, cliente, camión y depósito.
- Registro de envases entregados, devueltos, prestados o pendientes.
- Precios distintos por producto y localidad.
- Cobros en ruta, cuentas corrientes, rendición de choferes y cierre de caja.
- Facturación electrónica y reportes de ventas, gastos y rendimiento.
- Picos de demanda estacionales y atención fuera de horario.

La existencia de estos flujos se observa en los módulos que los proveedores del rubro ofrecen. Eso no demuestra por sí solo qué proporción de distribuidores sufre cada problema ni su intensidad.

## Competencia directa y sustitutos

| Producto | Cobertura pública | Precio publicado |
|---|---|---|
| [AppDeliveryGas](https://appdeliverygas.com.ar/) | App de reparto, clientes, ventas, cuentas corrientes; plan Empresa agrega control avanzado de envases, múltiples vehículos/usuarios, ARCA, caja y reportes. GPS y algunas funciones figuran como próximas. | Emprendedor gratis para un vehículo; Empresa a cotizar. |
| [Reparto.cloud](https://reparto.cloud/software-gas) | Trazabilidad de garrafas por cliente, stock en calle/depósito, pedidos por WhatsApp/QR, rutas, cobros y GPS según plan. | ARS 39.999, 74.999 y 99.999 mensuales, según límites publicados. |
| [Adiasoft ERP](https://www.adiasoft.com/ar/sistema-para-distribuidoras-gas-agua-retail-erp) | ERP multirrubro configurado para distribuidoras: preventa móvil, rutas, retornables, crédito y cobranzas. | Precio no confirmado en la página sectorial. Su página de precios aclara que en Argentina la facturación está configurada, pero todavía no emite comprobantes fiscales ARCA. |
| [XpertoGas](https://www.studioxperto.com/xpertogas) | Pedidos, rutas, despacho, envases, contratos, caja, cobranza y reportes para GLP. | No visible en la página consultada; producto orientado a Latinoamérica. |
| [ERPgas](https://erpgas.cl/) | ERP vertical chileno: pedidos, despacho, rutas, rendiciones, bodega, caja, multi-sucursal y app de choferes. | No visible; no se presume disponibilidad local. |

Como contexto, el comparador [CualSistema](https://cualsistema.com/ar/sistema-para/distribuidoras/) relevó ocho sistemas para distribuidoras en general y dos herramientas generalistas, con cinco precios verificados en octubre/noviembre de 2026. Entre los planes publicados aparecen El Roso desde ARS 30.000, Genuino desde ARS 37.500, Tilo desde ARS 24.000 y DistriCentral desde ARS 110.000 + IVA. No todos son soluciones específicas de gas ni todos ofrecen trazabilidad de envases; se incluyen como sustitutos de preventa, reparto, stock y facturación, no como equivalentes completos.

## Evidencia de compradores y presupuesto

- El informe oficial de Jefatura de Gabinete ante Diputados informa 376 distribuidores inscriptos en RNIGLP. Esto acredita que existe un universo identificable de operadores regulados, no intención de compra de software.
- CEGLA declara representar empresas pymes fraccionadoras y alrededor del 70% del mercado nacional. Su información ayuda a identificar actores sectoriales, pero no es un padrón completo de distribuidores independientes.
- Reparto.cloud publica planes pagos con precio y AppDeliveryGas ofrece un plan corporativo cotizado. Son señales de monetización intentada y de que proveedores consideran comercializable esta categoría; no verifican suscripciones, clientes activos, retención ni ingresos.
- Reparto.cloud publica cifras de pérdidas anuales y horas de coordinación manual. Son claims comerciales del proveedor, sin metodología o auditoría independiente visible; no se usan como cuantificación del dolor.

No se encontró en esta revisión un conjunto suficiente de testimonios independientes de distribuidores argentinos que permita medir frecuencia de pérdidas de envases, errores de rendición, costo de coordinación o insatisfacción con los sistemas actuales.

## Brecha residual examinada

Posibles diferenciales considerados:
1. Conciliación independiente de envases entre cliente, chofer, camión, depósito y fraccionadora.
2. Control de rendiciones y diferencias de caja por recorrido.
3. Operación offline y sincronización confiable en zonas con conectividad irregular.
4. Integración local con ARCA y particularidades de precios por zona.

No hay evidencia suficiente para sostener que estas brechas estén desatendidas: AppDeliveryGas y Reparto.cloud anuncian varias de ellas; Adiasoft cubre una parte del ERP y otros sistemas de distribución resuelven preventa, rutas y cobranza. Una limitación concreta observada —la facturación ARCA aún no fiscal en la configuración argentina de Adiasoft— no constituye una oportunidad por sí sola porque otros proveedores locales anuncian integración fiscal.

## Decisión

**NO-GO** para construir otro SaaS integral de distribuidoras de gas envasado. El comprador es identificable y existe una categoría comercial activa, pero la competencia directa ya cubre los procesos más específicos del rubro. No se identificó una brecha residual con evidencia independiente de repetición y presupuesto.

No descarto que exista una oportunidad puntual para un operador de determinada escala o región; no hay evidencia suficiente para formularla como producto vendible. No iniciar desarrollo.

## Qué faltaría para reconsiderar

- Evidencia directa de distribuidores que usen los productos existentes y documenten un proceso crítico que siga resolviéndose fuera del sistema.
- Confirmación de que ese problema aparece en varias empresas independientes.
- Evidencia de presupuesto, pago o compromiso explícito de piloto para una solución acotada.

## Límites de esta investigación

Investigación secundaria realizada sobre fuentes públicas. No se contactó a distribuidores ni proveedores, no se hicieron entrevistas, demos, pruebas funcionales, pilotos ni ventas. Los precios, funciones y claims de proveedores no son ventas verificadas. El registro RNIGLP no equivale a un censo de compradores de software. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables.

## Fuentes

- [Informe 145 JGM ante la Cámara de Diputados — operadores RNIGLP](https://www3.hcdn.gob.ar/dependencias/secparl/dgral_info_parlamentaria/dip/informes/INFORME145JGM.pdf)
- [CEGLA — quiénes somos](https://www.cegla.org/quienes-somos)
- [AppDeliveryGas — sitio y funcionalidades](https://appdeliverygas.com.ar/)
- [AppDeliveryGas — planes](https://appdeliverygas.com.ar/planes.php)
- [Reparto.cloud — software para distribuidoras de gas](https://reparto.cloud/software-gas)
- [Adiasoft — sistema para distribuidoras](https://www.adiasoft.com/ar/sistema-para-distribuidoras-gas-agua-retail-erp)
- [Adiasoft — precios y limitación ARCA Argentina](https://www.adiasoft.com/ar/precios?rubro=distribuidora)
- [XpertoGas](https://www.studioxperto.com/xpertogas)
- [ERPgas](https://erpgas.cl/)
- [CualSistema — comparativa de sistemas para distribuidoras](https://cualsistema.com/ar/sistema-para/distribuidoras/)
