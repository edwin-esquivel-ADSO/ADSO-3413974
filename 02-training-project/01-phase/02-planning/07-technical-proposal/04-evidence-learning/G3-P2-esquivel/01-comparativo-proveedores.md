# Comparativo Técnico–Económico de Proveedores (`2` Categorías) — Proyecto Nuvora

**Código:** `G3-P2-B1` · **Libro Excel con Fórmulas (`SUMPRODUCT` y `TCO 36M`):** [01-comparativo-proveedores.xlsx](./01-comparativo-proveedores.xlsx)  
**Fecha de Consulta Pública de Tarifas:** `2026-12-03` · **Autor:** `edwin-esquivel-ADSO` · **TRM:** `$4.000 COP / USD`  
**Escenario:** **Variante A** (`60` usr / `15` conc. / `1` sede / `>= 99,0 %` SLA) · **Línea Base:** `v1.0`  
**Trazabilidad:** Evalúa alternativas reales normalizadas contra las especificaciones de [FT-02, FT-03 y FT-04](../G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md).

---

## 1. Categoría 1 — Infraestructura Cloud + Base de Datos PostgreSQL (`FT-02` + `FT-03`)

### 1.1 Alternativas Reales Evaluadas (`3` Proveedores · Tarifas Públicas Verificadas `2026-12-03`)

| Atributo Técnico / Tarifario | **Alt. A: AWS Lightsail (Recomendada)** | **Alt. B: DigitalOcean (Mejor Descartada)** | **Alt. C: Render (Descartada)** |
| :--- | :--- | :--- | :--- |
| **Instancia App (`FT-03`)** | Linux Bundle `2 GB RAM / 2 vCPUs / 60 GB SSD / 3 TB` con **IPv4 pública** (`$12 USD/mes`; *$10 es solo IPv6*) | Droplet Basic `2 GiB RAM / 1 vCPU / 50 GiB SSD / 2 TB` con IPv4 (`$12 USD/mes`) | Web Service Standard `2 GB RAM / 1 CPU` (`$25 USD/mes`) |
| **Base de Datos (`FT-02` — Normalizada `40 GB`)** | Managed PostgreSQL `1 GB RAM / 1 vCPU / 40 GB SSD` nativo (**`$15 USD/mes`**) | Managed PostgreSQL `1 GiB / 10 GiB` (`$15,15 USD/mes`) + `+30 GiB × $0,215` normalizado (`+$6,45/mes`) = **`$21,60 USD/mes`** *(tier `1 GiB` topa en `30 GiB`)* | Basic PostgreSQL `1 GB (0.5 CPU)` (`$19 USD/mes`) + `40 GB × $0,30/GB` = **`$31,00 USD/mes`** |
| **Total Mensual Normalizado (`USD` / `COP`)** | **`$27,00 USD/mes`** (`$108.000 COP/mes`) | **`$33,60 USD/mes`** (`$134.400 COP/mes` eq. `40 GB`) | **`$56,00 USD/mes`** (`$224.000 COP/mes` eq. `40 GB`) |
| **Región / Latencia Colombia** | `us-east-1` (`~65–85 ms` RTT desde Colombia) | `NYC1 / NYC3` (`~70–90 ms`) | `Virginia / Oregon` (`~75–110 ms`) |
| **Red privada y Respaldo** | Subred privada VPC + dump `AES-256` SFTP | VPC privada + backup diario | Red privada interna Render |
| **Fuente Pública (`2026-12-03`)** | https://aws.amazon.com/lightsail/pricing/ | https://www.digitalocean.com/pricing/managed-databases | https://render.com/pricing |

> **Nota técnica clave (`IPv4` y normalización `40 GB`):** Se elige el plan de **`$12 USD/mes`** de AWS Lightsail (con IPv4 pública para compatibilidad total con operadores celulares en Neiva). Para evitar comparar capacidades desiguales frente a los `40 GB` de `FT-02`, en la hoja `2_TCO_36M_Completo` se normalizan DigitalOcean (`+$0,215/GiB` sobre `30 GiB`) y Render (`+$0,30/GB` por `40 GB`); cabe destacar que el tier base de `1 GiB` en DigitalOcean escala máximo hasta `30 GiB` (`$21,60/mes`, aunque cubre `<= 8,5 GB` reales de Nuvora a 36M), mientras Lightsail entrega **`40 GB` nativos por `$15 USD/mes`**.

### 1.2 Matriz Ponderada Categoría 1 (`Suma de Pesos = 100 %`, Escala `1,0` a `5,0` — `=SUMPRODUCT` en Excel)

| Criterio de Evaluación | Peso (%) | **AWS Lightsail** | **DigitalOcean** | **Render** | Justificación Objetiva |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. TCO completo `36M` normalizado `40 GB`** | `30 %` | `5,0` (`1,50`) | `4,0` (`1,20`) | `2,0` (`0,60`) | AWS (`$13.374.000`) ahorra `$950.400` frente a DO normalizado (`$14.324.400`) y `$4,18M` frente a Render (`$17.550.000`). |
| **2. Cumplimiento `FT-02`/`FT-03` (`2 vCPU`, IPv4, `40 GB`)** | `25 %` | `5,0` (`1,25`) | `4,0` (`1,00`) | `4,0` (`1,00`) | AWS da `2 vCPU` y `40 GB` BD nativos vs `1 vCPU / 10 GiB` base en DO y `0.5 CPU` en Render. |
| **3. Aislamiento subred `:5432` y respaldos `RPO/RTO`** | `20 %` | `4,5` (`0,90`) | `4,0` (`0,80`) | `4,0` (`0,80`) | Red privada aislada en una sola cuenta y backups automatizables `AES-256`. |
| **4. Portabilidad `Linux/POSIX` sin *lock-in*** | `15 %` | `5,0` (`0,75`) | `4,5` (`0,675`) | `3,5` (`0,525`) | VPS Linux estándar migrable en `< 2 h` frente a PaaS propietario en Render. |
| **5. Latencia hacia Colombia y SLA proveedor** | `10 %` | `4,5` (`0,45`) | `4,0` (`0,40`) | `4,0` (`0,40`) | Enlace directo hacia `us-east-1` (`RNF01 <= 1,5 s`). |
| **PUNTAJE TOTAL PONDERADO (`SUMPRODUCT`)** | **`100 %`** | **`4,85 / 5,00`** | **`4,08 / 5,00`** | **`3,33 / 5,00`** | **Ganadora:** **AWS Lightsail** (`+0,775` sobre DigitalOcean). |

### 1.3 TCO Completo a `36` Meses Categoría 1 (`Rubricas_G3 §1` — Normalizado a `>= 40 GB` BD, Sin IVA)

$$\text{TCO}_{36M,\text{Cloud}} = \text{Despliegue }(M10) + \text{Licencias OSS} + \text{Dominio/TLS }(36M) + \text{Operación Cloud+BD }(36M) + \text{Soporte }(36M) + \text{Capacitación}$$

| Rubro TCO (`36` Meses — `Hoja 2_TCO_36M_Completo`) | **Recomendada: AWS Lightsail** | **Mejor Descartada: DigitalOcean (Eq. `40 GB`)** | **Descartada: Render (Eq. `40 GB`)** |
| :--- | :---: | :---: | :---: |
| Adquisición / Despliegue nube y backups (`M10`: `33 h × $42.000`) | `$1.386.000` | `$1.386.000` | `$1.386.000` |
| Licencias de software servidor/BD (`Linux / Node / PostgreSQL`) | `$0` | `$0` | `$0` |
| Dominio `.com` + TLS (`3 años × $15 USD × $4.000`) | `$180.000` | `$180.000` | `$180.000` |
| Operación Servidor + BD `40 GB` (`36 meses × USD × $4.000`) | `$3.888.000` (`$27,00/mes`) | `$4.838.400` (`$33,60/mes`) | `$8.064.000` (`$56,00/mes`) |
| Soporte técnico, monitoreo y pruebas `RTO/RPO` (`36 × $220.000`, incl. `SFTP` y `SMTP RF03` free tier) | `$7.920.000` | `$7.920.000` | `$7.920.000` |
| Capacitación de administración consola (incluida en `M10`) | `$0` | `$0` | `$0` |
| **TCO COMPLETO `36` MESES (COP SIN IVA)** | **`$13.374.000`** | **`$14.324.400`** | **`$17.550.000`** |

---

## 2. Categoría 2 — Hardware Operativo en Mostrador de Caja (`FT-04` Línea Base `v1.0`)

### 2.1 Alternativas Reales Evaluadas (`MercadoLibre Colombia`, `Mavin Colombia` y `SAT Store`, Consulta `2026-12-04`)

| Atributo Técnico / Comercial | **Alt. A: Kit Nuevo Mini-PC `N100` (`8GB/256GB`) + Lector `2D` Escritorio** *(Recomendada)* | **Alt. B: Mini-PC Reacondicionado `i5` (`8GB/256GB`) + Pistola `2D` USB** *(Mejor Descartada)* | **Alt. C: Terminal POS Todo-en-Uno Comercial** *(Descartada)* |
| :--- | :--- | :--- | :--- |
| **Inversión Adquisición (`v1.0`)** | Mini-PC Intel N100 nuevo (`$1.200.000`) + Lector 2D omnidireccional escritorio (`$220.000`) = **`$1.420.000 COP`** | Mini-PC Corporativo Core i5 reacond. (`$650.000`) + Pistola 2D básica (`$130.000`) = **`$780.000 COP`** | Terminal POS todo-en-uno comercial (`$2.150.000`) |
| **Garantía legal en Colombia** | **`12 meses` equipo nuevo y factura** (`Ley 1480`) | `3 a 6 meses` (desgaste previo de fuente/SSD) | `12 meses` fabricante |
| **Reemplazo / mantenimiento años 2–3** | `$0` esperado en partes críticas | `~$420.000 COP` estimado (fuente/SSD/cable) | `~$450.000 COP` fuera garantía propietario |
| **Lectura QR en pantalla móvil** | Sensor `CMOS 2D` omnidireccional `< 300 ms` | Sensor básico (exige enfoque manual) | Depende de módulo integrado |
| **Enlace Verificado (`HTTP 200`, `2026-12-04`)** | [SAT Mini-PC POS](https://satstore.com.co/esp/punto-de-venta-pos/mini-pc.html) · [Mavin Lector 2D/QR](https://www.mavincolombia.com/lector-de-codigo-de-barras) · [SAT Lectores Mesa](https://satstore.com.co/esp/punto-de-venta-pos/lector-de-codigo-de-barras/de-mesa.html) *(ref. precio COP: [ML Mini-PC N100](https://listado.mercadolibre.com.co/mini-pc-intel-n100-8gb-256gb), [ML Lector 2D](https://listado.mercadolibre.com.co/lector-codigo-qr-2d-usb))* | [SAT Lectores Mano](https://satstore.com.co/esp/punto-de-venta-pos/lector-de-codigo-de-barras/de-mano.html) · [ML Mini-PC i5 Reac.](https://listado.mercadolibre.com.co/mini-pc-reacondicionado-i5) · [ML Lector 2D](https://listado.mercadolibre.com.co/lector-codigo-qr-2d-usb) | [SAT All-in-One 15E2](https://satstore.com.co/esp/aio-elo-15e2-j1900-ram-4gb-disco-120gb-ssd-no-os.html) · [ML Terminal POS AiO](https://listado.mercadolibre.com.co/terminal-pos-todo-en-uno) |

### 2.2 Matriz Ponderada Categoría 2 (`Suma de Pesos = 100 %`, Escala `1,0` a `5,0` — `=SUMPRODUCT` en Excel)

| Criterio de Evaluación | Peso (%) | **Alt. A: Nuevo N100 + 2D** | **Alt. B: Reacondicionado** | **Alt. C: All-in-One** | Justificación Objetiva |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Garantía Colombia (`>=12m`) y fiabilidad** | `30 %` | `5,0` (`1,50`) | `2,5` (`0,75`) | `4,0` (`1,20`) | Cero desgaste previo de componentes críticos en caja piloto. |
| **2. Lectura QR pantalla móvil (`FT-04`)** | `25 %` | `5,0` (`1,25`) | `4,0` (`1,00`) | `4,0` (`1,00`) | Lectura omnidireccional estable con brillo variable OLED/LCD. |
| **3. Costo adquisición + TCO completo `36` meses** | `20 %` | `4,5` (`0,90`) | `4,0` (`0,80`) | `2,5` (`0,50`) | A `36` meses Alt. A cuesta `$3.280.000` vs `$3.780.000` de Alt. B por riesgo de fallo y mayor soporte. |
| **4. Modularidad `USB HID / HDMI` y reemplazo** | `15 %` | `5,0` (`0,75`) | `4,5` (`0,675`) | `2,0` (`0,30`) | Un lector USB se reemplaza en `10 s` sin detener la estación. |
| **5. Ergonomía térmica en plazoleta (`<= 15 W`)** | `10 %` | `4,5` (`0,45`) | `3,5` (`0,35`) | `4,5` (`0,45`) | Silencioso, compacto y apto para ambiente sin aire dedicado. |
| **PUNTAJE TOTAL PONDERADO (`SUMPRODUCT`)** | **`100 %`** | **`4,85 / 5,00`** | **`3,58 / 5,00`** | **`3,45 / 5,00`** | **Ganadora:** **Kit Mini-PC N100 Nuevo + Lector 2D**. |

### 2.3 TCO Completo a `36` Meses Categoría 2 (`Hoja 2_TCO_36M_Completo` — Sin IVA)

| Rubro TCO Hardware Mostrador (`36` Meses) | **Recomendada: Kit N100 Nuevo (`v1.0`)** | **Mejor Descartada: Reacondicionado i5** | **Descartada: POS All-in-One** |
| :--- | :---: | :---: | :---: |
| Adquisición inicial hardware (`v1.0`) | `$1.420.000` | `$780.000` | `$2.150.000` |
| Licencias sistema operativo / navegador caja | `$0` *(Linux/Chromium u OEM incluido)* | `$0` | `$0` |
| Reemplazo preventivo años 2–3 (riesgo falla) | `$0` *(garantía 12m equipo nuevo)* | `$420.000` *(riesgo SSD/fuente/cable)* | `$450.000` *(repuesto propietario)* |
| Capacitación operativa cajeros (`10 h × $42.000`) | `$420.000` | `$420.000` | `$420.000` |
| Porción soporte técnico asignada a POS (`36` meses) | `$1.440.000` (`$40.000/mes`)* | `$2.160.000` (`$60.000/mes`) | `$1.440.000` (`$40.000/mes`)* |
| **TCO COMPLETO `36` MESES CATEGORÍA 2** | **`$3.280.000 COP`** | **`$3.780.000 COP`** | **`$4.460.000 COP`** |

*\*Nota contable (`M9`): Los `$40.000 COP/mes` (`$1.440.000` en 36M) asignados al punto POS corresponden a la **porción prorrateada en sitio** ya contenida dentro del rubro único de soporte de `$220.000 COP/mes` (`B2-10` en [02-presupuesto-nuvora.md](./02-presupuesto-nuvora.md)), no a un cobro duplicado. La alternativa reacondicionada exige `$20.000/mes` adicionales estimados en atención de fallas de hardware usado.*
