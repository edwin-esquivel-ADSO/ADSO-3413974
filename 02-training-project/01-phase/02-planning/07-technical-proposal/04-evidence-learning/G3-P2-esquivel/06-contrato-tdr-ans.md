# Revisión Contractual, Matriz de Cumplimiento de TdR y Acuerdos de Nivel de Servicio (ANS `v1.1`)

**Código:** `G3-P2-B6` · **Fecha:** `2026-12-04` *(Cierre Post-Validación `B5`)* · **Autor:** `edwin-esquivel-ADSO`  
**Documento Contractual Evaluado:** [07-propuesta-tecnica-v1.1.md](./07-propuesta-tecnica-v1.1.md) + Anexos `FT-01`..`FT-04` y `02-presupuesto-nuvora.xlsx` (`5` hojas)  
**Marco Legal Aplicado:** [03-referente-tecnico-normativo.md](../G3-P1-esquivel/03-referente-tecnico-normativo.md)

---

## 1. Lista de Chequeo Contractual de Cláusulas Mínimas (`14` Ítems Verificados)

| # | Cláusula Contractual Esencial (`C7`) | Estado | Sección Exacta en `B7` (`07-propuesta-tecnica-v1.1.md`) | Resumen del Blindaje Jurídico y Técnico |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Partes, objeto y alcance funcional delimitado** | **Cumple** | `Encabezado`, `§ 1`, `§ 2` y `§ 3.1` | Entrega llave en mano de Nuvora (`RF01`–`RF20`, `4` roles `RBAC`, `1` sede piloto en San Pedro Plaza). |
| **2** | **Exclusiones expresas del alcance** | **Cumple** | `§ 3.2` y `§ 9 (R6)` | Pasarelas bancarias (`PSE`/tarjetas), facturación electrónica `DIAN`, domicilios, apps nativas y multi-sede fuera de contrato. |
| **3** | **Plazo, hitos y ruta crítica vinculante** | **Cumple** | `§ 6` (`H1`–`H4`, `37 d` hábiles) | `12` tareas con `ES/EF/LS/LF`; retrasos imputables al cliente en punto eléctrico, enlace o `HDMI` extienden plazo de mutuo acuerdo. |
| **4** | **Valor total, desglose, IVA y esquema de pagos** | **Cumple** | `§ 8`, `§ 11` y `B2 (4_Presupuesto_v1_1_Ajustado)` | **`$37.793.711 COP`** Año 1 (margen `15 %` + IVA `19 %` al final), TCO `36M` **`$48.982.509 COP`**, pagos `40 % / 30 % / 30 %` + mensualidades operativas. |
| **5** | **Propiedad intelectual y licencia (`Ley 23/1982`, `Ley 1450 art. 28`, `Decisión 351`)** | **Cumple** | `§ 11` y `A4 § 3` | Titularidad moral y código base en creador; licencia comercial exclusiva de uso para `1` sede piloto + propiedad plena del cliente sobre sus datos SQL. |
| **6** | **Protección de datos (`Ley 1581/2012` y `Decreto 1074/2015 arts. 2.2.2.25.5.1/.2`)** | **Cumple** | `§ 11` y `A3 Ref. 1` | Cliente = **Responsable**; proveedor = **Encargado** bajo contrato de **Transmisión** cloud en AWS (`usuarios.autoriza_datos` + `fecha_registro`, prohibido uso propio). |
| **7** | **Confidencialidad y reserva técnica (`Ley 1273/2009`)** | **Cumple** | `§ 11` | Reserva obligatoria sobre llaves `API`, credenciales `SSH/BD`, tarifas y métricas comerciales por `3` años tras terminar el contrato. |
| **8** | **Transferencia de conocimiento y capacitación** | **Cumple** | `§ 3.1`, `§ 6 (T11)` y `Registro Cambios (SUG-04)` | **`14 horas`** prácticas presenciales en plazoleta (`v1.1`) para cajeros y locatarios en dos jornadas + guía rápida de contingencia. |
| **9** | **Garantía técnica de software y hardware** | **Cumple** | `§ 10.1`, `§ 10.2` y `FT-01`/`FT-04` | `90 días` calendario de garantía software por defectos + `12 meses` de garantía legal comercial en Colombia (`Ley 1480`) para Kit POS (`2` lectores `v1.1`). |
| **10** | **Acuerdos de Nivel de Servicio (`ANS`) y compensaciones** | **Cumple** | `§ 10.3` y `B6 § 3` | Disponibilidad `>= 99,0 %` (`24/7`), latencia `<= 1,5 s`, `RPO <= 12 h`, `RTO <= 30 min` y soporte humano `08:00–22:00 COT`, con **créditos/compensaciones explícitas en las `4` métricas**. |
| **11** | **Control formal de cambios** | **Cumple** | `§ 9 (R6)` y `Registro Cambios` | Cualquier requerimiento externo (`SUG-03`/`SUG-05`) exige análisis de impacto en `EDT` y presupuesto y aprobación por adendo escrito previo. |
| **12** | **Seguridad de accesos, `RBAC` y bitácora inmutable** | **Cumple** | `§ 4` y `§ 5` | `4` roles `RBAC`, `Argon2id`, `TLS 1.3`, `:5432` aislado en subred privada, `SMTP :587` (`RF03`) y `auditoria_logs ON DELETE RESTRICT`. |
| **13** | **Terminación anticipada y reversibilidad de datos (*Exit Plan*)** | **Cumple** | `§ 11` y `A4 § 3` | Al término del contrato, entrega de dump `PostgreSQL` íntegro (`pg_dump` + diccionario) en `<= 5 días hábiles` sin secuestro de datos (*zero lock-in*). |
| **14** | **Entregables, criterios de aceptación y jurisdicción** | **Cumple** | `§ 6`, `§ 11` y `§ 12` | Vigencia `30` días, actas por hito `H1`–`H4`, arreglo directo `15` días y ley colombiana (`Neiva, Huila`). |

---

## 2. Matriz de Cumplimiento de Términos de Referencia (`TdR` — `7` Requisitos Simulados desde Variante A y `G1`/`G2`)

*(Aclaración metodológica `C7`: Al tratarse de un caso formativo sin licitación externa física, los **`7` TdR** siguientes fueron **simulados a partir de los requisitos de `Variante A` (`Anexo A`), `G1` y `G2`** y evaluados mediante la escala literal **`Cumple / Parcial / No cumple`**).*

| Código TdR | Exigencia Técnica o Económica Simulada | Criterio Mínimo Esperado | Evidencia y Valor Ofertado en `B7 (v1.1)` | Resultado (`Cumple / Parcial / No cumple`) |
| :---: | :--- | :--- | :--- | :---: |
| **`TDR-01`** | Cobertura funcional del piloto (`G1`/`G2`) | `20 RF` + `10 RNF` + `4` roles `RBAC` | `20/20 RF` (incl. `RF03` correo `:587`), `10/10 RNF`, `4` roles, `Strategy` + `Facade` (`§ 3.1`, `§ 4`). | **Cumple** |
| **`TDR-02`** | Tope presupuestal Año 1 (**Variante A**) | Precio total cliente `<= $45.000.000 COP` | **`$37.793.711 COP`** (`$7.206.289` bajo el tope — `§ 8` y `4_Presupuesto_v1_1_Ajustado`). | **Cumple** |
| **`TDR-03`** | Capacidad concurrente (**Variante A**) | `60` usuarios totales y `15` concurrentes pico | `2 vCPU / 2 GB RAM` IPv4 probada hasta `20 RPS` (`+33 %` margen — `§ 5`). | **Cumple** |
| **`TDR-04`** | Neutralidad de fichas y equipamiento caja | Especificaciones sin marcas + terminal caja | `FT-01`..`FT-04` neutrales + `1` Mini-PC + **`2` lectores 2D** *(supera mínimo con respaldo `SUG-01`)*. | **Cumple** |
| **`TDR-05`** | Seguridad antifraude y `Ley 1581` / `Decreto 1074` | Cero doble canje + autorización + contrato Encargado | `SELECT ... FOR UPDATE`, `Argon2id`, `TLS 1.3`, contrato **Transmisión** (`§ 11`). | **Cumple** |
| **`TDR-06`** | Continuidad y recuperación ante fallos | Respaldos diarios (`RPO <= 24 h`), `RTO <= 30 min` | **`RPO <= 12 h`** (`02:00 / 12:00 COT`) + `RTO <= 30 min` *(supera mínimo por `SUG-02`)*. | **Cumple** |
| **`TDR-07`** | Capacitación y transferencia operativa | Inducción operativa a cajeros y locatarios (`>= 10 h`) | **`14 horas` presenciales** cubriendo turnos rotativos (`§ 6 T11`) *(supera mínimo por `SUG-04`)*. | **Cumple** |

---

## 3. Acuerdos de Nivel de Servicio Definitivos (`ANS v1.1` Post-Acta `B5`)

*(Aclaración de horarios `M1`: La plataforma opera **`24/7`** con SLA **`>= 99,0 %`** cubriendo todo el horario comercial `08:00–22:00 COT` de `RNF06`, y la mesa de soporte humano atiende igualmente de **`08:00 a 22:00 COT`**, lunes a domingo. Todas las métricas incluyen **compensación explícita** por incumplimiento atribuible al operador).*

| ID ANS | Métrica Medible | Meta Comprometida (`v1.1`) | Ventana / Fuente de Medición | Protocolo de Escalado y Compensación Exigible |
| :---: | :--- | :---: | :--- | :--- |
| **`ANS-01`** | **Disponibilidad Mensual de Plataforma Web/API** | **`>= 99,0 %`** *(máx. `7 h 12 min/mes`)* | Sondeo sintético `/health` cada `60 s` (`24/7`): `(Min totales - Min caída no programada) / Min totales`. Excluye mantenimiento `02:00–03:30 COT`. | Alerta `< 1 min`; **compensación:** crédito del **`5 %` sobre la mensualidad de soporte (`B2-10`)** por cada bloque adicional de `0,5 %` por debajo de `99,0 %` (tope `30 %` mes). |
| **`ANS-02`** | **Latencia de Validación y Canje QR en Caja** | **`<= 1.500 ms` (`P95`)** · catálogo `<= 350 ms` | Percentil `95` mensual en logs API de `MotorCuponesCanje` (excluyendo falla del enlace Internet local del cliente). | Revisión de índices `PostgreSQL` / consultas en `< 24 h`; **compensación:** si `P95` supera `1.500 ms` por `>= 3` días en el mes sin mitigación, **crédito del `3 %` sobre `B2-10`** y ajuste de cómputo sin recargo al cliente ese mes. |
| **`ANS-03`** | **Recuperación ante Desastres (`RPO / RTO`)** | **`RPO <= 12 h`** *(v1.1)* · **`RTO <= 30 min`** | `pg_dump` cifrado `AES-256` a `SFTP :22` a las **`02:00` y `12:00 COT`** + simulacro mensual documentado de restauración. | Ejecución de runbook de restauración en `<= 30 min`; **compensación:** si falla copia o se exceden `30 min` de `RTO` por causa del operador, **crédito del `5 %` sobre `B2-10`** + re-ejecución auditada en `< 24 h`. |
| **`ANS-04`** | **Atención y Solución de Incidentes (`08:00–22:00 COT`)** | **`S1` Crítico**: Resp. `<= 30 min`, Sol. `<= 4 h`<br>**`S2` Alto**: Resp. `<= 2 h`, Sol. `<= 8 h` | Ticket en mesa de ayuda durante horario comercial unificado (`08:00–22:00 COT`, lunes a domingo). | Relevo inmediato al `2.º` lector USB o digitación manual (`< 1 min`); **compensación:** por cada incidente `S1` resuelto después de `4 h` por causa del operador, **crédito del `3 %` sobre `B2-10`** (o `2 h` de soporte evolutivo sin costo). |
