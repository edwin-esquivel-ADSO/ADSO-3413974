# Presupuesto Oficial Detallado (Software, Hardware, Contingencia, Margen e IVA) — Proyecto Nuvora (`v1.0`)

**Código:** `G3-P2-B2` · **Libro Excel Vinculado:** [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx) (`3` hojas `v1.0` con fórmulas en vivo)  
**Fecha:** `2026-12-02` · **Autor:** `edwin-esquivel-ADSO` · **TRM:** `$4.000 COP / USD` · **Escenario:** **Variante A** (Tope Año 1: `$45.000.000 COP`)

---

## 1. Convenciones Financieras Aplicadas (`Anexo D Rubricas_G3`)

1. **Separación Estricta (`C2`):** Cada partida declara explícitamente si corresponde a **Software / Servicio** o **Hardware**, **Directo** o **Indirecto**, **Único** o **Recurrente**, y su **trazabilidad exacta al nodo/componente** del diagrama de despliegue o declaración `"Excluido de nodo"`, respaldada con subtotales automáticos **`=SUMIF(...)`** en Excel.
2. **Reserva de Contingencia Calculada (`R1`–`R5`):** Equivale exactamente a la suma de los valores esperados (`Probabilidad × Impacto`) de los `5` riesgos cubiertos (`Anexo B`) = **`$1.860.000 COP`** (`7,52 %` sobre el subtotal `v1.0`, dentro del rango `5 %–15 %`).
3. **Orden Exacto Margen Comercial (`15 %`) e IVA Legal (`19 %`) al Final:**
   - Primero se suma `Subtotal + Contingencia = Costo Base Total`.
   - Luego se calcula el **Precio de Venta Antes de IVA** con margen sobre el precio:
     $$\text{Precio Venta Sin IVA} = \frac{\text{Costo Base Total}}{1 - 0,15} = \frac{\text{Costo Base Total}}{0,85}$$
     *(Diferenciado del recargo/markup `× 1,15`, garantizando una utilidad comercial real del `15 %` sobre la venta antes de impuestos).*
   - Finalmente, se liquida el **IVA del `19 %` al final sobre el Precio de Venta Gravable** (`= Precio Sin IVA × 19 %`), obteniendo el **Precio Total al Cliente con IVA** sin cobrar margen sobre el impuesto.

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

## 3. Presupuesto Oficial Línea Base `v1.0` (`Hoja 2_Presupuesto_v1_0`)

### 3.1 Detalle por Ítems y Trazabilidad Arquitectónica (`6` Categorías)

| Ítem | Categoría / Concepto | Tipo | Clasif. | Recurrencia | Nodo / Componente Diagrama (`A4`–`A6` / `B1`) | Cant. | Valor Unit. (`COP`) | **Año 1 (`12M`)** | **Años 2–3 (`24M`)** | **Total `36M` (`COP`)** |
| :---: | :--- | :---: | :---: | :---: | :--- | :-: | :---: | :---: | :---: | :---: |
| `B2-01` | Desarrollo Ingeniería SW (`409,34 h` PERT) | SW / Ing. | Directo | Único | `AppWeb` + `ValidadorCajaUI` + Capa Lógica | `1` | `$17.192.280` | `$17.192.280` | `$0` | `$17.192.280` |
| `B2-02` | Gestión ágil y QA transversal (`10 %`) | SW / QA | Indirecto | Único | **Excluido de nodo** (gestión y QA transversal) | `1` | `$1.719.228` | `$1.719.228` | `$0` | `$1.719.228` |
| `B2-03` | Licencias runtime & stack (`React 18+Vite+TS / Node / PG 18`) | SW (OSS) | Directo | Único | `NodoApp` + `NodoDatos` (`MIT / Apache / PG`) | `1` | `$0` | `$0` | `$0` | `$0` |
| `B2-04` | Dominio `.com` + Certificado TLS (`$15 USD/año`) | Servicio | Directo | Recurrente | `NodoApp` (Borde `HTTPS :443`) | `1` | `$60.000` | `$60.000` | `$120.000` | `$180.000` |
| `B2-05` | Mini-PC Nuevo `Intel N100` (`8GB/256GB`, `FT-04`) | **Hardware** | Directo | Único | `NodoCliente` — `ValidadorCajaUI` | `1` | `$1.200.000` | `$1.200.000` | `$0` | `$1.200.000` |
| `B2-06` | Lector Óptico QR 2D USB HID (`FT-04`) | **Hardware** | Directo | Único | `NodoCliente` — `ValidadorCajaUI` | `1` | `$220.000` | `$220.000` | `$0` | `$220.000` |
| `B2-07` | Instancia Cloud IPv4 (`AWS Lightsail 2 GB/2 vCPU $12 USD`) | Servicio | Directo | Recurrente | `NodoApp` (Servidor Web/API IPv4 pública) | `12` | `$48.000` | `$576.000` | `$1.152.000` | `$1.728.000` |
| `B2-08` | PostgreSQL Administrada + Backup SFTP (`$15 USD/mes`) | Servicio | Directo | Recurrente | `NodoDatos` (`:5432`) + `NodoRespaldo SFTP :22` | `12` | `$60.000` | `$720.000` | `$1.440.000` | `$2.160.000` |
| `B2-09` | Capacitación presencial locatarios y cajeros (`10 h`) | Servicio | Directo | Único | **Excluido de nodo** (inducción en plazoleta) | `10` | `$42.000` | `$420.000` | `$0` | `$420.000` |
| `B2-10` | Soporte mensual, monitoreo y pruebas `RTO/RPO` (`$220k/mes`) | Servicio | Directo | Recurrente | `CapaAccesoDatosAuditoria` + soporte operativo | `12` | `$220.000` | `$2.640.000` | `$5.280.000` | `$7.920.000` |

### 3.2 Subtotales Estructurales (`=SUMIF`) y Liquidación Final (`v1.0` — Orden Anexo D)

| Concepto de Resumen y Liquidación (`2_Presupuesto_v1_0`) | Año 1 (`12 Meses`) | Años 2–3 (`24 Meses`) | Total `36` Meses (`COP`) |
| :--- | :---: | :---: | :---: |
| Subtotal **Hardware Físico** (`SUMIF`) | `$1.420.000` | `$0` | `$1.420.000` |
| Subtotal **Software, Talento, Nube, Dominio, Cap. y Soporte** | `$23.327.508` | `$7.992.000` | `$31.319.508` |
| Costos **Directos** (`SUMIF`) / **Indirectos** (`SUMIF`) | `$23.028.280` / `$1.719.228` | `$7.992.000` / `$0` | `$31.020.280` / `$1.719.228` |
| Costos **Únicos** (`SUMIF`) / **Recurrentes** (`SUMIF`) | `$20.751.508` / `$3.996.000` | `$0` / `$7.992.000` | `$20.751.508` / `$11.988.000` |
| **SUBTOTAL GENERAL SIN CONTINGENCIA** | **`$24.747.508`** | **`$7.992.000`** | **`$32.739.508`** |
| `(+) 6. Contingencia` (`R1`–`R5`, **`7,52 %`** Año 1) | `$1.860.000` | `$0` | `$1.860.000` |
| **(=) COSTO BASE TOTAL (`Subtotal + Contingencia`)** | **`$26.607.508`** | **`$7.992.000`** | **`$34.599.508`** |
| **(=) PRECIO VENTA SIN IVA (`Costo Base / 0,85` — Margen `15 %`)** | **`$31.302.951`** | **`$9.402.352`** | **`$40.705.303`** |
| *Utilidad Comercial Neta (`15 %` sobre venta sin IVA)* | `$4.695.443` | `$1.410.352` | `$6.105.795` |
| `(+) IVA Legal 19 %` *(aplicado al final sobre Precio Gravable)* | `$5.947.561` | `$1.786.446` | `$7.734.007` |
| **(=) PRECIO TOTAL AL CLIENTE CON IVA (`v1.0`)** | **`$37.250.512 COP`** | **`$11.188.798 COP`** | **`$48.439.310 COP`** |
| Tope Presupuestal Variante A (Año 1) | `$45.000.000 COP` | — | — |
| **Holgura Disponible bajo Tope Variante A (Año 1)** | **`$7.749.488 COP`** | — | — |

---

## 4. Flujo Consolidado por Año (`v1.0` — `Hoja 3_Flujo_36_Meses_v1_0`)

| Concepto Financiero | Año 1 (`Meses 1–12`) | Año 2 (`Meses 13–24`) | Año 3 (`Meses 25–36`) | Total `36 Meses` |
| :--- | :---: | :---: | :---: | :---: |
| Inversión Única (`Dev + QA + HW POS + Capacitación`) | `$20.751.508` | `$0` | `$0` | `$20.751.508` |
| Operación Recurrente (`Cloud IPv4 + BD + Dominio + Soporte`) | `$3.996.000` | `$3.996.000` | `$3.996.000` | `$11.988.000` |
| Reserva de Contingencia (`R1`–`R5`) | `$1.860.000` | `$0` | `$0` | `$1.860.000` |
| **Costo Base Total (`Subtotal + Contingencia`)** | **`$26.607.508`** | **`$3.996.000`** | **`$3.996.000`** | **`$34.599.508`** |
| **Precio Venta Antes de IVA (`Costo Base / 0,85`)** | `$31.302.951` | `$4.701.176` | `$4.701.176` | **`$40.705.303`** |
| Utilidad Comercial (`15 %`) | `$4.695.443` | `$705.176` | `$705.176` | `$6.105.795` |
| IVA Legal `19 %` (al final sobre venta gravable) | `$5.947.561` | `$893.223` | `$893.223` | `$7.734.007` |
| **PRECIO TOTAL CLIENTE CON IVA (`v1.0`)** | **`$37.250.512`** | **`$5.594.399`** | **`$5.594.399`** | **`$48.439.310`** |

*(Nota de exactitud: La suma anual `$37.250.512 + $5.594.399 + $5.594.399 = $48.439.310` coincide al peso con `2_Presupuesto_v1_0!K31`).*
