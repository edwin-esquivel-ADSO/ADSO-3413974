# Condiciones Técnicas y Parámetros de Capacidad — Proyecto Nuvora (`v1.1`)

**Código:** `G3-P1-A5` · **Fecha:** `2026-12-04` · **Autor:** `edwin-esquivel-ADSO` · **Estado:** `v1.1` *(Propaga `SUG-02` post-Validación `B5`)*  
**Base Paramétrica (Variante A):** `60` usuarios totales, `15` concurrentes pico, `1` sede piloto en Neiva, disponibilidad objetivo `>= 99,0 %` mensual.

---

## 1. Derivación Cuantitativa de Condiciones Técnicas (`8` Parámetros · Rúbrica `C5`)

| # | Parámetro Técnico Exigido (`C5`) | Valor Objetivo (`Variante A · v1.1`) | Fórmula / Supuesto Explícito | Trazabilidad (`G1` / `G2` / `A2`) |
| :-: | :--- | :---: | :--- | :--- |
| **1** | **Usuarios totales y concurrencia pico** | `60` usuarios totales · `15` concurrentes pico (`20 RPS` ráfaga) | `60` usuarios piloto (`~45` visitantes, `10` locatarios, `4` cajeros, `1` admin); `15` simultáneos × `0,3` acciones/s = `4,5 RPS` medios × factor ráfaga `~4,4x` = **`20 RPS`** objetivo de API. | `Anexo A`, `FT-01`, `FT-03` |
| **2** | **Capacidad de cómputo (CPU y RAM)** | App: `2 vCPU`, `2 GB RAM`<br>BD: `1 vCPU`, `1 GB RAM` | `15 conc. × 45 MB = 675 MB` proceso API + `~512 MB` SO Linux LTS/TLS = `1,19 GB` (`20 conc. prueba +33 % = 1,41 GB < 2 GB`, `< 75 %` RAM); BD `~190 MB` conexiones + buffers `< 650 MB < 1 GB`. | `FT-02`, `FT-03`, `A4` |
| **3** | **Almacenamiento inicial y crecimiento a `36` meses** | `40 GB` BD + `50–60 GB` VPS (`< 22 %` ocupado al mes `36`) | Crecimiento anual estimado: `~120` canjes/día (`43.800/año × 4 KB ≈ 175 MB/año` datos + bitácora) + `~0,8 GB/año` imágenes optimizadas + `~1 GB/año` WAL/índices/logs ≈ **`~2,0 GB/año`** (`~6,1 GB` reales en `36` meses, holgura `> 6x` en `40 GB`). | `FT-02`, `FT-03`, `RNF09` |
| **4** | **Ancho de banda y transferencia mensual (`C5`)** | `~17,8 GB/mes` proyectados (`<= 3 TB/mes` cuota VPS) · Enlace caja `>= 10 Mbps` | `(15 conc. × ~40 consultas/día × 30 días = 18.000 sesiones/mes)` × `~850 KB` carga inicial SPA/imágenes caché ≈ `15,3 GB/mes` + `~2,5 GB/mes` backups/admin = **`~17,8 GB/mes`** (`< 1 %` de `3 TB/mes` incluidos en VPS; holgura `> 150x`). En caja se requiere enlace local estable `>= 10 Mbps`. | `FT-03`, `FT-04`, `RNF08` |
| **5** | **Disponibilidad objetivo y ventana de mantenimiento** | **`>= 99,0 %` mensual** (`<= 7 h 12 min/mes` de caída tolerada) | Mes de `30 días = 720 h`; `1 % × 720 h = 7,2 h` máximas al mes. La plataforma opera `24/7` cubriendo íntegramente el horario comercial `08:00–22:00 COT` de `RNF06` (`G2-P1`); mantenimiento preventivo de **`02:00 a 03:30 COT`** con aviso `48 h` antes. | `Anexo A`, `FT-02`, `FT-03`, `RNF06` |
| **6** | **Tiempo de respuesta (`P95`)** | Validación QR caja: **`<= 1.500 ms`**<br>Catálogo `$COP`: **`<= 350 ms`** | Consulta SQL indexada (`idx_productos_precio_regular` y `idx_promociones_estado_fechas` en `05-script-creacion-nuvora.sql`) `< 25 ms` + RTT Colombia ↔ `us-east-1` (`~80 ms`) + procesamiento TLS/JSON (`~40 ms`) ≈ `145–280 ms` típicos, bajo el umbral de `1,5 s`. | `FT-01`, `RNF01`, `G2-P2 SQL` |
| **7** | **`RPO` y `RTO` de copias de seguridad (`v1.1`)** | **`RPO <= 12 h`** *(v1.1)* · **`RTO <= 30 min`** | Copia lógica cifrada `AES-256` (`pg_dump`) cada **`12 horas` (`02:00` y `12:00 COT`)** hacia SFTP externo con retención `30` días tras `SUG-02` de `Acta B5` *(línea base `v1.0`: `02:00 COT` / `RPO <= 24 h`)*. Prueba mensual cronometrada `<= 30 min`. | `FT-02`, `FT-03`, `B5`, `B7` |
| **8** | **Seguridad, sincronización horaria y correo `RF03`** | `TLS 1.3`, `Argon2id`, `NTP < 100 ms`, `FOR UPDATE`, `SMTP :587` | Garantiza vigencia uniforme de `2 h` desde reloj servidor (`RNF03`), cero doble canje (`RNF04`), reintento limpio ante microcortes en caja (`RNF08`), recuperación de contraseña `RF03` vía `SMTP/API TLS :587` y bitácora inmutable (`RF20`). | `G2-P2` SQL, `RNF02–04`, `RNF08` |

---

## 2. Requisitos Previos en Sitio (Responsabilidad del Cliente Piloto)

Para garantizar estas condiciones en **San Pedro Plaza (`Neiva`)**, el cliente dispone:
1. Toma eléctrica regulada (`110 V`) en punto de mostrador para conectar el kit `FT-04`.
2. Conexión Ethernet RJ45 o Wi-Fi estable (`>= 10 Mbps`) y monitor `HDMI/DisplayPort` (`Full HD`) disponible en caja.
3. Un usuario administrador (`ADMINISTRADOR` RBAC) encargado de altas de locales y validación operativa inicial.
