# Acta de Reunión y Validación con Contraparte (`B5`) — Proyecto Nuvora

**Código de Acta:** `ACT-NUV-G3-05`  
**Fecha y Hora de Sesión:** `2026-12-04 · 16:42 – 17:01 COT` *(realizada antes del cierre oficial del `2026-12-05` `06:00 a. m. COT`)*  
**Medio:** Revisión remota de contraparte y validación formal por escrito en [GitHub Issue #1](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1) sobre [03-propuesta-tecnica-v1.0.pdf](./03-propuesta-tecnica-v1.0.pdf) y [04-presentacion-nuvora.html](./04-presentacion-nuvora.html)

---

## 1. Participantes (Solo Usuarios de GitHub o Roles — Cero Datos Personales)

| Participante | Rol en la Sesión | Usuario de GitHub |
| :--- | :--- | :--- |
| **Proponente Técnico / Líder de Proyecto** | Exposición técnica, cronograma EDT y presupuesto oficial `v1.0` | `@edwin-esquivel-ADSO` (Ficha `3413974`) |
| **Contraparte Evaluadora (Rol Cliente Plazoleta)** | Revisión operativa de caja, garantías, ANS y validación comercial | `@covaleda402` *(Ficha `3413974` — par evaluador externo a la autoría del doc)* |

---

## 2. Resumen de Presentación y Puntos Evaluados

1. El proponente expuso la presentación ejecutiva de `10` diapositivas (`04-presentacion-nuvora.html`) centrada en la necesidad de **San Pedro Plaza (Neiva)**: búsqueda por presupuesto `$COP` y eliminación de doble redención QR en mostrador.
2. Se revisó el presupuesto `v1.0` (**`$37.250.512 COP` Año 1** con margen `15 %` e IVA `19 %` al final; **`$7.749.488 COP`** debajo del techo **Variante A** de `$45.000.000 COP`) y el cronograma de **`37 días hábiles`**.
3. La contraparte validó la selección de **AWS Lightsail IPv4 (`$27 USD/mes`)** y el esquema `PostgreSQL 18 3FN`, planteando **`5` observaciones concretas** enfocadas en contingencia física del lector, ventana `RPO` antes del mediodía, alcance `DIAN`, capacitación de turnos rotativos y apps nativas.

---

## 3. Registro de Sugerencias Recibidas, Clasificación y Decisiones (`SUG-01` a `SUG-05`)

| ID | Sugerencia / Objeción de la Contraparte | Clasificación | Prioridad | Decisión y Justificación | Impacto Cuantificado en Costo, Plazo y Riesgo |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **`SUG-01`** | *"Incluir un segundo lector óptico QR USB como respaldo físico inmediato en mostrador ante daño de cable en hora pico."* | **Aceptada** | Alta | Se incorpora `+1` lector 2D USB HID en `FT-04` (`B2-06`: `1 → 2` unidades) garantizando relevo en `5 s`. | **Costo base:** `+$220.000 COP` (`+$308.000` neto aprox. con margen `15%` + IVA `19%`). **Plazo:** `0 d` (`T10` tiene `16 d` de holgura). **Riesgo:** Mitiga `R3`. |
| **`SUG-02`** | *"Realizar copia de seguridad también antes o al inicio del mediodía para no perder las promociones/canjes de la mañana (`RPO <= 12 h`)."* | **Negociada** | Alta | Se descarta comprar réplica DB costosa, pero se **acuerda programar `pg_dump` cifrado cada `12 h` (`02:00` y `12:00 COT`)** dentro de los `40 GB` existentes. | **Costo base:** **`$0 COP`** (absorbido en cuota BD y `B2-10`). **Plazo:** `0 d`. **ANS `B6`:** `RPO` mejora de `<= 24 h` a **`<= 12 h`**. |
| **`SUG-03`** | *"Integrar el validador QR directamente con los sistemas registradores y facturación electrónica `DIAN` de cada franquicia."* | **Rechazada** | Baja *(Fase 2)* | Excluida del piloto `Variante A`: cada local opera un software fiscal distinto con credenciales independientes, excediendo el plazo (`37 d`) y tope (`$45M`). | **Costo:** `$0` (`v1.1`). **Plazo:** `0 d`. **Riesgo:** Evita materializar `R6` manteniendo alcance acotado. |
| **`SUG-04`** | *"Ampliar las horas de capacitación presencial para cubrir rotación de cajeros en turnos de tarde y fin de semana."* | **Aceptada** | Media | Se amplía la partida `B2-09` de **`10 h` a `14 h`** (`+4 h` prácticas presenciales en dos jornadas dentro de `T11`). | **Costo base:** `+$168.000 COP` (`4 h × $42.000`; `+$235.199` neto c/ margen + IVA). **Plazo:** `0 d` (`T11` mantiene `3 d`). **Riesgo:** Mitiga `R5`. |
| **`SUG-05`** | *"Desarrollar aplicación móvil nativa descargable en Play Store y App Store adicional al portal web."* | **Rechazada** | Baja *(Fase 2)* | Se conserva enfoque **Web/PWA responsiva** (`FT-01`): evita fricción de descarga a visitantes ocasionales y evita sobrecosto `> $18M`. | **Costo:** `$0`. **Plazo:** `0 d`. Protege viabilidad dentro de `Variante A`. |

---

## 4. Impacto Financiero Consolidado (`v1.0` → `v1.1` · Orden Anexo D)

| Indicador Presupuestal (`02-presupuesto-nuvora.xlsx`) | Propuesta Inicial `v1.0` | Variación Neta (`SUG-01` + `SUG-04`) | Propuesta Ajustada **`v1.1`** |
| :--- | :---: | :---: | :---: |
| Subtotal Directo/Indirecto (Sin Contingencia) | `$24.747.508` | `+$388.000` (`$220k` + `$168k`) | **`$25.135.508`** |
| Reserva de Contingencia (`R1`–`R5`) | `$1.860.000` (`7,52 %`) | `$0` *(mismos 5 riesgos)* | **`$1.860.000`** (`7,40 %`) |
| **Costo Base Total (`Subtotal + Contingencia`)** | **`$26.607.508`** | **`+$388.000`** | **`$26.995.508`** |
| Precio Venta Antes de IVA (`Margen 15 % = Costo / 0,85`) | `$31.302.951` | `+$456.470` | **`$31.759.421`** |
| IVA Legal `19 %` (al final sobre Precio Gravable) | `$5.947.561` | `+$86.729` | **`$6.034.290`** |
| **PRECIO TOTAL CLIENTE CON IVA (AÑO 1)** | **`$37.250.512 COP`** | **`+$543.199 COP`** | **`$37.793.711 COP`** |
| **Holgura bajo Tope Variante A (`$45.000.000`)** | `$7.749.488 COP` | `-$543.199 COP` | **`$7.206.289 COP`** *(Cumple tope)* |

---

## 5. Compromisos y Constancia Escrita de la Contraparte (`Rubricas_G3 C5`)

1. **Proponente (`@edwin-esquivel-ADSO`):** Aplicar los ajustes `SUG-01`, `SUG-02` y `SUG-04` en la hoja `4_Presupuesto_v1_1_Ajustado`, el diagrama `03-diagrama-despliegue-g3.svg`, el ANS [06-contrato-tdr-ans.md](./06-contrato-tdr-ans.md) y [07-propuesta-tecnica-v1.1.md](./07-propuesta-tecnica-v1.1.md).
2. **Contraparte (`@covaleda402`):** Confirmación escrita de revisión, sugerencias `[SUG-01]`–`[SUG-05]` y aceptación para `v1.1` publicada en [Issue #1 (#issuecomment-7425427901)](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901).

> **Constancia Verificable de Ejecución Real (`2026-12-04`):**  
> - `[x]` Sesión y revisión ejecutadas con la contraparte `@covaleda402` (`Fecha real: 2026-12-04 16:42 – 17:01 COT` · Issue abierto en [Issue #1](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1)).  
> - `[x]` Confirmación escrita verificable publicada por `@covaleda402` (`2026-12-04T22:01:22Z` / `17:01:22 COT`): https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901.
