# Estimación Preliminar Económica (12 y 36 Meses) — Proyecto Nuvora

**Código:** `G3-P1-A6` · **Libro Excel Vinculado:** [06-estimacion-economica.xlsx](./06-estimacion-economica.xlsx) (`3` hojas con fórmulas en vivo)  
**Fecha:** `2026-12-04` · **Autor:** `edwin-esquivel-ADSO` · **TRM de Referencia:** `$4.000 COP / USD`  
**Alcance Financiero (`A6` vs `B2`):** Presenta costos preliminares **directos e indirectos a `12` y `36` meses antes de reserva de contingencia, IVA (`19 %`) y margen comercial**, los cuales se liquidan formalmente en `G3-P2` ([02-presupuesto-nuvora.md](../G3-P2-esquivel/02-presupuesto-nuvora.md)).

---

## 1. Parámetros Económicos Base (`Hoja 1_Supuestos_Variante`)

| Parámetro | Valor Aplicado | Fuente |
| :--- | :---: | :--- |
| **Escenario seleccionado** | **Variante A** (`60` usr, `15` conc., `1` sede, `99,0 %`) | `Rubricas_G3.md` Anexo A |
| **Tope presupuesto Año 1 (Referencia cliente)** | `$45.000.000 COP` | `Rubricas_G3.md` Anexo A |
| **TRM de referencia** | `$4.000 COP/USD` | `Rubricas_G3.md` Anexo D |
| **Tarifa promedio talento formativo** | `$42.000 COP/hora` | Referencia desarrollador junior/semisenior Colombia |
| **Rango de incertidumbre temprana** | **`-15 % / +25 %`** | Estimación temprana previa a cotización formal |

---

## 2. Estimación de Esfuerzo por Método PERT (`Hoja 2_Esfuerzo_PERT` — `10` Módulos)

$$E = \frac{O + 4M + P}{6}$$

| ID | Módulo / Entregable de Ingeniería | O (h) | M (h) | P (h) | Horas PERT (`E`) | Costo Directo (`$42.000/h`) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `M01` | Levantamiento de alcance, SRS v2.0, UML y trazabilidad `G1` | `32` | `40` | `54` | `41,00 h` | `$1.722.000` |
| `M02` | Arquitectura 3 capas, patrones `Strategy/Facade` y modelo `3FN` `G2` | `38` | `48` | `64` | `49,00 h` | `$2.058.000` |
| `M03` | Módulo Autenticación RBAC (`4` roles), `Argon2id` y Ley 1581 | `28` | `36` | `48` | `36,67 h` | `$1.540.140` |
| `M04` | Módulo Catálogo locales, categorías `N:M` y filtro presupuesto `$COP` | `34` | `42` | `56` | `43,00 h` | `$1.806.000` |
| `M05` | Módulo Promociones, franjas horarias relámpago e `IEstrategiaVigencia` | `36` | `44` | `58` | `45,00 h` | `$1.890.000` |
| `M06` | Módulo Billetera QR cupones y temporizador `2h` con reloj servidor | `30` | `38` | `50` | `38,67 h` | `$1.624.140` |
| `M07` | Módulo Validador Caja (`FachadaCanjeMostrador` + `FOR UPDATE`) | `40` | `50` | `66` | `51,00 h` | `$2.142.000` |
| `M08` | Bitácora inmutable `auditoria_logs` y consultas analíticas `RF19` | `24` | `30` | `42` | `31,00 h` | `$1.302.000` |
| `M09` | Pruebas integración SQL, concurrencia, seguridad TLS y rendimiento | `32` | `40` | `54` | `41,00 h` | `$1.722.000` |
| `M10` | Despliegue nube Lightsail IPv4, respaldos SFTP y documentación técnica | `26` | `32` | `44` | `33,00 h` | `$1.386.000` |
| **TOTAL** | **Talento Humano Directo (`10` módulos)** | — | — | — | **`409,34 h`** | **`$17.192.280`** |

*(Se suma un **costo indirecto** del **`10 %`** para gestión ágil y aseguramiento QA transversal: **`$1.719.228 COP`**).*

---

## 3. Proyección Preliminar a `12` y `36` Meses (`Hoja 3_Estimacion_12_36M`)

> **Referencias públicas verificadas el `2026-12-02`:**  
> - Instancia IaaS Linux con **IPv4 pública (`2 GB RAM / 2 vCPU / 60 GB SSD`)**: **`$12 USD/mes`** (`$48.000 COP/mes`) + PostgreSQL Administrada (`1 GB RAM / 40 GB`): **`$15 USD/mes`** (`$60.000 COP/mes`) = **`$27 USD/mes` (`$108.000 COP/mes`)** (`AWS Lightsail` — `$10` corresponde al paquete IPv6-only).  
> - Hardware mostrador Colombia (`MercadoLibre Colombia`, consulta `2026-12-02`): Mini-PC nuevo Intel N100 (`8 GB/256 GB`) rango `$1.100.000–$1.900.000` (estimado base **`$1.200.000`**); lector óptico 2D/QR de escritorio rango `$130.000–$250.000` (estimado base **`$220.000`**) → Kit base **`$1.420.000 COP`**.

| Rubro Económico | Clasificación | Recurrencia | Costo Unit. / Mes | Año 1 (`12 M`) | Años 2–3 (`24 M`) | Total `36` Meses (`COP`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Talento humano desarrollo e ingeniería (`PERT`) | Directo | Único | `$17.192.280` | `$17.192.280` | `$0` | `$17.192.280` |
| Gestión técnica y QA indirecto (`10 %` talento) | Indirecto | Único | `$1.719.228` | `$1.719.228` | `$0` | `$1.719.228` |
| Licenciamiento herramientas dev / stack OSS (`MIT/Apache/PG`) | Directo | Único | `$0` | `$0` | `$0` | `$0` |
| Dominio público `.com` y TLS automático (`$15 USD/año`) | Directo | Recurrente | `$60.000` | `$60.000` | `$120.000` | `$180.000` |
| Infraestructura Cloud IPv4 + PostgreSQL (`$27 USD/mes`) | Directo | Recurrente | `$108.000` | `$1.296.000` | `$2.592.000` | `$3.888.000` |
| Kit Hardware Mostrador Caja (`1 Mini-PC N100 + 1 Lector 2D`) | Directo | Único | `$1.420.000` | `$1.420.000` | `$0` | `$1.420.000` |
| Soporte técnico, monitoreo y prueba restauración mensual | Directo | Recurrente | `$220.000` | `$2.640.000` | `$5.280.000` | `$7.920.000` |
| Capacitación inicial operativa (`10 h` locatarios y cajeros) | Directo | Único | `$420.000` | `$420.000` | `$0` | `$420.000` |
| **TOTAL INVERSIÓN PRELIMINAR BASE (SIN CONTINGENCIA, IVA NI MARGEN)** | — | — | — | **`$24.747.508`** | **`$7.992.000`** | **`$32.739.508`** |

### 3.1 Subtotales Automáticos por Clasificación y Recurrencia (`Fórmulas SUMIF` en Excel)

| Agrupación (`SUMIF`) | Año 1 (`12 Meses`) | Años 2–3 (`24 Meses`) | Total `36` Meses (`COP`) |
| :--- | :---: | :---: | :---: |
| **Costos Directos** | `$23.028.280` | `$7.992.000` | **`$31.020.280`** |
| **Costos Indirectos** | `$1.719.228` | `$0` | **`$1.719.228`** |
| **Costos Únicos (CAPEX + Implementación)** | `$20.751.508` | `$0` | **`$20.751.508`** |
| **Costos Recurrentes (OPEX Operación)** | `$3.996.000` | `$7.992.000` | **`$11.988.000`** |

---

## 4. Rango de Incertidumbre (`-15 % / +25 %`) y Holgura Variante A

| Escenario de Incertidumbre | Año 1 (`12 Meses`) | Horizonte `36 Meses` | Observación |
| :--- | :---: | :---: | :--- |
| **Optimista (`-15 %`)** | `$21.035.382` | `$27.828.582` | Reutilización directa de `24-week` SPA y despliegue ágil. |
| **Base PERT Esperado** | **`$24.747.508`** | **`$32.739.508`** | Pasa íntegro a `B2` como subtotal inicial antes de contingencia, margen e IVA. |
| **Pesimista (`+25 %`)** | `$30.934.385` | `$40.924.385` | Sigue muy por debajo del techo cliente anual. |
| **Tope Presupuesto Variante A (Año 1)** | **`$45.000.000`** | — | **Holgura preliminar Año 1:** `$20.252.492` para cubrir contingencia, margen `15 %` e IVA `19 %`. |

---

## 5. Supuestos y Exclusiones Declaradas

- **Supuestos:** `1` sede piloto en Neiva (`Variante A`), tarifa horaria formativa de `$42.000 COP/h`, disponibilidad de monitor `HDMI` y red Internet local `>= 10 Mbps` en caja, `TRM $4.000 COP/USD`, entorno de *staging* ejecutado localmente (`$0`) y envío transaccional `RF03` (`SMTP/API TLS :587`) cubierto en capa gratuita (`< 3.000` correos/mes, `$0 COP`). *Nota de trazabilidad hacia `B2`:* esta línea base preliminar (`$24.747.508` Año 1 / `$32.739.508` a `36M`) ingresa íntegra a `2_Presupuesto_v1_0` y luego incorpora en `4_Presupuesto_v1_1_Ajustado` (`post-Acta B5`) `+$220.000` (`2.º` lector) y `+$168.000` (`+4 h` capacitación), cerrando en `$25.135.508` base (`$37.793.711` con contingencia, margen `15 %` e IVA `19 %`).
- **Exclusiones:** pasarela bancaria en línea (`PSE`/tarjetas), facturación electrónica `DIAN`, módulo de domicilios, apps móviles nativas iOS/Android, adecuaciones eléctricas físicas del centro comercial o expansión multi-sede fuera del piloto.
