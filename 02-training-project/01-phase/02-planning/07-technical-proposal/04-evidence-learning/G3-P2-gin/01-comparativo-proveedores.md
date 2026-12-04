# B1 · Análisis Comparativo de Proveedores y TCO a 36 Meses — GIN (TiendApp)

**Producto:** G3-P2 · Propuesta técnica y validación  
**Autor (GitHub):** `@Tomasberserk`  
**Fecha de consulta de precios y enlaces:** `2026-12-03`  
**Hoja de cálculo con fórmulas vivas:** [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) *(hoja `B1_Comparativo_TCO`)*  
**Escenario:** **Variante A** (`60` usuarios, `15` concurrentes, `1` sede, `99,0 %` disp., TRM `\$4.000 COP/USD`, valores sin IVA).

---

## 1. Categoría 1 · Infraestructura Cloud VPS + Almacenamiento S3 (`FT-HW-01`)

Todas las alternativas se normalizaron contra la misma ficha [`FT-HW-01`](../G3-P1-gin/02-fichas-tecnicas-diligenciadas.md) (`≥ 2 vCPU`, `≥ 4 GB RAM`, `≥ 80 GB SSD/NVMe`, `≥ 1 TB/mes`, `SLA ≥ 99,5 %`, `50 GB` backups externos).

### 1.1 Alternativas Reales Consultadas (3 Proveedores)

| Alternativa | Plan evaluado | Especificación normalizada | Costo mensual (sin IVA) | Fuente oficial y fecha de consulta |
| :--- | :--- | :--- | :---: | :--- |
| **1. DigitalOcean *(Recomendada)*** | Basic Droplet + Backups + Spaces S3 | `2 vCPU`, `4 GB RAM`, `80 GB SSD`, `4 TB` transf., SLA `99,99 %` | `USD $36,25` (`\$145.000 COP`) | [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets) (`2026-12-03`) |
| **2. AWS Lightsail *(Mejor descartada)*** | Linux Bundle 4 GB + S3/Snapshots | `2 vCPU`, `4 GB RAM`, `80 GB SSD`, `4 TB` transf., SLA `99,99 %` | `USD $38,50` (`\$154.000 COP`) | [aws.amazon.com/lightsail/pricing](https://aws.amazon.com/lightsail/pricing/) (`2026-12-03`) |
| **3. Hetzner Cloud US *(Descartada)*** | CPX21 Región Ashburn EE. UU. + Backups | `3 vCPU`, `4 GB RAM`, `80 GB NVMe`, SLA `99,9 %` | `USD $42,99` (`\$171.960 COP`) | [hetzner.com/cloud](https://www.hetzner.com/cloud/) (`2026-12-03`) |

### 1.2 Matriz Ponderada (5 Criterios = 100 %) y TCO a 36 Meses

| Criterio de evaluación | Peso | DigitalOcean | Pond. DO | AWS Lightsail | Pond. AWS | Hetzner US | Pond. Hetz |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Costo TCO a 36 meses | `30 %` | 95 | 28,50 | 88 | 26,40 | 78 | 23,40 |
| 2. Cumplimiento técnico y SLA (`≥ 99,5 %`) | `25 %` | 95 | 23,75 | 95 | 23,75 | 85 | 21,25 |
| 3. Latencia y desempeño hacia Neiva (US-East) | `20 %` | 92 | 18,40 | 94 | 18,80 | 88 | 17,60 |
| 4. Soporte y documentación para equipo PYME | `15 %` | 95 | 14,25 | 82 | 12,30 | 78 | 11,70 |
| 5. Facilidad operativa y facturación predecible | `10 %` | 96 | 9,60 | 80 | 8,00 | 82 | 8,20 |
| **TOTAL PONDERADO** | **100 %** | — | **94,50** | — | **89,25** | — | **82,15** |

| Rubro TCO 36 Meses (Cat. 1) | DigitalOcean *(Recomendada)* | AWS Lightsail *(Mejor descartada)* | Diferencia |
| :--- | :---: | :---: | :---: |
| Infraestructura VPS + Backups S3 (`36 meses`) | \$5.220.000 | \$5.544.000 | +\$324.000 |
| Dominio `.co` (`3 años × $90.000`) | \$270.000 | \$270.000 | \$0 |
| Sobrecosto de configuración IAM / redes adicionales | \$0 | \$220.000 | +\$220.000 |
| **TCO TOTAL 36 MESES (SIN IVA)** | **\$5.490.000** | **\$6.034.000** | **+\$544.000 (+9,9 %)** |

**Recomendación Cat. 1:** Se selecciona **DigitalOcean** (`94,50 pts`, TCO 36m `\$5.490.000`). **AWS Lightsail** se descarta porque, aunque iguala el SLA (`99,99 %`), resulta `\$544.000` más costosa en 36 meses y exige mayor carga operativa IAM; **Hetzner US** se descarta porque su tarifa en región EE. UU. (necesaria para baja latencia a Colombia) es la más alta (`\$6,46 M` en 36m).

---

## 2. Categoría 2 · Hardware Mostrador POS + Lector 1D/2D (`FT-HW-02`)

Evaluación normalizada contra [`FT-HW-02`](../G3-P1-gin/02-fichas-tecnicas-diligenciadas.md) (`≥ 4 núcleos`, `≥ 8 GB RAM`, `≥ 256 GB SSD`, pantalla `≥ 14"`, lector óptico USB 1D/2D `≥ 100 lecturas/s`, garantía `≥ 12 meses`).

### 2.1 Alternativas Reales Consultadas (3 Proveedores)

| Alternativa | Configuración normalizada | Adquisición Año 1 (sin IVA) | Fuente oficial y fecha de consulta |
| :--- | :--- | :---: | :--- |
| **1. Kit Ktronix + Distribuidor POS ML *(Recomendada)*** | Equipo 15,6" Ryzen 3 / `8 GB` / `512 GB SSD` (`\$2.200.000`) + Lector omnidireccional 1D/2D USB (`\$280.000`) · Garantía 12m Colombia | **\$2.480.000** | [ktronix.com](https://www.ktronix.com/) y [mercadolibre.com.co](https://www.mercadolibre.com.co/) (`2026-12-03`) |
| **2. Kit Falabella + Mavin Colombia *(Mejor descartada)*** | Equipo All-in-One `8 GB` / `256 GB SSD` (`\$2.390.000`) + Lector omnidireccional 2D SAT (`\$320.000`) · Garantía 12m | **\$2.710.000** | [falabella.com.co](https://www.falabella.com.co/) y [mavincolombia.com](https://mavincolombia.com/) (`2026-12-03`) |
| **3. Kit Genérico Mini-PC + Pistola 2D *(Descartada)*** | Mini-PC entrada + monitor 19" (`\$2.100.000`) + pistola genérica 2D (`\$95.000`) · Garantía limitada 3–6 meses | **\$2.195.000** | [mercadolibre.com.co](https://www.mercadolibre.com.co/) (`2026-12-03`) |

### 2.2 Matriz Ponderada (5 Criterios = 100 %) y TCO a 36 Meses

| Criterio de evaluación | Peso | Ktronix + ML | Pond. Ktr | Falabella + Mavin | Pond. Fal | Genérico | Pond. Gen |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Costo TCO a 36 meses | `30 %` | 94 | 28,20 | 86 | 25,80 | 80 | 24,00 |
| 2. Cumplimiento técnico `FT-HW-02` | `25 %` | 96 | 24,00 | 92 | 23,00 | 75 | 18,75 |
| 3. Garantía local y centros en Colombia | `20 %` | 95 | 19,00 | 90 | 18,00 | 55 | 11,00 |
| 4. Ergonomía y durabilidad en mostrador | `15 %` | 92 | 13,80 | 92 | 13,80 | 65 | 9,75 |
| 5. Disponibilidad y facturación legal | `10 %` | 95 | 9,50 | 95 | 9,50 | 70 | 7,00 |
| **TOTAL PONDERADO** | **100 %** | — | **94,50** | — | **90,10** | — | **70,50** |

| Rubro TCO 36 Meses (Cat. 2) | Ktronix + ML *(Recomendada)* | Falabella + Mavin *(Mejor descartada)* | Diferencia |
| :--- | :---: | :---: | :---: |
| Adquisición Estación POS + Lector 1D/2D (Año 1) | \$2.480.000 | \$2.710.000 | +\$230.000 |
| Mantenimiento preventivo años 2 y 3 (`$120.000/año`) | \$240.000 | \$240.000 | \$0 |
| **TCO TOTAL 36 MESES (SIN IVA)** | **\$2.720.000** | **\$2.950.000** | **+\$230.000 (+8,5 %)** |

**Recomendación Cat. 2:** Se selecciona **Kit Ktronix + Lector 2D ML** (`94,50 pts`, TCO 36m `\$2.720.000`). **Falabella + Mavin** se descarta por ser `\$230.000` más costosa con menor capacidad SSD (`256 GB` vs `512 GB`); el **Kit Genérico** se descarta pese al menor precio inicial porque su garantía reducida (3–6 meses) y falta de integración elevan el riesgo de paradas en mostrador.
