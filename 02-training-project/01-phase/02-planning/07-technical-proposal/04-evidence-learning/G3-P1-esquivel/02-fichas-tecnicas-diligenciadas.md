# Fichas Técnicas Diligenciadas — Proyecto Nuvora (`FT-01` a `FT-04` · Línea Base `v1.0`)

**Formato Utilizado:** `FOR-G3-FT-01` (`15` campos — [01-formato-ficha-tecnica.md](./01-formato-ficha-tecnica.md))  
**Escenario Base:** **Variante A** (`60` usuarios totales, `15` usuarios concurrentes pico, `1` sede piloto en Neiva, disponibilidad objetivo `99,0 %` mensual)  
**Fecha de Emisión:** `2026-12-03` · **Autor:** `edwin-esquivel-ADSO`  
**Nota de Neutralidad y Coherencia:** Ninguna característica impone marcas comerciales. Todos los códigos `RNF01`–`RNF10`, casos de uso `CU-01`–`CU-12` y rutas de `G2-P1`/`G2-P2` corresponden literalmente a tu fork `ADSO-3413974`.

---

## Ficha Técnica `FT-01` — Plataforma Web Aplicativa Nuvora

| # | Campo | Especificación Diligenciada |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | `FT-01` |
| **2** | **Nombre Genérico del Recurso** | Sistema Web de Promociones por Presupuesto y Validación Única de Cupones QR (Nuvora) |
| **3** | **Categoría / Tipo** | Software Aplicativo (Arquitectura 3 Capas: SPA Web + API Lógica + Persistencia SQL) |
| **4** | **Versión y Estado** | `v1.0` — Línea Base Piloto (alcance `G1` y `G2`) |
| **5** | **Fecha y Horizonte** | `2026-12-03` · Horizonte operativo `36` meses |
| **6** | **Objetivo y Alcance en Nuvora** | Gestionar catálogo de locales y menús, filtrar combos por presupuesto en `$COP`, parametrizar promociones regulares y franjas relámpago (`Strategy`), emitir cupones QR dinámicos (`2 h` reloj servidor), enviar enlaces de recuperación (`RF03`) y validar el canje único en mostrador (`Facade`). Cubre `RF01`–`RF20` (`CU-01` a `CU-12`). |
| **7** | **Cantidad y Unidad de Medida** | `1` instancia productiva multi-local por sede piloto (cubre hasta `60` usuarios registrados y `15` concurrentes pico). |
| **8** | **Características Técnicas Mínimas** | `7` atributos medibles verificables (ver subtabla `8. Características Técnicas Mínimas Medibles (FT-01)` abajo). |
| **9** | **Compatibilidad, Interfaces y Protocolos** | API REST JSON sobre `HTTPS (TLS 1.3)` puerto `:443`; códigos QR estándar `ISO/IEC 18004`; envío de correo transaccional (`RF03`) por `SMTP / API TLS :587` en capa gratuita; SPA `React 18.3 + Vite 5.4 + TypeScript 5.6` sobre backend `Node.js / TypeScript`; compatible con `Chrome`, `Firefox`, `Safari` y `Edge`. |
| **10** | **Criterios de Aceptación y Prueba** | a) Suite `Vitest` + DDL `11` tablas `3FN` aprobada al `100 %`.<br>b) Prueba concurrente de `2` cajeros escaneando el mismo cupón simultáneamente: `1` éxito (`REDIMIDO`) y `1` rechazo `HTTP 409`.<br>c) Expiración a `120 min` desde reloj servidor, envío `RF03` y respuesta `<= 1,5 s`. |
| **11** | **RNF Asociados (`G1`/`G2`)** | `RNF01` (Eficiencia `<= 1,5 s`), `RNF02` (Seguridad hash+sal y TLS), `RNF03` (Integridad cupones 2 h), `RNF04` (Concurrencia `0` duplicados), `RNF05` (Usabilidad móvil `>= 48 px`), `RNF06` (Disponibilidad `>= 99,0 %`), `RNF07` (Mantenibilidad `3` capas), `RNF08` (Tolerancia a fallos), `RNF09` (Cumplimiento `Ley 1581`), `RNF10` (Compatibilidad `4` navegadores). |
| **12** | **Normativa Aplicable** | `Ley 1581 de 2012` + `Decreto 1074 de 2015`; `Ley 23 de 1982` + `Ley 1450 de 2011 art. 28`; `Decisión Andina 351 de 1993`; `Ley 1273 de 2009`; `ISO/IEC 25010:2023`; `ISO/IEC 27001:2022`; `WCAG 2.2 AA`. |
| **13** | **Supuestos y Exclusiones** | **Supuestos:** `1` sede piloto en Neiva (`Variante A`), `TRM $4.000`. **Exclusiones:** sin pasarela bancaria (`PSE`/tarjetas), sin facturación electrónica `DIAN`, sin domicilios ni app nativa de tiendas móviles. |
| **14** | **Garantía, Soporte y RPO/RTO** | `90` días calendario de garantía correctiva post-entrega + plan mensual de soporte por `36` meses; ventana de mantenimiento `02:00–03:30 COT`. |
| **15** | **Observaciones y Trazabilidad** | Reutiliza frontend SPA **`React 18 + Vite`** de `03-execute/24-week/proyecto.zip` (ajustando la mención previa de *Next.js* en `G2-P1/01-ficha-interpretacion-plataforma.md`) integrado al backend `Node.js/TS` (`G2-P1/02-diagrama-clases.md`, `G2-P2/05-script-creacion-nuvora.sql`). Responsable: `edwin-esquivel-ADSO`. |

#### `8.` Características Técnicas Mínimas Medibles (`FT-01`)

| # | Parámetro Técnico | Valor Mínimo / Objetivo | Unidad | Método de Verificación |
| :-: | :--- | :---: | :---: | :--- |
| `1` | Concurrencia pico y ráfaga API | `>= 15` usuarios (`<= 20` ráfaga) | sesiones / RPS | Prueba de carga simulada con script HTTP antes de entrega. |
| `2` | Tiempo de respuesta validación QR (`P95`) | `<= 1.500` (catálogo `<= 350`) | milisegundos | Logs cronometrados de API en endpoint de redención (`RNF01`). |
| `3` | Cifrado de credenciales en reposo | `Argon2id` (`>= 64 MiB`, `t=3`, `p=1`) + sal única | algoritmo + bytes | Inspección de base de datos confirmando `0` contraseñas en texto plano (`RNF02`). |
| `4` | Control de acceso `RBAC` | `4` roles estrictos (`VISITANTE`, `LOCATARIO`, `CAJERO`, `ADMINISTRADOR`) | roles | Pruebas negativas `HTTP 403` entre rutas de distintos roles. |
| `5` | Integridad de redención concurrente | `SELECT ... FOR UPDATE` + `UNIQUE` (`0 %` doble canje) | % duplicados | Test concurrente paralelo en PostgreSQL (`RNF04`). |
| `6` | Inmutabilidad de bitácora | `ON DELETE RESTRICT` en `auditoria_logs` | restricción FK | Intento controlado de `DELETE` verificado con rechazo SQL. |
| `7` | Usabilidad táctil y accesibilidad | Botones `>= 48 × 48` y contraste `>= 4,5:1` | px / ratio | Auditoría `WCAG 2.2 AA` y verificación responsiva `320–1920 px` (`RNF05`). |

---

## Ficha Técnica `FT-02` — Servicio de Base de Datos Relacional Administrada

| # | Campo | Especificación Diligenciada |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | `FT-02` |
| **2** | **Nombre Genérico del Recurso** | Motor de Base de Datos Relacional SQL Administrado con Respaldo Cifrado |
| **3** | **Categoría / Tipo** | Base de Datos Administrada (Servicio PaaS Relacional ACID) |
| **4** | **Versión y Estado** | `v1.1` — Ajustada post-Acta `B5` (`SUG-02`: `RPO <= 12 h`, línea base `v1.0: <= 24 h`) |
| **5** | **Fecha y Horizonte** | `2026-12-04` · Operación continua `36` meses |
| **6** | **Objetivo y Alcance en Nuvora** | Alojar el esquema normalizado en `3FN` (`11` tablas, `70` columnas, `15` claves foráneas, `6` `UNIQUE`, `15` `CHECK`, `3` índices) de `G2-P2`, soportando transacciones atómicas y bitácora inmutable. |
| **7** | **Cantidad y Unidad de Medida** | `1` instancia de base de datos relacional administrada con `40 GB` de almacenamiento SSD/NVMe. |
| **8** | **Características Técnicas Mínimas** | `6` atributos medibles verificables (ver subtabla `8. Características Técnicas Mínimas Medibles (FT-02)` abajo). |
| **9** | **Compatibilidad, Interfaces y Protocolos** | Protocolo `PostgreSQL wire v3` sobre `TCP/TLS` puerto `:5432`; utilidades estándar `pg_dump` / `pg_restore`; compatible con script DDL `05-script-creacion-nuvora.sql`. |
| **10** | **Criterios de Aceptación y Prueba** | a) Despliegue limpio de las `11` tablas y `15` `CHECK` desde cero.<br>b) Verificación de puerto `:5432` bloqueado desde IP pública externa.<br>c) Prueba de restauración desde copia cifrada completada en `<= 30 min`. |
| **11** | **RNF Asociados (`G1`/`G2`)** | `RNF01` (Eficiencia filtro `$COP`), `RNF02` (Seguridad acceso cifrado), `RNF04` (Fiabilidad transaccional `FOR UPDATE`), `RNF06` (Disponibilidad `>= 99,0 %`), `RNF09` (Cumplimiento `Ley 1581` — `usuarios.autoriza_datos`). |
| **12** | **Normativa Aplicable** | `Ley 1581 de 2012` + `Decreto 1074 de 2015` (arts. `2.2.2.25.5.1` y `2.2.2.25.5.2`); `Ley 1273 de 2009`; `ISO/IEC 27001:2022`. |
| **13** | **Supuestos y Exclusiones** | **Supuestos:** crecimiento proyectado `<= 8,5 GB` en `36` meses (`> 4x` margen en `40 GB`). **Exclusiones:** sin réplica multi-región activa-activa (innecesaria para piloto de `1` sede). |
| **14** | **Garantía, Soporte y RPO/RTO** | Respaldo automático cifrado cada **`12 h` (`02:00` y `12:00 COT`, retención `30` días)** tras ajuste `SUG-02` en `B5` *(línea base `v1.0`: `02:00 COT` / `RPO <= 24 h`)*, alcanzando **`RPO <= 12 h`** y **`RTO <= 30 min`**, más prueba mensual documentada de recuperación. |
| **15** | **Observaciones y Trazabilidad** | `G2-P2` ([01-modelo-conceptual.md](../../../06-architecture/04-evidence-learning/G2-P2-esquivel/01-modelo-conceptual.md), [02-modelo-logico.md](../../../06-architecture/04-evidence-learning/G2-P2-esquivel/02-modelo-logico.md), [05-script-creacion-nuvora.sql](../../../06-architecture/04-evidence-learning/G2-P2-esquivel/05-script-creacion-nuvora.sql)), `G3-P1` (`A4`, `A5`, `A6`), `G3-P2` (`B1`, `B2-08`). Responsable: Líder Backend / BD. |

#### `8.` Características Técnicas Mínimas Medibles (`FT-02`)

| # | Parámetro Técnico | Valor Mínimo / Objetivo | Unidad | Método de Verificación |
| :-: | :--- | :---: | :---: | :--- |
| `1` | Motor SQL y aislamiento transaccional | Relacional ACID (`PostgreSQL 18` o compatible SQL ANSI) con bloqueo de fila | estándar SQL | Ejecución de `05-script-creacion-nuvora.sql` y prueba `SELECT ... FOR UPDATE`. |
| `2` | Memoria RAM dedicada | `>= 1` | GB RAM | Consulta en consola del servicio PaaS (`>= 1024 MiB`). |
| `3` | Almacenamiento SSD asignado | `>= 40` | GB SSD | Verificación de cuota de disco asignada en proveedor. |
| `4` | Aislamiento de red | Subred privada únicamente (`0` acceso `:5432` desde Internet) | estado puerto | Escaneo externo (`nmap` / `nc`) verificando puerto cerrado. |
| `5` | Cifrado de copias de seguridad | `AES-256` en respaldo cada `12 h` con retención `>= 30` | días / cifrado | Auditoría de política de backups (`02:00` y `12:00 COT`) y verificación de archivo cifrado. |
| `6` | Disponibilidad y tiempo recuperación | `>= 99,0 %` mensual · **`RPO <= 12 h`** *(v1.1 post-`B5`)* · `RTO <= 30 min` | % / horas / min | SLA del servicio + cronometraje de simulacro mensual de restauración. |

---

## Ficha Técnica `FT-03` — Servidor Cloud de Aplicación Web y API

| # | Campo | Especificación Diligenciada |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | `FT-03` |
| **2** | **Nombre Genérico del Recurso** | Servidor Virtual Privado Linux (`IaaS / VPS`) con IPv4 Pública para Web, API y Proxy TLS |
| **3** | **Categoría / Tipo** | Servidor / Nube (`IaaS Compute Linux`) |
| **4** | **Versión y Estado** | `v1.0` — Línea Base Piloto |
| **5** | **Fecha y Horizonte** | `2026-12-03` · Operación continua `36` meses |
| **6** | **Objetivo y Alcance en Nuvora** | Ejecutar el proxy inverso `HTTPS`, servir los activos SPA (`AppWebVisitanteLocatario`, `ValidadorCajaUI`), correr la API (`ServicioAutenticacionSeguridad`, `ServicioCatalogoPromociones`, `MotorCuponesCanje`) y emitir enlaces `RF03` vía relay `SMTP/API TLS :587`. |
| **7** | **Cantidad y Unidad de Medida** | `1` instancia virtual privada (`VPS Linux`) con `1` dirección `IPv4` pública fija dedicada. |
| **8** | **Características Técnicas Mínimas** | `6` atributos medibles verificables (ver subtabla `8. Características Técnicas Mínimas Medibles (FT-03)` abajo). |
| **9** | **Compatibilidad, Interfaces y Protocolos** | Compatible con contenedores `OCI/Docker`, `systemd` o `PM2`; puertos entrantes `:443` y `:80 -> 443`, `SSH :22` por llave; salida interna `:5432` hacia `FT-02`, salida `TCP/TLS :587` (o `:443`) hacia proveedor `SMTP/API` transaccional (`RF03`, ya que los proveedores VPS/cloud estándar bloquean `:25` saliente) y `NTP` UDP `:123`. |
| **10** | **Criterios de Aceptación y Prueba** | a) Escaneo externo confirmando únicamente puertos `:80/:443` expuestos al público.<br>b) Certificado `TLS 1.3` activo y envío verificado de correo `RF03` por `:587`.<br>c) Prueba de carga con `20` usuarios concurrentes (**margen `+33 %`** sobre los `15` pico de Variante A) manteniendo RAM `< 75 %` (`~1,41 GB < 2 GB`) y CPU `< 65 %`. |
| **11** | **RNF Asociados (`G1`/`G2`)** | `RNF01` (Eficiencia `< 1,5 s`), `RNF02` (Seguridad TLS 1.3), `RNF06` (Disponibilidad `>= 99,0 %` operando `24/7`), `RNF07` (Mantenibilidad capas), `RNF08` (Tolerancia a fallos). |
| **12** | **Normativa Aplicable** | `Ley 1581 de 2012` + `Decreto 1074 de 2015` (seguridad en tránsito y transmisión internacional); `Ley 1273 de 2009`; `OWASP Top 10`. |
| **13** | **Supuestos y Exclusiones** | **Supuestos:** región América Este (`~65–85 ms` RTT desde Neiva) e IPv4 pública para compatibilidad con operadores móviles en Colombia; el plan `IaaS` evaluado en `B1` entrega `60 GB SSD` (superando el mínimo `>= 50 GB` de ficha). **Exclusiones:** sin balanceador multicapa ni clúster Kubernetes en piloto. |
| **14** | **Garantía, Soporte y RPO/RTO** | SLA proveedor IaaS `>= 99,9 %` (soporta meta global `>= 99,0 %`), snapshot semanal de configuración y despliegue reproducible. |
| **15** | **Observaciones y Trazabilidad** | `G2-P1` ([05-vista-componentes.md](../../../06-architecture/04-evidence-learning/G2-P1-esquivel/05-vista-componentes.md), [06-vista-despliegue.md](../../../06-architecture/04-evidence-learning/G2-P1-esquivel/06-vista-despliegue.md)), `G3-P1` (`A4`, `A5`, `A6`), `G3-P2` (`B1`, `B2-07`, `B3`). Responsable: Líder Infraestructura y QA. |

#### `8.` Características Técnicas Mínimas Medibles (`FT-03`)

| # | Parámetro Técnico | Valor Mínimo / Objetivo | Unidad | Método de Verificación |
| :-: | :--- | :---: | :---: | :--- |
| `1` | Capacidad de procesamiento | `>= 2` núcleos virtuales (`x86_64` o `ARM64` `>= 2,0 GHz`) | vCPU | Comando `nproc` y `lscpu` en instancia Linux aprovisionada. |
| `2` | Memoria RAM física asignada | `>= 2` | GB RAM | Comando `free -m` confirmando `>= 2048 MiB`. |
| `3` | Almacenamiento SSD local | `>= 50` (`60 GB` reales en plan seleccionado `B1`) | GB SSD | Comando `df -h /` confirmando cuota mínima disponible. |
| `4` | Conectividad pública y transferencia | `IPv4` pública fija + `>= 2` | TB / mes | Verificación de IP pública asignada y prueba HTTP desde red celular IPv4 Colombia. |
| `5` | Sincronización de reloj del sistema | Deriva máxima `< 100` vía servicio `NTP` | milisegundos | Comando `chronyc tracking` o `timedatectl` verificado antes de producción (`RN-05`). |
| `6` | Endurecimiento, TLS y correo `RF03` | `TLS 1.3` + `HSTS` + firewall + salida `SMTP/API TLS :587` | protocolo / estado | `openssl s_client -tls1_3`, revisión `ufw` y envío de correo de prueba `RF03`. |

---

## Ficha Técnica `FT-04` — Kit Hardware Terminal de Caja y Lector Óptico QR (`Mostrador`)

| # | Campo | Especificación Diligenciada |
| :-: | :--- | :--- |
| **1** | **ID de Ficha** | `FT-04` |
| **2** | **Nombre Genérico del Recurso** | Estación Compacta de Mostrador + Lector Óptico de Códigos 2D/QR para Punto de Canje |
| **3** | **Categoría / Tipo** | Hardware Operativo en Sitio (`NodoCliente — ValidadorCajaUI`) |
| **4** | **Versión y Estado** | `v1.1` — Ajustada post-Acta `B5` (`SUG-01`: `1` estación + **`2` lectores ópticos 2D**, desde `1` en `v1.0`) |
| **5** | **Fecha y Horizonte** | `2026-12-04` · Vida útil proyectada `>= 36` meses |
| **6** | **Objetivo y Alcance en Nuvora** | Proveer al mostrador piloto de San Pedro Plaza una terminal estable para ejecutar `ValidadorCajaUI` (`CU-10` y `CU-11`, requisitos `RF16`–`RF18`) y leer códigos QR desde la pantalla del celular del visitante en menos de `0,5 s`. |
| **7** | **Cantidad y Unidad de Medida** | `1` unidad de estación compacta de cómputo (`Mini-PC`) + **`2` unidades de lector óptico 2D/QR `USB HID`** (`1` principal + `1` respaldo inmediato en caja tras `SUG-01` de `Acta B5`; línea base `v1.0`: `1` lector). |
| **8** | **Características Técnicas Mínimas** | `7` atributos medibles verificables (ver subtabla `8. Características Técnicas Mínimas Medibles (FT-04)` abajo). |
| **9** | **Compatibilidad, Interfaces y Protocolos** | Ejecuta navegador moderno (`Chrome/Edge/Chromium`) sobre `Linux Desktop` o `Windows 11 OEM` preinstalado en el equipo nuevo sin sobrecosto; el lector `USB HID` opera como emulador estándar de teclado (`token + Enter`) sin instalar drivers propietarios sobre `ValidadorCajaUI`. |
| **10** | **Criterios de Aceptación y Prueba** | a) `20` lecturas seguidas de QR de Nuvora en pantallas de `3` smartphones distintos (brillo bajo, alto y vidrio templado) en `< 1,0 s` c/u.<br>b) Verificación física de puertos, red Ethernet/Wi-Fi y factura con garantía escrita en Colombia `>= 12` meses. |
| **11** | **RNF Asociados (`G1`/`G2`)** | `RNF01` (Agilidad `< 1,5 s`), `RNF05` (Usabilidad operativa de caja), `RNF08` (Tolerancia a fallos mediante teclado alfanumérico de respaldo en UI), `RNF10` (Compatibilidad navegadores actuales). |
| **12** | **Normativa Aplicable** | `Ley 1480 de 2011` (Estatuto del Consumidor — garantía legal mínima de `12` meses en Colombia); `MercaGo_Normativa` regla de validación presencial en punto de venta. |
| **13** | **Supuestos y Exclusiones** | **Supuestos:** la sede piloto dispone de toma eléctrica regulada `110 V`, red Internet local `>= 10 Mbps` y pantalla `HDMI` disponible en mostrador. **Exclusiones:** no incluye datáfono bancario, impresora térmica ni cajón monedero. |
| **14** | **Garantía, Soporte y RPO/RTO** | Garantía comercial mínima de `12` meses con proveedor en Colombia; ante fallo físico temporal del lector, el cajero continúa operando de inmediato digitando el código alfanumérico (`RF16`) sin detener la atención. |
| **15** | **Observaciones y Trazabilidad** | `G1-P1` (`RF16`–`RF18`), `G2-P1` ([05-vista-componentes.md](../../../06-architecture/04-evidence-learning/G2-P1-esquivel/05-vista-componentes.md)), `G3-P1` (`A4`, `A6`), `G3-P2` (`B1` Hardware POS, `B2-05`, `B2-06`). Responsable: Líder Infraestructura y Soporte en Sitio. |

#### `8.` Características Técnicas Mínimas Medibles (`FT-04`)

| # | Parámetro Técnico | Valor Mínimo / Objetivo | Unidad | Método de Verificación |
| :-: | :--- | :---: | :---: | :--- |
| `1` | Procesamiento de estación | Arquitectura `x86_64`, `>= 4` núcleos, turbo `>= 2,8 GHz`, `TDP <= 15 W` | núcleos / GHz / W | Inspección física de especificaciones de sistema (`msinfo32` / `lscpu`). |
| `2` | Memoria y disco local | `>= 8` GB RAM y `>= 256` GB SSD/NVMe | GB | Verificación del sistema operativo antes de firma de entrega. |
| `3` | Conectividad de red | Ethernet `1000 Mbps (RJ45)` + `Wi-Fi dual band (2,4/5 GHz)` | Mbps / banda | Prueba de conexión por cable y respaldo Wi-Fi en sitio. |
| `4` | Puertos periféricos y video | `>= 3` puertos USB (`2.0/3.0`) libres + salida `HDMI/DP` `1080p @ 60 Hz` | puertos / res. | Conexión simultánea de monitor, teclado/mouse y lector QR. |
| `5` | Sensor óptico del lector | `CMOS 2D` omnidireccional apto para pantallas retroiluminadas móviles (`QR`, `DataMatrix`) | tipo sensor | Test práctico sobre pantallas OLED y LCD con brillo reducido. |
| `6` | Velocidad e interfaz lector | Respuesta `<= 300 ms`, conexión `USB HID` plug-and-play con cable `>= 1,5 m` | ms / metros | Cronometraje de `20` escaneos seguidos en campo de texto de `ValidadorCajaUI`. |
| `7` | Resistencia física mostrador | Tolerancia a caídas `>= 1,2 m` o sellado mínimo `IP42` y rango `0 °C a 45 °C` | metros / °C | Verificación en ficha técnica del fabricante adjunta con la factura. |
