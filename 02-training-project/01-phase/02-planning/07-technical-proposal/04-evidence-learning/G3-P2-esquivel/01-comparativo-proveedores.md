# Comparativo Técnico–Económico de Proveedores (`2` Categorías) — Proyecto Nuvora

**Código:** `G3-P2-B1` · **Libro Excel con Fórmulas (`SUMPRODUCT` y `TCO 36M`):** [01-comparativo-proveedores.xlsx](./01-comparativo-proveedores.xlsx)  
**Fecha de Consulta Pública de Tarifas:** `2026-12-02` · **Autor:** `edwin-esquivel-ADSO` · **TRM:** `$4.000 COP / USD`  
**Escenario:** **Variante A** (`60` usr / `15` conc. / `1` sede / `>= 99,0 %` SLA) · **Línea Base:** `v1.0`  
**Trazabilidad:** Evalúa alternativas reales para materializar las fichas neutrales [FT-02, FT-03 y FT-04](../G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md).

---

## 1. Categoría 1 — Infraestructura Cloud + Base de Datos PostgreSQL (`FT-02` + `FT-03`)

### 1.1 Alternativas Reales Evaluadas (`3` Proveedores · Tarifas Públicas `2026-12-02`)

| Atributo Técnico / Tarifario | **Alt. A: AWS Lightsail (Recomendada)** | **Alt. B: DigitalOcean (Mejor Descartada)** | **Alt. C: Render (Descartada)** |
| :--- | :--- | :--- | :--- |
| **Instancia App (`FT-03`)** | Linux Bundle `2 GB RAM / 2 vCPUs / 60 GB SSD / 3 TB` con **IPv4 pública** (`$12 USD/mes`; *$10 es solo IPv6*) | Droplet Basic `2 GiB RAM / 1 vCPU / 50 GB SSD / 2 TB` con IPv4 (`$12 USD/mes`) | Web Service Standard `2 GB RAM / 1 CPU` (`$25 USD/mes`) |
| **Base de Datos (`FT-02`)** | Managed PostgreSQL `1 GB RAM / 1 vCPU / 40 GB SSD` (`$15 USD/mes`) | Managed DB PostgreSQL `1 GiB RAM / 1 vCPU / 10 GiB` (`$15,15 USD/mes`; *$0,215/GiB extra hasta 30 GiB*) | Basic PostgreSQL `1 GB RAM (0.5 CPU)` (`$19 USD/mes`) + `15 GB` disco (`$4,50 USD/mes`) |
| **Total Mensual (`USD` / `COP`)** | **`$27,00 USD/mes`** (`$108.000 COP/mes`) | **`$27,15 USD/mes`** (`$108.600 COP/mes` con solo `10 GiB` BD) | **`$48,50 USD/mes`** (`$194.000 COP/mes`) |
| **Región / Latencia Colombia** | `us-east-1` (`~65–85 ms` RTT desde Colombia) | `NYC1 / NYC3` (`~70–90 ms`) | `Oregon / Virginia` (`~75–110 ms`) |
| **Red privada y Respaldo** | Subred privada Lightsail + dump `AES-256` SFTP | VPC privada + backup automático | Red privada interna Render |
| **Fuente Pública (`2026-12-02`)** | https://aws.amazon.com/lightsail/pricing/ | https://www.digitalocean.com/pricing/managed-databases | https://render.com/pricing |

> **Nota técnica clave (`IPv4` vs `IPv6`):** Se selecciona el plan de **`$12 USD/mes`** de AWS Lightsail (y **no** el de `$10 USD`) porque en Colombia numerosos operadores celulares y redes Wi-Fi de visitantes aún enrutan exclusivamente por IPv4; además incluye **`2 vCPUs`**, **`60 GB SSD`** y **`40 GB`** nativos de PostgreSQL sin cargos extra por disco.

### 1.2 Matriz Ponderada Categoría 1 (`Suma de Pesos = 100 %`, Escala `1,0` a `5,0` — `=SUMPRODUCT` en Excel)

| Criterio de Evaluación | Peso (%) | **AWS Lightsail** | **DigitalOcean** | **Render** | Justificación Objetiva |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. TCO completo a 36 meses bajo Variante A** | `30 %` | `5,0` (`1,50`) | `4,5` (`1,35`) | `2,0` (`0,60`) | AWS logra el menor TCO completo (`$13.374.000 COP`) frente a DO (`$13.395.600` con `10 GiB`) y Render (`$16.470.000`). |
| **2. Cumplimiento `FT-02`/`FT-03` (`2 vCPU`, IPv4, `40 GB` BD)** | `25 %` | `5,0` (`1,25`) | `4,0` (`1,00`) | `4,0` (`1,00`) | AWS entrega `2 vCPU` y `40 GB` BD nativos vs `1 vCPU` y solo `10 GiB` BD inicial en DigitalOcean. |
| **3. Aislamiento subred `:5432` y respaldos `RPO/RTO`** | `20 %` | `4,5` (`0,90`) | `4,0` (`0,80`) | `4,0` (`0,80`) | Red privada aislada en una sola cuenta y backups automatizables `AES-256`. |
| **4. Portabilidad `Linux/POSIX` sin *lock-in*** | `15 %` | `5,0` (`0,75`) | `4,5` (`0,675`) | `3,5` (`0,525`) | VPS Linux estándar migrable en `< 2 h` frente a PaaS propietario en Render. |
| **5. Latencia hacia Colombia y SLA proveedor** | `10 %` | `4,5` (`0,45`) | `4,0` (`0,40`) | `4,0` (`0,40`) | Enlace directo hacia `us-east-1` (`RNF01 <= 1,5 s`). |
| **PUNTAJE TOTAL PONDERADO (`SUMPRODUCT`)** | **`100 %`** | **`4,85 / 5,00`** | **`4,23 / 5,00`** | **`3,33 / 5,00`** | **Ganadora:** **AWS Lightsail** (`+0,625` sobre DigitalOcean). |

### 1.3 TCO Completo a `36` Meses Categoría 1 (`Rubricas_G3 §1` — Todos los Rubros, Sin IVA)

$$\text{TCO}_{36M,\text{Cloud}} = \text{Despliegue }(M10) + \text{Licencias OSS} + \text{Dominio/TLS }(36M) + \text{Operación Cloud+BD }(36M) + \text{Soporte }(36M) + \text{Capacitación}$$

| Rubro TCO (`36` Meses — `Hoja 2_TCO_36M_Completo`) | **Recomendada: AWS Lightsail** | **Mejor Descartada: DigitalOcean (`10 GiB`)** | **Descartada: Render** |
| :--- | :---: | :---: | :---: |
| Adquisición / Despliegue nube y backups (`M10`: `33 h × $42.000`) | `$1.386.000` | `$1.386.000` | `$1.386.000` |
| Licencias de software servidor/BD (`Linux / Node / PostgreSQL`) | `$0` | `$0` | `$0` |
| Dominio `.com` + TLS (`3 años × $15 USD × $4.000`) | `$180.000` | `$180.000` | `$180.000` |
| Operación Servidor + BD (`36 meses × tarifa USD × $4.000`) | `$3.888.000` (`$27/mes`) | `$3.909.600` (`$27,15/mes`) | `$6.984.000` (`$48,50/mes`) |
| Soporte técnico, monitoreo y pruebas `RTO/RPO` (`36 × $220.000`) | `$7.920.000` | `$7.920.000` | `$7.920.000` |
| Capacitación de administración consola (incluida en `M10`) | `$0` | `$0` | `$0` |
| **TCO COMPLETO `36` MESES (COP SIN IVA)** | **`$13.374.000`** | **`$13.395.600`** *(o `$14.324.400` con `40 GiB` BD)* | **`$16.470.000`** |

---

## 2. Categoría 2 — Hardware Operativo en Mostrador de Caja (`FT-04` Línea Base `v1.0`)

### 2.1 Alternativas Reales Evaluadas (`MercadoLibre Colombia`, Consulta `2026-12-02`)

| Atributo Técnico / Comercial | **Alt. A: Kit Nuevo Mini-PC `N100` (`8GB/256GB`) + Lector `2D` Escritorio** *(Recomendada)* | **Alt. B: Mini-PC Reacondicionado `i5` (`8GB/256GB`) + Pistola `2D` USB** *(Mejor Descartada)* | **Alt. C: Terminal POS Todo-en-Uno Comercial** *(Descartada)* |
| :--- | :--- | :--- | :--- |
| **Inversión Adquisición (`v1.0`)** | Mini-PC nuevo `$1.200.000` *(rango mercado `$1,1M–$1,9M`)* + Lector `2D` `$220.000` *(rango `$130k–$250k`)* = **`$1.420.000 COP`** | Reacond. `$650.000` + Pistola básica `$130.000` = **`$780.000 COP`** | Terminal integrada **`$2.150.000 COP`** |
| **Garantía legal en Colombia** | **`12 meses` equipo nuevo y factura** (`Ley 1480`) | `3 a 6 meses` (desgaste previo de fuente/SSD) | `12 meses` fabricante |
| **Reemplazo / mantenimiento años 2–3** | `$0` esperado en partes críticas | `~$420.000 COP` estimado (fuente/SSD/cable) | `~$450.000 COP` fuera garantía propietario |
| **Lectura QR en pantalla móvil** | Sensor `CMOS 2D` omnidireccional `< 300 ms` | Sensor básico (exige enfoque manual) | Depende de módulo integrado |
| **Referencia Pública (`2026-12-02`)** | MercadoLibre Colombia (`N100 8GB 256GB` y `Lector QR 2D omnidireccional USB`) — https://www.mercadolibre.com.co/ | MercadoLibre Colombia (`Mini-PC corporativo reacondicionado i5 8GB`) — https://www.mercadolibre.com.co/ | MercadoLibre Colombia (`Terminal POS todo en uno pantalla táctil`) — https://www.mercadolibre.com.co/ |

### 2.2 Matriz Ponderada Categoría 2 (`Suma de Pesos = 100 %`, Escala `1,0` a `5,0` — `=SUMPRODUCT` en Excel)

| Criterio de Evaluación | Peso (%) | **Alt. A: Nuevo N100 + 2D** | **Alt. B: Reacondicionado** | **Alt. C: All-in-One** | Justificación Objetiva |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Garantía Colombia (`>=12m`) y fiabilidad** | `30 %` | `5,0` (`1,50`) | `2,5` (`0,75`) | `4,0` (`1,20`) | Cero desgaste previo de componentes críticos en caja piloto. |
| **2. Lectura QR pantalla móvil (`FT-04`)** | `25 %` | `5,0` (`1,25`) | `4,0` (`1,00`) | `4,0` (`1,00`) | Lectura omnidireccional estable con brillo variable OLED/LCD. |
| **3. Costo adquisición + TCO completo `36` meses** | `20 %` | `4,5` (`0,90`) | `4,0` (`0,80`) | `2,5` (`0,50`) | A `36` meses Alt. A cuesta `$3.280.000` vs `$3.780.000` de Alt. B por riesgo de fallo y mayor soporte. |
| **4. Modularidad `USB HID / HDMI` y reemplazo** | `15 %` | `5,0` (`0,75`) | `4,5` (`0,675`) | `2,0` (`0,30`) | Un lector USB se reemplaza en `10 s` sin detener la estación. |
| **5. Ergonomía térmica en plazoleta (`<= 15 W`)** | `10 %` | `4,5` (`0,45`) | `3,5` (`0,35`) | `4,5` (`0,45`) | Silencioso, compacto y apto para ambiente sin aire dedicado. |
| **PUNTAJE TOTAL PONDERADO (`SUMPRODUCT`)** | **`100 %`** | **`4,85 / 5,00`** | **`3,58 / 5,00`** | **`3,45 / 5,00`** | **Ganadora:** **Kit Mini-PC N100 Nuevo + Lector 2D**. |

### 2.3 TCO Completo a `36` Meses Categoría 2 (`Hoja 2_TCO_36M_Completo` — Todos los Rubros, Sin IVA)

| Rubro TCO Hardware Mostrador (`36` Meses) | **Recomendada: Kit N100 Nuevo (`v1.0`)** | **Mejor Descartada: Reacondicionado i5** | **Descartada: POS All-in-One** |
| :--- | :---: | :---: | :---: |
| Adquisición inicial hardware (`v1.0`) | `$1.420.000` | `$780.000` | `$2.150.000` |
| Licencias sistema operativo / navegador caja | `$0` | `$0` | `$0` |
| Reemplazo preventivo años 2–3 (riesgo falla) | `$0` *(garantía 12m equipo nuevo)* | `$420.000` *(riesgo SSD/fuente/cable)* | `$450.000` *(repuesto propietario)* |
| Capacitación operativa cajeros (`10 h × $42.000`) | `$420.000` | `$420.000` | `$420.000` |
| Soporte técnico asignado a punto POS (`36` meses) | `$1.440.000` (`$40.000/mes`) | `$2.160.000` (`$60.000/mes` incidencias) | `$1.440.000` (`$40.000/mes`) |
| **TCO COMPLETO `36` MESES CATEGORÍA 2** | **`$3.280.000 COP`** | **`$3.780.000 COP`** | **`$4.460.000 COP`** |

**Conclusión de Selección (`B1`):** Se recomienda **AWS Lightsail (`$27 USD/mes` con IPv4 y `2 vCPU`)** + **Kit Nuevo Mini-PC N100 y Lector 2D (`$1.420.000`)**. Aunque el equipo reacondicionado parece `$640.000` más barato al inicio, su **TCO completo a `36` meses** termina siendo **`$500.000 COP` más costoso** y compromete la continuidad en hora pico de almuerzo.
