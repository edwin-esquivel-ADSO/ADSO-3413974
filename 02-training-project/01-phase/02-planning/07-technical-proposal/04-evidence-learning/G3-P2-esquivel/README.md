# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación (`B1` a `B7`) |
| Usuario de GitHub del autor | `@edwin-esquivel-ADSO` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **Variante A** (`60` usuarios totales, `15` concurrentes pico, `1` sede, `99,0 %` mensual, tope Año 1 `$45.000.000 COP`, TRM `$4.000` — declarada como supuesto del ejercicio por coincidir con el piloto de `1` sede del caso) |
| Caso de estudio (nombre del proyecto de mi fork) | **Nuvora** — Plataforma web de promociones por presupuesto y redención única de cupones QR en plazoleta de comidas (Caso Piloto: San Pedro Plaza, Neiva) |
| Fecha de la última actualización | 2026-12-04 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Diagrama de despliegue (`B3` / `B7`) | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-esquivel/06-vista-despliegue.drawio` y `05-vista-componentes.md` | Reutilicé la topología de `4` nodos (`Cliente`, `Aplicación`, `Base de Datos`, `Respaldo`) y los componentes de negocio (`Strategy` y `Facade`), adaptándolos a las instancias concretas seleccionadas para **Variante A** (`AWS Lightsail IPv4`, `PostgreSQL 18 40 GB`, `SMTP :587` y `Kit POS FT-04`). |
| Modelo relacional y seguridad (`B3`, `B6`) | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-esquivel/05-script-creacion-nuvora.sql` y `06-politicas-seguridad-roles.md` | Incorporé las `11` tablas `3FN`, el estado `EMITIDO → REDIMIDO`, `ON DELETE RESTRICT` en `auditoria_logs`, `SELECT ... FOR UPDATE`, `Argon2id` y las `9` políticas de `4` roles `RBAC` dentro de las cláusulas contractuales y TdR simulados de `B6`. |
| Insumos de Producto 1 (`B1`, `B2`, `B3`) | `G3-P1-esquivel/02-fichas-tecnicas-diligenciadas.md`, `04-dimensionamiento-licencias.md` y `06-estimacion-economica.xlsx` | Mantuve consistencia exacta desde `FT-01`..`FT-04` y `A6` (`409,34 h` PERT, `$17.192.280` dev + `10 %` QA) hacia el comparativo `B1` y el presupuesto oficial `B2`. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El comparativo ponderado de proveedores (`B1`), el presupuesto con contingencia calculada desde matriz de riesgos y orden Margen-IVA (`B2`), el cronograma CPM de `12` tareas (`B3`), la estrategia de negociación (`B4`), el acta de validación (`B5`) y las cláusulas/TdR simulados (`B6`) se construyeron desde cero siguiendo `Rubricas_G3.md`, `Guia_Aprendizaje_Propuesta_Tecnica.pdf` y fuentes públicas de precios/leyes.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `01-comparativo-proveedores.md` + `.xlsx` (`B1`) | Libro Excel con fórmulas `=SUMPRODUCT` (`100 %` pesos), caché `<v>`, metadatos `core.xml` limpios (`edwin-esquivel-ADSO`) y `TCO` completo `36M` normalizado a `40 GB` BD (`AWS Lightsail IPv4 $27/mes` vs `DO eq. $33,60/mes` y `Render $56/mes`), más enlaces `HTTP 200` (`SAT Store`, `Mavin Colombia` y `MercadoLibre CO`) y aclaración de porción POS de soporte. | Evitar *TCO parcial*, comparar capacidades homogéneas a `40 GB` y asegurar enlaces verificables sin bloqueo (`C1`). |
| `02-presupuesto-nuvora.md` + `.xlsx` (`B2`) | Libro de `5` hojas (`v1.0` + `4_Presupuesto_v1_1_Ajustado` + `5_Flujo_36_Meses_v1_1`) con `212` fórmulas `=SUMIF`/margen/IVA, caché `<v>` recalculada en Excel y `core.xml` limpio (`edwin-esquivel-ADSO`), reserva `R1–R5` (`$1.860.000`), margen `15 %` (`Costo/0,85`) e **IVA `19 %` al final**, trazado a nodos reales del diagrama `G3`. | Cumplir orden estricto `Anexo D`, eliminar referencias obsoletas (`CapaAccesoDatosAuditoria`) y garantizar lectura directa en `openpyxl(data_only=True)` (`C2`). |
| `03-propuesta-tecnica-v1.0.md` + `.pdf` + diagrama `v1.0` (`B3`) | Propuesta completa de `12` secciones (`7` págs PDF), EDT `12` tareas con CPM (`37 d`), `6` riesgos, `EMITIDO → REDIMIDO`, horario `24/7` (`08:00–22:00`), `SMTP :587` (`RF03`) y diagrama `v1.0` limpio. | Cumplir `C3` sin errores tipográficos ni mezcla temporal `v1.1` previa al acta `B5`. |
| `04-presentacion-contraparte.md` + `.html` (`B4`) | Presentación HTML de `10` slides (sin backticks crudos) + guion `10 min` con propósito (`Ideal`, `Mínima`, `MAPAN`) y `4` objeciones. | Soportar sesión real de validación ante contraparte (`C4`). |
| `05-acta-validacion.md` (`B5`), `06-contrato-tdr-ans.md` (`B6`), `07-propuesta-tecnica-v1.1.md` + `.pdf` (`B7`) | Acta validada por `@covaleda402` en [Issue #1 (#issuecomment-7425427901)](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901) (`SUG-01..05`), `14` cláusulas contrato, `7` TdR simulados (`Cumple`), `4` ANS con compensaciones explícitas y propuesta `v1.1` completa con tablas EDT/Riesgos (`7` págs PDF) y diagrama `v1.1`. | Cerrar negociación verificable en GitHub, trazabilidad de cambios y nivel de servicio exigible (`C5`, `C6`, `C7`). |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas cada una): [01-comparativo-proveedores.md](./01-comparativo-proveedores.md) · [01-comparativo-proveedores.xlsx](./01-comparativo-proveedores.xlsx)
- [x] B2. Presupuesto de software y hardware (hoja de cálculo con fórmulas, columna de trazabilidad a los nodos del diagrama y fila de margen): [02-presupuesto-nuvora.md](./02-presupuesto-nuvora.md) · [02-presupuesto-nuvora.xlsx](./02-presupuesto-nuvora.xlsx)
- [x] B3. Propuesta técnica (12 secciones, 6 a 12 páginas, diagrama de arquitectura o despliegue) versión 1.0: [03-propuesta-tecnica-v1.0.md](./03-propuesta-tecnica-v1.0.md) · [03-propuesta-tecnica-v1.0.pdf](./03-propuesta-tecnica-v1.0.pdf) · [03-diagrama-despliegue-g3-v1.0.svg](./03-diagrama-despliegue-g3-v1.0.svg) · [03-diagrama-despliegue-g3-v1.0.drawio](./03-diagrama-despliegue-g3-v1.0.drawio)
- [x] B4. Presentación a la contraparte: [04-presentacion-contraparte.md](./04-presentacion-contraparte.md) · [04-presentacion-nuvora.html](./04-presentacion-nuvora.html)
- [x] B5. Acta de validación (sugerencias clasificadas y ajustes — *validada en [Issue #1 (#issuecomment-7425427901)](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901)*): [05-acta-validacion.md](./05-acta-validacion.md)
- [x] B6. Lista de verificación para contrato, matriz de cumplimiento de términos de referencia y ANS: [06-contrato-tdr-ans.md](./06-contrato-tdr-ans.md)
- [x] B7. Propuesta ajustada versión 1.1 con control de cambios: [07-propuesta-tecnica-v1.1.md](./07-propuesta-tecnica-v1.1.md) · [07-propuesta-tecnica-v1.1.pdf](./07-propuesta-tecnica-v1.1.pdf) · [03-diagrama-despliegue-g3.svg](./03-diagrama-despliegue-g3.svg) · [03-diagrama-despliegue-g3.drawio](./03-diagrama-despliegue-g3.drawio)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | `3` alternativas por cada una de las `2` categorías / **sí** (`100 %` exacto en ambas matrices) |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | `6` riesgos (`Anexo B`, `$1.860.000` cubiertos) / `12` tareas con `ES/EF/LS/LF/Holgura` (`37 d`) |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | `5` sugerencias (`2` aceptadas, `1` negociada, `2` rechazadas) / `3` parámetros ajustados con Antes/Después |
| [P2] Fecha del acta de validación (anterior a la entrega) | **`2026-12-04`** (`17:01 COT` · `@covaleda402` en [Issue #1](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901), anterior al `2026-12-05 06:00 a. m.`) |
| Mis hojas de cálculo usan fórmulas | **sí** (`01-comparativo-proveedores.xlsx` y `02-presupuesto-nuvora.xlsx` usan `SUM`, `SUMPRODUCT`, `SUMIF`, `ROUND` e `IF` con caché `<v>` recalculada en Excel) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-02` | Publicación de comparativo inicial `B1` (`01-comparativo-proveedores.*`) y presupuesto base `v1.0` (`02-presupuesto-nuvora.*`). | [`a7ef9ad`](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/commit/a7ef9ad) |
| `2026-12-03` | Actualización de `B1` (`40 GB` normalizado, caché `<v>`), publicación de `B3 v1.0` (`7` págs PDF + diagrama `v1.0`) y `B4` (`10` slides HTML sin backticks). | [`7122e62`](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/commit/7122e62) |
| `2026-12-04` | Validación `B5` por `@covaleda402` en Issue `#1`, actualización de `B1` (enlaces retail CO + `core.xml`), `B2` (`5` hojas `v1.1` cacheadas), `B5`, `B6`, `B7 v1.1` (`7` págs PDF + diagrama `v1.1`) y `README.md`. | Commits 3 y 4 (`2026-12-04`) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| AWS Lightsail Pricing (`https://aws.amazon.com/lightsail/pricing/`) | `2026-12-03` | Validar Linux `2 GB / 2 vCPU / 60 GB` IPv4 (`$12 USD/mes`) y Managed PostgreSQL `40 GB` (`$15 USD/mes`). |
| DigitalOcean Managed Databases (`https://www.digitalocean.com/pricing/managed-databases`) | `2026-12-03` | Normalizar tier PostgreSQL `1 GiB` (`$15,15` + `$0,215/GiB` sobre `30 GiB`) en `B1`. |
| Render Pricing (`https://render.com/pricing`) | `2026-12-03` | Verificar Web Standard `2 GB` (`$25`) + PostgreSQL `1 GB` (`$19` + `$0,30/GB`) normalizado a `40 GB` en `B1`. |
| MercadoLibre CO, `SAT Store` ([Mini-PC](https://satstore.com.co/esp/punto-de-venta-pos/mini-pc.html), [Lectores Mesa](https://satstore.com.co/esp/punto-de-venta-pos/lector-de-codigo-de-barras/de-mesa.html), [All-in-One 15E2](https://satstore.com.co/esp/aio-elo-15e2-j1900-ram-4gb-disco-120gb-ssd-no-os.html)) y `Mavin Colombia` ([Lector 2D/QR](https://www.mavincolombia.com/lector-de-codigo-de-barras)) | `2026-12-04` | Validar rangos reales y enlaces abiertos `HTTP 200` en Colombia del hardware POS de mostrador (`B1`, `B2`). |
| Ley 1581 (`i=49981`), Decreto 1074 (`i=76608`), Ley 23 (`i=3431`), Ley 1450/2011 art. 28, Decisión 351 CAN (`comunidadandina.org/normativa-andina/decision-351/`), Ley 1273 (`i=34492`) y Estándares `ISO/OWASP/WCAG` | `2026-12-04` | Respaldar cláusulas contractuales de datos, propiedad intelectual y seguridad en `B3`, `B6` y `B7`. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente de IA (Gemini / Antigravity) | Estructuración Markdown, diseño HTML/SVG, automatización de fórmulas Excel y exportación PDF. | `B1`–`B7`, diagramas `.svg`/`.drawio`, deck HTML y Excel `B1`/`B2`. | Auditoría de URLs (`HTTP 200`), verificación de caché `<v>` con Excel COM, conteo de páginas PDF y cruce exacto contra `G1`/`G2` SQL y `24-week`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: El caso de estudio base del año (*Nuvora — Plazoleta San Pedro Plaza*) se planteó en equipo formativo junto con `@covaleda402` y el tercer integrante del grupo de la Ficha `3413974`; en Guía 3 el desarrollo es individual y diferenciado (`@edwin-esquivel-ADSO` trabaja la **Variante A** con tope `$45.000.000`, arquitectura `3` capas `React/Vite + Node/TS + PostgreSQL`, kit POS físico `FT-04` y sus propios cálculos). Asimismo, `@covaleda402` actuó exclusivamente como contraparte evaluadora en el [Issue #1](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/issues/1#issuecomment-7425427901) sin compartir archivos ni cifras de su entrega.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@edwin-esquivel-ADSO` · Fecha: `2026-12-04`
