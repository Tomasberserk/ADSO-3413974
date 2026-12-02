# A2 · Fichas Técnicas Diligenciadas (4 Fichas) — Gestión Neiva (GIN / TiendApp)

**Producto:** G3-P1 · Especificaciones técnicas  
**Autor (GitHub):** `@Tomasberserk`  
**Formato aplicado:** [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md) (14 campos, basado en ISO/IEC/IEEE 29148:2018 e ISO/IEC 25010:2023).  
**Escenario base:** **Variante A** *(60 usuarios totales · 15 usuarios concurrentes pico · 1 sede · 99,0 % disponibilidad mensual · tope Año 1 \$45.000.000 COP)*.  
**Resumen:** **4 fichas completas** (2 de software/servicio —incluyendo nuestro software propio GIN— y 2 de hardware/infraestructura), cada una con **7 a 8 características medibles** y **0 marcas exigidas como requisito**.

---

## Ficha 1 (`FT-SW-01`) · Software Propio — Plataforma Web/PWA de Inventario Inteligente y POS (GIN)

| Campo | Especificación |
| :--- | :--- |
| **1. Código de Ficha** | `FT-SW-01` |
| **2. Nombre del Componente** | Sistema Web/PWA de Gestión de Inventario Inteligente, Alertas y Punto de Venta (POS) — GIN |
| **3. Categoría** | Software propio (Aplicación Web SPA/PWA + API REST en 3 Capas) |
| **4. Versión y Fecha** | `v1.0` · `2026-12-01` |
| **5. Variante del Escenario** | **Variante A** (60 usuarios totales, 15 concurrentes pico, 1 sede, 99,0 % disp.) |
| **6. Descripción y Propósito** | Aplicación núcleo del proyecto GIN para administrar catálogo de productos, categorías, lotes perecederos (alertas ≤ 15 días), ventas rápidas en mostrador con escaneo de código de barras, descuento automático de stock y cierre diario de caja (`RF-01` a `RF-10`). |
| **8. Cantidad y Unidad de Medida** | `1` licencia de uso comercial por sede (implementación completa para 1 sede y hasta 60 usuarios nominales). |
| **9. Compatibilidad e Interoperabilidad** | Navegadores compatibles con HTML5/ES2022 (escritorio y móvil Android/iOS), API REST JSON sobre HTTPS puerto 443, lectura óptica de códigos EAN-13/EAN-8/UPC-A/QR vía WebRTC o teclado HID, exportación estándar CSV/XLSX. |
| **10. Normas y Estándares** | ISO/IEC 25010:2023 (calidad de software), ISO/IEC/IEEE 29148:2018, Ley 1581 de 2012 / Decreto 1074 de 2015, Ley 23 de 1982, Decisión Andina 351 de 1993, TLS 1.3 (RFC 8446). |
| **11. Licenciamiento / Propiedad** | Licencia comercial propietaria de uso por sede (código fuente titularidad del equipo desarrollador; registro declarativo ante DNDA; dependencias de terceros bajo licencias permisivas MIT/Apache/BSD). |
| **12. Garantía y Soporte (ANS)** | Garantía correctiva de 6 meses sobre defectos de código; disponibilidad operativa ≥ 99,0 % mensual (máx. 7,2 h caída/mes); tiempo de respuesta a incidentes críticos ≤ 4 horas hábiles. |
| **13. Neutralidad Tecnológica** | Se especifican protocolos abiertos (HTTP/HTTPS, REST/JSON, HTML5, SQL ANSI); cualquier navegador moderno o dispositivo compatible opera sin atadura a fabricantes cerrados. |
| **14. Observaciones y Aceptación** | Aceptación condicionada a ejecución exitosa de suite automatizada E2E (login, CRUD inventario, venta POS con descuento atómico, alertas y cierre de caja) y validación de 0 errores críticos. |

**7. Características Técnicas Medibles (`FT-SW-01` — 8 atributos):**

| # | Atributo | Valor requerido | Unidad | Método de verificación |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Usuarios totales soportados | `≥ 60` | usuarios nominales | Consulta de cuentas activas y prueba de carga en entorno de staging. |
| 2 | Concurrencia en hora pico | `≥ 15` *(diseño 18 con +20 %)* | sesiones simultáneas | Prueba de estrés con herramienta de carga HTTP (Locust) durante 15 min sin errores 5xx. |
| 3 | Tiempo de respuesta búsqueda/filtro | `≤ 500` *(percentil 95)* | milisegundos (ms) | Medición cronometrada en API sobre catálogo poblado con 10 000 productos. |
| 4 | Tiempo de carga inicial de inventario | `≤ 2,0` | segundos (s) | Auditoría automatizada de rendimiento web (Lighthouse / DevTools) en red 4G estándar. |
| 5 | Tiempo total de registro de venta POS | `≤ 15` | segundos (s) | Prueba funcional E2E cronometrada (escaneo/selección + cobro + recibo + descuento stock). |
| 6 | Seguridad de credenciales y transporte | `100 %` hash+sal y TLS `≥ 1.3` | porcentaje / versión | Inspección de columna `usuario.hash_contrasena` (sin texto plano) y escaneo SSL/TLS del puerto 443. |
| 7 | Aislamiento multi-tienda y control RBAC | `100 %` bloqueo (`HTTP 403`) | código HTTP | Prueba automatizada de seguridad enviando token de tienda A hacia recurso de tienda B y rol Cajero hacia Cierre. |
| 8 | Disponibilidad mensual del servicio | `≥ 99,0` *(máx. 7,2 h/mes)* | porcentaje (%) | Reporte mensual de monitor de disponibilidad HTTP (`/health`) con muestreo cada 60 s. |

---

## Ficha 2 (`FT-SW-02`) · Software Base — Sistema Gestor de Base de Datos Relacional (RDBMS)

| Campo | Especificación |
| :--- | :--- |
| **1. Código de Ficha** | `FT-SW-02` |
| **2. Nombre del Componente** | Sistema Gestor de Base de Datos Relacional Transaccional (RDBMS) |
| **3. Categoría** | Software base de persistencia de datos |
| **4. Versión y Fecha** | `v1.0` · `2026-12-01` |
| **5. Variante del Escenario** | **Variante A** (60 usuarios totales, 15 concurrentes pico, 1 sede, 99,0 % disp.) |
| **6. Descripción y Propósito** | Motor relacional encargado de persistir las 10 tablas normalizadas en 3FN de GIN (`tienda`, `rol`, `usuario`, `categoria`, `producto`, `lote`, `cierre_caja`, `venta`, `detalle_venta`, `alerta_inventario`), garantizando atomicidad ACID en ventas e integridad referencial. |
| **8. Cantidad y Unidad de Medida** | `1` instancia de servidor de base de datos relacional (licencia open source sin costo por núcleo). |
| **9. Compatibilidad e Interoperabilidad** | Cumplimiento SQL ANSI:2016, driver nativo compatible con Python 3.12 (DB-API 2.0 / SQLAlchemy 2.x), comunicación TCP cifrada TLS en red privada (puerto configurable, ref. 5432), exportación lógica en SQL plano. |
| **10. Normas y Estándares** | ISO/IEC 9075 (SQL), ISO/IEC 25010 (integridad y recuperabilidad), Ley 1581 de 2012 (control de acceso y respaldo seguro). |
| **11. Licenciamiento / Propiedad** | Licencia de código abierto permisiva sin regalías comerciales (referencia técnica: licencia estilo BSD/PostgreSQL, costo \$0 COP por licencia). |
| **12. Garantía y Soporte (ANS)** | Actualizaciones de seguridad vigentes por ciclo LTS ≥ 5 años; respaldos diarios automatizados con prueba mensual de restauración verificada. |
| **13. Neutralidad Tecnológica** | No se exige un fabricante propietario; cualquier motor RDBMS de código abierto compatible con SQL ANSI, transacciones ACID, `CHECK`, `FOREIGN KEY` y tipo exacto `DECIMAL(12,2)` cumple la ficha *(se referencia PostgreSQL 16 por alineación con G2)*. |
| **14. Observaciones y Aceptación** | Aceptación mediante ejecución sin errores del script `schema_gin.sql` (10 tablas, 74 columnas, 16 FK con `ON DELETE`, 25 `CHECK`) y prueba de rechazo de stock negativo y `ON DELETE RESTRICT`. |

**7. Características Técnicas Medibles (`FT-SW-02` — 7 atributos):**

| # | Atributo | Valor requerido | Unidad | Método de verificación |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Cumplimiento transaccional ACID | `100 %` (`ROLLBACK` atómico) | cumplimiento binario | Prueba de fallo simulado en venta POS verificando que `producto.cantidad_actual` no cambie si falla `detalle_venta`. |
| 2 | Conexiones concurrentes soportadas | `≥ 50` | conexiones simultáneas | Prueba de apertura de pool de conexiones activas (`max_connections`) sin degradación. |
| 3 | Precisión aritmética monetaria | `DECIMAL(12,2)` exacto | dígitos decimales | Prueba unitaria de suma de 1 000 ventas verificando error de redondeo igual a `0,00` COP. |
| 4 | Latencia de consulta indexada | `≤ 100` *(sobre 10 000 filas)* | milisegundos (ms) | Ejecución de `EXPLAIN ANALYZE` sobre `idx_producto_tienda_nombre` confirmando uso de índice (`Index Scan`). |
| 5 | Integridad referencial y declarativa | `16` FK + `25` `CHECK` activos | restricciones | Ejecución de pruebas automatizadas de violación `CHECK` (precio < 0) y `ON DELETE RESTRICT`. |
| 6 | Punto Objetivo de Recuperación (RPO) | `≤ 24` | horas (h) | Verificación de registro cron de respaldo cifrado diario automático (`02:00 a. m.`) en almacenamiento externo. |
| 7 | Tiempo Objetivo de Recuperación (RTO) | `≤ 30` | minutos (min) | Simulacro mensual cronometrado de restauración completa del respaldo en entorno limpio con conteo de filas. |

---

## Ficha 3 (`FT-HW-01`) · Infraestructura — Servidor Virtual Privado (VPS / Cloud) de Producción

| Campo | Especificación |
| :--- | :--- |
| **1. Código de Ficha** | `FT-HW-01` |
| **2. Nombre del Componente** | Instancia de Servidor Virtual Privado (VPS) con Almacenamiento Externo de Respaldos |
| **3. Categoría** | Infraestructura de cómputo en la nube (IaaS) |
| **4. Versión y Fecha** | `v1.0` · `2026-12-01` |
| **5. Variante del Escenario** | **Variante A** (60 usuarios totales, 15 concurrentes pico, 1 sede, 99,0 % disp.) |
| **6. Descripción y Propósito** | Aloja los contenedores aislados en red privada (Proxy inverso TLS, API REST Backend, Temporizador Diario 06:00 y Motor de Base de Datos sin IP pública) descritos en la Vista de Despliegue (`G2-P1/05-vista-despliegue.png`), más volumen externo para respaldos 3-2-1. |
| **8. Cantidad y Unidad de Medida** | `1` instancia VPS de producción (suscripción mensual/anual) + `1` espacio de almacenamiento de objetos externo (`≥ 50 GB`) para backups. |
| **9. Compatibilidad e Interoperabilidad** | Compatible con sistema operativo Linux 64 bits LTS, motor de contenedores OCI/Docker, firewall perimetral configurable, IPv4 fija y soporte TLS/SSL (puerto 443). |
| **10. Normas y Estándares** | ISO/IEC 27001:2022 (certificación del centro de datos del proveedor), TLS 1.3, cifrado AES-256 en reposo para respaldos. |
| **11. Licenciamiento / Propiedad** | Servicio arrendado bajo suscripción mensual/anual IaaS (propiedad de los datos 100 % del cliente). |
| **12. Garantía y Soporte (ANS)** | SLA de infraestructura del proveedor `≥ 99,5 %` mensual (superior al 99,0 % exigido a GIN para absorber ventanas de mantenimiento), soporte técnico 24/7 por ticket y monitoreo de estado. |
| **13. Neutralidad Tecnológica** | Se definen capacidades medibles de vCPU, RAM, NVMe y SLA; cualquier proveedor cloud o VPS comercial que cumpla o supere la tabla es elegible (evaluado en el comparativo `B1` del Producto 2). |
| **14. Observaciones y Aceptación** | Verificación al aprovisionamiento mediante comandos de sistema (`nproc`, `free -m`, `df -h`), escaneo de puertos externos (`nmap` confirmando solo puerto 443/22 restringido y puerto 5432 cerrado al exterior). |

**7. Características Técnicas Medibles (`FT-HW-01` — 7 atributos):**

| # | Atributo | Valor requerido | Unidad | Método de verificación |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Capacidad de procesamiento | `≥ 2` vCPU (`≥ 2,4` GHz) | vCPU / GHz | Comando `lscpu` / `nproc` en consola del servidor aprovisionado. |
| 2 | Memoria RAM dedicada | `≥ 4` | GB (GiB) | Comando `free -h` confirmando RAM disponible sin *swap* forzado. |
| 3 | Almacenamiento primario rápido | `≥ 80` SSD NVMe | GB | Comando `df -h` y prueba de lectura/escritura secuencial (`dd`/`fio` ≥ 300 MB/s). |
| 4 | Transferencia de red y ancho de banda | `≥ 1 000` GB/mes · enlace `≥ 100` | GB/mes · Mbps | Ficha de plan del proveedor y prueba de velocidad de red (`iperf3`/descarga). |
| 5 | Disponibilidad garantizada (SLA IaaS) | `≥ 99,5` | porcentaje mensual (%) | Acuerdo SLA publicado en el portal oficial del proveedor. |
| 6 | Seguridad perimetral de puertos | Solo `443` público (`5432` bloqueado) | puertos TCP | Escaneo externo de puertos (`nmap`) verificando cierre total de BD al exterior. |
| 7 | Almacenamiento externo de respaldos | `≥ 50` GB con cifrado AES-256 | GB / algoritmo | Prueba de subida y descarga cifrada de un respaldo diario y verificación de retención 30 días. |

---

## Ficha 4 (`FT-HW-02`) · Hardware de Mostrador — Estación POS y Lector de Código de Barras

| Campo | Especificación |
| :--- | :--- |
| **1. Código de Ficha** | `FT-HW-02` |
| **2. Nombre del Componente** | Equipo de Cómputo de Mostrador (Estación POS) + Lector Óptico de Código de Barras 1D/2D |
| **3. Categoría** | Hardware de puesto de trabajo (Nodo Cliente para 1 sede) |
| **4. Versión y Fecha** | `v1.0` · `2026-12-01` |
| **5. Variante del Escenario** | **Variante A** (`1` sede · punto de atención principal en mostrador) |
| **6. Descripción y Propósito** | Estación física ubicada en el mostrador de la tienda para operar la interfaz web/PWA de GIN (`CU-01` a `CU-10`) junto con un lector óptico USB que agiliza el escaneo de productos en `RF-03` y `RF-08` (`< 15 s` por venta). |
| **8. Cantidad y Unidad de Medida** | `1` estación de cómputo de mostrador + `1` lector óptico USB 1D/2D por sede (Total Variante A: `1` kit completo). |
| **9. Compatibilidad e Interoperabilidad** | Compatible con navegador web moderno (Chrome/Edge/Firefox), lector en modo teclado estándar USB HID (*Plug & Play* sin drivers propietarios), conectividad Wi-Fi doble banda y Ethernet RJ-45. |
| **10. Normas y Estándares** | Estándares de simbología GS1 (EAN-13, EAN-8, UPC-A) y QR (ISO/IEC 18004), certificación eléctrica de seguridad y eficiencia energética (ENERGY STAR o equivalente). |
| **11. Licenciamiento / Propiedad** | Adquisición en propiedad definitiva del cliente (compra única; sistema operativo preinstalado con licencia OEM legal o Linux de escritorio sin costo). |
| **12. Garantía y Soporte (ANS)** | Garantía comercial mínima de `12 meses` contra defectos de fábrica con reemplazo o reparación en centro autorizado local en `≤ 5 días hábiles`. |
| **13. Neutralidad Tecnológica** | Ningún campo exige marca comercial de computador ni de lector; se aceptan equipos de escritorio compacto (*Mini-PC*), portátil o *All-in-One* y lectores ópticos de cualquier fabricante que cumplan los umbrales medibles. |
| **14. Observaciones y Aceptación** | Acta de entrega verificando encendido, conexión estable a la URL HTTPS de GIN y lectura consecutiva exitosa de 20 códigos EAN-13 y 5 códigos QR reales en el formulario POS. |

**7. Características Técnicas Medibles (`FT-HW-02` — 7 atributos):**

| # | Atributo | Valor requerido | Unidad | Método de verificación |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Procesador de estación POS | `≥ 4` núcleos físicos · `≥ 2,0` GHz | núcleos / GHz | Revisión de especificaciones del sistema en BIOS / panel del sistema operativo. |
| 2 | Memoria RAM del equipo | `≥ 8` DDR4 o superior | GB | Inspección de propiedades del sistema (`8 192 MB` reconocidos). |
| 3 | Almacenamiento interno | `≥ 256` estado sólido (SSD) | GB | Verificación de unidad de disco (tipo SSD y capacidad nominal ≥ 256 GB). |
| 4 | Pantalla de operación | `≥ 14` pulgadas · `≥ 1366 × 768` | pulgadas / px | Revisión de resolución nativa en configuración de pantalla (cumple `RNF-02`). |
| 5 | Simbologías soportadas por el lector | EAN-13, EAN-8, UPC-A y QR (1D/2D) | simbologías | Prueba práctica de escaneo de 5 etiquetas comerciales reales + 1 código QR en GIN. |
| 6 | Velocidad y distancia de lectura | `≥ 100` lecturas/s · distancia `≥ 15` cm | lecturas/s · cm | Ficha técnica del fabricante y prueba de escaneo rápido en campo de búsqueda POS (`< 1 s`). |
| 7 | Conectividad de red y puertos | Ethernet `≥ 100/1000` Mbps + Wi-Fi 5 + `≥ 3` USB | Mbps / puertos | Prueba física de enlace de red y conexión simultánea del lector USB HID y periféricos. |
