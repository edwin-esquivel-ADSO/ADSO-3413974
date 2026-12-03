# Propuesta Técnica y Económica Oficial (`v1.0`) — Proyecto Nuvora

**Código del Documento:** `NUV-PROP-G3-v1.0` · **Fecha:** `2026-12-03` · **Versión:** `1.0 (Línea Base Piloto)`  
**Escenario Contratado:** **Variante A** (`60` usuarios totales, `15` concurrentes pico, `1` sede piloto en Neiva, `>= 99,0 %` SLA mensual, Tope Año 1 `$45.000.000 COP`)  
**Proponente Responsable:** `edwin-esquivel-ADSO` (Ficha `3413974`) · **Cliente Destinatario:** Administración Operativa Plazoleta de Comidas (**Centro Comercial San Pedro Plaza, Neiva**)

| Atributo de Oferta (`v1.0`) | Valor Oficial |
| :--- | :--- |
| **Solución Ofertada** | **Nuvora** — Plataforma Web de Promociones por Presupuesto y Redención Única QR |
| **Duración de Implementación** | **`37 días hábiles`** (`~7,4 semanas` calendario, `4` hitos, EDT de `12` paquetes) |
| **Inversión Total Año 1 (con Margen `15 %` + IVA `19 %` al final)** | **`$37.250.512 COP`** (`$7.749.488 COP` bajo el tope Variante A de `$45.000.000`) |
| **Proyección TCO Cliente `36` Meses (con IVA)** | **`$48.439.310 COP`** (`Año 1` + `24 meses` de operación cloud IPv4, BD, dominio y soporte) |

---

## 1. Resumen Ejecutivo

Los visitantes de la plazoleta de comidas de **San Pedro Plaza (Neiva)** dedican tiempo excesivo recorriendo vitrinas para identificar combos ajustados a su presupuesto en **`$COP`**, mientras los locatarios enfrentan pérdida de control y redenciones múltiples cuando publican cupones estáticos por redes o imágenes.

**Nuvora (`v1.0`)** soluciona ambos frentes mediante una **arquitectura web de 3 capas** (`SPA React 18 + Vite + TypeScript`, `API Node.js/TypeScript` con patrones `Strategy` y `Facade`, y `PostgreSQL 18` en `3FN` con `11` tablas) conectada a un punto físico compacto de mostrador (`FT-04`): el visitante filtra por su dinero disponible, emite un **cupón QR con expiración estricta de `2 horas` sincronizada contra reloj servidor (`NTP`)**, y el cajero valida el canje en **`<= 1,5 s`** bajo bloqueo transaccional único (`SELECT ... FOR UPDATE`), dejando trazabilidad inmutable en `auditoria_logs`.

La oferta llave en mano para el **Año 1 asciende a `$37.250.512 COP`** (incluyendo `409,34 h` PERT, gestión QA `10 %`, hardware nuevo de caja `FT-04`, hosting cloud `AWS Lightsail IPv4` + BD administrada por `12` meses, `10 h` de capacitación presencial, reserva de contingencia calculada de **`$1.860.000 COP`**, margen comercial del `15 %` e IVA legal del `19 %` aplicado al final), entregada en **`37 días hábiles`** con **`$7.749.488 COP`** de ahorro respecto al presupuesto máximo de la **Variante A**.

---

## 2. Entendimiento de la Necesidad y Objetivos del Proyecto

- **Dolores operativos actuales:**
  - Congestión en horas pico (`12:00–14:00` y fines de semana) por indecisión de compra basada en presupuesto.
  - Imposibilidad de impedir doble canje de capturas de pantalla o cupones promocionales en franjas horarias cortas.
  - Ausencia de métricas reales por local sobre cupones emitidos vs. efectivamente redimidos (`RF19`).
- **Objetivo General:** Implantar y operar durante `36` meses la plataforma **Nuvora** en la plazoleta piloto de San Pedro Plaza (`60` usuarios totales, `15` concurrentes pico, `1` sede) garantizando **`0 %` de doble redención**, disponibilidad **`>= 99,0 %` mensual** y control presupuestal bajo `$45.000.000 COP` en Año 1.
- **Objetivos Específicos Medibles:**
  1. Entregar `20/20` requisitos funcionales (`RF01`–`RF20`) y `10/10` no funcionales (`RNF01`–`RNF10`) en **`37 días hábiles`**.
  2. Mantener latencia **`P95 <= 350 ms`** en filtro por presupuesto y **`<= 1.500 ms`** en validación atómica QR (`RNF01`).
  3. Garantizar protección de datos personales desde el diseño (`usuarios.autoriza_datos` bajo `Ley 1581 de 2012`) y cifrado `Argon2id` + `TLS 1.3` (`RNF02`).

---

## 3. Alcance del Servicio (Inclusiones, Exclusiones y Supuestos)

### 3.1 Módulos y Capacidades Incluidas (`M01`–`M10` · `4` Roles RBAC)
- **`VISITANTE`:** Registro con consentimiento explícito `Ley 1581`, recuperación de contraseña por correo `SMTP/API TLS :587` (`RF03`), directorio de locales, filtro exacto por presupuesto `$COP`, promociones regulares/relámpago y billetera de cupones QR dinámicos (`2 h`, flujo UX de `5` pasos).
- **`LOCATARIO`:** Gestión de perfil público del negocio (`CU-09`), catálogo de platos/combos, creación y control de promociones con estrategias de vigencia regular o franja horaria (`IEstrategiaVigencia`) y límite de cupos.
- **`CAJERO`:** Módulo `ValidadorCajaUI` (`CU-10` / `CU-11`) con lectura mediante escáner 2D USB HID y campo alfanumérico de respaldo, cambio atómico **`EMITIDO → REDIMIDO`** vía `FachadaCanjeMostrador` y mensajes visuales claros (`aprobado`/`rechazado`).
- **`ADMINISTRADOR`:** Gestión de cuentas/categorías, métricas agregadas (`RF19`) y auditoría inmutable de lectura sobre `auditoria_logs`.
- **Infraestructura y Capacitación incluidas:** `12` meses de `AWS Lightsail IPv4` + `PostgreSQL 18`, dominio `.com` + `TLS 1.3`, capa gratuita `SMTP/API :587` (`RF03`), `1` kit hardware de caja (`1` Mini-PC N100 + `1` lector 2D USB HID) y **`10 horas`** de capacitación presencial en sitio.

### 3.2 Exclusiones Explícitas (`Fuera de Alcance v1.0`)
No forman parte de esta propuesta (y requerirán adendo de **Fase 2** según riesgo `R6`):
- Pasarelas de pagos electrónicos (`PSE`, tarjetas débito/crédito) ni datáfonos bancarios (`PCI-DSS`).
- Integración con software de facturación electrónica `DIAN` o sistemas contables `ERP` propios de cada franquicia.
- Módulo de domicilios externos, seguimiento GPS continuo o expansión multi-sede fuera del piloto.
- Desarrollo de aplicaciones nativas descargables en App Store / Play Store ni obra eléctrica/cableado físico del centro comercial.

### 3.3 Supuestos de Planificación (`Variante A`)
1. La operación piloto aplica para **`1` sede**, **`60` usuarios totales** y **`15` concurrentes pico**, con `TRM` de referencia **`$4.000 COP/USD`**.
2. El punto de mostrador en San Pedro Plaza dispone de energía eléctrica regulada `110 V`, enlace Internet estable (`>= 10 Mbps`) y monitor `HDMI/DisplayPort` (`Full HD`) existente.
3. Todas las horas de expiración de cupones (`2 h`) y franjas relámpago se validan contra el reloj servidor sincronizado por `NTP` (`RN-05`).

---

## 4. Solución Tecnológica, Arquitectura y Diagrama de Despliegue (`v1.0`)

Nuvora implementa una **arquitectura de 3 capas desacopladas** (`RNF07`) reutilizando el stack frontend **`React 18.3 + Vite 5.4 + TypeScript 5.6`** validado en `24-week` conectado al backend **`Node.js / TypeScript`** (`Strategy` y `Facade` de `G2-P1`) y **`PostgreSQL 18`** (`11` tablas `3FN`, `15` FK, `6` UNIQUE, `15` CHECK, `3` índices de `G2-P2`):

![Diagrama de Despliegue Ajustado G3 v1.0 — Nuvora Variante A](./03-diagrama-despliegue-g3-v1.0.svg)

*(Fuente editable: [03-diagrama-despliegue-g3-v1.0.drawio](./03-diagrama-despliegue-g3-v1.0.drawio)).*

| Nodo en Despliegue | Ficha (`A2`) | Especificación Asignada (`v1.0`) | Protocolo / Seguridad | Trazabilidad a `B2` |
| :--- | :---: | :--- | :--- | :--- |
| **`NodoCliente` (Visitante & Caja POS)** | `FT-01` + `FT-04` | SPA navegadores + `1` Mini-PC N100 (`8GB/256GB`) + `1` lector 2D USB | `HTTPS :443` (`TLS 1.3` / JSON) | `B2-01` + `B2-05`/`B2-06` |
| **`NodoApp` (`AWS Lightsail IPv4`)** | `FT-03` | Linux LTS `2 GB RAM`, `2 vCPU`, `60 GB SSD`, **IPv4 pública**, `NTP`, `SMTP :587` (`RF03`) | Firewall `:80/:443`, `SSH` llave | `B2-04` + `B2-07` (`$12/mes`) |
| **`NodoDatos` (`PostgreSQL 18`)** | `FT-02` | Administrada `1 GB RAM`, `1 vCPU`, `40 GB SSD` (`11` tablas `3FN`) | `TCP/TLS :5432` solo subred privada | `B2-08` (`$15/mes`) |
| **`NodoRespaldo` (`Backup SFTP`)** | `FT-02` | `pg_dump` diario `02:00 COT` cifrado `AES-256`, retención `30 d` | `SFTP :22` cifrado | `B2-08` + `B2-10` |

---

## 5. Especificaciones Técnicas de Hardware, Software y Capacidad

El detalle completo de especificaciones neutrales sin requerir marcas, dimensiones de licencias y métricas de capacidad reside en el **Producto 1 (`G3-P1-esquivel`)**:
- **Plantilla e Índice de Fichas (`FT-01` a `FT-04`):** [01-formato-ficha-tecnica.md](../G3-P1-esquivel/01-formato-ficha-tecnica.md) y [02-fichas-tecnicas-diligenciadas.md](../G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md).
- **Licencias (`9` componentes + `7` deps código + libs API):** [04-dimensionamiento-licencias.md](../G3-P1-esquivel/04-dimensionamiento-licencias.md) (stack `MIT`/`Apache-2.0`/`PG`, `$0` costo licencias OSS, cero riesgo *copyleft* `GPL`).
- **Condiciones Operativas (`8` parámetros):** [05-condiciones-tecnicas.md](../G3-P1-esquivel/05-condiciones-tecnicas.md) (`20 RPS`, ancho de banda `~17,8 GB/mes` frente a `3 TB` incluidos, `< 75 %` RAM pico a `20` conc., `< 22 %` disco BD al mes `36`).

---

## 6. Metodología de Ejecución, EDT y Ruta Crítica (`CPM` — `37` Días Hábiles)

Ejecución iterativa en `4` hitos verificables (`H1`–`H4`) sobre **`12` paquetes de trabajo** (`T01`–`T12`) con cálculo formal de inicio/fin temprano (`ES/EF`), tardío (`LS/LF`) y holgura (`H = LS - ES`) en **días hábiles**:

| ID | Paquete EDT / Actividad | Dur. (d) | Predec. | `ES` | `EF` | `LS` | `LF` | Holgura (`H`) | ¿Crítica? | Hito |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`T01`** | Acta de inicio, entorno Dev/Git y validación alcance | `4` | `—` | `0` | `4` | `0` | `4` | **`0 d`** | **Sí** | `H1`: Arranque (`d4`) |
| **`T02`** | Esquema `PostgreSQL 18` `3FN` (`11` tablas) e índices | `5` | `T01` | `4` | `9` | `4` | `9` | **`0 d`** | **Sí** | — |
| **`T03`** | API Autenticación `Argon2id`, `RBAC` (`4` roles), `SMTP :587` y `Ley 1581` | `6` | `T02` | `9` | `15` | `9` | `15` | **`0 d`** | **Sí** | — |
| `T04` | API Catálogo locales, categorías `N:M` y filtro `$COP` | `5` | `T02` | `9` | `14` | `10` | `15` | `1 d` | No | — |
| **`T05`** | Motor Promociones (`Strategy`) y Billetera QR (`2 h` NTP) | `6` | `T03, T04` | `15` | `21` | `15` | `21` | **`0 d`** | **Sí** | `H2`: Core QR (`d21`) |
| **`T06`** | Validador Caja (`Facade` + `FOR UPDATE` + bitácora) | `6` | `T05` | `21` | `27` | `21` | `27` | **`0 d`** | **Sí** | — |
| `T07` | UI SPA `React + Vite` (`WCAG 2.2 AA`, `5` pasos UX) | `5` | `T03, T04` | `15` | `20` | `22` | `27` | `7 d` | No | — |
| `T08` | Provisionamiento Cloud `Lightsail IPv4`, `TLS` y `SFTP` | `4` | `T02` | `9` | `13` | `23` | `27` | `14 d` | No | — |
| **`T09`** | Pruebas E2E, concurrencia QR, seguridad OWASP y carga | `5` | `T06, T07, T08` | `27` | `32` | `27` | `32` | **`0 d`** | **Sí** | `H3`: QA OK (`d32`) |
| `T10` | Compra, alistamiento y prueba física Kit POS (`FT-04`) | `3` | `T08` | `13` | `16` | `29` | `32` | `16 d` | No | — |
| **`T11`** | Capacitación presencial en plazoleta (`10 h` `v1.0`) | `3` | `T09, T10` | `32` | `35` | `32` | `35` | **`0 d`** | **Sí** | — |
| **`T12`** | Paso a producción piloto, marcha blanca y Acta Final | `2` | `T11` | `35` | `37` | `35` | `37` | **`0 d`** | **Sí** | **`H4`: Go-Live (`d37`)** |

- **Ruta Crítica (`Holgura = 0`):** **`T01 → T02 → T03 → T05 → T06 → T09 → T11 → T12` = `37 días hábiles`** (`~7,4` semanas).

---

## 7. Equipo del Proyecto y Roles Operativos (`3` Integrantes de Ingeniería)

| Rol del Equipo Ejecutor | Responsabilidades en Implementación (`T01`–`T12`) | Dedicación Clave |
| :--- | :--- | :--- |
| **Líder Técnico, Backend y Base de Datos (`edwin-esquivel-ADSO`)** | Diseño e implementación DDL `PostgreSQL 18`, API `Node.js/TS` (`Strategy/Facade`), bloqueo `FOR UPDATE`, pruebas SQL y gestión de riesgos/presupuesto. | `T01`, `T02`, `T03`, `T05`, `T06`, `T09` |
| **Desarrollador Frontend y Experiencia de Usuario (`UI/UX`)** | Construcción de vistas SPA (`React 18 + Vite + TS`), flujo de `5` pasos, accesibilidad `WCAG 2.2 AA`, `ValidadorCajaUI` y reintentos offline `RNF08`. | `T04`, `T07`, `T09`, `T11` |
| **Ingeniero de Infraestructura, QA y Soporte en Sitio** | Despliegue `AWS Lightsail IPv4`, certificados `TLS 1.3`, `NTP`, backups `AES-256`, alistamiento hardware POS `FT-04`, capacitación y soporte mensual. | `T08`, `T09`, `T10`, `T11`, `T12` |

---

## 8. Presupuesto Oficial `v1.0` y Costos Consolidados (`B2`)

Resumen financiero oficial del libro [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx) (`Hoja 2_Presupuesto_v1_0`), aplicando **Margen sobre el Precio (`15 %` = `Costo Base / 0,85`)** e **IVA legal (`19 %`) al final sobre la venta gravable**:

| Línea Presupuestal (`v1.0` · `TRM $4.000`) | Año 1 (`12 Meses`) | Horizonte `36 Meses` |
| :--- | :---: | :---: |
| Subtotal **Hardware POS** (`B2-05` Mini-PC + `B2-06` `1` Lector 2D) | `$1.420.000` | `$1.420.000` |
| Subtotal **Software, Talento PERT (`409,34h`), QA (`10%`), Nube IPv4, Capacitación (`10h`) y Soporte** | `$23.327.508` | `$31.319.508` |
| **Subtotal Base Sin Contingencia** | **`$24.747.508`** | **`$32.739.508`** |
| `(+) Reserva de Contingencia` (`R1`–`R5` cubiertos, **`7,52 %`**) | `$1.860.000` | `$1.860.000` |
| **(=) Costo Base Total (`Subtotal + Contingencia`)** | **`$26.607.508`** | **`$34.599.508`** |
| **(=) Precio Venta Antes de IVA (`Costo Base / (1 - 0,15)`)** *(Utilidad `$4.695.443` Año 1)* | **`$31.302.951`** | **`$40.705.303`** |
| `(+) IVA Legal 19 %` *(aplicado al final sobre Precio Gravable)* | `$5.947.561` | `$7.734.007` |
| **(=) PRECIO TOTAL AL CLIENTE CON IVA (`v1.0`)** | **`$37.250.512 COP`** | **`$48.439.310 COP`** |
| **Holgura Disponible bajo Tope Variante A (`$45.000.000`)** | **`$7.749.488 COP`** | — |

---

## 9. Matriz de Riesgos y Estrategia de Mitigación (`Anexo B`)

| ID | Riesgo Identificado | Causa Raíz | Prob. | Impacto (`COP`) | Valor Esperado (`P×I`) | ¿Cubre Reserva? | Respuesta y Responsable |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `R1` | Doble redención concurrente en almuerzos | Dos cajas escanean el mismo QR | `15 %` | `$2.400.000` | **`$360.000`** | **Sí** | Mitigar: `SELECT ... FOR UPDATE` + `UNIQUE` (Líder Backend) |
| `R2` | Latencia en BD cloud en campañas pico | Ráfaga puntual `> 15` usuarios | `25 %` | `$1.800.000` | **`$450.000`** | **Sí** | Mitigar: índices B-Tree + `2 vCPU` + upgrade rápido (Infra.) |
| `R3` | Falla física de lector QR USB en caja | Golpe o daño de cable en mostrador | `30 %` | `$1.100.000` | **`$330.000`** | **Sí** | Mitigar: respaldo ingreso manual UI (`RF16`) (Soporte POS) |
| `R4` | Desfase horario o microcorte Wi-Fi local | Reloj cliente o red local inestable | `20 %` | `$1.500.000` | **`$300.000`** | **Sí** | Mitigar: reloj `NTP` servidor + reintentos `RNF08` (API/Front) |
| `R5` | Resistencia o error de cajeros al validar | Rotación de personal en caja | `35 %` | `$1.200.000` | **`$420.000`** | **Sí** | Mitigar: `10 h` capacitación práctica + guía rápida (Líder Proy.) |
| `R6` | Solicitud tardía de pasarela bancaria / DIAN | Expectativa externa al piloto | `10 %` | `$4.000.000` | `$400.000` | **No** *(Alcance)* | Evitar / Rechazar en alcance: control de cambios Fase 2 (Gerencia) |
| **TOTAL** | **Reserva de Contingencia Exacta (`B2`)** | **Suma `R1` a `R5` cubiertos** | — | — | **`$1.860.000`** | **`7,52 %`** | Liberable solo contra riesgo materializado con acta |

---

## 10. Garantías, Soporte Técnico y Acuerdos de Nivel de Servicio (`ANS v1.0`)

1. **Garantía de Software (`FT-01`):** `90 días` calendario posteriores al acta de entrega en producción (`H4`), cubriendo corrección sin costo adicional de cualquier defecto funcional respecto a `RF01`–`RF20` o bloqueo de concurrencia.
2. **Garantía de Hardware (`FT-04`):** `12 meses` de garantía comercial legal en Colombia (`Ley 1480 de 2011`) con factura del proveedor para el Mini-PC N100 y lector óptico 2D USB.
3. **Soporte Técnico Mensual (`B2-10`):** La plataforma corre `24/7` (`>= 99,0 %`) cubriendo el horario comercial `08:00–22:00 COT` (`RNF06`), y el soporte humano prioritario atiende en la misma franja **`08:00–22:00 COT`** (lunes a domingo):

| Métrica ANS (`v1.0`) | Meta Comprometida | Fuente de Medición / Ventana y Compensación |
| :--- | :---: | :--- |
| **Disponibilidad mensual** | **`>= 99,0 %`** (`<= 7 h 12 min/mes`) | Sondeo sintético cada `60 s`; mantenimiento `02:00–03:30 COT`. Crédito `5 %` mensual por cada `0,5 %` bajo meta. |
| **Tiempo respuesta QR (`P95`)** | **`<= 1.500 ms`** (catálogo `<= 350 ms`) | Logs API `MotorCuponesCanje` (`RNF01`). Optimización prioritaria `< 24 h` y crédito `3 %` si persiste `> 3 d`. |
| **Recuperación (`RPO` / `RTO`)** | **`RPO <= 24 h`** · **`RTO <= 30 min`** | Backup diario `02:00 COT` cifrado `AES-256` a SFTP + simulacro mensual. Crédito `5 %` si supera ventana. |
| **Atención incidentes (`S1`)** | Resp. `<= 30 min` · Sol. `<= 4 h` | Mesa de ayuda `08:00–22:00 COT`; crédito `3 %` sobre soporte mensual si supera límite por causa atribuible al operador. |

---

## 11. Condiciones Comerciales, Pagos, Datos Personales y Propiedad Intelectual

- **Esquema de Facturación Año 1:**
  1. **`40 %`** sobre la inversión inicial (`Desarrollo + QA + Hardware + Capacitación`) a la firma del Acta de Inicio (`H1`).
  2. **`30 %`** al aprobar la entrega funcional del núcleo promocional y billetera QR (`H2` — día `21`).
  3. **`30 %`** al aprobar el paso a producción piloto (`H4` — día `37`), más **`12` cuotas mensuales iguales** correspondientes a operación continua (`Cloud IPv4 + BD + Dominio + Soporte`).
- **Propiedad Intelectual (`Ley 23/1982`, `Ley 1450/2011 art. 28`, `Decisión 351`):** Los derechos morales y código fuente base permanecen en el autor/equipo proponente, otorgando al **Centro Comercial San Pedro Plaza** una **licencia comercial exclusiva de uso para `1` sede piloto (`Variante A`)** sobre dependencias 100 % permisivas (`MIT`, `Apache-2.0`, `PostgreSQL License`) y propiedad total del cliente sobre sus datos exportables (`pg_dump` sin *lock-in*).
- **Protección de Datos Personales (`Ley 1581/2012`, `Decreto 1074/2015 arts. 2.2.2.25.5.1/.2`):** El cliente actúa como **Responsable** y el operador tecnológico como **Encargado** bajo cláusula formal de **Transmisión** de datos hacia `AWS Lightsail`, con registro explícito de consentimiento (`usuarios.autoriza_datos`) y prohibición de comercialización de datos (`Ley 1273 de 2009`).

---

## 12. Vigencia de la Oferta, Cierre y Anexos Integrados

**Vigencia de la Propuesta:** **`30 días calendario`** a partir del **`2026-12-03`** (sujeta a confirmación si la `TRM` supera variación de `+/- 5 %` sobre `$4.000 COP/USD`). **Anexos Integrados:** [01-formato-ficha-tecnica.md](../G3-P1-esquivel/01-formato-ficha-tecnica.md), [02-fichas-tecnicas-diligenciadas.md](../G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md), [03-referente-tecnico-normativo.md](../G3-P1-esquivel/03-referente-tecnico-normativo.md), [04-dimensionamiento-licencias.md](../G3-P1-esquivel/04-dimensionamiento-licencias.md), [05-condiciones-tecnicas.md](../G3-P1-esquivel/05-condiciones-tecnicas.md), [01-comparativo-proveedores.xlsx](./01-comparativo-proveedores.xlsx), [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx), [03-diagrama-despliegue-g3-v1.0.drawio](./03-diagrama-despliegue-g3-v1.0.drawio) y [04-presentacion-nuvora.html](./04-presentacion-nuvora.html).
