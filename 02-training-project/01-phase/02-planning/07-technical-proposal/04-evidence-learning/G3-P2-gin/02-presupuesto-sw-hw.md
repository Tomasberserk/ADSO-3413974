# B2 · Presupuesto Integral de Software y Hardware (Horizonte 36 Meses) — GIN (TiendApp)

**Producto:** G3-P2 · Propuesta técnica y validación  
**Autor (GitHub):** `@Tomasberserk` · **Fecha:** `2026-12-03`  
**Hoja de cálculo con fórmulas vivas (sin errores):** [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx)  
**Escenario:** **Variante A** (`60` usuarios totales, `15` concurrentes, `1` sede, `99,0 %` disp., tope Año 1 `\$45.000.000 COP` con IVA, TRM `\$4.000 COP/USD`, IVA `19 %` al final según Anexo D).

---

## 1. Convenciones de Cálculo Aplicadas (Anexo D)

1. **Moneda e impuesto:** Todos los rubros base se expresan en **COP sin IVA**; el **IVA del 19 %** se liquida únicamente al final sobre el precio de venta con contingencia (`Subtotal Base → + Contingencia → Margen → + IVA 19 %`).
2. **Coherencia exacta con `G3-P1/A6` y `B1`:** El Subtotal Base del Año 1 (`\$30.244.333`) coincide al peso con la estimación preliminar de Producto 1 ([`../G3-P1-gin/06-estimacion-economica-preliminar.xlsx`](../G3-P1-gin/06-estimacion-economica-preliminar.xlsx)), y los rubros de Hardware (`P-04`) y Nube (`P-05`) se vinculan dinámicamente por fórmula a la hoja `B1_Comparativo_TCO` (en Años 2–3 `P-04` incorpora además `\$240.000` de mantenimiento preventivo físico definido en el TCO de `B1`).
3. **Contingencia fundamentada en riesgos (`SUMIF`):** La categoría 6 equivale exactamente a la suma de los valores esperados (`Probabilidad × Impacto`) de los 5 riesgos cubiertos con reserva (`R1`–`R5`) en la hoja `Parametros_y_Riesgos` = **\$2.104.000** (`7,0 %` del subtotal, dentro de la franja recomendada `5 %–15 %`).
4. **Margen sobre precio de venta (no recargo simple):** Se declara un **margen del `12 %` sobre el precio de venta**, calculado como `Precio sin IVA = Costo con Contingencia / (1 − 0,12)`, lo cual equivale a un recargo del `13,64 %` sobre el costo.

---

## 2. Presupuesto Detallado (6 Categorías, SW/HW Separados y Trazabilidad a Nodos)

| ID | Rubro Presupuestal | Categoría | SW / HW | Dir. / Indir. | Único / Rec. | Nodo / Componente del Diagrama (`03-diagrama-despliegue-gin.drawio`) | Año 1 (COP) | Años 2–3 (COP) | Total 36 Meses (COP) |
| :-: | :--- | :--- | :-: | :-: | :-: | :--- | :---: | :---: | :---: |
| **P-01** | Desarrollo Ingeniería SW (`319 h` PERT: Auth, Catálogo, Lotes, Escáner, POS, Alertas, QA, Despliegue) | 1. Talento Humano | Software | Directo | Único | Nodo Aplicación (`FastAPI`) + WebApp PWA + Nodo BD | \$19.338.333 | \$0 | \$19.338.333 |
| **P-02** | Licencias Desarrollo y Diseño (`Figma Pro` 6m + `GitHub Team` CI/CD) | 2. Licencias | Software | Indirecto | Recurrente | Transversal (`DevOps / Diseño UI`) | \$936.000 | \$384.000 | \$1.320.000 |
| **P-03** | Licencia OS Estación POS Mostrador (OEM legal 1 sede) | 2. Licencias | Software | Directo | Único | Nodo Cliente (Mostrador POS) | \$450.000 | \$0 | \$450.000 |
| **P-04** | Estación de Cómputo Mostrador POS + Lector Óptico 1D/2D (`Kit Ktronix + ML`) | 3. Hardware | Hardware | Directo | Único | Nodo Cliente (Mostrador POS) | \$2.480.000 | \$240.000 | \$2.720.000 |
| **P-05** | Infraestructura Nube DigitalOcean (`Droplet 4GB/80GB + Backups + Spaces S3`) + Dominio `.co` | 4. Nube y Operación | Infraestructura | Directo | Recurrente | Nodo Proxy `Nginx` + Nodo Aplicación + Nodo BD + Respaldo `S3` | \$1.830.000 | \$3.660.000 | \$5.490.000 |
| **P-06** | Gastos Indirectos de Operación (internet pruebas, energía y administración) | 4. Nube y Operación | Servicio | Indirecto | Recurrente | *Excluido de nodo técnico (gasto administrativo del proyecto)* | \$1.800.000 | \$3.600.000 | \$5.400.000 |
| **P-07** | Gestión, Manuales y Capacitación a Tenderos/Cajeros (`26 h` PERT) | 5. Capacitación y Soporte | Software | Indirecto | Único | Nodo Cliente (Adopción usuarios finales) | \$1.430.000 | \$660.000 | \$2.090.000 |
| **P-08** | Soporte Técnico Operativo y Pruebas Mensuales de Restauración (`36 h` A1 + `124 h/año` A2–A3) | 5. Capacitación y Soporte | Software | Directo | Recurrente | Nodo Base de Datos + Nodo Aplicación (ANS `99,0 %`) | \$1.980.000 | \$14.240.000 | \$16.220.000 |
| **SUB-1** | **SUBTOTAL BASE DEL PROYECTO (SIN CONTINGENCIA NI IVA)** | — | — | — | — | *Coincide exacto con `G3-P1/A6` Año 1* | **\$30.244.333** | **\$22.784.000** | **\$53.028.333** |
| **P-09** | Reserva de Contingencia (`=SUMIF` de riesgos `R1`–`R5`, `7,0 %` del subtotal) | 6. Contingencia | Transversal | Indirecto | Único | Transversal (cubre `R1`–`R5` en todos los nodos) | \$2.104.000 | \$0 | \$2.104.000 |
| **SUB-2** | **COSTO TOTAL CON CONTINGENCIA (SIN IVA)** | — | — | — | — | — | **\$32.348.333** | **\$22.784.000** | **\$55.132.333** |
| **MARG** | Utilidad Comercial (Margen `12 %` sobre precio: `Costo / (1 − 0,12) − Costo`) | — | — | — | — | *Equivale a recargo `13,64 %` sobre costo* | \$4.411.136 | \$3.106.909 | \$7.518.045 |
| **PV-0** | **PRECIO DE VENTA ANTES DE IVA** | — | — | — | — | — | **\$36.759.469** | **\$25.890.909** | **\$62.650.378** |
| **IVA** | IVA Colombia (`19 %` al final — Anexo D) | — | — | — | — | — | \$6.984.299 | \$4.919.273 | \$11.903.572 |
| **TOTAL** | **PRECIO TOTAL DE LA OFERTA (CON IVA)** | — | — | — | — | **CUMPLE TOPE VARIANTE A (`≤ \$45.000.000`) · Holgura `\$1.256.232`** | **\$43.743.768** | **\$30.810.182** | **\$74.553.950** |

---

## 3. Control de Separación (SW vs. HW, Directo vs. Indirecto, Único vs. Recurrente)

Valores calculados por `SUMIF` sobre el Subtotal Base sin IVA (`\$30.244.333` Año 1 / `\$53.028.333` 36 meses):

| Dimensión de Control | Año 1 (COP) | % Año 1 | 36 Meses (COP) | Verificación |
| :--- | :---: | :-: | :---: | :--- |
| **Software** (Desarrollo, Licencias, Capacitación y Soporte) | \$24.134.333 | `79,8 %` | \$39.418.333 | SW separado de HW |
| **Hardware** (Estación POS + Lector 1D/2D) | \$2.480.000 | `8,2 %` | \$2.720.000 | HW separado de SW |
| **Infraestructura Nube y Servicios Operativos** | \$3.630.000 | `12,0 %` | \$10.890.000 | Nube + operación |
| **Costos Directos** | \$26.078.333 | `86,2 %` | \$44.218.333 | Directo trazable a producto |
| **Costos Indirectos** *(contingencia `\$2.104.000` se controla aparte en `P-09`)* | \$4.166.000 | `13,8 %` | \$8.810.000 | Administración / DevOps / adopción |
| **Costos Únicos (CAPEX)** | \$23.698.333 | `78,4 %` | \$24.598.333 | Inversión inicial |
| **Costos Recurrentes (OPEX)** | \$6.546.000 | `21,6 %` | \$28.430.000 | Operación y continuidad 36m |
