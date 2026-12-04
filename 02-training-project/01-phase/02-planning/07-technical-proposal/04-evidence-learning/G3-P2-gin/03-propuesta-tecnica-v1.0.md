# B3 · Propuesta Técnica Documentada (v1.0) — Gestión Neiva (GIN / TiendApp)

**Producto:** G3-P2 · Propuesta técnica y validación  
**Versión:** `v1.0` *(línea base presentada a contraparte)* · **Fecha:** `2026-12-03`  
**Autor (GitHub):** `@Tomasberserk` · **Ficha:** `3413974`  
**Escenario:** **Variante A** (`60` usuarios totales · `15` concurrentes pico · `1` sede · `99,0 %` disp. · tope Año 1 `\$45.000.000 COP` con IVA).

---

## 1. Resumen Ejecutivo

La presente propuesta técnica y comercial ofrece la implementación llave en mano del sistema **Gestión Neiva (`GIN` / TiendApp)**: una solución web responsiva (SPA/PWA) con backend API REST en **Python 3.12 / FastAPI** y base de datos relacional **PostgreSQL 16**, orientada a modernizar el control de inventario, la prevención de pérdidas por vencimiento de perecederos (`≤ 15 días`) y el punto de venta rápido (`≤ 15 s` por transacción) en tiendas de barrio.

Para el escenario **Variante A** (`60` usuarios nominales, `15` concurrentes, `1` sede y disponibilidad mensual `≥ 99,0 %`), la inversión total del **Año 1** asciende a **\$43.743.768 COP (IVA 19 % incluido)** —cumpliendo el tope presupuestal de `\$45.000.000` con una holgura de `\$1.256.232`— e incluye software completo (`RF-01` a `RF-10`), estación física POS con lector óptico 1D/2D, alojamiento cloud DigitalOcean con respaldos diarios cifrados, capacitación, garantía correctiva de 6 meses y soporte operativo. El plazo total de ejecución es de **12 semanas (58 días hábiles en ruta crítica)**.

---

## 2. Entendimiento de la Necesidad

De acuerdo con el análisis de requisitos consolidado en Guía 1 ([`G1-P2/07-informe-analisis-y-trazabilidad.md`](../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-gin/07-informe-analisis-y-trazabilidad.md)) y la encuesta de validación con tenderos (`08-week/TiendApp_Encuesta_Validacion (1).docx`), el comercio minorista enfrenta cuatro problemas críticos:
1. **Descuadre constante entre caja e inventario:** el registro manual en cuaderno provoca quiebres de stock imprevistos y falta de visibilidad de ganancias reales.
2. **Pérdida de capital en productos perecederos:** ausencia de alertas oportunas antes de la fecha de vencimiento de lotes de lácteos, granos y panadería.
3. **Lentitud en mostrador:** búsqueda manual de precios en horas pico y errores en cálculo de cambio.
4. **Riesgo de control de acceso:** falta de separación de permisos entre el propietario (*Tendero*) y los operadores de caja (*Cajeros*).

---

## 3. Alcance (Inclusiones, Exclusiones y Supuestos)

### 3.1 Inclusiones (10 Requisitos Funcionales y 5 No Funcionales)
- **Software completo GIN:** Autenticación multi-tienda y RBAC (`RF-07`), CRUD de productos y categorías (`RF-01`, `RF-02`), lectura de código de barras EAN-13/EAN-8/UPC-A/QR (`RF-03`), búsqueda en `< 500 ms` hasta `10 000` productos (`RF-04`, `RNF-05`), punto de venta POS con cobro polimórfico Efectivo/Transferencia (`RF-08`), descuento atómico de inventario y lotes FEFO (`RF-05`), alertas automáticas de stock mínimo y vencimiento `≤ 15 días` mediante Temporizador Diario 06:00 (`RF-06`, `RF-09`), y cierre diario de caja exportable (`RF-10`).
- **Infraestructura y Hardware:** Aprovisionamiento VPS DigitalOcean + S3 (`FT-HW-01`), entrega e instalación de 1 estación de cómputo POS + 1 lector óptico 1D/2D (`FT-HW-02`), capacitación (6 h) y 6 meses de garantía correctiva.

### 3.2 Exclusiones Explícitas
- No incluye conexión de internet física ni acometidas eléctricas del local comercial.
- No incluye pasarela bancaria de datáfono físico ni facturación electrónica ante la DIAN (fuera del alcance del MVP definido en G1).
- No incluye licenciamiento de software ofimático propietario ni soporte técnico sobre equipos ajenos al kit entregado.

### 3.3 Supuestos
- Escenario **Variante A** (`60` usuarios, `15` concurrentes, `1` sede, `99,0 %` mensual, tope `\$45.000.000`), TRM fija `\$4.000 COP/USD` e IVA `19 %` aplicado al final sobre el precio con contingencia.
- El cliente designa un punto de contacto con disponibilidad periódica (reuniones breves por sprint de 15–30 min) para validar entregas y suministrar el listado inicial de productos.

---

## 4. Solución Propuesta y Arquitectura de Despliegue

GIN se implementa bajo una **Arquitectura en 3 Capas (Monolito Modular)** sin saltos de capa, reutilizada y ajustada desde [`G2-P1-gin/05-vista-despliegue.drawio`](../../06-architecture/04-evidence-learning/G2-P1-gin/05-vista-despliegue.drawio) para reflejar el aprovisionamiento en DigitalOcean (`FT-HW-01`) y la estación POS de 1 sede (`FT-HW-02`):

- **Fuente editable:** [`03-diagrama-despliegue-gin.drawio`](./03-diagrama-despliegue-gin.drawio)
- **Imagen exportada:** [`03-diagrama-despliegue-gin.png`](./03-diagrama-despliegue-gin.png)

![Arquitectura y Vista de Despliegue GIN — Variante A](./03-diagrama-despliegue-gin.png)

- **Capa 1 · Presentación (`Nodo Cliente`):** WebApp SPA/PWA (React 19 + Vite + `@zxing/browser`) ejecutada en la estación POS y celulares autorizados; tráfico exclusivamente por **HTTPS :443 (TLS 1.3)**.
- **Capa 2 · Lógica de Negocio (`Nginx :443 → FastAPI :8000`):** Proxy inverso con terminación TLS y *rate-limiting*, middleware JWT con aislamiento multi-tienda (`HTTP 403`), `FachadaPOS` (patrón Facade), `IEstrategiaPago` (patrón Strategy: `PagoEfectivo` y `PagoTransferencia`) y proceso programado `cron-alertas-06h`.
- **Capa 3 · Datos y Continuidad (`PostgreSQL 16 :5432` sin IP pública + `Spaces S3 :443`):** 10 tablas en 3FN (`74` columnas, `16` FK con `ON DELETE`, `25` `CHECK`), transacciones ACID y respaldo cifrado diario AES-256 (`02:00 a. m.`) replicado externamente.

---

## 5. Especificaciones Técnicas y Referente Normativo

Todas las especificaciones técnicas medibles, referentes legales vigentes y cálculos de capacidad se remiten al **Producto 1 (`G3-P1-gin`)**:
- Plantilla propia (14 campos, ISO/IEC/IEEE 29148:2018 e ISO/IEC 25010:2023): [`../G3-P1-gin/01-formato-ficha-tecnica.md`](../G3-P1-gin/01-formato-ficha-tecnica.md)
- 4 Fichas técnicas diligenciadas sin marcas obligatorias (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`): [`../G3-P1-gin/02-fichas-tecnicas-diligenciadas.md`](../G3-P1-gin/02-fichas-tecnicas-diligenciadas.md)
- 5 Referentes legales oficiales (`Ley 1581/2012 + Decreto 1074/2015`, `Ley 23/1982`, `Decisión 351/1993`, `ISO/IEC 25010:2023`, `Ley 1273/2009`): [`../G3-P1-gin/03-referente-tecnico-normatividad.md`](../G3-P1-gin/03-referente-tecnico-normatividad.md)
- Licenciamiento (8 componentes, 10 dependencias reales, alerta `LGPL-3.0`) y capacidad (7 parámetros): [`../G3-P1-gin/04-dimensionamiento-licencias.md`](../G3-P1-gin/04-dimensionamiento-licencias.md) y [`05-estimacion-condiciones-tecnicas.md`](../G3-P1-gin/05-estimacion-condiciones-tecnicas.md).

---

## 6. Metodología, Cronograma EDT (12 Tareas) y Ruta Crítica Calculada

Se ejecuta bajo **Scrum** en iteraciones de 2 semanas con 3 hitos verificables de aceptación. A continuación se presenta la **EDT de 12 tareas** con cálculo CPM (*Critical Path Method*):

| ID | Tarea EDT | Duración (días háb.) | Predecesoras | ES | EF | LS | LF | Holgura (`LS−ES`) | ¿Ruta Crítica? |
| :-: | :--- | :---: | :---: | :-: | :-: | :-: | :-: | :---: | :---: |
| **T1** | Acta de inicio, refinamiento final y provisión VPS/CI-CD | 4 | — | 0 | 4 | 0 | 4 | **0 d** | **SÍ** |
| **T2** | Despliegue esquema PostgreSQL 16 (10 tablas) y Auth/RBAC | 8 | `T1` | 4 | 12 | 4 | 12 | **0 d** | **SÍ** |
| **T3** | Módulo Catálogo de Productos, Categorías y Escáner 1D/2D | 10 | `T2` | 12 | 22 | 12 | 22 | **0 d** | **SÍ** |
| **T4** | Módulo Lotes Perecederos y Cron Diario 06:00 (`RF-09`) | 7 | `T2` | 12 | 19 | 15 | 22 | 3 d | No |
| **T5** | Módulo POS, `FachadaPOS` y `Strategy` Cobros (`RF-05/08`) | 12 | `T3` | 22 | 34 | 22 | 34 | **0 d** | **SÍ** |
| **T6** | Motor de Alertas y Cierre Diario de Caja (`RF-06/10`) | 8 | `T3, T4` | 22 | 30 | 26 | 34 | 4 d | No |
| **T7** | Compra, entrega y alistamiento Hardware POS (`FT-HW-02`) | 6 | `T1` | 4 | 10 | 40 | 46 | 36 d | No |
| **T8** | Integración, Pruebas E2E, Carga (15+ conc.) y OWASP | 9 | `T5, T6` | 34 | 43 | 34 | 43 | **0 d** | **SÍ** |
| **T9** | Paso a Producción (Docker, Nginx TLS 1.3, Backups S3) | 5 | `T7, T8` | 43 | 48 | 43 | 48 | **0 d** | **SÍ** |
| **T10** | Carga inicial de catálogo del tendero y verificación en sitio | 4 | `T9` | 48 | 52 | 48 | 52 | **0 d** | **SÍ** |
| **T11** | Capacitación a Tendero/Cajeros y entrega de manuales | 3 | `T10` | 52 | 55 | 52 | 55 | **0 d** | **SÍ** |
| **T12** | Estabilización pos-lanzamiento y Acta de Recibo Final | 3 | `T11` | 55 | 58 | 55 | 58 | **0 d** | **SÍ** |

- **Ruta Crítica Calculada:** `T1 → T2 → T3 → T5 → T8 → T9 → T10 → T11 → T12` = **58 días hábiles (~12 semanas)**.
- **Hitos clave:** **H1 (Día 12 / Sem. 3):** BD y Seguridad validadas · **H2 (Día 43 / Sem. 9):** Piloto UAT aprobado · **H3 (Día 58 / Sem. 12):** Producción y entrega definitiva.

---

## 7. Equipo de Trabajo y Roles

| Rol en el proyecto | Responsabilidades principales | Dedicación |
| :--- | :--- | :---: |
| **Líder Técnico / Arquitecto (`@Tomasberserk`)** | Arquitectura 3 capas, diseño BD, módulo POS (`FachadaPOS`/`Strategy`), seguridad OWASP, despliegue y negociación técnica. | 100 % |
| **Desarrollador Full-Stack (Rol Dev-1)** | Módulos de Catálogo, Categorías, Lotes/Cron, Frontend PWA y lector `@zxing/browser`. | 100 % |
| **Analista QA / Implementador (Rol QA-1)** | Pruebas E2E Playwright, pruebas de carga Locust, pruebas mensuales de restauración, manuales y capacitación al tendero. | 50 % |

---

## 8. Costos, Presupuesto y Condiciones de Pago

El desglose completo con fórmulas vivas se entrega en [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) y [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md), 100 % consistente con `G3-P1/A6` y `B1`:

| Rubro | Año 1 (COP) | Horizonte 36 Meses (COP) |
| :--- | :---: | :---: |
| Subtotal Base (6 rubros SW, HW, Nube, Licencias, Soporte) | \$30.244.333 | \$53.028.333 |
| + Reserva de Contingencia (`R1`–`R5` = `7,0 %` del subtotal) | \$2.104.000 | \$2.104.000 |
| **= Costo Total con Contingencia (sin IVA)** | **\$32.348.333** | **\$55.132.333** |
| + Utilidad Comercial (Margen `12 %` sobre precio: `Costo / 0,88`) | \$4.411.136 | \$7.518.045 |
| **= Precio de Venta antes de IVA** | **\$36.759.469** | **\$62.650.378** |
| + IVA Colombia (`19 %` al final — Anexo D) | \$6.984.299 | \$11.903.572 |
| **= PRECIO TOTAL DE LA OFERTA (CON IVA)** | **\$43.743.768** | **\$74.553.950** |

- **Cumplimiento de tope Variante A (`\$45.000.000`):** Cumple con holgura de `\$1.256.232`.
- **Forma de pago:** 30 % a la firma del acta de inicio (`\$13.123.130`), 40 % a la aprobación del Hito 2 UAT (`\$17.497.507`), y 30 % al Acta de Recibo Final en producción (`\$13.123.131`).

---

## 9. Matriz de Riesgos y Reserva de Contingencia (6 Riesgos)

| N.º | Riesgo | Causa | Prob. | Impacto (COP) | Valor Esperado | ¿Cubre Reserva? | Respuesta | Responsable |
| :-: | :--- | :--- | :-: | :---: | :---: | :-: | :--- | :--- |
| **R1** | Retraso en carga inicial de catálogo | Falta de listado digital limpio | 30 % | \$2.200.000 | **\$660.000** | Sí | Mitigar (plantilla CSV asistida) | Rol QA-1 |
| **R2** | Alza de TRM > `\$4.000` COP/USD | Volatilidad cambiaria en cloud | 35 % | \$900.000 | **\$315.000** | Sí | Aceptar con reserva cambiaria | `@Tomasberserk` |
| **R3** | Fallo de hardware POS o lector | Uso intensivo o falla eléctrica | 20 % | \$2.480.000 | **\$496.000** | Sí | Transferir (garantía 12m + móvil) | Rol QA-1 |
| **R4** | Ajuste menor en cierre de caja | Requisito contable en UAT | 25 % | \$2.400.000 | **\$600.000** | Sí | Mitigar (control de cambios) | `@Tomasberserk` |
| **R5** | Migración `psycopg2` (`LGPL-3.0`) | Eventual entrega *on-premise* | 15 % | \$220.000 | **\$33.000** | Sí | Mitigar (plan `psycopg 3` 4 h) | Rol Dev-1 |
| **R6** | Caída prolongada de VPS (`> 7,2 h`) | Incidente centro de datos | 10 % | \$3.000.000 | \$300.000 | No | Transferir/Mitigar (SLA 99,99 % + S3) | `@Tomasberserk` |
| | **RESERVA DE CONTINGENCIA (R1–R5)** | | | | **\$2.104.000** | **7,0 %** | *(Dentro del rango 5 %–15 %)* | |

---

## 10. Garantías, Soporte y Niveles de Servicio (ANS)

- **Garantía de software:** 6 meses calendario sobre defectos de funcionamiento imputables al código sin costo adicional.
- **Garantía de hardware:** 12 meses directo con fabricante/distribuidor autorizado en Colombia (`Ktronix` / distribuidor POS).
- **Métricas ANS base:** Disponibilidad mensual `≥ 99,0 %`, tiempo de respuesta búsqueda `≤ 500 ms`, `RPO ≤ 24 h`, `RTO ≤ 30 min` y atención de incidentes críticos en `≤ 4 h` hábiles (detallado en `B6`).

---

## 11. Condiciones Comerciales y Propiedad Intelectual

- Al amparo de la **Ley 23 de 1982** y el **Art. 23 de la Decisión Andina 351 de 1993**, el proveedor conserva los derechos patrimoniales del código fuente de GIN (registrado ante la DNDA) y otorga al cliente una **licencia comercial no exclusiva e intransferible de uso para 1 sede (hasta 60 usuarios)**.
- La propiedad de todos los datos operativos (productos, ventas, lotes y cierres) pertenece **100 % al cliente**, con derecho a exportación íntegra en SQL/CSV/XLSX al finalizar el servicio.
- Confidencialidad recíproca y estricto cumplimiento de **Ley 1581 de 2012 / Decreto 1074 de 2015**.

---

## 12. Vigencia de la Oferta y Anexos

- **Vigencia de la oferta:** **30 días calendario** contados a partir del `2026-12-03` (válida hasta el `2027-01-02`).
- **Anexos vinculados:**
  - Anexo 1: Especificaciones Técnicas completas ([`../G3-P1-gin/`](../G3-P1-gin/))
  - Anexo 2: Comparativo de Proveedores y TCO 36m ([`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md))
  - Anexo 3: Presupuesto con Fórmulas Vivas ([`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx))
  - Anexo 4: Presentación Ejecutiva de Negociación ([`04-presentacion-contraparte.pptx`](./04-presentacion-contraparte.pptx))
