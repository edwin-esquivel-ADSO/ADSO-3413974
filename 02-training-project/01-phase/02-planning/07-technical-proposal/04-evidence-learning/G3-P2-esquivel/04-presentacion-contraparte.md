# Presentación Ejecutiva y Guion de Negociación (`B4`) — Proyecto Nuvora

**Código:** `G3-P2-B4` · **Presentación Visual Interactiva (`10` Diapositivas):** [04-presentacion-nuvora.html](./04-presentacion-nuvora.html)  
**Propuesta Sustentada:** [03-propuesta-tecnica-v1.0.md](./03-propuesta-tecnica-v1.0.md) (`Variante A`) · **Duración Total:** `10 minutos` (`~1 min / diapositiva`)  
**Responsable de Exposición:** `edwin-esquivel-ADSO` · **Audiencia:** Contraparte Evaluadora / Administración Plazoleta (`San Pedro Plaza, Neiva`)

---

## 1. Estrategia y Propósito Formal de la Negociación

| Dimensión Negociadora | Definición Previa a la Sesión |
| :--- | :--- |
| **Objetivo de Negociación** | Validar el alcance piloto, arquitectura `v1.0` y presupuesto oficial (**`$37.250.512 COP` Año 1**) para habilitar el arranque (`H1` — `37 días hábiles`), recogiendo sugerencias reales operativas para consolidar `v1.1`. |
| **Posición Ideal** | Aprobación del alcance completo (`M01`–`M10` + Kit POS `FT-04` + `AWS Lightsail IPv4` + Soporte 12M) a precio oficial **`$37.250.512 COP`** con desembolsos `40 % / 30 % / 30 %` sobre implementación y mensualidad operativa desde `Go-Live`. |
| **Posición Mínima Aceptable (Punto de Reserva)** | Precio mínimo Año 1 de **`$35.800.000 COP`** (conservando margen comercial mínimo **`>= 12 %`**, reserva de riesgos intacta e IVA `19 %` al final) o, si se aprueban refuerzos operativos de caja (`+1` lector / `+4 h` capacitación), permanecer **debajo de `$38.500.000 COP`** (siempre bajo tope `$45.000.000`). **No incluir gratis módulos fuera de alcance** (`DIAN`, datáfonos, apps nativas). |
| **MAPAN / BATNA** *(Mejor Alternativa si no hay acuerdo inmediato)* | Proponer despliegue piloto en **2 fases contractuales**: Fase 1 MVP Web (ejecutando `ValidadorCajaUI` temporalmente en PC existente del mostrador sin comprar el Mini-PC inicial, reduciendo desembolso Año 1 a `~$35,2M`), escalando a hardware dedicado tras `30` días de conversión comprobada. |

---

## 2. Guion por Diapositiva (`10` Slides en Orden Centrado en el Cliente)

### Slide 1 — Portada Ejecutiva (`0:00 – 0:40`)
- **En pantalla:** Nuvora · Piloto San Pedro Plaza (Neiva) · Variante A (`60` usr / `15` conc. / `99,0 %`) · **`$37.250.512`** Año 1 (`$7.749.488` holgura bajo `$45M`).
- **Guion:** *"Hoy presentamos Nuvora: una solución diseñada para convertir el flujo de la plazoleta en ventas rápidas por presupuesto, eliminando cupones duplicados en mostrador y por debajo de su presupuesto máximo."*

### Slide 2 — El Problema que Resolvemos Hoy (`0:40 – 1:40`)
- **En pantalla:** Indecisión del visitante por presupuesto (`$15k–$30k`), fraude con capturas de pantalla reutilizadas, falta de medición de conversión por local.
- **Guion:** *"Su administración no necesita obligar al cliente a descargar otra app ni tocar la contabilidad de cada restaurante; necesita agilizar la elección y cerrar las redenciones repetidas en caja."*

### Slide 3 — Experiencia Nuvora en 5 Pasos (`1:40 – 2:45`)
- **En pantalla:** `Ingresar → Fijar $COP → Elegir promo/relámpago → Generar QR (2 h NTP) → Validar en caja (<= 1,5 s)` (`EMITIDO → REDIMIDO`) + `4` roles `RBAC`.
- **Guion:** *"El visitante encuentra su almuerzo según su bolsillo en 5 pasos simples, y el cajero valida con bloqueo SQL `FOR UPDATE` pasando el cupón de `EMITIDO` a `REDIMIDO` sin permitir doble canje."*

### Slide 4 — Arquitectura y Respaldo en Nube (`2:45 – 3:45`)
- **En pantalla:** `SPA React 18 + Vite + TS` + `API Node.js/TS` + `AWS Lightsail IPv4` (`2 vCPU / 2 GB`, `$12 USD`) + `PostgreSQL 18` (`40 GB`, `$15 USD`) = **`$27 USD/mes` (`$108.000/mes`)** + `SMTP TLS :587` (`RF03`, capa gratuita `$0`) + Kit POS `FT-04` (`Mini-PC N100` `$1.200.000` + `Lector 2D` `$220.000` = **`$1.420.000`**).
- **Guion:** *"Seleccionamos AWS Lightsail con IPv4 pública y `2 vCPU` por un TCO completo de `$13,37M` a 36 meses frente a `$14,32M` en DigitalOcean normalizado a `40 GB` BD y `$17,55M` en Render, más hardware nuevo garantizado 12 meses en Colombia."*

### Slide 5 — Respaldo Normativo Colombiano (`3:45 – 4:40`)
- **En pantalla:** `Ley 1581 + Decreto 1074` (`usuarios.autoriza_datos` + contrato de **Transmisión** cloud `arts. 2.2.2.25.5.1/.2`), `Ley 23/1982 + Ley 1450/2011 art. 28 + Decisión 351` (licencia exclusiva por sede), `Ley 1273/2009` (`Argon2id` + `auditoria_logs RESTRICT`), `ISO 25010:2023/27001` y `WCAG 2.2 AA`.
- **Guion:** *"El centro comercial conserva la calidad de Responsable sobre los datos de sus visitantes, bajo un contrato claro de Transmisión con el encargado cloud y exportación SQL completa."*

### Slide 6 — Plan de Implementación en `37` Días Hábiles (`4:40 – 5:45`)
- **En pantalla:** `4` Hitos (`H1 d4`, `H2 d21`, `H3 d32`, `H4 d37`) y Ruta Crítica `T01 → T02 → T03 → T05 → T06 → T09 → T11 → T12`.
- **Guion:** *"En 7,4 semanas hábiles pasamos de acta de inicio a operación piloto capacitada en plazoleta, sin retrasos por compras de hardware porque corren en paralelo."*

### Slide 7 — Transparencia Económica `v1.0` (`5:45 – 7:00`)
- **En pantalla:** Base `$24.747.508` + Contingencia `$1.860.000` (`7,52 %`) = Costo Base `$26.607.508` → Precio Sin IVA (`Margen 15 % = Costo/0,85`): `$31.302.951` + **IVA `19 %` al final**: `$5.947.561` = **`$37.250.512 COP`** Año 1 (**`$7.749.488`** bajo tope `$45M`); Años 2–3 baja a **`$5.594.399/año`**.
- **Guion:** *"El IVA del 19 % se liquida al final sobre el precio de venta para no inflar utilidades sobre impuestos; todo el primer año incluido hardware queda $7,75 millones por debajo de su techo presupuestal."*

### Slide 8 — Fronteras Claras: Qué Incluye y Qué Excluye (`7:00 – 7:50`)
- **En pantalla:** Incluido (`RF01`–`RF20`, `PostgreSQL 3FN`, Kit POS nuevo, nube 12M, `10 h` capacitación, `90 d` garantía) vs Excluido (datáfonos, `DIAN`, domicilios, apps nativas, multi-sede).
- **Guion:** *"Dejar las fronteras claras protege tanto su inversión como el cronograma de 37 días."*

### Slide 9 — Acuerdos de Nivel de Servicio (`ANS`) y Resiliencia (`7:50 – 8:50`)
- **En pantalla:** SLA **`>= 99,0 %` (`24/7`, soporte `08:00–22:00`)**, validación **`<= 1,5 s`**, **`RPO <= 24 h`** *(optimizable a `12 h` si caja lo requiere)*, **`RTO <= 30 min`**, `S1 <= 30 min` respuesta.
- **Guion:** *"Si llega a fallar el lector USB en pleno almuerzo, el cajero digita el código corto bajo el QR; y si requieren mayor frecuencia de respaldo antes del mediodía, podemos negociarlo hoy."*

### Slide 10 — Preguntas de Validación y Cierre (`8:50 – 10:00`)
- **En pantalla:** Invitación a observaciones para Acta `B5` (respaldo lector físico, frecuencia backup `12 h`, horas extra capacitación fin de semana) y pasos para `v1.1`.
- **Guion:** *"Abrimos espacio para sus observaciones operativas de caja y administración para ajustar `v1.1` antes de arrancar."*

---

## 3. Banco de Objeciones Anticipadas y Respuestas (`4`)

| # | Objeción Probable del Cliente | Respuesta Técnica y Económica Preparada |
| :-: | :--- | :--- |
| **1** | **"¿Por qué `$37,25M` el primer año para `60` usuarios?"** | *"Porque el Año 1 absorbe toda la ingeniería (`409` horas PERT), hardware nuevo de mostrador (`$1,42M`), nube IPv4, capacitación, reserva real de riesgos (`$1,86M`) e IVA final de `$5,95M`. Ya en los años 2 y 3 el costo anual completo baja a **`$5,59M/año`**, y seguimos **`$7,75M`** por debajo del techo Variante A."* |
| **2** | **"¿Y si un visitante reenvía la captura del QR o lo escanean en dos cajas?"** | *"La captura pierde validez al instante del primer canje: la transacción `SELECT ... FOR UPDATE` en PostgreSQL pasa el cupón de `EMITIDO` a `REDIMIDO` y rechaza cualquier segundo intento en `< 1,5 s` con `HTTP 409`."* |
| **3** | **"¿Qué pasa si se daña el lector USB en hora pico de almuerzo?"** | *"El validador incluye campo manual para el código corto que aparece bajo cada QR (`RF16`), y como ajuste preventivo en `v1.1` podemos agregar un **segundo lector 2D USB de respaldo** por apenas `$220.000` base."* |
| **4** | **"¿Nuestros datos quedan amarrados a su servidor o software?"** | *"Nunca: por contrato bajo `Ley 1581` y `Decisión 351`, San Pedro Plaza es titular de sus datos con derecho de exportación SQL íntegra (`pg_dump`), y toda la arquitectura corre sobre Linux/Node/PostgreSQL estándar sin *lock-in*."* |
