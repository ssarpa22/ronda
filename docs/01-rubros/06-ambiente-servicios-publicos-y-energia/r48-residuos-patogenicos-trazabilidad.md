# R48 — operadores de residuos patogénicos y peligrosos

**Fecha:** 2026-11-29  
**Pregunta:** ¿los generadores, transportistas y plantas de tratamiento de residuos patogénicos en Argentina tienen una brecha digital recurrente y desatendida en manifiestos, cadena de custodia, logística, certificados y documentación de cumplimiento?

## Veredicto

**NO-GO para una plataforma generalista de manifiestos, trazabilidad y gestión documental de residuos patogénicos.**

La necesidad documental es real y legalmente exigida. Sin embargo, en la provincia de Buenos Aires existe un sistema público de manifiestos electrónicos que ya permite emitir, validar, rechazar, aprobar y cerrar manifiestos; generar certificados de tratamiento; buscar manifiestos/certificados; y cargar manifiestos patogénicos por lotes. A nivel nacional, SIMEL ofrece el manifiesto electrónico para residuos peligrosos sujetos a la Ley 24.051. Además, aparecen soluciones privadas de operadores/gestores con portales de generadores, logística y trazabilidad.

La oportunidad no supera el umbral: no se encontró evidencia independiente de que los sistemas oficiales y privados fallen en un flujo específico, de que exista un conjunto de compradores insatisfechos o de que haya presupuesto para reemplazarlos. La complejidad jurisdiccional es una característica del mercado, pero no prueba por sí sola una brecha comercial.

## Evidencia de compradores y demanda real

Las contrataciones públicas demuestran que hospitales y municipios compran regularmente servicios de recolección, transporte, tratamiento y disposición final. No prueban demanda de software.

- **Hospital Garrahan — Licitación Pública 93/2026:** contratación integral de recolección, transporte, tratamiento y disposición final de residuos patogénicos Y1, bajo normativa nacional y de CABA. Publicada el 29/10/2026.  
  https://www.boletinoficial.gob.ar/detalleAviso/tercera/2419744/20261029
- **Municipalidad de San Isidro — Licitación Pública 34/2026:** servicio de recolección, transporte, tratamiento, provisión de insumos y disposición final de residuos patogénicos, especiales y solventes; presupuesto oficial publicado de ARS 2.953.680.000. Apertura 16/11/2026. El monto corresponde al servicio contratado, no a tecnología.  
  https://www.sanisidro.gob.ar/tramites-y-servicios/licitaci%C3%B3n-p%C3%BAblica-n%C2%BA-34-0
- **Hospital Posadas — Licitación 85/2025:** el aviso de adjudicación publicado en febrero de 2026 identifica a ENVAIR0 S.A. como adjudicataria de un renglón por ARS 366.000.000 para retiro, transporte y disposición final de residuos patogénicos tratados. Es compra del servicio, no de software.  
  https://www.boletinoficial.gob.ar/detalleAviso/tercera/2407825/20260218
- **SENASA — Licitación 0010/2026:** contratación de recolección, transporte, tratamiento y disposición final de residuos patológicos.  
  https://www.boletinoficial.gob.ar/detalleAviso/tercera/2416482/20260825
- **Municipalidad de Azul — Licitación Pública 6/2026:** servicio para hospitales municipales y unidades sanitarias dependientes, por el período julio-diciembre de 2026.  
  https://indicadores.ar/contrataciones/llamados/aviso/secretaria-de-salud-licitacion-publica-n-6-2026-798b71

## Obligación normativa y sistemas públicos existentes

### Nación: SIMEL

La Ley 24.051 establece que la naturaleza y cantidad de los residuos, su origen, transferencias entre generador, transportista y planta, y los procesos de tratamiento/eliminación deben documentarse mediante manifiesto (arts. 12 y 13). El régimen se aplica según su ámbito jurisdiccional; no debe suponerse que reemplaza los regímenes provinciales para todo residuo patogénico.

El sistema oficial **SIMEL** permite asentar generación, operación y transporte de residuos peligrosos dentro del territorio nacional y crear un manifiesto electrónico obligatorio con un único reporte. El documento cubre clasificación, cantidad, origen, transferencias y tratamiento/disposición final.

Fuentes:
- Ley 24.051 actualizada: https://www.argentina.gob.ar/normativa/nacional/450/actualizacion
- Descripción oficial de SIMEL: https://www.argentina.gob.ar/jefatura/turismo-y-ambiente/ambiente/evaluacion-y-control-ambiental/residuos-peligrosos
- Portal SIMEL: https://simel.ambiente.gob.ar/manifiestos/

### Provincia de Buenos Aires: Manifiestos Electrónicos

La documentación oficial provincial describe una aplicación de **Manifiestos Electrónicos** para residuos especiales, no especiales y patogénicos. El catálogo de Software Público de la Provincia enumera funciones:
- Generar manifiestos electrónicos.
- Validar, rechazar, aprobar y cerrar manifiestos.
- Emitir certificados de tratamiento y certificados de disposición/operación para categorías alcanzadas.
- Buscar manifiestos por número y recuperar origen, destino, residuo, transportista y operador.
- Buscar certificados por número.
- Crear manifiestos patogénicos por lotes y generar certificados por lotes.
- Comprar valores/créditos para manifiestos y certificados.

El instructivo provincial 2026 explica la carga por lotes: el transportista envía un archivo de texto con los manifiestos; el sistema procesa registros y devuelve número de manifiesto o código de error. Luego el transportista imprime los manifiestos generados correctamente.

Fuentes:
- Catálogo oficial de Software Público GBA: https://softwarepublico.gba.gob.ar/catalogo-de-software-provincial
- Instructivo de Manifiesto Electrónico de Residuos 2026: https://www.ambiente.gba.gob.ar/sites/default/files/instructivos/instructivos_2026/Manifiesto_Electronico_Residuos_2026.pdf
- Resolución 85/2012: uso obligatorio de manifiestos de transporte de residuos patogénicos: https://normas.gba.gob.ar/ar-b/resolucion/2012/85/195346
- Resolución 553/2019: conservación por diez años de documentos alcanzados: https://normas.gba.gob.ar/ar-b/resolucion/2019/553/207805
- Dirección de Residuos Patogénicos GBA: https://mapadelestado.gba.gob.ar/organismos/2346

Esto es un hallazgo determinante: el flujo central que parecía una posible oportunidad —manifiesto, trazabilidad documental y certificado— ya tiene infraestructura pública digital en la provincia de Buenos Aires. Un producto privado tendría que resolver una capa adicional demostrable, no duplicar el sistema.

## Competencia y soluciones privadas observadas

| Proveedor / solución | Capacidades publicadas | Precio público |
|---|---|---|
| SERPA / Flowcore | Manual de aplicación web para generadores: historial de generación, manifiestos de recolección y disposición final, cancelación de visitas, perfiles y SLA. El manual está asociado a SERPA SRL y fechado en 2019. | No encontrado |
| INERTECH | Servicio integral de gestión segura de residuos patológicos; recolección, trazabilidad desde retiro a disposición final, tratamiento certificado y alta de generadores. Se presenta como operador/gestor, no como SaaS neutral. | No encontrado |
| GESTIONAR | Gestoría ambiental: categoriza residuos, selecciona transportistas y operadores habilitados, coordina retiros periódicos, gestiona manifiestos, verifica habilitaciones y archiva certificados de tratamiento/disposición. | Servicio a cotizar |
| Sistema Manifiestos Electrónicos GBA | Plataforma oficial para manifiestos, certificados, aprobaciones, búsquedas y lotes de patogénicos. | Compra de valores/créditos; no es SaaS privado |
| SIMEL Nación | Plataforma oficial de manifiesto electrónico para residuos peligrosos bajo régimen nacional. | No se identificó tarifa de software |

Fuentes:
- Manual SERPA / Flowcore: https://www.serpa.com.ar/assets/files/SERPA_Manual_APP.pdf
- INERTECH: https://inertech.com.ar/
- GESTIONAR: https://www.gestionar.com.ar/servicios/otros-tramites/transporte-residuos
- GBA: https://softwarepublico.gba.gob.ar/catalogo-de-software-provincial
- SIMEL: https://simel.ambiente.gob.ar/manifiestos/

Los sitios y manuales son evidencia de funcionalidades declaradas, no de calidad, cantidad de clientes, adopción ni resultados independientes.

## Oferta y estructura del sector en Provincia de Buenos Aires

Los registros públicos provinciales permiten identificar transportistas y operadores habilitados. En el listado de transportistas aparecen, entre otros, DESLER, ECO SUR, ECOLOGÍSTICA GREEN LIFE, ECONORBA, ECOURBANA, GALE SERVICIOS, HÁBITAT ECOLÓGICO, HIMA GESTIÓN AMBIENTAL, LAMCEF, MD SERVICIOS, MEDAM, ORO AMBIENTAL GROUP, PELCO, PUNTO RES, SISTEMAS AMBIENTALES, SOMA, TRANSPORTES PATOLÓGICOS y WASTE TREATMENT. El listado de operadores identifica plantas y tecnologías de tratamiento.

Fuentes:
- Registro de transportistas patogénicos GBA: https://sistemas.ambiente.gba.gob.ar/intra/TRANSPORTISTA/ConsultaWebP.php
- Registro de operadores patogénicos GBA: https://sistemas.opds.gba.gov.ar/intra/Operadores/ConsultaWebPato.php

Son registros administrativos y no deben interpretarse como censo completo del mercado argentino, cantidad de clientes, facturación ni disposición a pagar.

## Brechas examinadas

### 1. Manifiestos y cadena de custodia
La ley exige documentar el traspaso y el tratamiento. GBA ya dispone de manifiestos electrónicos con validación/cierre, certificados y cargas por lote; SIMEL cubre residuos peligrosos bajo el régimen nacional.

**Conclusión:** NO-GO para un producto que replique manifiestos o certificados.

### 2. Coordinación de retiros, SLA y experiencia del generador
SERPA/Flowcore publica una app para consultar historial, manifiestos, disposición final, cancelación de visitas y SLA. INERTECH publica trazabilidad y servicio de recolección. GESTIONAR coordina retiros y conserva documentación.

**Conclusión:** existe oferta privada. No se encontraron reseñas independientes, reclamos repetidos o compradores que demuestren una brecha persistente.

### 3. Interoperabilidad entre jurisdicciones
La existencia de SIMEL nacional y sistemas provinciales muestra pluralidad regulatoria. Pero no se encontró documentación de integraciones imposibles, doble carga con impacto medido o un conjunto de operadores que pagaría por una capa neutral.

**Conclusión:** hipótesis no validada.

### 4. Auditoría de pesaje, contenedores, diferencias y certificados tardíos
La normativa y los manifiestos contemplan cantidades, contenedores, actores, fechas y firmas. No se encontraron casos independientes de diferencias sistemáticas, certificados faltantes o disputas que las soluciones actuales no resuelvan.

**Conclusión:** problema plausible, evidencia comercial insuficiente.

## Señales de precio y disposición a pagar

- San Isidro publicó un presupuesto de ARS 2.953.680.000 para el servicio integral de residuos patogénicos y otros residuos. No es presupuesto de software.
- El aviso del Hospital Posadas registró una adjudicación por ARS 366.000.000 para un renglón del servicio de residuos tratados. No es una compra tecnológica.
- Los sistemas públicos provinciales y SIMEL no se presentan como SaaS privados con tarifa comparable.
- SERPA/Flowcore, INERTECH y GESTIONAR no publican precios verificables de software.
- No se encontraron contratos, pilotos pagos ni testimonios verificables de compradores que estén buscando reemplazar los sistemas oficiales o privados.

## Decisión

**NO-GO** para:
- SaaS generalista de residuos patogénicos/peligrosos.
- Emisión/archivo de manifiestos y certificados.
- Portal genérico de generadores.
- Coordinación básica de retiros y SLA.
- Trazabilidad documental genérica entre generador, transportista y planta.

**No se descarta todo el sector.** Solo se descarta esta formulación generalista con la evidencia disponible. Para reabrir, debería aparecer una brecha concreta y repetida —por ejemplo, conciliación de pesajes, contenedores o diferencias entre generador, transportista y planta— demostrada por compradores que ya usan las plataformas oficiales y privadas, con impacto medible y presupuesto o compromiso de piloto pago.

## Límites de la investigación

Investigación secundaria de fuentes públicas. Las licitaciones prueban compras del servicio de residuos, no compras de software. Los montos son importes de contratos de servicio y no deben atribuirse a tecnología. Las funciones de SERPA/Flowcore, INERTECH y GESTIONAR son declaraciones propias; no se verificó adopción, calidad ni ventas. Los registros de GBA no son un censo nacional. La aplicabilidad de SIMEL depende del ámbito de la Ley 24.051 y no debe confundirse con los regímenes provinciales. No se realizaron entrevistas, contactos comerciales, pruebas, pilotos ni ventas. No se estimaron TAM, MRR, ROI, ahorros ni disposición a pagar.
