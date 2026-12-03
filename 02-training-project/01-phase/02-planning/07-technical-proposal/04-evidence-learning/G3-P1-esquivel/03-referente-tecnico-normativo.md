# Referente Técnico y Normativo — Proyecto Nuvora

**Código:** `G3-P1-A3` · **Fecha de Consolidación y Verificación HTTP Oficial:** `2026-12-03`  
**Autor:** `edwin-esquivel-ADSO` (Ficha `3413974`)  
**Criterio de Rigor:** Se separa estrictamente la **normatividad legal colombiana y los estándares técnicos internacionales vigentes** (**Bloque A**) de las **reglas internas del proyecto formativo** (`MercaGo_Normativa_Proyecto.docx`, **Bloque B**).

---

## Bloque A — Marco Legal Colombiano y Estándares Internacionales (Verificados el `2026-12-03`)

### Referente 1 — Protección de Datos Personales en Colombia (`Ley 1581 de 2012` y `Decreto Único 1074 de 2015`)

- **Normas:**  
  - **Ley Estatutaria 1581 de 2012** (*Régimen General de Protección de Datos Personales*).  
  - **Decreto Único Reglamentario 1074 de 2015** (*Sector Comercio, Industria y Turismo — Libro 2, Parte 2, Título 2, Capítulo 25, artículos **`2.2.2.25.5.1` y `2.2.2.25.5.2`** sobre Transmisión internacional de datos personales*).
- **Fuentes Oficiales Verificadas (`HTTP 200`):**  
  - Función Pública EVA — Ley 1581 de 2012: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981  
  - Función Pública EVA — Decreto 1074 de 2015: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608
- **Aplicación Técnica Concreta en Nuvora (`G1` y `G2`):**
  1. **Minimización y finalidad:** En el registro (`CU-01` / `RF01`), el visitante aporta únicamente `nombre`, `correo` y contraseña protegida (`Argon2id` / hash con sal), sin solicitar cédula, dirección domiciliaria ni geolocalización continua.
  2. **Autorización previa, expresa e informada:** Conforme al modelo físico de datos de `G2-P2` ([05-script-creacion-nuvora.sql](../../../06-architecture/04-evidence-learning/G2-P2-esquivel/05-script-creacion-nuvora.sql)), el consentimiento explícito y su instante exacto quedan persistidos directamente en **`usuarios.autoriza_datos`** (`BOOLEAN NOT NULL`) y **`usuarios.fecha_registro`**, mientras la tabla `auditoria_logs` registra los eventos operativos e inmutables de redención en caja.
  3. **Derechos ARCO:** El usuario puede consultar, rectificar o solicitar supresión de sus datos personales; ante supresión de cuenta se anonimiza el identificador personal conservando intactas las cifras agregadas de auditoría contable (`auditoria_logs ON DELETE RESTRICT`).
  4. **Transferencia vs. Transmisión de Datos Personales (`Decreto 1074 arts. 2.2.2.25.5.1 y 2.2.2.25.5.2`):** Alojar la base `PostgreSQL` en infraestructura cloud externa (`AWS Lightsail`, región `us-east-1`) constituye una **Transmisión** de datos personales entre el **Responsable** (administración piloto de San Pedro Plaza) y un **Encargado** (proveedor/operador bajo contrato de transmisión con obligaciones de seguridad y prohibición de uso propio), distinguiéndola jurídicamente de una **Transferencia** autónoma a terceros.

---

### Referente 2 — Propiedad Intelectual, Derechos de Autor y Obra por Encargo (`Ley 23 de 1982`, `Ley 1450 de 2011 art. 28` y `Decisión Andina 351 de 1993`)

- **Normas:**  
  - **Ley 23 de 1982** (*Sobre Derechos de Autor*, modificada por Ley 1915 de 2018) y **Ley 1450 de 2011, artículo 28** (*que modifica el artículo 20 de la Ley 23 sobre presunción de transferencia patrimonial en obras por encargo*).  
  - **Decisión Andina 351 de 1993** (*Régimen Común sobre Derecho de Autor y Derechos Conexos*, Capítulo VIII sobre Programas de Ordenador y Bases de Datos).
- **Fuentes Oficiales Verificadas (`HTTP 200`):**  
  - Función Pública EVA — Ley 23 de 1982: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431  
  - Dirección Nacional de Derecho de Autor (DNDA) — Leyes: https://derechodeautor.gov.co/leyes  
  - Comunidad Andina — Decisión 351 de 1993: https://www.comunidadandina.org/normativa-andina/decision-351/  
  - OMPI / WIPO Lex — Decisión 351: https://www.wipo.int/wipolex/es/text/126136
- **Aplicación Técnica Concreta en Nuvora:**
  1. Reconoce el código fuente de Nuvora, sus diagramas y scripts DDL como **obra protegida por derecho de autor** (titularidad moral inalienable del autor y derechos patrimoniales regulados expresamente por escrito conforme al art. 20 de la Ley 23 / art. 28 de la Ley 1450 de 2011 para evitar ambigüedades en obra por encargo).
  2. Fundamenta la **licencia comercial de uso por sede** definida en `A4` y formalizada en `B6`, garantizando al cliente uso exclusivo en su sede piloto sin perder la titularidad base del desarrollador ni caer en licencias virales (`GPL`).
  3. Regula la licitud de las copias técnicas de seguridad (`Decisión 351`, art. 24–26) y el derecho de exportación SQL de los datos del cliente.

---

### Referente 3 — Delitos Informáticos y Seguridad de la Información (`Ley 1273 de 2009`)

- **Norma:** **Ley 1273 de 2009** (*Por medio de la cual se modifica el Código Penal y se crea un nuevo bien jurídico tutelado: de la protección de la información y de los datos*).
- **Fuente Oficial Verificada (`HTTP 200`):**  
  - Función Pública EVA — Ley 1273 de 2009: https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492
- **Aplicación Técnica Concreta en Nuvora:**
  1. Sustenta el control estricto de acceso por `4` roles (`RBAC`), hashing `Argon2id` y cierre de puerto `:5432` contra **acceso abusivo a sistema informático** (art. 269A).
  2. Protege la integridad de cupones y bitácoras (`SELECT ... FOR UPDATE` + `auditoria_logs ON DELETE RESTRICT`) contra alteración o daño informático (art. 269D) y respalda `HTTPS TLS 1.3` contra interceptación (art. 269C).

---

### Referente 4 — Estándares Internacionales de Calidad y Seguridad (`ISO/IEC 25010:2023`, `ISO/IEC 27001:2022`, `ISO/IEC/IEEE 29148:2018` y `OWASP Top 10`)

- **Estándares:**  
  - **ISO/IEC 25010:2023** (*Product quality model* — actualización de la edición `ISO/IEC 25010:2011` citada originalmente en `G1-P1` y la guía formativa, conservando los `8` atributos clásicos e incorporando *Safety* en la edición vigente `2023`).  
  - **ISO/IEC 27001:2022** (*Information security, cybersecurity and privacy protection — Controls*) e **ISO/IEC/IEEE 29148:2018** (*Requirements engineering*).  
  - **OWASP Top 10** (*Web Application Security Risks*).
- **Fuentes Oficiales Consultadas (`2026-12-03`):**  
  - ISO — ISO/IEC 25010:2023: https://www.iso.org/standard/78176.html  
  - ISO — ISO/IEC 27001:2022: https://www.iso.org/standard/82875.html  
  - ISO — ISO/IEC/IEEE 29148:2018: https://www.iso.org/standard/72089.html  
  - OWASP Foundation (`HTTP 200`): https://owasp.org/www-project-top-ten
- **Aplicación Técnica Concreta en Nuvora:** Estructura los `RNF01`–`RNF10`, las consultas parametrizadas contra inyección SQL (`A03`), control de acceso roto (`A01`) y controles de respaldo cifrado `AES-256` (`RPO <= 24 h` / `RTO <= 30 min`).

---

### Referente 5 — Accesibilidad Web Inclusiva (`W3C WCAG 2.2 Nivel AA`)

- **Estándar:** **W3C Web Content Accessibility Guidelines (WCAG) 2.2 — Nivel AA**.
- **Fuente Oficial Verificada (`HTTP 200`):** https://www.w3.org/TR/WCAG22/
- **Aplicación Técnica:** Contraste mínimo `>= 4,5:1`, botones táctiles `>= 48 × 48 px` (`RNF05`), navegación por teclado y código alfanumérico visible debajo de cada QR.

---

## Bloque B — Normativa Interna del Proyecto Formativo (`MercaGo_Normativa_Proyecto.docx`)

> **Aclaración Metodológica Expresa:** El archivo [`MercaGo_Normativa_Proyecto.docx`](../../../../../../03-execute/14-week/02-optional-activity/MercaGo_Normativa_Proyecto.docx) constituye un conjunto de **reglas internas de calidad del proyecto formativo**, no una ley colombiana ni reemplaza el Bloque A.

| Regla Interna (`MercaGo_Normativa_Proyecto.docx`) | Naturaleza | Implementación Real en Nuvora |
| :--- | :--- | :--- |
| **Consentimiento y cero venta de perfiles** | Lineamiento interno alineado a `Ley 1581` | Registra `usuarios.autoriza_datos = TRUE` y restringe acceso analítico (`RF19`) a totales por local. |
| **Validación presencial en punto de venta** | Regla de negocio anti-fraude | Reemplaza geoposicionamiento continuo por **validación presencial de `CAJERO` con QR dinámico de `2 h`** en mostrador. |
| **Regla de máximo `5` pasos de flujo de uso** | Lineamiento interno UX | `1. Ingresar` → `2. Fijar presupuesto $COP` → `3. Elegir promo` → `4. Generar QR (2 h)` → `5. Redimir en caja`. |
| **Controles técnicos OWASP, WCAG 2.1/2.2 AA e ISO 29148/25010/27001** | Estándar interno QA | Aplicados en pruebas de interfaz, consultas SQL parametrizadas y trazabilidad `G1 → G2 → G3`. |

---

## Matriz de Cumplimiento Normativo y Trazabilidad (`A3` · 7 Columnas de Rúbrica)

| Norma o Estándar | Qué Exige | A Qué Parte de Nuvora Aplica | Cómo se Cumple | Cómo se Verifica | Fecha de Consulta | Enlace Oficial de Verificación |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **Ley 1581 de 2012 + Decreto 1074 de 2015 (`arts. 2.2.2.25.5.1/.2`)** | Consentimiento previo, expreso e informado; minimización; derechos ARCO y contrato de **Transmisión** con Encargado cloud. | Registro (`CU-01`), tabla `usuarios`, base `PostgreSQL` (`FT-02`) y contrato (`B6`). | Persiste autorización booleana y marca en `usuarios.autoriza_datos` + `fecha_registro`, sin cédula/GPS, y cláusula Encargado. | Inspección SQL de `usuarios`, flujo `CU-01` y cláusula `6` de `06-contrato-tdr-ans.md`. | `2026-12-03` | [Ley 1581](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981) · [Decreto 1074](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608) |
| **Ley 23 de 1982 + Ley 1450 de 2011 (`art. 28`)** | Protección del software como obra literaria, derechos morales inalienables y pacto expreso sobre cesión patrimonial en obra por encargo. | Código fuente Nuvora, DDL SQL, UI (`FT-01`, `A4`, `B6`). | Dependencias `MIT`/`Apache-2.0`/`PG` sin copyleft viral y licencia comercial delimitada a `1` sede piloto con reserva de código base. | Inventario en `A4`, revisión de licencias `package.json` y cláusula `5` de `B6`. | `2026-12-03` | [Función Pública — Ley 23](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431) · [DNDA](https://derechodeautor.gov.co/leyes) |
| **Decisión Andina 351 de 1993** | Régimen común andino sobre programas de ordenador y bases de datos: titularidad, copias de respaldo lícitas y uso autorizado. | Aplicativo Nuvora (`FT-01`), respaldos cifrados (`FT-02`) y exportación SQL (`B6`). | Diferencia titularidad de código vs propiedad de los datos del cliente y garantiza *Exit Plan* con dump SQL. | Revisión cláusulas `5` y `13` de `06-contrato-tdr-ans.md` y política `AES-256`. | `2026-12-03` | [Comunidad Andina 351](https://www.comunidadandina.org/normativa-andina/decision-351/) · [WIPO Lex](https://www.wipo.int/wipolex/es/text/126136) |
| **ISO/IEC 25010:2023 + ISO/IEC 27001:2022 / OWASP Top 10** | Calidad medible (`P95`, fiabilidad, mantenibilidad), control de acceso, cifrado fuerte, backups `RPO/RTO` y mitigación Web. | API `Node/TS`, catálogo/canje (`FT-01`), servidor `Lightsail` (`FT-03`) y BD (`FT-02`). | Latencia `<= 1,5 s`, SLA `>= 99,0 %`, `Argon2id`, `TLS 1.3`, consultas parametrizadas, `FOR UPDATE` y `pg_dump AES-256`. | Tests `Vitest` + DDL `11` tablas, prueba concurrente QR, escaneo TLS y simulacro `RTO <= 30 min`. | `2026-12-03` | [ISO 25010](https://www.iso.org/standard/78176.html) · [ISO 27001](https://www.iso.org/standard/82875.html) · [OWASP](https://owasp.org/www-project-top-ten) |
| **Ley 1273 de 2009 + W3C WCAG 2.2 AA** *(5.º referente)* | Prevención de acceso abusivo, obstaculización y daño informático; accesibilidad web (`>= 4,5:1` y botones táctiles `>= 48 px`). | `RBAC` (`4` roles), `auditoria_logs RESTRICT`, PWA visitante/caja (`FT-01`). | `ON DELETE RESTRICT` en auditoría, expiración servidor `2 h` (`NTP`) y código alfanumérico bajo cada QR. | Test `HTTP 403` entre roles, rechazo `DELETE` en auditoría y chequeo `WCAG 2.2 AA`. | `2026-12-03` | [Ley 1273](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
