# R49 — alquiler de equipamiento médico domiciliario: software de operación y activos

**Fecha:** 2026-11-29  
**Segmento investigado:** empresas argentinas que alquilan equipamiento médico para uso domiciliario e institucional: concentradores de oxígeno, CPAP/BiPAP, ventiladores, aspiradores, camas ortopédicas y equipos relacionados.  
**Pregunta comercial:** ¿existe una brecha repetida y pagable en la gestión de alquileres, disponibilidad, entregas/devoluciones, mantenimiento, facturación y trazabilidad de estos activos que justifique un SaaS nuevo?

## Veredicto

**NO-GO para un SaaS generalista de alquiler de equipamiento médico** que ofrezca inventario por unidad, disponibilidad por período, reservas, entregas, devoluciones, daños/faltantes, clientes y cobros.

La demanda por alquiler de equipamiento médico es real y hay operadores argentinos con actividad relevante. Sin embargo, se encontró un competidor argentino que presenta explícitamente un producto de software para alquiler de equipamiento médico, además de suites internacionales especializadas en DME/HME (durable/home medical equipment). Los flujos básicos que inicialmente podrían parecer una oportunidad —unidad identificada, disponibilidad, entrega, devolución real, pendientes, daños y cobros— ya están cubiertos por la oferta encontrada.

No hay evidencia suficiente de una brecha residual no atendida, repetida entre compradores argentinos, ni de disposición a pagar por otra capa de software.

## 1. Evidencia de operadores y actividad compradora

### Operadores argentinos identificados

- **Labelec Ingeniería:** declara más de 20 años en alquiler domiciliario y más de 1.000 terapias en la región. Publica un catálogo que incluye concentradores de oxígeno, CPAP/BiPAP, bombas de infusión, aspiradores, camas ortopédicas y equipos hospitalarios. Es una declaración comercial del propio operador, no una cifra auditada. Fuente: https://labelec.com.ar/alquileres
- **Soporte Vital:** ofrece alquiler de CPAP/AutoCPAP, BiPAP, ventiladores domiciliarios, concentradores y aspiradores; solicita orden médica y publica seguimiento y soporte técnico. Fuente: https://soportevital.com.ar/solicitud-de-alquiler/
- **ATEMED:** publica venta y alquiler, entrega e instalación domiciliaria, capacitación, soporte 24/7 y servicio técnico propio. Fuente: https://atemed.com.ar/
- **RESPIRAR S.A.:** declara más de 23 años en oxigenoterapia y equipamiento domiciliario, con alquiler, venta, soporte técnico y atención a obras sociales, prepagas e instituciones. Fuente: https://www.respirar.com.ar/contacto-quienes-somos/
- **Seamed:** ofrece alquiler de concentradores, CPAP, BiPAP, ventiladores, aspiradores y otros equipos; publica preguntas frecuentes sobre pagos, fallas y devoluciones. Fuente: https://www.seamed.com.ar/alquier
- **Casa Libra:** ofrece alquiler hospitalario de respiradores, monitores, bombas, incubadoras, CPAP/BiPAP y camas, además de servicio técnico. Fuente: https://www.casalibra.com.ar/alquileres
- **Oxy Net:** ofrece asistencia respiratoria domiciliaria y suministro/alquiler de oxígeno y dispositivos asociados para prestadores. Fuente: https://oxynet.com.ar/prestadores/

Estas fuentes prueban oferta y actividad comercial declarada, no cantidad de clientes, rentabilidad ni satisfacción con sus sistemas internos.

### Compras públicas y señales de gasto en el servicio

- **GCBA / Hospital Santojanni, 2025:** el Boletín Oficial publicó una preadjudicación para alquiler de concentradores domiciliarios: 12 unidades por proveedor, con precios unitarios publicados de ARS 68.000 y ARS 78.000, y totales de ARS 816.000 y ARS 936.000. Es gasto en el servicio de alquiler, no en software. Fuente: https://documentosboletinoficial.buenosaires.gob.ar/publico/ck_LIC-LPU-PREADJUDICACION-MSGC-HGADS-0814-25-7145.pdf
- **GCBA / Hospital Santojanni, 2026:** adjudicación de alquiler de concentrador con tubo de backup, 12 unidades a ARS 55.000 cada una, total ARS 660.000. Fuente: https://documentosboletinoficial.buenosaires.gob.ar/publico/ck_LIC-LPU-ADJU-MSGC-HGADS-0019-26-7340.pdf
- **GCBA / Hospital María Curie, abril de 2026:** llamado para alquiler de concentrador de oxígeno domiciliario. Fuente: https://documentosboletinoficial.buenosaires.gob.ar/publico/ck_LIC-LPU-LLAMADO-MSGC-HMOMC-0478-26-7338.pdf

La contratación pública confirma que instituciones compran alquileres de estos equipos. No permite inferir presupuesto ni voluntad de compra de software por parte de los proveedores.

## 2. Dolor operativo que parecía prometedor

El flujo de alquiler de activos serializados tiene complejidad real:

1. Identificar cada equipo físico y su estado.
2. Conocer disponibilidad durante un período, no sólo en una fecha.
3. Registrar entrega e instalación en domicilio.
4. Evitar considerar disponible un equipo que todavía no fue devuelto.
5. Registrar devoluciones parciales, daños, faltantes y atrasos.
6. Vincular equipos con pacientes, prestadores, instituciones, órdenes y períodos de alquiler.
7. Coordinar mantenimiento preventivo, reparación, limpieza y liberación para un nuevo uso.
8. Conciliar alquileres, extensiones, reemplazos, cobros y documentación.

Las páginas de operadores describen entrega, instalación, seguimiento, soporte y mantenimiento. Seamed publica preguntas frecuentes sobre fallas, pagos y devolución. Son señales de complejidad del servicio, pero **no prueban** que los operadores gestionen estos procesos con planillas ni que sufran errores frecuentes.

## 3. Competencia directa: hallazgo que descarta la hipótesis genérica

### FLAP Alquileres — competidor argentino con página específica para equipamiento médico

FLAP publica una página dedicada a software para alquiler de equipamiento médico. Sus ejemplos incluyen concentradores de oxígeno, camas hospitalarias, aspiradores y monitores.

Funciones publicadas:
- Disponibilidad de cada unidad por rango de fechas.
- Identificación individual de equipos.
- Reservas, entregas y devoluciones.
- Control de devolución efectiva: el equipo no vuelve a figurar disponible sólo porque venció la fecha prevista.
- Devoluciones parciales.
- Registro de daños, faltantes, demoras y garantías pendientes.
- Clientes, estados y cobros asociados al alquiler.
- Página pública de alquileres y reservas, según plan/configuración.

**Alcance declarado:** FLAP aclara que no reemplaza controles técnicos, mantenimiento, trazabilidad sanitaria ni certificaciones regulatorias. Esto delimita una posible brecha, pero no la valida como problema comprador.

Fuentes:
- Página específica para equipamiento médico: https://flap.com.ar/alquileres/equipamiento-medico
- Plataforma general de alquileres: https://flap.com.ar/alquileres
- Planes de FLAP Alquileres: https://flap.com.ar/precios/alquileres

La página de precios de Alquileres indica **precio a consultar** y propone demostración. No se encontró un precio público verificable del módulo médico. No se debe asumir cantidad de clientes, ventas o adopción.

### Suites internacionales DME/HME

La categoría internacional DME/HME está desarrollada. Entre las ofertas identificadas:

- **Brightree:** plataforma amplia para proveedores HME/DME, con flujos de inventario, facturación y operaciones.
- **NikoHealth:** publica facturación, intake, inventario, alquileres, entregas y seguimiento serializado.
- **WellSky CareTend / Bonafide:** soluciones de operación y facturación para proveedores de equipamiento médico domiciliario.
- **ARM Software:** gestión y visibilidad de alquileres y cumplimiento DME.
- **RUX Software:** seguimiento serializado y procesos de sanitización.
- **Wynne Systems / RentalResult:** gestión de activos y operaciones de alquiler.
- **Rentablez:** publica disponibilidad por fechas, reservas, depósitos, alquileres mensuales, entregas/retiros, reemplazo de equipos y facturación recurrente.

Fuentes de referencia:
- Comparativa de software de alquiler médico: https://reservety.com/guides/rental-business/medical-equipment-rental-software.html
- TrackDME, seguimiento de salida, devolución y reacondicionamiento: https://www.trackdme.com/medical-equipment-rental-software
- Rentablez, flujos de alquiler médico: https://rentablez.com/medical-equipment/
- Comparativa de software DME billing: https://www.onemedbilling.com/blog-details/best-dme-medical-billing-software

Las comparativas de terceros pueden tener sesgo comercial y no sustituyen pruebas de producto. Se usan para constatar que existe una categoría de oferta, no para atribuir cuota de mercado ni adopción argentina.

## 4. Brechas residuales que merecerían investigación, pero no alcanzan un GO

### A. Mantenimiento, limpieza y liberación técnica entre pacientes

FLAP declara expresamente que no cubre mantenimiento ni trazabilidad sanitaria. Podría existir un flujo específico para inspección, sanitización, reparación, calibración y liberación antes de volver a alquilar.

**Por qué no alcanza:** no se encontraron testimonios independientes de operadores argentinos que describan fallas recurrentes, costos, auditorías fallidas, pérdidas de activos o disposición a pagar por resolverlo. Los proveedores internacionales ya anuncian funciones relacionadas con mantenimiento y sanitización.

### B. Conciliación de alquileres con obras sociales, prepagas y hospitales

La relación entre equipo, paciente, indicación, autorización, período efectivamente prestado, extensión, reemplazo y factura podría generar discrepancias administrativas.

**Por qué no alcanza:** no se encontró evidencia pública suficiente de errores recurrentes atribuibles a la falta de software, ni de una brecha que no esté cubierta por sistemas de gestión de prestaciones o soluciones DME/HME.

### C. Operación argentina: autorizaciones, documentación y facturación

Una capa local podría integrar documentación de pacientes, órdenes médicas, autorizaciones, facturación electrónica y seguimiento de prestadores.

**Por qué no alcanza:** la existencia de particularidades locales no prueba una oportunidad. No se verificó que FLAP u otros sistemas sean incapaces de adaptarse, ni que exista presupuesto específico para una solución alternativa.

## 5. Matriz de decisión

| Criterio | Evidencia encontrada | Evaluación |
|---|---|---|
| Compradores/operadores identificables | Labelec, Soporte Vital, ATEMED, RESPIRAR, Seamed, Casa Libra, Oxy Net | Sí |
| Demanda real por el servicio | Operadores activos y compras públicas de alquiler | Sí, para alquiler; no para software |
| Dolor operativo plausible | Activos serializados, entregas, devoluciones, mantenimiento, pacientes y facturación | Plausible, no validado como dolor no resuelto |
| Competencia específica argentina | FLAP publica solución dedicada a equipamiento médico | Fuerte |
| Competencia DME/HME internacional | Brightree, NikoHealth, WellSky, ARM, RUX, entre otras | Fuerte |
| Precio público del competidor local | FLAP Alquileres: precio a consultar | No disponible |
| Evidencia independiente de insatisfacción | No se halló evidencia suficiente y localizada | No |
| Compromisos de piloto o pago | Ninguno | No |
| Brecha pagable verificable | Ninguna demostrada | No |

## 6. Decisión final

**NO-GO** para construir otro sistema generalista de alquiler de equipamiento médico domiciliario.

No alcanza con ofrecer:
- inventario por equipo,
- disponibilidad por fechas,
- reservas,
- entregas y devoluciones,
- registro de daños/faltantes,
- clientes y cobros.

FLAP ya comunica esos flujos para equipamiento médico desde Argentina, y la categoría internacional DME/HME cubre necesidades aún más profundas.

Las brechas de mantenimiento/sanitización y conciliación con financiadores son hipótesis para futuras investigaciones, no una autorización para desarrollar un producto. Sólo deberían reabrirse si aparece evidencia directa y repetida de compradores que hoy no puedan resolverlas con las herramientas disponibles, junto con presupuesto o compromiso de piloto.

## 7. Límites de esta ronda

- Investigación secundaria basada en páginas públicas, documentación comercial, boletines oficiales y comparativas de software.
- No se entrevistó ni contactó a operadores, hospitales, obras sociales ni proveedores.
- No se probaron las plataformas ni se verificaron sus funcionalidades mediante cuentas de usuario.
- No se verificaron ventas, cantidad de clientes, retención ni satisfacción de FLAP o de los competidores internacionales.
- Los importes de licitaciones son pagos por alquiler de equipos, no presupuesto de software.
- No se estimaron TAM, MRR, ROI, ahorros ni disposición a pagar.
- No se construyó ni se propone construir un MVP.

## Fuentes principales

1. Labelec Ingeniería — https://labelec.com.ar/alquileres
2. Soporte Vital — https://soportevital.com.ar/solicitud-de-alquiler/
3. ATEMED — https://atemed.com.ar/
4. RESPIRAR — https://www.respirar.com.ar/contacto-quienes-somos/
5. Seamed — https://www.seamed.com.ar/alquier
6. FLAP Alquileres para equipamiento médico — https://flap.com.ar/alquileres/equipamiento-medico
7. FLAP Alquileres, planes — https://flap.com.ar/precios/alquileres
8. TrackDME — https://www.trackdme.com/medical-equipment-rental-software
9. Rentablez — https://rentablez.com/medical-equipment/
10. Boletín Oficial GCBA, adjudicación 2026 — https://documentosboletinoficial.buenosaires.gob.ar/publico/ck_LIC-LPU-ADJU-MSGC-HGADS-0019-26-7340.pdf
11. Boletín Oficial GCBA, preadjudicación 2025 — https://documentosboletinoficial.buenosaires.gob.ar/publico/ck_LIC-LPU-PREADJUDICACION-MSGC-HGADS-0814-25-7145.pdf
