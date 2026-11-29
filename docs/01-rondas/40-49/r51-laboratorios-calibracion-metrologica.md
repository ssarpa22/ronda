# R51 — software para laboratorios de calibración metrológica

**Fecha:** 2026-11-29  
**Segmento:** laboratorios argentinos que prestan servicios de calibración de instrumentos a terceros o realizan calibraciones internas bajo sistemas de calidad; foco en laboratorios pequeños y medianos con alcance ISO/IEC 17025.

## Pregunta

¿Existe una brecha comercial repetida y pagable en la gestión de órdenes, captura de lecturas, cálculo de incertidumbre, patrones, trazabilidad, revisión técnica y emisión de certificados? ¿Podría un producto localizado para Argentina competir contra sistemas especializados internacionales y herramientas de código abierto?

## 1. Compradores y evidencia de actividad

Los compradores potenciales no son todas las empresas que poseen instrumentos: son laboratorios que ejecutan calibraciones y deben demostrar competencia técnica, trazabilidad y control de registros. Entre los ejemplos públicos argentinos aparecen:

- **CNEA / LCIM:** ofrece calibración acreditada y no acreditada de balanzas, calibres, micrómetros, relojes comparadores y equipos de temperatura; declara operar desde 2007 y contar con acreditación OAA LC 037 desde 2013. [Fuente](https://www.argentina.gob.ar/cnea/cac/laboratorios-e-instalaciones/calibraci%C3%B3n-de-instrumentos).
- **CIPEM:** declara estar acreditado bajo ISO/IEC 17025 por el OAA desde 2010 y calibrar centenares de máquinas de ensayo e instrumentos al año. [Fuente](https://www.cipem.com.ar/servicio-de-calibracion).
- **WIKA Argentina:** publica servicios de calibración en laboratorio e in situ y declara reconocimiento OAA bajo ISO/IEC 17025. [Fuente](https://www.wika.com/es-ar/servicio_calibracion.WIKA).
- **Testo Argentina:** publica su laboratorio de calibración reconocido por OAA, registro 007. [Fuente](https://www.testo.com/es-AR/servicio/Calibraciones).
- **FAdeA:** describe un laboratorio de calibraciones para la industria aeronáutica, con servicios acreditados y no acreditados. [Fuente](https://www.fadeasa.com.ar/es/servicios/).

El OAA mantiene un buscador público de entidades acreditadas. La página de búsqueda muestra 336 resultados totales de distintos esquemas y tipos; ese total **no** representa laboratorios de calibración y no se usa como tamaño de mercado. [Registro OAA](https://www.oaa.org.ar/publico/entidades-acreditadas/busqueda).

El Plan Nacional de Calidad publicó una referencia histórica de 25 laboratorios de calibración acreditados por OAA y 46 laboratorios de calibración de la entonces Red SAC. No es un conteo vigente ni debe sumarse como censo actual. En enero de 2026, el Gobierno informó un nuevo proceso de incorporación/reconocimiento de laboratorios luego de la disolución de la Red SAC del INTI, señalando que 58 laboratorios se habían sumado al sistema; la nota no permite atribuir los 58 exclusivamente a calibración. [Plan Nacional de Calidad](https://www.argentina.gob.ar/sites/default/files/plan_nacional_de_calidad_web.pdf) · [Comunicado 06/01/2026](https://www.argentina.gob.ar/noticias/el-organismo-argentino-de-acreditacion-ya-sumo-a-58-laboratorios-para-impulsar-las).

El INTI describía la Red SAC como una red federal de laboratorios de empresas, universidades, organismos públicos e institutos que prestaban servicios internos y/o externos bajo ISO/IEC 17025 o IEC 17034, con trazabilidad a patrones nacionales. [Requisitos de proveedores SAC, revisión febrero 2024](https://www.inti.gob.ar/assets/uploads/files/sac/criterios-documentales/RQ-SAC-02-Requisitos-proveedor-de-servicios-de-medicion.pdf).

**Lectura:** existe una categoría profesional y regulada, con compradores identificables. La cantidad de compradores argentinos potenciales parece acotada frente a verticales de software horizontal; las fuentes consultadas no permiten calcular un censo actual fiable de laboratorios de calibración ni su gasto en software.

## 2. Problemas operativos que el software debe resolver

Los flujos técnicamente relevantes son:

1. Alta de clientes, instrumentos, rangos, magnitudes y órdenes de trabajo.
2. Asignación de métodos, procedimientos, técnicos y patrones de referencia.
3. Captura de lecturas por punto, condiciones ambientales y resultados «as found / as left».
4. Cálculo y documentación de incertidumbre de medición, incluyendo componentes tipo A/B y cobertura.
5. Control de validez de patrones y cadena de trazabilidad.
6. Revisión técnica, aprobación, firma y control de versiones de certificados.
7. Competencia del personal, no conformidades, acciones correctivas y ensayos de aptitud.
8. Programación, cotizaciones, visitas in situ, entrega y recordatorios de recalibración.

Estos requisitos describen el trabajo técnico y la oferta de los proveedores, no constituyen por sí mismos evidencia de que los laboratorios estén insatisfechos con sus herramientas actuales. No se encontraron testimonios independientes suficientes que cuantifiquen horas perdidas, errores, certificados demorados o rechazos de auditoría atribuibles a software.

## 3. Competencia y sustitutos

### Axiospec

[Axiospec](https://axiospec.com/) ofrece gestión cloud de calibraciones y gages para fabricantes, talleres y laboratorios. Publica plan gratuito para 50 instrumentos y precios de USD 59/mes (500 instrumentos), USD 129 (1.500), USD 229 (10.000) y USD 399 (ilimitado), con usuarios ilimitados. Declara cubrir ISO/IEC 17025, certificados PDF, firmas, historial inviolable, patrones, incertidumbre, operación multi-sede, API en planes superiores y captura móvil offline. También ofrece migración gratuita desde planillas, GAGEtrak y GAGEpack. Son precios y capacidades publicados por el proveedor, no ventas verificadas. [Precios y funcionalidades](https://axiospec.com/).

### Calibra Fácil

[Calibra Fácil](https://github.com/CalibraFacil/calibrafacil) es un proyecto de código abierto MIT, en portugués, orientado a laboratorios ISO/IEC 17025 y talleres autorizados de metrología legal. Publica flujo de calibración, motor de incertidumbre GUM, certificados PDF, firmas ICP-Brasil, trazabilidad, calidad, portal de clientes, órdenes, cotizaciones, integración Conta Azul y aplicación de escritorio offline. El repositorio declara que comenzó como SaaS comercial usado por laboratorios acreditados brasileños y luego pasó a mantenimiento comunitario; esto es una declaración del proyecto, no una verificación independiente. El propio proyecto aclara que cada laboratorio debe validar el software para su uso. [Repositorio y funcionalidades](https://github.com/CalibraFacil/calibrafacil).

### Calibix

[Calibix](https://calibix.in/) ofrece gestión de laboratorios de calibración y ensayo: consultas, órdenes, recepción de instrumentos, lecturas, incertidumbre, revisión de certificados, despacho y facturación. Declara haber sido desarrollado junto a Regal Caltech, laboratorio acreditado NABL de India. Es una oferta internacional y no se verificó presencia comercial argentina.

### Otras herramientas

El mercado incluye GAGEtrak, IndySoft, Fluke MET/CAL / MET/TEAM, Beamex CMX, GageList, Calibration Control, Qualer y módulos de calidad/activos como QT9. Sus coberturas y modelos de precio varían; varias venden mediante cotización. [Comparativa de software de calibración](https://softwareconnect.com/roundups/best-calibration-management-software/) · [Comparativa de precios 2026](https://calibracore.com/calibration-software-pricing).

### Sustitutos internos

Planillas, formularios, documentos y plantillas de certificados pueden cubrir parte de la operación, especialmente en laboratorios pequeños o con pocas órdenes. No se halló evidencia directa para estimar cuántos laboratorios argentinos siguen operando de esa manera, cuánto les cuesta ni por qué no migran.

## 4. Brechas examinadas

| Hipótesis de brecha | Resultado de la investigación |
|---|---|
| Interfaz y soporte en español | Axiospec ofrece español; la competencia internacional reduce esta brecha. |
| Localización argentina (OAA, trazabilidad nacional, documentos y facturación) | Podría requerir adaptación, pero no se verificó que los proveedores actuales fallen en estos puntos ni que los laboratorios paguen por una alternativa local. |
| Cálculo de incertidumbre y métodos específicos | Ya aparece en Calibra Fácil, Calibix, Axiospec y herramientas consolidadas. |
| Trabajo offline y captura en campo | Axiospec y Calibra Fácil publican operación offline. |
| Certificados, firma, QR y portal de clientes | Cubiertos por varias ofertas. |
| Transición desde la Red SAC y cambios institucionales 2026 | Hay un cambio institucional documentado, pero no evidencia de que genere una necesidad de software concreta, urgente y presupuestada. |
| Integración entre sistemas heredados y equipos de medición | Posible oportunidad técnica, sin casos repetidos ni compradores identificados en las fuentes revisadas. |

## 5. Veredicto

**NO-GO para un SaaS generalista de gestión de laboratorios de calibración metrológica en Argentina.**

Razones:

- El segmento comprador argentino identificable es especializado y probablemente limitado; las fuentes disponibles no permiten demostrar escala comercial suficiente.
- Los flujos centrales —órdenes, lecturas, incertidumbre, patrones, trazabilidad, certificados, firmas, portal y offline— ya están cubiertos por productos específicos.
- Axiospec ofrece una alternativa cloud con interfaz en español, plan gratuito y precios públicos relativamente accesibles, reduciendo la hipótesis de una oportunidad basada solamente en localización o precio.
- Calibra Fácil demuestra que existe incluso una alternativa abierta con cobertura técnica profunda, aunque su mantenimiento comunitario y la validación requerida implican riesgos para el usuario.
- No se encontró evidencia independiente de un dolor repetido no resuelto, impacto económico, presupuesto, compromiso de piloto ni disposición a pagar por un nuevo proveedor argentino.

No se descarta toda oportunidad dentro de metrología. Solo se descarta, con la evidencia actual, construir otro sistema generalista de laboratorio o un simple gestor de vencimientos/certificados.

## 6. Qué evidencia podría reabrirla

Solo tendría sentido reabrir una hipótesis mucho más estrecha si aparecieran varios laboratorios independientes que documenten el mismo problema, por ejemplo:

- integración concreta entre instrumentos/equipos de medición y sistemas de registro;
- migración verificable desde software heredado que pierda trazabilidad o historial;
- una exigencia local específica que las soluciones existentes no puedan satisfacer;
- un flujo técnico de magnitud determinada que no esté cubierto por los motores de incertidumbre/métodos disponibles.

Para cambiar el veredicto se necesitarían al menos cinco laboratorios con el mismo dolor, tres pilotos con datos reales y dos compromisos de pago, siguiendo los gates generales del repositorio. Ninguno de esos hitos se realizó en esta ronda.

## 7. Límites y fuentes

Investigación secundaria realizada con fuentes públicas consultadas el 29/11/2026. No hubo entrevistas, contactos comerciales, pruebas funcionales, pilotos, clientes ni pagos. Los precios, funcionalidades, clientes y resultados publicados por proveedores son declaraciones comerciales salvo que se indique otra cosa. Las compras de servicios de calibración, la acreditación y la existencia de laboratorios no prueban demanda de software. No se estimaron TAM, MRR, ROI, ahorros ni pérdidas evitables.

Fuentes principales:
- [OAA — entidades acreditadas](https://oaa.org.ar/publico/entidades-acreditadas)
- [OAA — buscador](https://www.oaa.org.ar/publico/entidades-acreditadas/busqueda)
- [INTI — requisitos SAC, febrero 2024](https://www.inti.gob.ar/assets/uploads/files/sac/criterios-documentales/RQ-SAC-02-Requisitos-proveedor-de-servicios-de-medicion.pdf)
- [Argentina.gob.ar — nuevo marco de reconocimiento de laboratorios, 06/01/2026](https://www.argentina.gob.ar/noticias/el-organismo-argentino-de-acreditacion-ya-sumo-a-58-laboratorios-para-impulsar-las)
- [CNEA — laboratorio LCIM](https://www.argentina.gob.ar/cnea/cac/laboratorios-e-instalaciones/calibraci%C3%B3n-de-instrumentos)
- [CIPEM — calibración ISO 17025](https://www.cipem.com.ar/servicio-de-calibracion)
- [WIKA Argentina — calibración](https://www.wika.com/es-ar/servicio_calibracion.WIKA)
- [Axiospec](https://axiospec.com/)
- [Calibra Fácil](https://github.com/CalibraFacil/calibrafacil)
- [Calibix](https://calibix.in/)
- [SoftwareConnect — comparativa](https://softwareconnect.com/roundups/best-calibration-management-software/)
