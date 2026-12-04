# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 Especificaciones técnicas (`A1` a `A6`) |
| Usuario de GitHub del autor | `@edwin-esquivel-ADSO` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **Variante A** (`60` usuarios totales, `15` concurrentes pico, `1` sede, `99,0 %` mensual, tope Año 1 `$45.000.000 COP`, TRM `$4.000` — declarada como supuesto del ejercicio por coincidir con el piloto de `1` sede del caso de estudio) |
| Caso de estudio (nombre del proyecto de mi fork) | **Nuvora** — Plataforma web de promociones por presupuesto y redención única de cupones QR en plazoleta de comidas (Caso Piloto: San Pedro Plaza, Neiva) |
| Fecha de la última actualización | 2026-12-04 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Fichas técnicas (`A2`) y Condiciones técnicas (`A5`) | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-esquivel/05-matriz-requisito-caso-de-uso.md` y `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-esquivel/01-ficha-interpretacion-plataforma.md`, `05-vista-componentes.md`, `06-vista-despliegue.md` | Retomé exactamente los `20 RF` (`RF01`–`RF20`), los `10 RNF` (`RNF01`–`RNF10`), los `4` roles y los casos de uso (`CU-01`–`CU-12`) para convertirlos en `4` fichas técnicas medibles y parámetros de capacidad derivados de Variante A. |
| Referente normativo (`A3`) — Bloque B y trazabilidad SQL | `03-execute/14-week/02-optional-activity/MercaGo_Normativa_Proyecto.docx` y `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-esquivel/05-script-creacion-nuvora.sql` | Extraje las reglas internas del proyecto formativo (`5` pasos UX, minimización, OWASP/WCAG) y las separé de la ley colombiana real, verificando en SQL `usuarios.autoriza_datos`, `usuarios.fecha_registro` e índices reales (`idx_productos_precio_regular`). |
| Dimensionamiento e inventario de dependencias (`A4`) | `03-execute/24-week/02-optional-activity/proyecto.zip` (`frontend/package.json`) y `G2-P1-esquivel/01-ficha-interpretacion-plataforma.md` | Inventarié las `7` dependencias reales del frontend (`React 18.3.1`, `Vite 5.4.8`, `TypeScript 5.6.2`, `Vitest 2.1.2`, etc.) con sus licencias permisivas, conectándolas con el backend `Node.js/TypeScript + PostgreSQL 18` de `G2-P1`. |
| Estimación económica (`A6`) | `G1-P2-esquivel/` y `G2-P1-esquivel/` (alcance funcional y arquitectura) | Descompuse el alcance de Nuvora en `10` módulos (`M01`–`M10`) para estimar esfuerzo PERT y proyectarlo a `12` y `36` meses sin IVA ni margen. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: La estructura de `A1` (`FOR-G3-FT-01`), los referentes legales vigentes de `A3` (`Ley 1581`, `Decreto 1074`, `Ley 23`, `Ley 1450`, `Decisión 351`, `Ley 1273`), el cálculo de licencias/reemplazo (`A4`) y la metodología PERT/horizon `12–36M` (`A6`) se construyeron desde cero apoyados en `Rubricas_G3.md`, `Guia_Aprendizaje_Propuesta_Tecnica.pdf` (`GFPI-F-135 V04`) y fuentes oficiales consultadas.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `01-formato-ficha-tecnica.md` (`A1`) | Construí desde cero la plantilla `FOR-G3-FT-01` de `15` campos incluyendo `Cantidad y Unidad de Medida` y subtabla `Parámetro \| Valor \| Unidad \| Verificación`. | Garantizar criterio `C1` (`>= 12` campos, estándares `ISO/IEC/IEEE 29148` e `ISO/IEC 25010` y neutralidad absoluta de marca). |
| `02-fichas-tecnicas-diligenciadas.md` (`A2`) | Construí `4` fichas (`FT-01`..`FT-04`), alinié `RNF01–RNF10`, `CU-10/11`, rutas reales `05-vista-componentes`/`06-vista-despliegue` y `01-modelo-conceptual`/`02-modelo-logico`, neutralicé mención VPS en `FT-03`, añadí `SMTP :587`, expliqué transición *Next.js* → `React + Vite` y propagué `v1.1` post-`B5` (`2` lectores y `RPO <= 12 h`). | Corregir desalineaciones con `G1/G2`, mantener neutralidad sin marcas (`C2`) y conservar coherencia total con `B5`/`B7`. |
| `03-referente-tecnico-normativo.md` (`A3`) | Tabla verificada (`7` columnas, `5` referentes): añadí `Ley 1450/2011 art. 28`, arts. `2.2.2.25.5.1/.2` del `Decreto 1074`, enlaces `HTTP 200` verificados (`?i=76608`, `?i=34492`, `comunidadandina.org/normativa-andina/decision-351/`, `derechodeautor.gov.co`, OWASP) eliminando enlace erróneo previo y separando `MercaGo_Normativa`. | Cumplir `C3` con citas legales precisas y `100 %` enlaces oficiales verificados en `2026-12-04`. |
| `04-dimensionamiento-licencias.md` (`A4`) | Matriz de `9` componentes (`staging` local `$0` y `SMTP :587` capa gratuita `RF03`), `7` deps `package.json` + `3` libs Node (`pg@8.23.1`, `argon2@0.45.2`, `qrcode@1.5.4` verificadas en `npm` el `2026-12-03`) y licencia comercial por sede. | Cubrir infraestructura real de correo/staging y compatibilidad comercial sin *copyleft* (`C4`). |
| `05-condiciones-tecnicas.md` (`A5`) | Añadí **ancho de banda (`~17,8 GB/mes` vs `3 TB`)**, corregí índice SQL real `idx_productos_precio_regular`, unifiqué plataforma `24/7` (`08:00–22:00` `RNF06`) y propagué `RPO <= 12 h` (`02:00`/`12:00 COT`) tras `B5`. | Cumplir `C5` derivando todas las métricas desde `60/15/1 sede/99,0 %` con exactitud contra `G2-P2` y `B7`. |
| `06-estimacion-economica.md` + `.xlsx` (`A6`) | Libro Excel de `3` hojas con `76` fórmulas vivas, caché `<v>` recalculada en Excel y metadatos `core.xml` limpios (`edwin-esquivel-ADSO`), IPv4 `$12 USD`, Kit POS `$1.420.000` y trazabilidad explícita hacia `B2 v1.0`/`v1.1`. | Evitar valores sin caché ni metadatos personales y proyectar base limpia sin IVA ni margen hacia `B2` (`C6`). |

## 4. Enlaces a los entregables

- [x] A1. Formato de ficha técnica: [01-formato-ficha-tecnica.md](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 o más): [02-fichas-tecnicas-diligenciadas.md](./02-fichas-tecnicas-diligenciadas.md)
- [x] A3. Referente técnico (4 referentes obligatorios con fecha y enlace de verificación; un quinto opcional): [03-referente-tecnico-normativo.md](./03-referente-tecnico-normativo.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [04-dimensionamiento-licencias.md](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (5 o más parámetros): [05-condiciones-tecnicas.md](./05-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja de cálculo con fórmulas): [06-estimacion-economica.md](./06-estimacion-economica.md) · [06-estimacion-economica.xlsx](./06-estimacion-economica.xlsx)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | `4` fichas (`FT-01`..`FT-04`) / `6` a `7` características medibles c/u (`15` campos formato) |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | `5` referentes legales/estándares + bloque interno separado / **sí** |
| [P1] Componentes de licencias / dependencias inventariadas | `9` componentes dimensionados / `7` deps reales `package.json` + `3` libs API Node |
| Mis hojas de cálculo usan fórmulas | **sí** (`06-estimacion-economica.xlsx` usa `76` fórmulas `ROUND`, `SUM`, `SUMIF` con caché `<v>` recalculada en Excel) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-02` | Publicación inicial de `01-formato-ficha-tecnica.md` (`A1`), `02-fichas-tecnicas-diligenciadas.md` (`A2`) y `03-referente-tecnico-normativo.md` (`A3`). | [`c6ff6e8`](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/commit/c6ff6e8) |
| `2026-12-03` | Publicación de `04-dimensionamiento-licencias.md` (`A4`) y `05-condiciones-tecnicas.md` (`A5`), más ajuste de precisión normativa y rutas `G2-P1`/`G2-P2` en `A2` y `A3`. | [`2fa3688`](https://github.com/edwin-esquivel-ADSO/ADSO-3413974/commit/2fa3688) |
| `2026-12-04` | Depuración enlace `A3` (Decisión 351), neutralización VPS y propagación `v1.1` (`2` lectores / `RPO <= 12 h`) en `A2`/`A5`, cierre `A6` con caché `<v>` y `README.md`. | Commit 3 (`2026-12-04`) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Ley 1581 de 2012 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981`) y Decreto 1074 de 2015 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608`) | `2026-12-04` | Validar autorización `usuarios.autoriza_datos`, derechos ARCO y arts. `2.2.2.25.5.1/.2` sobre Transmisión cloud (`A3`). |
| Ley 23 de 1982 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431`), Ley 1450 de 2011 art. 28 y DNDA (`https://www.derechodeautor.gov.co/es/leyes`) | `2026-12-04` | Derechos de autor del software, obra por encargo y licencia comercial (`A3`, `A4`). |
| Decisión Andina 351 de 1993 (`https://www.comunidadandina.org/normativa-andina/decision-351/`) y Ley 1273 de 2009 (`https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=34492`) | `2026-12-04` | Régimen andino de programas de ordenador y protección penal contra acceso abusivo/alteración (`A3`). |
| ISO 25010:2023 (`https://www.iso.org/standard/78176.html`), ISO 27001:2022 (`https://www.iso.org/standard/82875.html`), ISO 29148 (`https://www.iso.org/standard/72089.html`), OWASP (`https://owasp.org/www-project-top-ten`) y WCAG 2.2 (`https://www.w3.org/TR/WCAG22/`) | `2026-12-04` | Estándares de especificación, calidad, seguridad y accesibilidad (`A1`–`A5`). |
| Registro `npm` (`https://www.npmjs.com/package/pg`, `argon2`, `qrcode`), AWS Lightsail (`https://aws.amazon.com/lightsail/pricing/`) y MercadoLibre CO (`https://listado.mercadolibre.com.co/mini-pc-intel-n100-8gb-256gb`) | `2026-12-03` | Confirmar versiones/licencias MIT `npm`, tarifa IPv4 `$12 USD/mes` y precios hardware Colombia (`A4`, `A6`). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente de IA (Gemini / Antigravity) | Apoyo en redacción Markdown, auditoría cruzada contra `G1/G2` y generación automatizada de Excel `openpyxl`. | Borradores de `A1`–`A6` y estructura de `06-estimacion-economica.xlsx`. | Verificación HTTP directa de enlaces, contraste de versiones `npm`/`package.json` reales, recálculo de fórmulas vía Excel COM (`0` errores) y revisión contra `Rubricas_G3.md`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: El caso de estudio base del año (*Nuvora — Plazoleta San Pedro Plaza*) se planteó en equipo formativo junto con `@covaleda402` y el tercer integrante del grupo de la Ficha `3413974`; en esta Guía 3 las entregas están completamente diferenciadas (`@edwin-esquivel-ADSO` desarrolla de forma individual la **Variante A** con tope `$45.000.000`, arquitectura `3` capas `React/Vite + Node/TS + PostgreSQL`, kit POS físico `FT-04` y sus propios cálculos y normas, distintos de la variante y arquitectura de `@covaleda402`).

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@edwin-esquivel-ADSO` · Fecha: `2026-12-04`
