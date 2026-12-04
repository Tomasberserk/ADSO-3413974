# G3 · Propuesta técnica · README de entrega — Producto 1 (`G3-P1-gin`)

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | **P1 · Especificaciones técnicas** |
| Usuario de GitHub del autor | `@Tomasberserk` |
| Ficha | `3413974` |
| Variante del escenario asignada (A, B, C o D) | **Variante A** *(60 usuarios totales · 15 concurrentes · 1 sede · 99,0 % disp. · tope Año 1 \$45.000.000 — parametrizada en Excel)* |
| Caso de estudio (nombre del proyecto de mi fork) | Gestión Neiva (`GIN`) / TiendApp — Sistema de Inventario Inteligente y Punto de Venta (POS) |
| Fecha de la última actualización | `2026-12-03` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Fichas técnicas (`A2`) y condiciones técnicas (`A5`) | [`03-execute/04-week/02-optional-activity/SRS_TiendApp_v3.xlsx`](../../../../../../03-execute/04-week/02-optional-activity/SRS_TiendApp_v3.xlsx) y [`03-execute/14-week/02-optional-activity/Normativa_Proyecto_Inventario_Inteligente.docx`](../../../../../../03-execute/14-week/02-optional-activity/Normativa_Proyecto_Inventario_Inteligente.docx) | Tomé los `RF-01`–`RF-10` y metas `RNF-01`–`RNF-05` (`< 500 ms`, `10 000` productos, `< 15 s` venta, aislamiento `403`) y los convertí en 4 fichas medibles neutras sin marcas y 7 parámetros con fórmula. |
| Arquitectura base y despliegue para `FT-SW-02` y `FT-HW-01` | [`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-gin/05-vista-despliegue.md`](../../../../02-planning/06-architecture/04-evidence-learning/G2-P1-gin/05-vista-despliegue.md) y [`G2-P2-gin/schema_gin.sql`](../../../../02-planning/06-architecture/04-evidence-learning/G2-P2-gin/schema_gin.sql) | Reutilicé la topología de nodos (`Cliente`, `Nginx`, `FastAPI`, `PostgreSQL`, `S3`) y las 10 tablas / 74 columnas para dimensionar el VPS, el RDBMS y los respaldos RPO/RTO. |
| Inventario real de dependencias (`A4`) | Repositorio del proyecto `GESTION_INVENTARIO_INTELIGENTE` (`requirements.txt` y `frontend/package.json`) | Extraje 10 dependencias reales con versiones exactas y audité sus licencias (`MIT`, `Apache-2.0`, `BSD-3` y alerta `LGPL-3.0` en `psycopg2-binary`). |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: **El formato propio de ficha técnica (`A1`), el referente técnico legal vigente (`A3`), el dimensionamiento formal de licencias (`A4`) y la hoja de estimación económica con PERT (`A6`) se construyeron desde cero para esta guía.**

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| **A1. Formato de ficha técnica** | Diseñé una plantilla propia de **14 campos** basada en `ISO/IEC/IEEE 29148:2018` e `ISO/IEC 25010:2023`, con subtabla obligatoria de valor, unidad y método de verificación. | Cumple C1 (≥ 12 campos, estándar citado y usado en todas las fichas). |
| **A2. Fichas técnicas (4)** | Diligencié `FT-SW-01` (GIN), `FT-SW-02` (RDBMS), `FT-HW-01` (VPS+S3) y `FT-HW-02` (Estación POS + Lector 1D/2D) con 7–8 características medibles cada una y 0 marcas exigidas. | Cumple C2 (2 software + 2 hardware/infraestructura, ≥ 6 atributos medibles, neutralidad tecnológica y valores de Variante A). |
| **A3. Referente técnico legal** | Construí tabla verificada de **5 normas** (Ley 1581/2012 + Decreto 1074/2015, Ley 23/1982, Decisión Andina 351/1993, ISO/IEC 25010:2023 y Ley 1273/2009) separándola explícitamente de la normativa interna de Semana 14. | Cumple C3 (4 referentes obligatorios + 1 pertinente, vigencia verificada en fuente oficial con fecha `2026-12-01`). |
| **A4. Dimensionamiento de licencias** | Dimensioné 8 componentes con fórmulas desde Variante A, inventarié 10 dependencias reales (alertando `LGPL-3.0` en `psycopg2-binary`) y justifiqué la licencia comercial propietaria + registro DNDA para GIN. | Cumple C4 (≥ 6 componentes, ≥ 5 dependencias, obligaciones y licencia propia justificada). |
| **A5. Condiciones técnicas** | Calculé 7 parámetros (usuarios, almacenamiento Año 1/Año 3, ancho de banda, disponibilidad 99,0 %, latencias, RPO ≤ 24 h y RTO ≤ 30 min) con fórmulas explícitas. | Cumple C5 (≥ 5 parámetros coherentes con las fichas A2 y Variante A). |
| **A6. Estimación económica preliminar** | Construí libro Excel con 4 hojas y **fórmulas vivas** (0 errores): 11 ítems PERT 3 puntos, 12 y 36 meses, directos/indirectos, únicos/recurrentes, rango ±15 % y validación automática contra el tope de \$45.000.000. | Cumple C6 (fórmulas vivas, ≥ 8 ítems esfuerzo, 12 y 36 meses, supuestos y exclusiones). |

## 4. Enlaces a los entregables

### Solo Producto 1

- [x] A1. Formato de ficha técnica: [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 fichas): [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md)
- [x] A3. Referente técnico (5 referentes con fecha y enlace oficial): [`03-referente-tecnico-normatividad.md`](./03-referente-tecnico-normatividad.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [`04-dimensionamiento-licencias.md`](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (7 parámetros con fórmula): [`05-estimacion-condiciones-tecnicas.md`](./05-estimacion-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (Excel con fórmulas + resumen): [`06-estimacion-economica-preliminar.xlsx`](./06-estimacion-economica-preliminar.xlsx) · [`06-estimacion-economica-preliminar.md`](./06-estimacion-economica-preliminar.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | **4 fichas** / **7 a 8 por ficha** *(mín. 4 / 6)* |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | **5 referentes** / **Sí** *(incluye Ley 1273/2009 adicional)* |
| [P1] Componentes de licencias / dependencias inventariadas | **8 componentes** / **10 dependencias** *(mín. 6 / 5)* |
| Mis hojas de cálculo usan fórmulas | **Sí** *(recalculado en Excel: 0 errores de fórmula)* |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-02` | Diseño de plantilla `A1` (14 campos), diligenciamiento de 4 fichas `A2` (Variante A) y referente legal oficial `A3` (5 normas separadas de normativa interna). | [`5d3a460`](https://github.com/Tomasberserk/ADSO-3413974/commit/5d3a460) · [`24a529c`](https://github.com/Tomasberserk/ADSO-3413974/commit/24a529c) |
| `2026-12-03` | Dimensionamiento de licencias e inventario real `A4` (8 componentes, 10 dependencias con alerta `LGPL-3.0`), estimación de capacidad/RPO/RTO `A5`, libro Excel con fórmulas PERT `A6` y cierre de `README.md`. | [`89f8cd1`](https://github.com/Tomasberserk/ADSO-3413974/commit/89f8cd1) · [`6b50259`](https://github.com/Tomasberserk/ADSO-3413974/commit/6b50259) · commit de cierre `A6 + README` |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Función Pública — Ley 1581 de 2012 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981`) | `2026-12-01` | Verificar vigencia y exigencias de Hábeas Data para `A3`. |
| SIC — Protección de Datos / Decreto 1074 de 2015 (`https://www.sic.gov.co/manejo-de-informacion-personal`) | `2026-12-01` | Verificar compilación reglamentaria del tratamiento de datos personales (`A3`). |
| Función Pública — Ley 23 de 1982 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431`) | `2026-12-01` | Verificar marco de derechos de autor en Colombia (`A3` y `A4`). |
| Comunidad Andina — Decisión 351 de 1993 (`https://www.comunidadandina.org/DocOficialesFiles/dec/DEC351.pdf`) | `2026-12-01` | Verificar Art. 23 sobre protección de programas de ordenador (`A3` y `A4`). |
| ISO — ISO/IEC 25010:2023 (`https://www.iso.org/standard/78176.html`) | `2026-12-01` | Estándar técnico de calidad de producto software para `A1`, `A2` y `A3`. |
| Función Pública — Ley 1273 de 2009 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492`) | `2026-12-01` | Quinto referente pertinente sobre delitos informáticos (`A3`). |
| DNDA — Registro de Soporte Lógico (`https://derechodeautor.gov.co/es/registro-de-obras`) | `2026-12-01` | Validar registro declarativo del software propio GIN (`A3` y `A4`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente de IA (Antigravity / Gemini) | Apoyo en estructuración de fichas técnicas (`A1`–`A2`), verificación de tablas de licenciamiento (`A4`), cálculos de capacidad (`A5`) y generación de fórmulas en Excel (`A6`). | `A1` a `A6` y `README.md` | Verifiqué la vigencia de las 5 normas en fuentes oficiales (`2026-12-01`), extraje las 10 dependencias reales desde `requirements.txt` y `package.json`, comprobé la alerta `LGPL-3.0`, recalculé el Excel en Microsoft Excel verificando 0 errores de fórmula y revisé que el total Año 1 (\$35.990.757) cumpla el tope de Variante A (\$45.000.000). |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el insumo base SRS del año fue del equipo TiendApp/GIN; las especificaciones técnicas, licenciamiento, cálculos y hoja de costos de esta entrega son individuales.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@Tomasberserk` · Fecha: `2026-12-03`
