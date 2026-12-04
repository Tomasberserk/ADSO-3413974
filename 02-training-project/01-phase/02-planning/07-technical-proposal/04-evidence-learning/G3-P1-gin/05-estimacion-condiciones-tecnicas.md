# A5 · Estimación de Condiciones Técnicas (Capacidad y Servicio) — GIN (TiendApp)

**Producto:** G3-P1 · Especificaciones técnicas  
**Autor (GitHub):** `@Tomasberserk`  
**Escenario base:** **Variante A** (`60` usuarios totales · `15` concurrentes pico · `1` sede · `99,0 %` disponibilidad mensual).  
**Total de parámetros calculados con fórmula:** **7 parámetros** (mínimo exigido por `Rubricas_G3.md`: 5 parámetros), 100 % coherentes con las 4 fichas técnicas de [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md).

---

## Tabla Maestra de Condiciones Técnicas y Fórmulas de Dimensionamiento

| # | Parámetro de capacidad / servicio | Fórmula o supuesto declarado (desde Variante A) | Resultado calculado | Coherencia con Fichas (`A2`) |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Usuarios totales y concurrentes en hora pico** | • Usuarios totales (Variante A): `U_tot = 60`<br>• Usuarios concurrentes pico (Variante A): `U_pico = 15` (`25 %` de `U_tot`)<br>• Margen de diseño de seguridad (`+20 %`): `U_diseno = 15 × 1,20 = 18` sesiones simultáneas | **60 totales · 15 pico** *(capacidad diseñada: 18 simultáneos; pool BD: 50)* | Coincide con `FT-SW-01` (#1 y #2) y `FT-SW-02` (#2). |
| **2** | **Almacenamiento inicial y crecimiento a 1 y 3 años** | • Catálogo máx. (`RNF-05`): `10 000 prod × 2 KB = 20 MB` + `2 000` fotos optimizadas × `150 KB = 300 MB` (`0,32 GB`)<br>• Transacciones POS (`500 ventas/día × 365 días × 1,5 KB/venta = 274 MB/año`) + índices y logs (`× 2,5`) ≈ `0,7 GB/año`<br>• Sistema operativo, contenedores Docker e imágenes base: `8,5 GB`<br>• Respaldos locales temporales (7 días) + crecimiento anual (`+25 %` volumen operativo):<br>`Alm_Año1 = 8,5 + 0,32 + 0,70 + 3,3 = 12,8 GB`<br>`Alm_Año3 = 8,5 + 0,32 + (0,70 × 3 × 1,25) + 5,0 + margen = 22,5 GB` *(y 30 copias diarias externas ≈ `18 GB` en S3)* | **Año 1: ~12,8 GB**<br>**Año 3: ~22,5 GB**<br>*(Servidor dimensionado en **80 GB NVMe** + **50 GB S3** — holgura > 250 %)* | Coincide con `FT-HW-01` (#3: ≥ 80 GB NVMe y #7: ≥ 50 GB S3). |
| **3** | **Ancho de banda pico y transferencia mensual** | • Supuesto de carga en hora pico: `15` usuarios × `6 peticiones/min` = `90 req/min` = `1,5 req/s`<br>• Tamaño promedio de respuesta JSON/activos: `120 KB` (`960 Kb`)<br>• Ancho de banda pico: `BW_pico = 1,5 req/s × 960 Kb = 1,44 Mbps` (con factor de ráfaga `× 5` = `7,2 Mbps` mínimo)<br>• Transferencia mensual (12 h/día × 30 días, 40 % carga media + backups externos): `~65 GB/mes` | **Pico mínimo: 10 Mbps**<br>**Tráfico mensual: ~65 GB/mes**<br>*(VPS provee `≥ 100 Mbps` y `≥ 1 000 GB/mes`)* | Coincide con `FT-HW-01` (#4) y `FT-HW-02` (#7). |
| **4** | **Disponibilidad objetivo y presupuesto de indisponibilidad** | • Meta Variante A: `Disp = 99,0 % mensual`<br>• Horas por mes estándar: `30 días × 24 h = 720 h`<br>• Indisponibilidad máxima permitida: `720 h × (1 − 0,990) = 7,2 horas/mes` (`432 minutos/mes`)<br>• Infraestructura IaaS requerida: `≥ 99,5 %` (`≤ 3,6 h/mes`) para dejar `3,6 h/mes` de margen a despliegues de app | **≥ 99,0 % mensual** *(máx. 7,2 h de caída al mes)* | Coincide con `FT-SW-01` (#8) y `FT-HW-01` (#5). |
| **5** | **Tiempos de respuesta objetivo (desempeño)** | • Derivados de `RNF-01` y `RNF-05` (catálogo hasta 10 000 productos):<br>– Consulta indexada en BD: `≤ 100 ms`<br>– API búsqueda/filtrado POS (p95): `≤ 500 ms`<br>– Lectura de código de barras: `≤ 1,0 s`<br>– Carga inicial listado: `≤ 2,0 s`<br>– Ciclo completo de venta POS: `≤ 15 s` | **BD ≤ 100 ms · Búsqueda ≤ 500 ms · Venta ≤ 15 s** | Coincide con `FT-SW-01` (#3, #4, #5) y `FT-SW-02` (#4). |
| **6** | **RPO (Punto Objetivo de Recuperación)** | • Respaldo automático `pg_dump` cifrado AES-256 ejecutado diariamente a las `02:00 a. m.` y replicado a almacenamiento externo S3 (`P7` de G2).<br>• En el peor escenario de pérdida total justo antes del respaldo nocturno, la ventana máxima de datos a reconstruir es de 1 jornada operativa. | **RPO ≤ 24 horas** *(1 copia diaria externa, retención 30 días)* | Coincide con `FT-SW-02` (#6) y `FT-HW-01` (#7). |
| **7** | **RTO (Tiempo Objetivo de Recuperación)** | • Despliegue basado en contenedores Docker (`docker-compose`) + script de restauración `pg_restore` probado mensualmente (`P8` de G2):<br>`T_aprovisionar (10 min) + T_descarga_backup (5 min) + T_restore_BD (8 min) + T_verificacion (7 min) = 30 min` | **RTO ≤ 30 minutos** *(verificado con prueba mensual)* | Coincide con `FT-SW-02` (#7). |

---

## Nota de Escalabilidad hacia Otras Variantes
Si el escenario escalara de Variante A (`15` concurrentes, `1` sede) a Variante B (`30` concurrentes, `2` sedes, `99,5 %`), únicamente se ajustaría la instancia VPS a `4 vCPU / 8 GB RAM`, el kit POS a `2` unidades y el respaldo a WAL continuo (`RPO ≤ 15 min`), sin rediseñar la arquitectura de 3 capas.
