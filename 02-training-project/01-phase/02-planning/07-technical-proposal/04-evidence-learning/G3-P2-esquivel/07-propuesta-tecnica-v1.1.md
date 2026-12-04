# Propuesta Técnica y Económica Ajustada (`v1.1` — Versión Definitiva) — Proyecto Nuvora

**Código del Documento:** `NUV-PROP-G3-v1.1` · **Fecha:** `2026-12-04` · **Versión:** **`1.1 (Ajustada Post-Validación B5)`**  
**Escenario Contratado:** **Variante A** (`60` usuarios totales, `15` concurrentes pico, `1` sede piloto en Neiva, `>= 99,0 %` SLA mensual, Tope Año 1 `$45.000.000 COP`)  
**Proponente:** `edwin-esquivel-ADSO` (`Ficha 3413974`) · **Contraparte Validadora:** `@covaleda402` *(según [05-acta-validacion.md](./05-acta-validacion.md) y [Issue #1](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901))*

| Atributo de Oferta Definitiva (`v1.1`) | Valor Oficial Validado |
| :--- | :--- |
| **Solución Ofertada** | **Nuvora (`v1.1`)** — Plataforma Web de Promociones por Presupuesto y Redención Única QR |
| **Duración de Implementación** | **`37 días hábiles`** (`~7,4 semanas`, `4` hitos, Ruta Crítica inalterada) |
| **Inversión Total Año 1 (con Margen `15 %` + IVA `19 %` al final)** | **`$37.793.711 COP`** (`$7.206.289 COP` bajo tope Variante A de `$45.000.000`) |
| **Proyección TCO Cliente `36` Meses (con IVA)** | **`$48.982.509 COP`** (`Año 1 $37.793.711` + `Año 2 $5.594.399` + `Año 3 $5.594.399`) |

---

## Registro de Control de Cambios (`v1.0` → `v1.1`)

Esta versión actualiza la propuesta inicial [03-propuesta-tecnica-v1.0.md](./03-propuesta-tecnica-v1.0.md) incorporando las decisiones documentadas en el Acta [05-acta-validacion.md](./05-acta-validacion.md) y propagándolas al presupuesto ([02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx) hojas `4_Presupuesto_v1_1_Ajustado` y `5_Flujo_36_Meses_v1_1`), el diagrama de despliegue ([03-diagrama-despliegue-g3.svg](./03-diagrama-despliegue-g3.svg)) y los ANS ([06-contrato-tdr-ans.md](./06-contrato-tdr-ans.md)).

### Tabla de Propagación Antes / Después (`v1.0` vs. `v1.1`)

| Parámetro Modificado | Versión **`v1.0`** | Versión **`v1.1`** | Motivo (`Acta B5`) e Impacto Cuantificado |
| :--- | :---: | :---: | :--- |
| **Lectores ópticos QR en mostrador (`FT-04` / `B2-06`)** | `1` lector 2D (`$220.000`) | **`2` lectores 2D (`$440.000`)** | **`SUG-01` Aceptada:** respaldo físico instantáneo en hora pico. **Costo:** `+$220.000` base (`+$308.000` c/ margen+IVA); **Plazo:** `0 d` (`T10` `16 d` holgura); **Riesgo:** reduce impacto `R3`. |
| **Capacitación presencial en plazoleta (`B2-09`)** | `10 horas` (`$420.000`) | **`14 horas` (`$588.000`)** | **`SUG-04` Aceptada:** `+4 h` para turnos tarde/fin de semana. **Costo:** `+$168.000` base (`+$235.199` c/ margen+IVA); **Plazo:** `0 d` (doble jornada dentro de `T11`); **Riesgo:** mitiga `R5`. |
| **Frecuencia respaldo BD & `RPO` (`FT-02` / `ANS-03`)** | Diario `02:00` (**`RPO <= 24 h`**) | **Cada `12 h` (`02:00` y `12:00` → `RPO <= 12 h`)** | **`SUG-02` Negociada:** protege transacciones matutinas antes del almuerzo dentro de los `40 GB` ya contratados (**`$0`** alza cloud; **Plazo:** `0 d`). |
| **Subtotal Base Sin Contingencia** | `$24.747.508` | **`$25.135.508`** | `+$388.000 COP` netos en hardware y capacitación. |
| **Reserva Contingencia (`R1`–`R5`)** | `$1.860.000` (`7,52 %`) | **`$1.860.000` (`7,40 %`)** | Mantiene intacta la suma de valores esperados de `5` riesgos cubiertos. |
| **Precio Venta Sin IVA (`Margen 15 %`) / IVA `19 %` final** | `$31.302.951` / `$5.947.561` | **`$31.759.421` / `$6.034.290`** | Orden estricto Anexo D: Margen `Costo Base / 0,85` y luego `IVA 19 %` al final. |
| **PRECIO TOTAL CLIENTE CON IVA (AÑO 1)** | `$37.250.512 COP` | **`$37.793.711 COP`** | **`+$543.199 COP`** (`$7.206.289` bajo tope `$45M`). |

### Sugerencias Rechazadas con Argumento Técnico (`C6`)
- **`SUG-03` (Integración con facturación electrónica `DIAN` y POS contable de cada franquicia):** Cada restaurante del centro comercial opera un ERP/registradora distinto con certificados fiscales propios; construir conectores heterogéneos rompería el cronograma de `37` días y superaría el tope de `$45.000.000 COP`. Queda documentada como **Fase 2** (`R6`).
- **`SUG-05` (Apps móviles nativas iOS/Android):** Duplicaría el esfuerzo de ingeniería (`> $18M COP`) e introduciría barrera de descarga al visitante casual de plazoleta; la **SPA Web responsiva (`React 18 + Vite`)** opera de inmediato en el navegador móvil sin instalación.

---

## 1. Resumen Ejecutivo (`v1.1`)

**Nuvora (`v1.1`)** entrega al **Centro Comercial San Pedro Plaza (Neiva)** una plataforma web responsiva de `3` capas (`React 18 + Vite + TypeScript`, `API Node.js/TS` con `Strategy` y `Facade`, y `PostgreSQL 18 3FN`) integrada con una terminal dedicada de mostrador (`FT-04`) equipada ahora con **doble lector óptico 2D**, **`14 horas` de capacitación en turnos rotativos** y **respaldos cifrados cada `12 horas` (`RPO <= 12 h`)**.

Con un precio oficial todo incluido para el **Año 1 de `$37.793.711 COP`** (margen `15 %` e IVA `19 %` liquidado al final), el proyecto mantiene **`$7.206.289 COP` de holgura bajo el techo de la Variante A**, se implementa en **`37 días hábiles`** y opera durante los años `2` y `3` por **`$5.594.399 COP/año`**.

---

## 2. Entendimiento de la Necesidad y Objetivos Validados

- **Necesidad operativa confirmada:** Reducir congestión en almuerzos (`12:00–14:00`), eliminar doble canje de cupones en caja y brindar métricas por local (`RF19`) sin instalar apps móviles pesadas.
- **Objetivo General:** Operar en piloto durante `36` meses en `1` sede (`60` usuarios totales, `15` concurrentes pico) con **`0 %` de doble redención**, disponibilidad **`>= 99,0 %` mensual**, validación **`<= 1,5 s` (`P95`)** y recuperación **`RPO <= 12 h` / `RTO <= 30 min`**.

---

## 3. Alcance del Servicio (`v1.1`: Inclusiones, Exclusiones y Supuestos)

### 3.1 Módulos y Entregables Incluidos (`M01`–`M10` · `4` Roles `RBAC`)
- Roles **`VISITANTE`**, **`LOCATARIO`**, **`CAJERO`** y **`ADMINISTRADOR`** cubriendo `20/20 RF` (`RF01`–`RF20`, incl. envío `RF03` por `SMTP :587`) y `10/10 RNF` (`RNF01`–`RNF10`), con cambio atómico **`EMITIDO → REDIMIDO`**.
- Infraestructura `AWS Lightsail IPv4` (`2 vCPU / 2 GB`) + `PostgreSQL 18` (`40 GB`) por `12` meses iniciales, dominio `.com` + `TLS 1.3`, **respaldo automatizado cada `12 h` (`02:00` y `12:00 COT`)**, Kit POS `FT-04` con **`1` Mini-PC N100 + `2` lectores 2D USB HID**, **`14 horas`** de capacitación presencial y `90` días de garantía + soporte mensual (`08:00–22:00 COT`).

### 3.2 Exclusiones Explícitas
Excluidos del alcance `v1.1`: pasarelas bancarias (`PSE`/tarjetas/datáfonos), facturación `DIAN` (`SUG-03`), apps nativas iOS/Android (`SUG-05`), domicilios y expansión multi-sede.

### 3.3 Supuestos Vigentes (`Variante A`)
1. Piloto para `1` sede, `60` usuarios totales, `15` concurrentes pico y `TRM $4.000 COP/USD`.
2. Disponibilidad previa en caja de energía `110 V`, enlace Internet `>= 10 Mbps` y monitor `HDMI`.
3. Vigencia de cupones (`2 h`) y franjas relámpago gobernadas por reloj servidor `NTP` (`RN-05`).

---

## 4. Solución Tecnológica, Arquitectura y Diagrama de Despliegue Ajustado (`v1.1`)

![Diagrama de Despliegue Ajustado G3 v1.1 — Nuvora Variante A](./03-diagrama-despliegue-g3.svg)

*(Fuente editable: [03-diagrama-despliegue-g3.drawio](./03-diagrama-despliegue-g3.drawio)).*

| Nodo en Despliegue (`v1.1`) | Ficha (`A2`) | Especificación Definitiva (`v1.1`) | Protocolo / Seguridad | Trazabilidad a `B2` |
| :--- | :---: | :--- | :--- | :--- |
| **`NodoCliente` (Visitante & POS)** | `FT-01` + `FT-04` | SPA `React 18+Vite` + `1` Mini-PC N100 + **`2` lectores 2D USB HID** | `HTTPS :443` (`TLS 1.3` / JSON) | `B2-01` + `B2-05`/`B2-06` |
| **`NodoApp` (`AWS Lightsail IPv4`)** | `FT-03` | Linux LTS `2 GB RAM`, `2 vCPU`, `60 GB SSD`, **IPv4 pública**, `NTP`, `SMTP :587` (`RF03`) | Firewall `:80/:443`, `SSH` llave | `B2-04` + `B2-07` (`$12/mes`) |
| **`NodoDatos` (`PostgreSQL 18`)** | `FT-02` | Administrada `1 GB RAM`, `1 vCPU`, `40 GB SSD` (`11` tablas `3FN`) | `TCP/TLS :5432` solo subred privada | `B2-08` (`$15/mes`) |
| **`NodoRespaldo` (`SFTP :22`)** | `FT-02` *(v1.1)* | **`pg_dump` cada `12 h` (`02:00` y `12:00`) cifrado `AES-256`**, retención `30 d` | `SFTP :22` (`RPO <= 12 h`) | `B2-08` + `B2-10` |

---

## 5. Especificaciones Técnicas, Licencias y Capacidad (`G3-P1`)

Las fichas de [02-fichas-tecnicas-diligenciadas.md](../G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md) (`FT-01` a `FT-04`) y los parámetros de [05-condiciones-tecnicas.md](../G3-P1-esquivel/05-condiciones-tecnicas.md) propagan oficialmente el ajuste `v1.1` tras el `Acta B5` (`FT-04` con **`2` lectores 2D USB HID** por `SUG-01`; `FT-02` y `A5` con respaldos **cada `12 horas` → `RPO <= 12 h`** por `SUG-02`). El inventario de licencias (`7` deps reales de `24-week` + libs API Node `pg`, `argon2`, `qrcode` sin *copyleft* `GPL`) permanece en [04-dimensionamiento-licencias.md](../G3-P1-esquivel/04-dimensionamiento-licencias.md).

---

## 6. Metodología, EDT y Ruta Crítica (`37` Días Hábiles — Sin Atraso en `v1.1`)

La compra del `2.º` lector (`SUG-01`) se absorbe dentro de `T10` (`16 d` de holgura) y las `+4 h` de capacitación (`SUG-04`) se dictan en doble jornada dentro de los `3 d` de `T11`, conservando la **Ruta Crítica de `37 días hábiles`**:

| ID | Paquete EDT / Actividad | Dur. (d) | Predec. | `ES` | `EF` | `LS` | `LF` | Holgura (`H`) | ¿Crítica? | Ajuste `v1.1` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`T01`** | Acta de inicio, entorno Dev/Git y validación alcance | `4` | `—` | `0` | `4` | `0` | `4` | **`0 d`** | **Sí** | `H1` (`d4`) |
| **`T02`** | Esquema `PostgreSQL 18` `3FN` (`11` tablas) e índices | `5` | `T01` | `4` | `9` | `4` | `9` | **`0 d`** | **Sí** | Sin cambio |
| **`T03`** | API Autenticación `Argon2id`, `RBAC`, `SMTP :587` y `Ley 1581` | `6` | `T02` | `9` | `15` | `9` | `15` | **`0 d`** | **Sí** | Sin cambio |
| `T04` | API Catálogo locales, categorías `N:M` y filtro `$COP` | `5` | `T02` | `9` | `14` | `10` | `15` | `1 d` | No | Sin cambio |
| **`T05`** | Motor Promociones (`Strategy`) y Billetera QR (`2 h` NTP) | `6` | `T03, T04` | `15` | `21` | `15` | `21` | **`0 d`** | **Sí** | `H2` (`d21`) |
| **`T06`** | Validador Caja (`Facade` + `FOR UPDATE` + bitácora) | `6` | `T05` | `21` | `27` | `21` | `27` | **`0 d`** | **Sí** | Sin cambio |
| `T07` | UI SPA `React + Vite` (`WCAG 2.2 AA`, `5` pasos UX) | `5` | `T03, T04` | `15` | `20` | `22` | `27` | `7 d` | No | Sin cambio |
| `T08` | Provisionamiento Cloud `Lightsail IPv4`, `TLS` y `SFTP c/12h` | `4` | `T02` | `9` | `13` | `23` | `27` | `14 d` | No | Cron **`c/12h`** (`SUG-02`) |
| **`T09`** | Pruebas E2E, concurrencia QR, seguridad OWASP y carga | `5` | `T06, T07, T08` | `27` | `32` | `27` | `32` | **`0 d`** | **Sí** | `H3` (`d32`) |
| `T10` | Compra, alistamiento y prueba física Kit POS (`FT-04`) | `3` | `T08` | `13` | `16` | `29` | `32` | `16 d` | No | **`2` lectores** (`SUG-01`) |
| **`T11`** | Capacitación presencial en plazoleta (**`14 h` `v1.1`**) | `3` | `T09, T10` | `32` | `35` | `32` | `35` | **`0 d`** | **Sí** | **`+4 h`** en 2 turnos (`SUG-04`) |
| **`T12`** | Paso a producción piloto, marcha blanca y Acta Final | `2` | `T11` | `35` | `37` | `35` | `37` | **`0 d`** | **Sí** | **`H4`: Go-Live (`d37`)** |

---

## 7. Equipo del Proyecto y Roles Operativos (`3` Integrantes)

1. **Líder Técnico, Backend y Base de Datos (`@edwin-esquivel-ADSO`):** API `Node.js/TS` (`Strategy/Facade`), esquema `PostgreSQL 18 3FN`, bloqueo `FOR UPDATE`, cronograma y presupuestos.
2. **Desarrollador Frontend & UX:** SPA `React 18 + Vite + TS`, flujo de `5` pasos, accesibilidad `WCAG 2.2 AA` y `ValidadorCajaUI`.
3. **Ingeniero Cloud, QA y Soporte POS:** `AWS Lightsail IPv4`, `TLS 1.3`, automatización `pg_dump c/12 h`, instalación Kit POS (`2` lectores), capacitación (`14 h`) y pruebas `RTO/RPO`.

---

## 8. Presupuesto Definitivo `v1.1` y Flujo a `36` Meses (`B2`)

*(Fuente verificada: [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx) hojas `4_Presupuesto_v1_1_Ajustado` y `5_Flujo_36_Meses_v1_1`).*

| Concepto Consolidado (`v1.1` · `TRM $4.000`) | Año 1 (`12 M`) | Año 2 (`12 M`) | Año 3 (`12 M`) | Total `36 Meses` |
| :--- | :---: | :---: | :---: | :---: |
| Ingeniería `PERT` (`409,34 h`) + QA indirecto `10 %` | `$18.911.508` | `$0` | `$0` | `$18.911.508` |
| Hardware POS (`1` Mini-PC N100 + **`2` Lectores 2D**) | **`$1.640.000`** | `$0` | `$0` | **`$1.640.000`** |
| Capacitación Operativa (**`14 horas`** presenciales) | **`$588.000`** | `$0` | `$0` | **`$588.000`** |
| Operación (`Cloud IPv4 $12` + `BD $15` + `Dom $15/a` + `Soporte`) | `$3.996.000` | `$3.996.000` | `$3.996.000` | `$11.988.000` |
| **Subtotal Base Sin Contingencia (`v1.1`)** | **`$25.135.508`** | **`$3.996.000`** | **`$3.996.000`** | **`$33.127.508`** |
| `(+) Contingencia` (`R1`–`R5`, **`7,40 %` Año 1**) | `$1.860.000` | `$0` | `$0` | `$1.860.000` |
| **(=) Costo Base Total (`Subtotal + Contingencia`)** | **`$26.995.508`** | **`$3.996.000`** | **`$3.996.000`** | **`$34.987.508`** |
| **(=) Precio Venta Sin IVA (`Margen 15 % = Costo Base / 0,85`)** | `$31.759.421` | `$4.701.176` | `$4.701.176` | **`$41.161.773`** |
| `(+) IVA Legal 19 %` *(al final sobre Precio Gravable)* | `$6.034.290` | `$893.223` | `$893.223` | `$7.820.736` |
| **(=) PRECIO TOTAL CLIENTE CON IVA (`v1.1`)** | **`$37.793.711 COP`** | **`$5.594.399 COP`** | **`$5.594.399 COP`** | **`$48.982.509 COP`** |

---

## 9. Matriz de Riesgos Actualizada (`Anexo B`)

| ID | Riesgo | Prob. | Impacto (`COP`) | Valor Esperado | ¿Cubre Reserva? | Estado Residual en `v1.1` |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `R1` | Doble redención concurrente en almuerzos | `15 %` | `$2.400.000` | `$360.000` | **Sí** | Mitigado (`SELECT ... FOR UPDATE` + `UNIQUE`). |
| `R2` | Latencia en BD cloud en campañas pico | `25 %` | `$1.800.000` | `$450.000` | **Sí** | Mitigado (`2 vCPU` + índices B-Tree). |
| `R3` | Falla física de lector QR USB en caja | `30 %` | `$1.100.000` | `$330.000` | **Sí** | **Reducido** por `2.º` lector USB (`SUG-01`) + código manual. |
| `R4` | Desfase horario o microcorte Wi-Fi local | `20 %` | `$1.500.000` | `$300.000` | **Sí** | Mitigado (`NTP` servidor + reintentos `RNF08`). |
| `R5` | Resistencia o error de cajeros al validar | `35 %` | `$1.200.000` | `$420.000` | **Sí** | **Reducido** por `+4 h` capacitación práctica (`SUG-04`). |
| `R6` | Solicitud tardía de pasarela bancaria / DIAN | `10 %` | `$4.000.000` | `$400.000` | **No** *(Alcance)* | Contenido con rechazo formal de `SUG-03` (Fase 2). |
| **TOTAL** | **Reserva de Contingencia Exacta (`B2`)** | — | — | **`$1.860.000`** | **`7,40 %`** | **Cobertura financiera intacta.** |

---

## 10. Garantías, Soporte y Acuerdos de Nivel de Servicio (`ANS v1.1`)

1. **Garantía Software (`FT-01`):** `90 días` calendario post-`Go-Live` sin costo adicional por corrección de defectos.
2. **Garantía Hardware (`FT-04`):** `12 meses` en Colombia (`Ley 1480`) para Mini-PC N100 y ambos lectores 2D USB HID.
3. **ANS Definitivos (`06-contrato-tdr-ans.md § 3`):**

| ID | Indicador ANS (`v1.1`) | Meta Contractual | Compensación y Ventana |
| :-: | :--- | :---: | :--- |
| `ANS-01` | Disponibilidad mensual (`24/7`) | **`>= 99,0 %`** | Mantenimiento `02:00–03:30 COT`; crédito `5 %` soporte por cada `0,5 %` bajo meta. |
| `ANS-02` | Latencia `P95` validación QR | **`<= 1.500 ms`** (`<= 350 ms` catálogo) | Logs API `MotorCuponesCanje`; crédito `3 %` si excede `>= 3` días sin ajuste. |
| `ANS-03` | Continuidad (`v1.1` mejorado) | **`RPO <= 12 h`** · **`RTO <= 30 min`** | `pg_dump AES-256` `02:00` y `12:00 COT`; crédito `5 %` si supera ventana. |
| `ANS-04` | Respuesta crítica `S1` (`08:00–22:00`) | **`<= 30 min`** resp. / **`<= 4 h`** sol. | Relevo con `2.º` lector USB o código manual; crédito `3 %` si excede `4 h`. |

---

## 11. Condiciones Comerciales, Datos Personales (`Ley 1581`) y Propiedad Intelectual

- **Pagos Año 1:** `40 %` al Acta de Inicio (`H1`), `30 %` al hito `H2` (día `21`) y `30 %` al `Go-Live` (`H4` — día `37`) sobre inversión inicial + `12` cuotas mensuales de operación continua. **Holgura final bajo tope Variante A (`$45.000.000`): `$7.206.289 COP`**.
- **Propiedad Intelectual y Plan de Salida (`Ley 23/1982`, `Ley 1450/2011 art. 28`, `Decisión 351`):** Licencia comercial de uso exclusivo por `1` sede piloto a favor del cliente sobre stack permisivo (`MIT/Apache/PG`); en terminación contractual se entrega `pg_dump` completo en `<= 5` días hábiles sin *lock-in*.
- **Protección de Datos (`Ley 1581/2012`, `Decreto 1074/2015 arts. 2.2.2.25.5.1/.2`, `Ley 1273/2009`):** Cliente **Responsable**, proveedor **Encargado** bajo contrato formal de **Transmisión** de datos hacia AWS (`usuarios.autoriza_datos` + `fecha_registro`), confidencialidad por `3` años post-contrato.
- **Jurisdicción:** Leyes de la República de Colombia (`Neiva, Huila`), arreglo directo de `15` días previo a conciliación.

---

## 12. Vigencia de la Oferta, Anexos y Aceptación

**Vigencia de la Oferta:** `30 días calendario` desde **`2026-12-04`** (`TRM $4.000`, sujeta a ajuste si varía `+/- 5 %`). **Anexos Integrados:** [01-comparativo-proveedores.xlsx](./01-comparativo-proveedores.xlsx), [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx), [03-diagrama-despliegue-g3.drawio](./03-diagrama-despliegue-g3.drawio), [05-acta-validacion.md](./05-acta-validacion.md) y [06-contrato-tdr-ans.md](./06-contrato-tdr-ans.md).
