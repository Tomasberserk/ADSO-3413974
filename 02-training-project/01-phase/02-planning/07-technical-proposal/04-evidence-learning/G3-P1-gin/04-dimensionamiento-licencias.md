# A4 · Dimensionamiento de Licencias e Inventario de Dependencias — GIN (TiendApp)

**Producto:** G3-P1 · Especificaciones técnicas  
**Autor (GitHub):** `@Tomasberserk`  
**Escenario:** **Variante A** (`60` usuarios totales · `15` concurrentes pico · `1` sede · `3` desarrolladores en fase de construcción · TRM referencia `$4.000 COP/USD`, valores sin IVA según Anexo D).

---

## 1. Dimensionamiento de Licencias por Componente (8 Componentes — mínimo exigido: 6)

| # | Componente | Categoría | Licencia | Modelo de cobro | Fórmula de cantidad (Variante A) | Cantidad | Costo unit. (COP) | Total Año 1 (COP) | Total 36 meses (COP) | Obligación de cumplimiento |
| :-: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | **Sistema Operativo Servidor** *(Ubuntu Server 24.04 LTS)* | SO Servidor | GPLv2 / Open Source | Gratuita (sin suscripción) | `= N_servidores` (`1` VPS) | `1` instancia | \$0 | \$0 | \$0 | Conservar avisos de copyright; no redistribuir modificaciones cerradas del kernel. |
| 2 | **Base de Datos Relacional** *(PostgreSQL 16)* | Base de datos | PostgreSQL License *(permisiva)* | Gratuita (sin cobro por núcleo) | `= N_sedes_cluster` (`1` instancia) | `1` instancia | \$0 | \$0 | \$0 | Mantener aviso de licencia PostgreSQL en documentación técnica. |
| 3 | **Backend OO y API** *(Python 3.12 + FastAPI + Uvicorn)* | Lenguaje / Framework | PSF + MIT + BSD-3 | Gratuita (Open Source) | `= 1` entorno de ejecución + `3` dev | `1` prod | \$0 | \$0 | \$0 | Incluir texto de licencias MIT/PSF en `THIRD_PARTY_LICENSES.txt`. |
| 4 | **Frontend SPA/PWA** *(React 19 + Vite + Tailwind)* | Framework UI | MIT | Gratuita (Open Source) | `= 1` bundle web compilado | `1` app | \$0 | \$0 | \$0 | Conservar aviso de copyright MIT en compilación/documentación. |
| 5 | **Herramientas de Desarrollo y Diseño** *(VS Code + Figma Starter / Plan Pro)* | Desarrollo / Diseño | MIT (VS Code) / Comercial SaaS (Figma) | Nominal por diseñador (Figma Pro 1 asiento, 6 meses fase dev) | `= N_diseñadores_UI` (`1` asiento × 6 meses × USD \$15 × TRM \$4.000) | `1` asiento (6 m) | \$60.000 /mes | \$360.000 | \$360.000 | Uso comercial permitido bajo suscripción nominal; prohibido compartir cuenta entre varios usuarios. |
| 6 | **Hosting / VPS Producción + Respaldos S3 + Dominio `.co`/TLS** | Nube / Infraestructura | Servicio SaaS/IaaS comercial + Let's Encrypt | Suscripción mensual por instancia + anual dominio | `= (1 VPS × $120.000/mes + 1 S3 50GB × $25.000/mes) × 12 + 1 dominio × $90.000/año` | `1` entorno | \$145.000 /mes + \$90.000/año | \$1.830.000 | \$5.490.000 | Respetar términos de uso aceptable (AUP); renovar certificado TLS cada 90 días (automatizado) y dominio anual. |
| 7 | **Control de Versiones y CI/CD** *(GitHub Team — repositorios privados)* | CI/CD / DevOps | Comercial SaaS | Nominal por desarrollador | `= N_devs × USD $4/mes × TRM $4.000 × 12` (`3` devs en Año 1; `1` mantenedor Años 2–3) | `3` devs (A1) / `1` (A2–A3) | \$16.000 /dev/mes | \$576.000 | \$960.000 | Prohibido compartir credenciales nominales; cumplimiento de cuotas de minutos de CI/CD. |
| 8 | **Licencia OS Estación POS Mostrador** *(Windows 11 Pro OEM o Linux Desktop)* | SO Cliente POS | Comercial OEM (por equipo) | Pago único por dispositivo | `= N_sedes × 1 estación POS` (`1` equipo; ref. OEM legal) | `1` licencia única | \$450.000 único | \$450.000 | \$450.000 | Licencia OEM vinculada al hardware físico; conservar factura legal para auditoría de licenciamiento. |
| | **TOTAL LICENCIAS E INFRAESTRUCTURA BASE (sin IVA)** | | | | | | | **\$3.216.000** | **\$7.260.000** | *(Valores sincronizados 100 % con `06-estimacion-economica-preliminar.xlsx`)* |

*(Nota: Todos los 60 usuarios nominales / 15 concurrentes de la Variante A acceden vía navegador web sin requerir licencias CAL por usuario en PostgreSQL ni en FastAPI, optimizando radicalmente el TCO frente a motores comerciales como SQL Server o Oracle.)*

---

## 2. Inventario de Dependencias Reales del Código (10 Dependencias — mínimo exigido: 5)

Extraído directamente de los archivos reales `requirements.txt` y `frontend/package.json` del repositorio del proyecto (`GESTION_INVENTARIO_INTELIGENTE`):

| # | Dependencia (archivo fuente) | Versión | Uso en GIN | Licencia | Tipo | Alerta de compatibilidad y acción de cumplimiento |
| :-: | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | `fastapi` (`requirements.txt`) | `>=0.115.0` | API REST Capa 2 | **MIT** | Permisiva | Sin conflicto comercial; incluir atribución en `THIRD_PARTY_LICENSES.txt`. |
| 2 | `sqlalchemy` (`requirements.txt`) | `>=2.0.30` | ORM / Repositorios DAL | **MIT** | Permisiva | Sin conflicto comercial; atribución en documentación. |
| 3 | **`psycopg2-binary`** (`requirements.txt`) | `2.9.10` | Driver PostgreSQL | **LGPL-3.0** | **Copyleft débil** | **ALERTA DE COMPATIBILIDAD:** Al ser `LGPL-3.0`, si se redistribuyera binario enlazado estáticamente habría obligación de permitir re-enlazado. **Acción:** se ejecuta en servidor SaaS (sin redistribución de binarios) o se migra a `psycopg` 3 (LGPL dinámico sin empaquetado estático); costo de migración estimado: `4 h × $55.000 = $220.000` si se requiere entrega *on-premise*. |
| 4 | `pydantic` (`requirements.txt`) | `2.10.6` | Validación de esquemas OO | **MIT** | Permisiva | Sin conflicto comercial; atribución requerida. |
| 5 | `PyJWT` (`requirements.txt`) | `>=2.9.0` | Tokens JWT multi-tienda | **MIT** | Permisiva | Sin conflicto comercial; mantener actualizado contra CVEs. |
| 6 | `bcrypt` (`requirements.txt`) | `>=4.0.0` | Hashing de contraseñas con sal | **Apache-2.0** | Permisiva | Compatible con licencia comercial; conservar archivo `NOTICE` de Apache-2.0. |
| 7 | `uvicorn` (`requirements.txt`) | `0.24.0` | Servidor ASGI FastAPI | **BSD-3-Clause** | Permisiva | Compatible; prohibido usar nombre del autor para respaldo comercial. |
| 8 | `openpyxl` (`requirements.txt`) | `3.1.2` | Exportación reportes Excel `RF-10` | **MIT** | Permisiva | Sin conflicto comercial; atribución requerida. |
| 9 | `react` (`frontend/package.json`) | `^19.0.0` | Interfaz Web SPA/PWA | **MIT** | Permisiva | Sin conflicto comercial; atribución en bundle. |
| 10 | `@zxing/browser` (`frontend/package.json`) | `^0.2.0` | Escaneo cámara código barras `RF-03` | **MIT** | Permisiva | Sin conflicto comercial; atribución requerida. |

---

## 3. Decisión y Justificación de la Licencia de Nuestro Propio Software (GIN)

- **Licencia elegida para GIN (TiendApp):** **Licencia Comercial Propietaria de Uso por Sede (modelo SaaS / licencia no exclusiva e intransferible)** con retención de derechos patrimoniales del código fuente a favor del proveedor y **registro declarativo del soporte lógico ante la DNDA** (al amparo de la Ley 23 de 1982 y el Art. 23 de la Decisión Andina 351 de 1993).
- **Justificación técnica y comercial:**
  1. **Viabilidad económica:** permite comercializar GIN a múltiples tiendas de barrio en Neiva cobrando implementación + suscripción mensual de soporte/alojamiento sin perder la propiedad intelectual del producto.
  2. **Compatibilidad legal limpia:** 9 de las 10 dependencias clave son **permisivas** (`MIT`, `Apache-2.0`, `BSD-3`), lo que autoriza legalmente licenciar el software derivado bajo términos comerciales cerrados sin «contagio» copyleft (a diferencia de GPLv3), y el único componente `LGPL-3.0` (`psycopg2-binary`) cumple sin fricción en despliegue web servidor.
  3. **Opción de cesión explícita:** si el cliente requiriera exclusividad y entrega total del código fuente, se negocia como cláusula adicional de cesión patrimonial por escrito (con incremento de tarifa), nunca por omisión.
