# A6 · Estimación Preliminar de Condiciones Económicas — GIN (TiendApp)

**Producto:** G3-P1 · Especificaciones técnicas  
**Autor (GitHub):** `@Tomasberserk`  
**Libro de cálculo con fórmulas vivas:** [`06-estimacion-economica-preliminar.xlsx`](./06-estimacion-economica-preliminar.xlsx) *(4 hojas: `Parametros_Variante`, `Esfuerzo_Talento`, `Licencias_Infra`, `Resumen_12_36_Meses` — verificado con 0 errores de fórmula)*.  
**Método de estimación de esfuerzo declarado:** **Horas por Módulo (*Bottom-Up*) con técnica PERT de 3 puntos** (`Horas = (Optimista + 4 × Más Probable + Pesimista) / 6`) sobre **11 ítems de esfuerzo** (mínimo exigido: 8).  
**Escenario:** **Variante A** (tope Año 1: `\$45.000.000 COP` con IVA · TRM `\$4.000 COP/USD` · IVA `19 %` al final).

---

## 1. Resumen Económico Consolidado (12 y 36 Meses — Valores en COP)

| Rubro / Concepto | Año 1 (12 meses) | % Año 1 | Horizonte 36 meses |
| :--- | :---: | :---: | :---: |
| 1. Talento Humano (`381,0 h` PERT en 11 ítems + soporte A2–A3) | \$22.748.333 | 75,2 % | \$37.648.333 |
| 2. Licencias de Software y Herramientas (`A4`: Figma, GitHub, OEM) | \$1.386.000 | 4,6 % | \$1.770.000 |
| 3. Infraestructura Nube, Backups S3 y Dominio `.co` (`FT-HW-01`) | \$1.830.000 | 6,1 % | \$5.490.000 |
| 4. Hardware de Mostrador (`FT-HW-02`: Estación POS + Lector 1D/2D) | \$2.480.000 | 8,2 % | \$2.480.000 |
| 5. Gastos Indirectos de Operación (internet pruebas, energía, admón.) | \$1.800.000 | 6,0 % | \$5.400.000 |
| **SUBTOTAL ESTIMADO (SIN IVA)** | **\$30.244.333** | **100,0 %** | **\$52.788.333** |
| IVA Estimado (`19 %` sobre subtotal — Anexo D) | \$5.746.423 | — | \$10.029.783 |
| **TOTAL PRELIMINAR (CON IVA)** | **\$35.990.757** | **80,0 % del tope** | **\$62.818.117** |

> **Verificación contra tope Variante A (`\$45.000.000`):** **CUMPLE TOPE** con una holgura de `\$9.009.243 COP` (20,0 %), lo cual permite absorber la reserva de contingencia por riesgos y el margen comercial en el presupuesto definitivo `B2` del Producto 2.

---

## 2. Clasificación de Costos (Sin IVA) y Rango de Error (`±15 %`)

| Clasificación | Año 1 (COP) | % Subtotal | 36 Meses (COP) |
| :--- | :---: | :---: | :---: |
| **Costos Directos** | \$26.311.667 | 87,0 % | \$44.031.667 |
| **Costos Indirectos** | \$3.932.667 | 13,0 % | \$8.756.667 |
| **Costos Únicos (CAPEX / Implementación)** | \$24.058.333 | 79,5 % | \$24.058.333 |
| **Costos Recurrentes (OPEX / Operación)** | \$6.186.000 | 20,5 % | \$28.730.000 |

- **Rango de error preliminar (`±15 %`) sobre Total Año 1 con IVA:**
  - Escenario Optimista (`-15 %`): **\$30.592.143 COP**
  - Escenario Base: **\$35.990.757 COP**
  - Escenario Pesimista (`+15 %`): **\$41.389.370 COP** *(sigue cumpliendo el tope de \$45.000.000)*

---

## 3. Supuestos y Exclusiones Declaradas
- **Supuestos:** Escenario Variante A (60 usuarios, 15 concurrentes, 1 sede, tope \$45.000.000 Año 1), TRM fija `\$4.000 COP/USD`, tarifas hora mercado regional (`\$55.000` Dev / `\$65.000` Líder QA), y contingencia/margen reservados para el presupuesto formal `B2`.
- **Exclusiones:** No incluye acometida eléctrica ni plan de internet físico del local de la tienda, ni integración de datáfono bancario o facturación electrónica DIAN (fuera del alcance del MVP definido en G1).
