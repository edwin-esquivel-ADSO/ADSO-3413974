# Presupuesto Oficial Detallado (Software, Hardware, Contingencia, Margen e IVA) — Proyecto Nuvora

**Código:** `G3-P2-B2` · **Libro Excel Vinculado:** [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx) (`5` hojas con fórmulas y caché `<v>` en vivo)  
**Fecha:** `2026-12-04` · **Autor:** `edwin-esquivel-ADSO` · **TRM:** `$4.000 COP / USD` · **Escenario:** **Variante A** (Tope Año 1: `$45.000.000 COP`)

---

## 1. Convenciones Financieras Aplicadas (`Anexo D Rubricas_G3`)

1. **Separación Estricta (`C2`):** Cada partida declara explícitamente **Categoría**, **Tipo (`Software / Servicio` o `Hardware`)**, **Clasificación (`Directo / Indirecto`)**, **Recurrencia (`Único / Recurrente`)** y **trazabilidad exacta al nodo/componente** del diagrama de despliegue o `"Excluido de nodo"`, respaldada con subtotales automáticos **`=SUMIF(...)`** en Excel.
2. **Reserva de Contingencia Calculada (`R1`–`R5`):** Suma exacta de los valores esperados (`Probabilidad × Impacto`) de los `5` riesgos cubiertos (`Anexo B`) = **`$1.860.000 COP`** (`7,52 %` en `v1.0` y `7,40 %` en `v1.1`, dentro de `5 %–15 %`).
3. **Orden Exacto Margen Comercial (`15 %`) e IVA Legal (`19 %`) al Final:**
   - `Subtotal + Contingencia = Costo Base Total`.
   - `Precio de Venta Antes de IVA = Costo Base Total / (1 - 0,15)` (margen real sobre venta, no recargo `× 1,15`).
   - `IVA Legal 19 % al final = Precio de Venta Sin IVA × 19 %` → `Precio Total al Cliente con IVA`.

---

## 2. Base de Riesgos y Contingencia (`Hoja 1_Riesgos_Contingencia`)

| ID | Riesgo (`Anexo B`) | Prob. | Impacto (`COP`) | Valor Esperado (`P×I`) | ¿Cubre Reserva? | Reserva Aplicada |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `R1` | Doble redención concurrente en hora pico almuerzos | `15 %` | `$2.400.000` | `$360.000` | **Sí** | `$360.000` |
| `R2` | Sobreconsumo o latencia en BD cloud en campañas pico | `25 %` | `$1.800.000` | `$450.000` | **Sí** | `$450.000` |
| `R3` | Falla física de lector QR USB o demora de hardware en caja | `30 %` | `$1.100.000` | `$330.000` | **Sí** | `$330.000` |
| `R4` | Desfase horario o caída temporal de red en plazoleta | `20 %` | `$1.500.000` | `$300.000` | **Sí** | `$300.000` |
| `R5` | Resistencia operativa o error de cajeros al usar validador | `35 %` | `$1.200.000` | `$420.000` | **Sí** | `$420.000` |
| `R6` | Solicitud tardía de integración bancaria o facturación `DIAN` | `10 %` | `$4.000.000` | `$400.000` | **No** *(Fuera alcance)* | `$0` |
| **TOTAL** | **Reserva de Contingencia Incorporada a B2** | — | — | `$2.260.000` bruto | **5 cubiertos (`R1–R5`)** | **`$1.860.000`** |

---

## 3. Desglose Comparativo `v1.0` (`2_Presupuesto_v1_0`) vs. `v1.1` (`4_Presupuesto_v1_1_Ajustado`)

### 3.1 Detalle por Ítems y Trazabilidad Arquitectónica (`6` Categorías)

| Ítem | Categoría (`Excel`) | Concepto | Tipo | Clasif. | Recurrencia | Nodo / Componente Diagrama (`G3`) | **`v1.0` Año 1** | **`v1.1` Año 1** | **Años 2–3 (`24M`)** |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| `B2-01` | `1. Talento Humano` | Desarrollo Ingeniería SW (`409,34 h` PERT × `$42.000`) | SW / Ing. | Directo | Único | `AppWeb` + `ValidadorCajaUI` + Capa Lógica | `$17.192.280` | `$17.192.280` | `$0` |
| `B2-02` | `1. Talento Humano` | Gestión ágil y aseguramiento QA transversal (`10 %`) | SW / QA | Indirecto | Único | **Excluido de nodo** (gestión y QA transversal) | `$1.719.228` | `$1.719.228` | `$0` |
| `B2-03` | `2. Licencias` | Licencias runtime & stack (`React 18+Vite+TS / Node / PG 18`) | SW (OSS) | Directo | Único | `NodoApp` + `NodoDatos` (`MIT / Apache / PG`) | `$0` | `$0` | `$0` |
| `B2-04` | `2. Licencias` | Dominio `.com` + Certificado TLS (`$15 USD/año`) | Servicio | Directo | Recurrente | `NodoApp` (Borde `HTTPS :443`) | `$60.000` | `$60.000` | `$120.000` |
| `B2-05` | `3. Hardware / Infra. Física` | Mini-PC Nuevo `Intel N100` (`8GB/256GB`, `FT-04`) | **Hardware** | Directo | Único | `NodoCliente` — `ValidadorCajaUI` | `$1.200.000` | `$1.200.000` | `$0` |
| `B2-06` | `3. Hardware / Infra. Física` | Lector Óptico QR 2D USB HID (`1` en `v1.0` → **`2` en `v1.1`**) | **Hardware** | Directo | Único | `NodoCliente` — `ValidadorCajaUI` (`SUG-01`) | `$220.000` | **`$440.000`** | `$0` |
| `B2-07` | `4. Nube y Operación` | Instancia Cloud IPv4 (`AWS Lightsail 2 GB/2 vCPU $12 USD`) | Servicio | Directo | Recurrente | `NodoApp` (Servidor Web/API + `SMTP :587` free) | `$576.000` | `$576.000` | `$1.152.000` |
| `B2-08` | `4. Nube y Operación` | PostgreSQL Administrada + Backup SFTP (`$15 USD/mes`) | Servicio | Directo | Recurrente | `NodoDatos` (`:5432`) + `NodoRespaldo SFTP :22` | `$720.000` | `$720.000` | `$1.440.000` |
| `B2-09` | `5. Capacitación y Soporte` | Capacitación Presencial (`10 h` `v1.0` → **`14 h` `v1.1`**) | Servicio | Directo | Único | **Excluido de nodo** (inducción en plazoleta `SUG-04`) | `$420.000` | **`$588.000`** | `$0` |
| `B2-10` | `5. Capacitación y Soporte` | Soporte mensual, monitoreo y pruebas `RTO/RPO` (`$220k/mes`) | Servicio | Directo | Recurrente | `NodoApp` + `NodoDatos (nuvora_db)` + `NodoRespaldo` | `$2.640.000` | `$2.640.000` | `$5.280.000` |

### 3.2 Subtotales Estructurales (`Fórmulas SUMIF` en Excel) y Liquidación Final (`Orden Anexo D`)

| Concepto de Resumen y Liquidación | **`v1.0` Año 1** | **`v1.1` Año 1** | **`v1.0` Total `36M`** | **`v1.1` Total `36M`** |
| :--- | :---: | :---: | :---: | :---: |
| Subtotal **Hardware Físico** (`SUMIF`) | `$1.420.000` | **`$1.640.000`** | `$1.420.000` | **`$1.640.000`** |
| Subtotal **Software, Talento, Nube y Soporte** | `$23.327.508` | **`$23.495.508`** | `$31.319.508` | **`$31.487.508`** |
| Costos **Directos** (`SUMIF`) / **Indirectos** (`SUMIF`) | `$23.028.280` / `$1.719.228` | **`$23.416.280`** / `$1.719.228` | `$31.020.280` / `$1.719.228` | **`$31.408.280`** / `$1.719.228` |
| Costos **Únicos** (`SUMIF`) / **Recurrentes** (`SUMIF`) | `$20.751.508` / `$3.996.000` | **`$21.139.508`** / `$3.996.000` | `$20.751.508` / `$11.988.000` | **`$21.139.508`** / `$11.988.000` |
| **SUBTOTAL GENERAL SIN CONTINGENCIA** | **`$24.747.508`** | **`$25.135.508`** | **`$32.739.508`** | **`$33.127.508`** |
| `(+) 6. Contingencia` (`R1`–`R5`, `7,52 %` / `7,40 %`) | `$1.860.000` | **`$1.860.000`** | `$1.860.000` | **`$1.860.000`** |
| **(=) COSTO BASE TOTAL (`Subtotal + Contingencia`)** | **`$26.607.508`** | **`$26.995.508`** | **`$34.599.508`** | **`$34.987.508`** |
| **(=) PRECIO VENTA SIN IVA (`Costo Base / 0,85` — Margen `15 %`)** | **`$31.302.951`** | **`$31.759.421`** | **`$40.705.303`** *(ver nota)* | **`$41.161.773`** |
| *Utilidad Comercial Neta (`15 %` sobre venta sin IVA)* | `$4.695.443` | **`$4.763.913`** | `$6.105.795` | **`$6.174.265`** |
| `(+) IVA Legal 19 %` *(aplicado al final sobre Precio Gravable)* | `$5.947.561` | **`$6.034.290`** | `$7.734.007` | **`$7.820.736`** |
| **(=) PRECIO TOTAL AL CLIENTE CON IVA** | **`$37.250.512 COP`** | **`$37.793.711 COP`** | **`$48.439.310 COP`** | **`$48.982.509 COP`** |
| Tope Presupuestal Variante A (Año 1) | `$45.000.000` | `$45.000.000` | — | — |
| **Holgura Disponible bajo Tope Variante A (Año 1)** | **`$7.749.488 COP`** | **`$7.206.289 COP`** | — | — |

*(Nota de redondeo en Años 2–3: En Excel `=2*ROUND((J26/2)/(1-$I$27),0)` calcula `2 × ROUND($3.996.000 / 0,85) = 2 × $4.701.176 = $9.402.352` por periodo anual, garantizando suma exacta al peso frente a las hojas `3_Flujo_36_Meses_v1_0` y `5_Flujo_36_Meses_v1_1`).*

---

## 4. Flujo Consolidado por Año (`v1.1` — `Hoja 5_Flujo_36_Meses_v1_1`)

| Concepto Financiero | Año 1 (`Meses 1–12`) | Año 2 (`Meses 13–24`) | Año 3 (`Meses 25–36`) | Total `36 Meses` |
| :--- | :---: | :---: | :---: | :---: |
| Inversión Única (`Dev + QA + HW POS + Capacitación`) | `$21.139.508` | `$0` | `$0` | `$21.139.508` |
| Operación Recurrente (`Cloud IPv4 + BD + Dominio + Soporte`) | `$3.996.000` | `$3.996.000` | `$3.996.000` | `$11.988.000` |
| Reserva de Contingencia (`R1`–`R5`) | `$1.860.000` | `$0` | `$0` | `$1.860.000` |
| **Costo Base Total (`Subtotal + Contingencia`)** | **`$26.995.508`** | **`$3.996.000`** | **`$3.996.000`** | **`$34.987.508`** |
| **Precio Venta Antes de IVA (`Costo Base / 0,85`)** | `$31.759.421` | `$4.701.176` | `$4.701.176` | **`$41.161.773`** |
| Utilidad Comercial (`15 %`) | `$4.763.913` | `$705.176` | `$705.176` | `$6.174.265` |
| IVA Legal `19 %` (al final sobre venta gravable) | `$6.034.290` | `$893.223` | `$893.223` | `$7.820.736` |
| **PRECIO TOTAL CLIENTE CON IVA** | **`$37.793.711`** | **`$5.594.399`** | **`$5.594.399`** | **`$48.982.509`** |
