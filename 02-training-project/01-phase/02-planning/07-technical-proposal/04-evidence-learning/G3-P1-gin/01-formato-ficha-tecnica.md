# A1 · Formato Propio de Ficha Técnica — Gestión Neiva (GIN / TiendApp)

**Producto:** G3-P1 · Especificaciones técnicas  
**Autor (GitHub):** `@Tomasberserk`  
**Estándares de referencia:** **ISO/IEC/IEEE 29148:2018** *(actualización vigente del estándar IEEE 830 para especificación de requisitos de software y sistemas)* e **ISO/IEC 25010:2023** *(modelo de calidad de producto software para atributos medibles y verificables)*.  
**Total de campos estructurales:** **14 campos** (mínimo exigido por `Rubricas_G3.md`: 12 campos).

---

## 1. Propósito y Reglas de Uso del Formato

Esta plantilla se diseñó específicamente para documentar de manera uniforme y verificable cada componente de **software, hardware e infraestructura** del proyecto **Gestión Neiva (`GIN`)**. Se aplica de forma idéntica en las 4 fichas diligenciadas de [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md).

**Reglas obligatorias de diligenciamiento:**
1. **Medibilidad:** toda característica técnica debe declarar **valor numérico o condición binaria + unidad de medida + método objetivo de verificación** (prohibidos adjetivos vagos como «rápido», «bueno» o «seguro»).
2. **Neutralidad tecnológica:** ninguna ficha exige una marca o modelo comercial específico como requisito, salvo compatibilidad técnica debidamente justificada.
3. **Trazabilidad al escenario:** los valores de capacidad, concurrencia y disponibilidad deben derivar de la variante asignada (**Variante A**: 60 usuarios totales, 15 concurrentes pico, 1 sede, 99,0 % mensual, tope Año 1 \$45.000.000 COP).

---

## 2. Estructura del Formato Propio de Ficha Técnica (14 Campos)

| # | Campo del formato | Descripción de qué se registra | Obligatorio |
| :-: | :--- | :--- | :---: |
| **1** | **Código de Ficha** | Identificador único (`FT-SW-NN` para software/servicios; `FT-HW-NN` para hardware/infraestructura). | Sí |
| **2** | **Nombre del Componente / Bien / Servicio** | Denominación genérica y neutra sin exigir marcas comerciales. | Sí |
| **3** | **Categoría** | Clasificación: *Software propio*, *Software base/servicio*, *Infraestructura Cloud/Servidor* o *Hardware de mostrador*. | Sí |
| **4** | **Versión y Fecha de Elaboración** | Control de versión (`v1.0`) y fecha en formato `AAAA-MM-DD`. | Sí |
| **5** | **Variante del Escenario Aplicada** | Letra de variante (`A`, `B`, `C` o `D`) y parámetros que condicionan la ficha. | Sí |
| **6** | **Descripción Funcional y Propósito** | Rol exacto del componente dentro de la arquitectura de 3 capas de GIN y requisitos que soporta. | Sí |
| **7** | **Características Técnicas Medibles (≥ 6)** | Subtabla con 4 columnas obligatorias: **Atributo**, **Valor mínimo/objetivo**, **Unidad** y **Método de verificación**. | Sí |
| **8** | **Cantidad y Unidad de Medida** | Número exacto de unidades/instancias/licencias requeridas y su unidad (ej. `1 instancia mensual`, `1 equipo`). | Sí |
| **9** | **Compatibilidad e Interoperabilidad** | Protocolos, sistemas operativos, navegadores, puertos o estándares de integración exigidos. | Sí |
| **10** | **Normas y Estándares Aplicables** | Referentes legales (Ley 1581, Ley 23, Decisión 351) y estándares técnicos (ISO/IEC 25010, TLS 1.3, EAN-13). | Sí |
| **11** | **Condiciones de Licenciamiento / Propiedad** | Tipo de licencia (propietaria, MIT, PostgreSQL, suscripción) y obligaciones de cumplimiento. | Sí |
| **12** | **Garantía, Soporte y Mantenimiento (ANS)** | Duración de garantía, ventana de soporte, tiempo de respuesta y compromisos mínimos de continuidad. | Sí |
| **13** | **Cláusula de Neutralidad Tecnológica** | Declaración expresa de que las especificaciones son funcionales/medibles y admiten cualquier proveedor equivalente. | Sí |
| **14** | **Observaciones y Criterios de Aceptación** | Pruebas de recibo a satisfacción previas al pago o puesta en producción. | Sí |

---

## 3. Plantilla en Blanco Lista para Diligenciar

```markdown
### [1. Código de Ficha] · [2. Nombre del Componente / Bien / Servicio]

| Campo | Especificación |
| :--- | :--- |
| **1. Código de Ficha** | `FT-XX-00` |
| **2. Nombre** | [Nombre genérico sin marca] |
| **3. Categoría** | [Software propio / Software base / Infraestructura / Hardware] |
| **4. Versión y Fecha** | `v1.0` · `AAAA-MM-DD` |
| **5. Variante del Escenario** | Variante [A/B/C/D] |
| **6. Descripción y Propósito** | [Función dentro del sistema] |
| **8. Cantidad y Unidad de Medida** | [Número] [Unidad] |
| **9. Compatibilidad e Interoperabilidad** | [Protocolos, interfaces y entornos soportados] |
| **10. Normas y Estándares** | [Leyes y normas ISO/IEEE aplicables] |
| **11. Licenciamiento / Propiedad** | [Tipo de licencia y modelo] |
| **12. Garantía y Soporte (ANS)** | [Tiempo garantía, disponibilidad, soporte] |
| **13. Neutralidad Tecnológica** | [Declaración sin marca obligatoria] |
| **14. Observaciones y Aceptación** | [Condición de recibo a satisfacción] |

**7. Características Técnicas Medibles:**
| # | Atributo | Valor requerido | Unidad | Método de verificación |
| :-: | :--- | :--- | :---: | :--- |
| 1 | | | | |
```
