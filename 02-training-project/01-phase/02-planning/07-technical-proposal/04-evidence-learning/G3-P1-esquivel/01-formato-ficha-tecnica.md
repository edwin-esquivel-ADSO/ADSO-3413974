# Formato Estándar de Ficha Técnica — Proyecto Nuvora

**Código del Formato:** `FOR-G3-FT-01`  
**Versión:** `1.0`  
**Fecha de Emisión:** `2026-12-02`  
**Responsable de Diseño:** `edwin-esquivel-ADSO` (Ficha `3413974`)  
**Estándares de Referencia:** `ISO/IEC/IEEE 29148:2018` (especificación y trazabilidad técnica) e `ISO/IEC 25010:2023` (calidad de producto software)

---

## 1. Propósito del Formato

Estandarizar la especificación de activos de **software**, **servicios cloud/base de datos** y **hardware operativo** del proyecto **Nuvora** (plataforma de promociones dinámicas por presupuesto y validación de cupones QR para plazoleta de comidas piloto, sede **Centro Comercial San Pedro Plaza, Neiva**).  

Este formato aplica la regla de **neutralidad tecnológica**: las especificaciones se formulan mediante **parámetros medibles y verificables** (`valor + unidad + método de verificación`), **sin exigir marcas comerciales ni referencias de un fabricante único** como requisito obligatorio en la ficha técnica base.

---

## 2. Plantilla Oficial de `15` Campos (`FOR-G3-FT-01`)

| # | Campo | Descripción / Criterio de Diligenciamiento |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | Código único consecutivo (`FT-01`, `FT-02`, `FT-03`, `FT-04`...). |
| **2** | **Nombre Genérico del Recurso** | Denominación neutral del componente de software, plataforma o hardware (sin exigir marca comercial). |
| **3** | **Categoría / Tipo** | Clasificación estricta: `Software Aplicativo`, `Base de Datos Administrada`, `Servidor / Nube (IaaS/PaaS)` o `Hardware Operativo`. |
| **4** | **Versión y Estado** | Versión de la especificación técnica (`v1.0`) y estado (`Línea Base Piloto`). |
| **5** | **Fecha de Emisión y Horizonte** | Fecha ISO `YYYY-MM-DD` y horizonte operativo proyectado (`12` / `36` meses). |
| **6** | **Objetivo y Alcance en Nuvora** | Rol dentro del sistema, casos de uso (`CU-01` a `CU-12`) y nodos arquitectónicos que atiende. |
| **7** | **Cantidad y Unidad de Medida** | Volumen requerido derivado de la variante asignada (ej. `1 instancia`, `1 unidad / kit por caja`, `40 GB SSD`), con unidad explícita. |
| **8** | **Características Técnicas Mínimas (`>= 6` medibles)** | Tabla estructurada con `Parámetro | Valor Mínimo/Objetivo | Unidad | Método de Verificación`. **Prohibido exigir marca comercial.** |
| **9** | **Compatibilidad, Interfaces y Protocolos** | Protocolos de comunicación (`HTTPS TLS 1.3`, `TCP/TLS :5432`, `USB HID`), formatos (`JSON`, `QR ISO/IEC 18004`) y dependencias de ejecución. |
| **10** | **Criterios de Aceptación y Prueba** | Pruebas objetivas y métricas de pase antes de paso a producción (latencia, concurrencia SQL, lectura óptica). |
| **11** | **RNF Asociados (`ISO/IEC 25010`, IDs G1/G2)** | Vínculo exacto con los códigos `RNF01` a `RNF10` definidos en `G1-P1` y `G2-P1`. |
| **12** | **Normativa y Estándares Aplicables** | Referentes legales e internacionales de `A3` (`Ley 1581/2012 + Decreto 1074/2015`, `Ley 23/1982`, `Decisión Andina 351/1993`, `Ley 1273/2009`, `WCAG 2.2 AA`). |
| **13** | **Supuestos, Límites y Exclusiones** | Parámetros de la variante vigente (**Variante A**: `60` usuarios totales, `15` concurrentes pico, `1` sede, `99,0 %` mensual) y qué queda excluido. |
| **14** | **Garantía, Soporte y Respaldo (`RPO / RTO`)** | Cobertura de garantía comercial/técnica, ventana de mantenimiento, copias de seguridad y tiempos comprometidos de recuperación. |
| **15** | **Observaciones, Responsable y Trazabilidad** | Vínculo con `G1`, `G2`, `A4`–`A6` y `B1`–`B3`, notas operativas y rol responsable. |

---

## 3. Instrucciones de Diligenciamiento y Reglas de Exactitud

1. **Neutralidad de Marca:** Ningún campo técnico (`#2` ni `#8`) puede imponer un fabricante específico. Cuando sea necesario interoperar, se especifica el **estándar industrial** (`USB HID`, `POSIX Linux`, `SQL ACID / wire protocol PostgreSQL`), nunca la marca.
2. **Medibilidad Obligatoria:** Toda característica de la tabla `#8` debe expresar explícitamente **valor**, **unidad** y **cómo se verifica**.
3. **Coherencia Cross-Guía:** Los códigos `RNF01`–`RNF10` y `CU-01`–`CU-12` deben coincidir literalmente con los definidos en `G1-P1` y `G2-P1`.

---

## 4. Plantilla Vacía Reutilizable

```markdown
### Ficha Técnica FT-XX — [Nombre Genérico del Activo]

| # | Campo | Especificación |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | FT-XX |
| **2** | **Nombre Genérico** | [Denominación neutral sin marca] |
| **3** | **Categoría / Tipo** | [Software / BD / Cloud / Hardware] |
| **4** | **Versión y Estado** | v1.0 — Línea Base Piloto |
| **5** | **Fecha y Horizonte** | YYYY-MM-DD · 36 meses |
| **6** | **Objetivo y Alcance** | [Qué módulo, CU y nodo atiende] |
| **7** | **Cantidad y Unidad de Medida** | [Cantidad + Unidad explícita] |
| **8** | **Características Técnicas (`>= 6`)** | Ver tabla `Parámetro \| Valor \| Unidad \| Método de Verificación` |
| **9** | **Compatibilidad y Protocolos** | [Puertos, formatos, interfaces] |
| **10** | **Criterios de Aceptación** | [Pruebas objetivas de entrega] |
| **11** | **RNF (`G1`/`G2`)** | [RNFxx exactos] |
| **12** | **Normativa Aplicable** | [Referencias de A3] |
| **13** | **Supuestos y Exclusiones** | [Variante A + exclusiones] |
| **14** | **Garantía, Soporte y RPO/RTO** | [Acuerdos mínimos] |
| **15** | **Observaciones y Trazabilidad** | [G1 / G2 / G3 + Rol] |
```
