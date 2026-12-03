# Dimensionamiento Técnico y Estrategia de Licenciamiento — Proyecto Nuvora

**Código:** `G3-P1-A4` · **Fecha:** `2026-12-03` · **Autor:** `edwin-esquivel-ADSO` · **Línea Base:** `v1.0`  
**Parámetros de Entrada (Variante A):** `60` usuarios totales, `15` concurrentes pico, `1` sede piloto (`San Pedro Plaza, Neiva`), disponibilidad mensual objetivo `>= 99,0 %`, `TRM $4.000 COP/USD`.

---

## 1. Dimensionamiento de Licencias, Cupos y Recursos (`9` Componentes · Rúbrica `C4`)

| # | Componente Técnico | Tipo de Licencia | Modelo de Cobro | Cantidad Calculada (Fórmula Variante A) | Costo y Periodo (`COP` sin IVA) | Obligación de Cumplimiento | Nodo / Ubicación |
| :-: | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **1** | **Licencia de Uso Plataforma Nuvora (Producto Propio)** | Comercial Privativa por Sede | Por sede / instancia | `1` sede piloto = `1` instancia (`60` usr: `~45` visit., `10` locat., `4` caj., `1` admin) | Incluida en desarrollo `M01–M10` (Pago único impl.) | Uso exclusivo en `1` sede; prohibida reventa o ingeniería inversa (`Ley 23/1982` + `Ley 1450/2011 art. 28`). | Todos los nodos (`FT-01`) |
| **2** | **Sistema Operativo Servidor + Runtime (`Linux LTS` + `Node.js 22` + `React/Vite`)** | Open Source (`GPLv2 SO uso` / `MIT`) | Gratuita (sin cobro por vCPU ni usuario) | `1` entorno producción en VPS + `1` entorno *staging/QA* local en equipo de desarrollo (sin VPS extra pagado) | **`$0` / Permanente** | Conservar avisos `MIT`/`Apache-2.0` en compilados; `staging` corre localmente vía Docker/Node sin costo adicional de nube. | `NodoApp` (`FT-03`) + Dev local |
| **3** | **Instancia Cómputo Cloud (`VPS Linux 2 vCPU / 2 GB RAM` c/ IPv4)** | Servicio IaaS / Suscripción | Mensual por instancia (`2 vCPU` + IPv4 pública) | `15 conc. × 45 MB = 675 MB + 512 MB SO/proxy = 1,19 GB` (`20 conc. prueba +33 % = 1,41 GB < 2 GB` -> `1` inst. `2 GB`) | **`$48.000/mes`** (`$12 USD` × `$4.000`) · **`$576.000/año`** | Pago mensual recurrente y cumplimiento de términos de uso aceptable IaaS. | `NodoApp` (`FT-03`) |
| **4** | **Base de Datos Administrada (`PostgreSQL 18` — `1 GB RAM / 40 GB SSD`)** | `PostgreSQL License` (motor) + PaaS (infra) | Gratuita (motor) + Mensual (PaaS administrado) | `15 conc. -> pool máx 20 conex. (~190 MB)` + datos `36M <= 8,5 GB -> 1 inst. 40 GB` | **`$60.000/mes`** (`$15 USD` × `$4.000`) · **`$720.000/año`** | Encargado de tratamiento `Ley 1581`; puerto `:5432` cerrado a Internet pública. | `NodoDatos` (`FT-02`) |
| **5** | **Dominio Público `.com` + Certificado `TLS 1.3`** | Registro DNS anual + `ACME` gratuito | Suscripción anual (dominio) / Gratuita (TLS) | `1` dominio público para acceso HTTPS en plazoleta + renovaciones automáticas | **`$60.000/año`** (`$15 USD` × `$4.000`) · TLS `$0` | Renovación anual obligatoria y mantenimiento de titularidad a favor de la sede piloto. | Borde `HTTPS :443` |
| **6** | **Respaldo Cifrado Externo (`AES-256` vía `SFTP`)** | Software estándar `OpenSSH / pg_dump` | Incluido en cuota PaaS / Almacenamiento | Cota conservadora al Año 3: `~180 MB respaldo × 30 días diarios = ~5,4 GB < 40 GB` *(vs `175 MB/año` datos puros en `A5`)* | Incluido en `B2-08` + soporte `B2-10` | Cifrado obligatorio `AES-256`, retención `30` días y prueba mensual de recuperación (`Decreto 1074`). | `NodoRespaldo` |
| **7** | **Puesto Operativo Caja Mostrador (`SO Terminal + Lector USB HID`)** | `Linux Desktop / Chromium` (OSS) o `Windows OEM` incluido | Pago único con hardware (sin suscripción) | `1` punto de caja piloto (`1` Mini-PC nuevo + `1` lector 2D USB HID) | HW `$1.420.000` único (SO/navegador `$0` adicional) | Licencia OEM genuina preinstalada en equipo nuevo o distribución `Linux Desktop` + `Chromium` sin sobrecosto. | `NodoCliente` (`FT-04`) |
| **8** | **Herramientas de Desarrollo, Diseño y Control Versiones (`VS Code`, `Git/GitHub`, `Vitest`, `Draw.io`)** | `MIT` / `Apache-2.0` / Plan gratuito | Gratuita por desarrollador | `1` estación de desarrollo (`1` cuenta aprendiz GitHub + `3` cuentas equipo) | **`$0` / Permanente** | Uso legítimo bajo términos gratuitos; prohibido subir secretos o datos reales al repositorio. | Entorno Dev (fuera prod.) |
| **9** | **Servicio de Correo Transaccional (`SMTP / API TLS :587` para `RF03`)** | SaaS Capa Gratuita (`Resend / Brevo / SES`) | Gratuita hasta cuota mensual (`3.000` correos/mes) | `60` usuarios piloto -> `< 30` envíos de recuperación/mes (`< 1 %` de capa gratuita) | **`$0` / Mensual** (`< 3.000` envíos/mes) | Autenticación SPF/DKIM en dominio `.com`; salida por `:587` o `:443` (puerto `:25` bloqueado en VPS). | `NodoApp` (`FT-01`/`FT-03`) |

---

## 2. Inventario Real de Dependencias del Código (`03-execute/24-week` + Stack API `G2-P1`)

### 2.1 Dependencias Verificadas en `03-execute/24-week/02-optional-activity/proyecto.zip` (`frontend/package.json`)

> **Aclaración de Coherencia con el Fork:** En `03-execute/24-week/02-optional-activity/proyecto.zip`, el taller incluyó un frontend SPA real en **`React 18.3.1 + Vite 5.4.8 + TypeScript 5.6.2`** y un backend de práctica en `Go 1.25 (go.mod)`. Para **Nuvora**, se reutiliza íntegramente el frontend **SPA (`React + Vite + TypeScript + Vitest`)** (ajustando la mención previa a *Next.js* de `G2-P1/01`) conectado al backend **`Node.js / TypeScript + PostgreSQL 18`** definido en `G2-P1`.

| # | Dependencia Verificada (`frontend/package.json`) | Versión Exacta | Uso en Nuvora | Licencia | Costo | Alerta de Compatibilidad Comercial (`Ley 23 / A4`) |
| :-: | :--- | :---: | :--- | :---: | :---: | :--- |
| **1** | `react` | `18.3.1` | Renderizado declarativo de vistas visitante/cajero | `MIT` | `$0` | **Sin alerta (Verde):** compatible con licencia comercial cerrada de Nuvora; conservar aviso `MIT`. |
| **2** | `react-dom` | `18.3.1` | Montaje DOM de la SPA móvil/caja | `MIT` | `$0` | **Sin alerta (Verde):** licencia permisiva `MIT`. |
| **3** | `react-router-dom` | `6.26.2` | Navegación SPA entre catálogo, billetera y caja | `MIT` | `$0` | **Sin alerta (Verde):** licencia permisiva `MIT`. |
| **4** | `typescript` | `5.6.2` | Tipado estático de DTOs, `IEstrategiaVigencia` y fachada | `Apache-2.0` | `$0` | **Sin alerta (Verde):** compatible comercial; conservar archivo `NOTICE`/atribución en distribución compilada. |
| **5** | `vite` | `5.4.8` | Empaquetado rápido de activos estáticos a producción | `MIT` | `$0` | **Sin alerta (Verde):** herramienta de construcción (`devDependency`), no se ejecuta en cliente. |
| **6** | `vitest` | `2.1.2` | Suite de pruebas unitarias automatizadas | `MIT` | `$0` | **Sin alerta (Verde):** solo fase pruebas/CI. |
| **7** | `@testing-library/react` | `16.0.1` | Pruebas de componentes UI (`ValidadorCajaUI`) | `MIT` | `$0` | **Sin alerta (Verde):** solo fase pruebas/CI. |

### 2.2 Dependencias Proyectadas para la Capa Backend API (`G2-P1` — `Node.js / TypeScript + PostgreSQL 18`)

*(Verificadas en registro público `https://registry.npmjs.org` el **`2026-12-03`**; valoradas usando la tarifa horaria de ingeniería **`$42.000 COP/hora` definida en `A6`**):*

| Componente Backend API | Versión Verificada (`2026-12-03`) | Fuente Pública `npm` | Licencia | Alerta de Compatibilidad / Costo de Reemplazo (`$42.000/h` de `A6`) |
| :--- | :---: | :--- | :---: | :--- |
| `pg` (`node-postgres`) | `8.23.1` | https://www.npmjs.com/package/pg | `MIT` | **Verde (`$0`):** pool SQL ACID (`FOR UPDATE`). Reemplazo por otro driver: `~8 h × $42.000 = $336.000 COP`. |
| `argon2` (`Argon2id`) | `0.45.2` | https://www.npmjs.com/package/argon2 | `MIT` | **Verde (`$0`):** hash irreversible con sal (`RNF02`). Reemplazo por `bcrypt`: `~4 h × $42.000 = $168.000 COP`. |
| `qrcode` | `1.5.4` | https://www.npmjs.com/package/qrcode | `MIT` | **Verde (`$0`):** generación QR en cupones `2 h` (`RF14`). Reemplazo por alternativa `MIT`: `~3 h × $42.000 = $126.000 COP`. |

---

## 3. Decisión y Justificación de la Licencia Propia de Nuvora

1. **Modelo Elegido — Licencia Comercial de Uso Exclusivo por Sede (Código Privativo + Stack Subyacente OSS Permisivo):**
   - El código fuente propio de negocio (`Strategy`, `Facade`, reglas antifraude y esquema SQL) se protege bajo **derecho de autor (`Ley 23 de 1982`, `Ley 1450 de 2011 art. 28` y `Decisión Andina 351`)**, otorgando al cliente (**Centro Comercial San Pedro Plaza**) una **licencia comercial perpetua de uso restringida a `1` sede piloto (`Variante A`)** junto con propiedad plena de sus bases de datos (`pg_dump` exportable).
   - **Por qué NO `GPLv3`:** El *copyleft* fuerte obligaría a liberar el código fuente en caso de distribución o derivación, comprometiendo la propiedad intelectual del desarrollo comercial.
   - **Por qué NO cobrar por usuario:** Con `60` usuarios piloto (mayoría visitantes ocasionales de plazoleta), cobrar licencia nominal encarecería el acceso; licenciar **por sede (`1` instancia)** resulta transparente y predecible.
2. **Escalamiento por Crecimiento:** Superar `1` sede o `15` usuarios concurrentes sostenidos activa adendo de escalamiento por sede adicional sin reescribir la base del sistema.
