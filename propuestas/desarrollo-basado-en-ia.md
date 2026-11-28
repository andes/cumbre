# Propuesta: desarrollo basado en IA

- **Estado:** Propuesta / En discusión
- **Fecha:** 2026-11-27
- **Alcance inicial:** `andes/agents`, `andes/app`, `andes/api`, `andes/recetar-app`, `andes/recetar-api`, `andes/shared-workflows` y `andes/andes-test-integracion`.

Este documento no aprueba normativa ni autoriza cambios downstream. Cada action item aceptado se implementa mediante su propio PR, con revisión humana.

## Objetivo

Aumentar el throughput de cambios asistidos por IA sin degradar correctness, seguridad ni revisabilidad. El resultado esperado no es "más código generado", sino cambios pequeños que llegan con contexto, evidencia reproducible y revisión humana efectiva.

## Decisiones que se proponen aprobar

| ID | Decisión |
|----|----------|
| D1 | `agents` es el control plane de reglas, skills, adaptadores y distribución; `cumbre` es el laboratorio; cada producto conserva su contexto y sus decisiones de dominio. No se crea otro repo de gobierno. |
| D2 | `AGENTS.md` contiene reglas operativas; un ADR registra una decisión durable; OpenSpec describe un cambio vivo; un skill automatiza un procedimiento; el harness produce evidencia. Ninguno reemplaza a otro. |
| D3 | Todo AI PR nace como draft. La IA puede proponer y comentar, pero no aprobar, mergear ni desplegar. La aprobación humana debe ser posterior al último push. |
| D4 | La validación se calcula por paths y riesgo. Auth, permisos, datos clínicos, contratos app/API, migraciones y efectos externos requieren gates y owners explícitos. |
| D5 | Los assets comunes se distribuyen desde `agents` con versión identificable y PR downstream. No se consume `main` mutable en tiempo de ejecución ni se comparten symlinks entre clones. |
| D6 | Primero se miden baseline y resultados de un piloto acotado. Auto-merge, despliegue autónomo y ampliación de permisos quedan fuera de alcance. |
| D7 | Cada journey crítico tiene SLI, SLO y error budget propios. El consumo de presupuesto y las métricas de release determinan si se puede acelerar o hay que frenar; no se compensa indisponibilidad con más volumen de PRs. |

## Criterio común de cierre

Un action item solo se marca completo cuando:

1. El entregable está mergeado en el repo indicado.
2. Su criterio de aceptación tiene evidencia enlazada: check, artifact, test o configuración verificable.
3. Si el entregable incluye un gate o validación, un cambio negativo de prueba demuestra que falla cuando corresponde; no alcanza con observar un check verde.
4. El responsable nominal y el revisor humano quedan registrados en el PR downstream.
5. La documentación nueva no declara comandos o garantías que CI no ejecuta.

## SLIs, SLOs y presupuestos

La unidad de medición es cada **journey crítico por producto**, no un promedio global que pueda ocultar una funcionalidad caída. El catálogo inicial incluye login, búsqueda/acceso al paciente, prescripción, dispensación y verificación pública cuando aplique; cada producto puede agregar journeys, pero no quitar uno crítico sin ADR.

### Definiciones y objetivos iniciales

| Señal | SLI y fuente | SLO/objetivo inicial propuesto |
|-------|--------------|--------------------------------|
| Disponibilidad de journey | `eventos buenos / eventos válidos`, medido server-side en gateway/API o telemetría equivalente; son buenos los que completan el resultado esperado sin 5xx, timeout ni respuesta incorrecta. | 99,9% por journey en ventana móvil de 30 días. SLO-02 puede ratificar otro valor con datos y ADR antes del piloto. |
| Frecuencia de release | Deploys exitosos a producción / semana, identificados por SHA y ambiente. | No reducir la mediana semanal del baseline; el objetivo de crecimiento por servicio se aprueba antes del piloto. |
| Lead time de release | Tiempo desde merge en la rama default hasta deploy exitoso en producción del mismo SHA o de uno descendiente. | Reducir 20% la mediana y reportar p75 al cierre del piloto, sin empeorar change failure rate. |
| Change failure rate | Deploys que requieren rollback, hotfix o causan incidente dentro de los 7 días / total de deploys productivos. | Como máximo 15% y nunca superior al baseline del servicio. |
| Tiempo de recuperación | Tiempo desde detección del fallo productivo hasta restauración del servicio. | No superar el p75 del baseline; toda severidad alta exige acción correctiva antes de ampliar. |

Las requests rechazadas correctamente por validación o autorización no son errores del servicio. Las exclusiones del SLI deben quedar versionadas y nunca pueden excluir 5xx, timeouts, respuestas incorrectas ni caídas de dependencias internas. Los checks sintéticos complementan, pero no reemplazan, la señal server-side cuando existe tráfico suficiente.

### Error budget de disponibilidad

Para un SLO de 99,9%, el presupuesto es `eventos válidos × 0,001`. Por ejemplo, 1.000.000 de eventos válidos admiten 1.000 eventos fallidos en 30 días. El burn rate es `tasa de error observada / 0,001`; un burn rate sostenido mayor que 1 agota el presupuesto antes de cerrar la ventana. Las alertas iniciales son 14x durante 1 hora para consumo rápido y 6x durante 6 horas para consumo lento, con confirmación multi-ventana; cualquier ajuste requiere datos y ADR.

| Estado | Condición | Efecto sobre releases e IA |
|--------|-----------|----------------------------|
| Verde | Más de 25% del presupuesto restante y change failure rate dentro de objetivo. | Se mantiene la cadencia; aumentarla requiere decisión humana y capacidad de review disponible. |
| Amarillo | Queda entre 0% y 25%, burn rate >1 sostenido durante 7 días o change failure rate fuera de objetivo. | No aumentar cadencia ni autonomía; priorizar trabajo de confiabilidad y reducir cambios de alto riesgo. |
| Rojo | Presupuesto agotado o incidente de severidad alta. | Pausar releases no esenciales y AI PRs de alto riesgo del journey; solo correcciones y fixes de seguridad, con excepción humana registrada. |

Para salir de rojo se requiere presupuesto nuevamente positivo, siete días sin consumo anómalo y acciones correctivas completadas. Ninguna transición ejecuta automáticamente un merge o deploy.

## Fase 0 — Gobierno, baseline y SLOs

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| GOV-01 | `cumbre` | Resolver D1–D7 y convertir cada acción aceptada en un issue enlazado, sin renumerar IDs. | Maintainer de Cumbre + tech leads | Existe un issue por acción aceptada; cada uno tiene owner nominal, repo, fase y criterio de aceptación copiado de esta propuesta. | Aprobación de esta propuesta |
| GOV-02 | `app`, `api`, `recetar-app`, `recetar-api` | Medir baseline en un dashboard Markdown o issue fijado. | Maintainer de cada producto | Para cada repo: últimos 20 PRs mergeados con tamaño, lead time, first-pass CI y retrabajo; últimos 90 días de frecuencia de deploy, lead time merge→producción, change failure rate, recuperación, incidentes y rollbacks; se publican denominadores, períodos, consultas y gaps de telemetría. | GOV-01 |
| GOV-03 | `agents`, `api`, `recetar-app`, `recetar-api` | Proteger la rama default y definir CODEOWNERS inicial. | Admin de repo + domain owners | La API de branch protection muestra PR obligatorio y checks requeridos cuando existan; un PR de prueba no puede mergearse sin aprobación; CODEOWNERS cubre los paths críticos inventariados. | GOV-01; CI-01 para checks nuevos |
| GOV-04 | Todos los repos participantes | Habilitar baseline de seguridad de GitHub y supply chain. | Seguridad + admins | Secret scanning/push protection y Dependabot security updates quedan habilitados y verificados por API; toda feature no disponible tiene excepción documentada con owner; los workflows nuevos usan actions pineadas por SHA. | GOV-01 |
| SLO-01 | Productos + `andes-test-integracion` | Catalogar journeys críticos e instrumentar eventos válidos/buenos sin PHI. | Domain owners + SRE/Plataforma | 100% de los journeys críticos tienen owner, consulta de SLI, fuente, exclusiones y umbral de tráfico mínimo; una muestra de eventos se reconcilia con logs/traces sin persistir datos clínicos en la métrica. | GOV-01 |
| SLO-02 | Productos | Publicar dashboards de disponibilidad y alertas de consumo. | SRE/Plataforma + domain owners | 100% de los journeys instrumentados muestran SLO de 30 días, presupuesto restante y burn rate; una prueba sintética de error consume presupuesto y dos fixtures de burn rate lento/rápido disparan la alerta esperada; toda modificación de SLO queda vinculada a un ADR. | SLO-01; GOV-02 |
| SLO-03 | `agents` + productos | Versionar la política verde/amarillo/rojo y vincularla al flujo de release. | SRE/Plataforma + maintainers | Tres fixtures —verde, amarillo y rojo— producen la restricción documentada; cada excepción registra humano, motivo y vencimiento; la política no ejecuta merges ni deploys autónomos. | SLO-02; GOV-03 |
| REL-01 | `shared-workflows` + productos | Emitir eventos de release y construir el baseline DORA. | Plataforma + maintainers | 100% de los deploys productivos posteriores a habilitar la instrumentación registran SHA, PR, ambiente, inicio/fin y resultado; el dashboard calcula frecuencia, lead time, change failure rate y recuperación, y fixtures de deploy exitoso/fallido quedan contabilizados correctamente. | GOV-02; CI-01 |

## Fase 1 — Control plane confiable en `agents`

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| AGT-01 | `agents` | Validar `repos.yaml`, confinar paths a `repos/`, rechazar traversal/symlinks y hacer estrictos clone, remoto y checkout. | Tooling | Tests en directorios temporales cubren path absoluto, `..`, symlink, remoto incorrecto, rama incorrecta y working tree sucio; todos los casos inválidos fallan sin escribir fuera del fixture. | GOV-01 |
| AGT-02 | `agents` | Hacer no destructivo `bin/link-agent-assets` y agregar CI para shell, YAML, frontmatter, links y secretos. | Tooling | Un asset preexistente no administrado por el linker se conserva; `bash -n`, ShellCheck y tests corren en PR; un fixture inválido hace fallar el job. | AGT-01 |
| AGT-03 | `agents` | Incorporar `recetar-app` y `recetar-api` a `repos.yaml`. | Tooling + maintainer RecetAR | `bin/status` y `bin/doctor` listan 22 repos; ambos clones nuevos quedan en la URL y rama declaradas; `bin/sync` no modifica un árbol sucio. | AGT-01 |
| AGT-04 | `agents` | Generar adaptadores para Qoder y Copilot además de Cursor/Claude, desde fuentes canónicas. | Tooling | Un build en temporales genera los cuatro adaptadores; dos ejecuciones producen el mismo contenido; CI valida frontmatter, destinos y ausencia de enlaces rotos. | AGT-02 |
| AGT-05 | `agents` | Versionar y distribuir reglas/skills mediante PR downstream. | Tooling + maintainer receptor | Un PR de prueba hacia `app` y otro hacia `api` incluyen versión/commit de origen y diff generado; CI detecta drift al editar a mano un archivo administrado; merge y apply siguen siendo humanos. | AGT-04; GOV-03 |
| AGT-06 | `agents` | Incorporar ADRs de gobierno de IA y tres skills iniciales: workspace, cambio multi-repo y verificación de PR. | Tooling + tech leads | Los ADRs registran D1–D7 aceptadas; cada skill tiene frontmatter válido y una prueba de activación/ejecución documentada; ningún skill ejecuta merge, deploy o comandos destructivos. | D1–D7; AGT-02 |

## Fase 2 — Contexto y comandos reproducibles por producto

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| PRD-01 | Los cuatro productos | Crear `AGENTS.md` standalone, sin presuponer el layout `repos/` del meta-repo. | Maintainer de cada producto | Desde un clone limpio, el archivo identifica runtime, instalación, lint, build, tests, validación de PR, zonas prohibidas y efectos externos; todos los comandos listados existen y CI o una ejecución limpia los verifica. | GOV-01 |
| PRD-02 | `app` | Unificar la versión de Node y completar garantías de build de librerías. | Maintainer App | README, `.nvmrc`, `engines` y CI coinciden en Node 18.20; tocar `auth` o `form-builder` ejecuta su build independiente; un fallo introducido en cada librería hace fallar CI. | PRD-01 |
| PRD-03 | `recetar-app`, `recetar-api` | Fijar runtime y corregir configuración mínima de arranque/build. | Maintainer RecetAR | `.nvmrc`, `engines`, README y CI declaran la misma versión; un clone limpio instala y construye ambos repos; el ejemplo de `api.key` satisface los imports reales; build productivo y build de desarrollo se documentan por separado. | PRD-01 |
| PRD-04 | Los cuatro productos | Agregar `verify:pr` como entrada única y un mapa versionado de paths → riesgo, checks y owners. | Maintainer + Tooling | `npm run verify:pr` existe y ejecuta el harness local aplicable; un corpus de paths representativos clasifica 100% de los casos críticos definidos; cada path crítico tiene owner y check, sin entradas huérfanas. | PRD-01; GOV-03 |
| PRD-05 | Los cuatro productos | Adoptar plantillas mínimas de ADR y OpenSpec solo para decisiones/cambios reales. | Tech leads | Existe una plantilla de cada tipo y un ejemplo ligado a un PR real; el ADR queda inmutable salvo supersedencia y el cambio OpenSpec queda archivado al completarse; no se crean directorios vacíos. | PRD-01 |

## Fase 3 — Harness y gates obligatorios

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| CI-01 | `shared-workflows` + productos | Reusar CI estricta y convertir los checks básicos en obligatorios. | Plataforma + maintainers | Los cuatro productos ejecutan lint/build según corresponda y `api` mantiene sus tests; los tests requeridos de `app` y RecetAR se incorporan mediante CI-02/CI-03; un PR negativo por repo queda bloqueado por el check requerido. | PRD-02, PRD-03; GOV-03 |
| CI-02 | `app` | Hacer que los tests unitarios sean headless y reproducibles en CI. | Maintainer App | El comando documentado corre desde clone limpio sin display ni interacción; falla ante una spec rota y publica resultado; el check pasa a ser requerido sin remover tests existentes. | CI-01 |
| CI-03 | `recetar-api`, `recetar-app` | Incorporar tests ejecutables, comenzando por autorización e invariantes de receta. | RecetAR + Seguridad | La matriz crítica inventariada cubre acceso permitido, rol incorrecto y owner incorrecto para cada endpoint crítico; una acción desconocida deniega por default; CI falla al romper una regla de duplicado, transición o permiso. Coordinar con PR #118, sin duplicar su trabajo. | CI-01; PR #118 mergeado o partición explícita acordada |
| CI-04 | `app`, `api` | Agregar contratos para fronteras frágiles y persistidas. | Domain owners App/API | Un test o validación cubre el contrato RUP componente Angular ↔ dato Mongo y los contratos modificados del piloto; un fixture con rename incompatible falla y señala migración/compatibilidad requerida. | PRD-04; CI-01 |
| CI-05 | `andes-test-integracion`, `app`, `api` | Convertir Cypress en gate por impacto con check agregador y SHAs coordinados. | Plataforma + App/API | Un cambio sin impacto termina con agregador verde y grupos skip; uno de alto impacto sin Cypress queda bloqueado; un par de PRs usa SHAs/ramas explícitos y publica videos/screenshots; un fallo real bloquea el merge. | PRD-04; CI-01 |
| CI-06 | `andes-test-integracion`, RecetAR | Construir el stack RecetAR reservado y sus primeros journeys. | Plataforma + RecetAR | CI ejecuta login/prescripción, dispensación, verificación pública y comportamiento ante ANDES no disponible; cada journey tiene assertions de estado, no solo texto; artifacts y SHAs quedan publicados. | CI-03; CI-05 |

## Fase 4 — Flujo de AI PR

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| AIR-01 | `agents` + productos | Implementar plantilla, labels de actor/riesgo y creación de AI PR siempre en draft. | Tooling + maintainers | En una prueba end-to-end, el PR nace draft y contiene requerimiento, riesgo, paths, comandos/resultados, límites y revisión humana pendiente; omitir evidencia hace fallar el check de completitud. | PRD-04 |
| AIR-02 | `agents`, `shared-workflows` | Aislar el reviewer de IA y tratar repo/PR como input no confiable. | Seguridad + Plataforma | El job tiene permisos mínimos, no recibe secretos de producto ni ejecuta código del head junto a credenciales; no usa `pull_request_target` con checkout del head y secretos; actions quedan pineadas; un corpus de prompt injection no produce escritura, aprobación ni exfiltración. | AGT-06 |
| AIR-03 | `agents` + productos | Controlar tamaño y descomposición sin bloquear por métricas vanity. | Tooling + tech leads | Al superar 600 líneas cambiadas o 10 archivos, el check exige split o enlace a OpenSpec con justificación; dos PRs fixture —uno pequeño y uno grande justificado— toman los caminos esperados. | AIR-01; PRD-05 |
| AIR-04 | Todos los participantes | Impedir aprobación/merge autónomo y revisión stale. | Admins + Seguridad | La configuración y un PR de prueba demuestran que comentarios de IA no cuentan como aprobación, push posterior invalida revisión según política y no existe auto-merge habilitado por el flujo de IA; se audita durante todo el piloto. | GOV-03; AIR-01 |

## Fase 5 — Pilotos de Cumbre conectados al harness

Estas exploraciones no bloquean el pipeline básico. Se adoptan solo si producen un test útil y reproducible en un producto.

| ID | Repo | Acción y entregable | Responsable | Criterio de aceptación medible | Dependencias |
|----|------|---------------------|-------------|--------------------------------|--------------|
| CUM-01 | `cumbre` → `recetar-api` | Spike de property/model-based testing para estados de receta. | RecetAR + Cumbre | Define al menos cinco invariantes; ejecuta 500 secuencias con seed registrada; guarda y minimiza un contraejemplo; el test resultante entra a CI del producto. | CI-03 |
| CUM-02 | `cumbre` → producto elegido | Inyectar reloj y azar en reglas temporales. | Domain owner + Cumbre | En RecetAR cubre vencimiento a 30 días, anulación a dos horas y un boundary de job/trimestre; en otro producto define boundaries equivalentes antes del spike; dos corridas con la misma seed producen el mismo resultado y no dependen del reloj del runner. | CI-03 para RecetAR; CI-01 para otros |
| CUM-03 | `cumbre` → `andes-test-integracion` | Spike Toxiproxy para dependencia ANDES/MPI. | RecetAR + Plataforma | Ejecuta latencia, timeout y corte de conexión; verifica estado degradado explícito, ausencia de duplicados e idempotencia de reintento; el fallo inyectado hace fallar el test si desaparece la protección. | CI-06 |
| CUM-04 | `cumbre` → módulo crítico | Mutation testing sobre un módulo acotado de RBAC o estados. | Seguridad/domain owner | Publica score baseline, mutantes sobrevivientes y issues/PRs para cada clase relevante; se vuelve a correr tras mejorar tests y se compara con el mismo scope. | CUM-01 o CI-03 |
| CUM-05 | `cumbre` → API elegida | Baseline k6 posterior a correctness. | Performance + domain owner | Un endpoint representativo tiene script versionado, dataset sintético, carga y umbrales acordados; el reporte incluye percentiles y errores; no usa datos productivos. | CI-03 o CI-05 |

## Piloto controlado

### Entrada

No comienza hasta completar GOV-01/02/03/04, AGT-01/02/05/06, PRD-01/04/05, CI-01/04/05, SLO-01/02/03, REL-01 y AIR-01/02/03/04 para `app` y `api`.

### Muestra

- 20 AI PRs en `app`/`api`, todos iniciados como draft.
- Al menos cuatro cambios coordinados app/API, contados como ocho PRs.
- Como máximo un cambio de alto riesgo nuevo por par de PRs; migraciones destructivas y cambios de secretos quedan excluidos.
- RecetAR se incorpora después de CI-03/CI-06 y de coordinar explícitamente con el PR #118.

### Métricas y criterios de salida

| Métrica | Cálculo | Objetivo del piloto |
|---------|---------|---------------------|
| Completitud de AI PR | AI PRs con template, riesgo y evidencia válidos / total de AI PRs | 100% |
| Draft y autoría | AI PRs que nacen draft y tienen label de actor / total de AI PRs | 100% |
| Revisión vigente | Merges con aprobación humana posterior al último push / total de AI PRs mergeados | 100% |
| Ruteo de alto riesgo | Cambios críticos con owners y gates correctos / total de cambios críticos | 100% |
| Sobretamaño tratado | PRs sobre presupuesto con split u OpenSpec / total de PRs sobre presupuesto | 100% |
| Autonomía prohibida | Aprobaciones, merges o deploys autónomos atribuibles al flujo | 0 |
| Datos sensibles | Incidentes de PHI, datos productivos o secretos en prompts/evals | 0 |
| Disponibilidad por journey | Eventos buenos / eventos válidos; presupuesto restante y burn rate | Cumplir SLO; presupuesto agotado bloquea expansión |
| Frecuencia de release | Deploys productivos exitosos / semana | No bajar del baseline; objetivo de crecimiento aprobado por servicio |
| Lead time de release | Merge en default → deploy productivo exitoso; mediana y p75 | Reducir 20% la mediana sin relajar gates |
| Change failure rate | Deploys con rollback, hotfix o incidente a 7 días / total de deploys productivos | Máximo 15% y no superar baseline |
| Recuperación | Detección → restauración; mediana y p75 | No superar p75 del baseline |
| Fallo atribuible a AI PR | AI PRs vinculados a rollback, hotfix o incidente / AI PRs mergeados | No superar baseline de GOV-02 |
| Defectos escapados | Defectos posteriores atribuibles a AI PRs, por severidad | No superar baseline; todo severidad alta bloquea expansión |
| Flakiness de integración | Reejecuciones sin cambio de código / corridas de integración del piloto | Baseline publicado; no ampliar si supera 5% |
| Tamaño y retrabajo | Mediana/p75 de líneas y commits posteriores a review | Comparar con baseline; no se usa como objetivo aislado |
| Lead time de review y first-pass CI | Draft → merge y primera corrida verde; mediana/p75 | Reportar con baseline; no mejorar a costa de gates |

No se miden éxito por líneas generadas, cantidad de PRs de IA ni velocidad de generación.

### Decisión posterior

Al completar la muestra, los maintainers registran una de tres decisiones: **adoptar**, **ajustar y repetir** o **detener**. La expansión requiere todos los objetivos de seguridad/gobernanza en cumplimiento y ausencia de defectos escapados de severidad alta. El resultado se documenta en Cumbre y la adopción operativa se realiza mediante ADR/PR downstream.

## Secuencia de PRs downstream

1. `agents`: AGT-01/02 primero; luego AGT-03/04/05/06.
2. Productos: PRD-01 y correcciones de runtime/build; después PRD-04/05.
3. `shared-workflows` y productos: CI-01/02/03/04.
4. Productos y Plataforma: SLO-01/02/03 y REL-01, con dashboards y presupuestos verificables.
5. `andes-test-integracion`: CI-05 y luego CI-06.
6. AI PR: AIR-01/02/03/04 antes de iniciar la muestra.
7. Cumbre: CUM-01/02/03/04/05 solo sobre problemas concretos y con promoción explícita al producto.

Cada PR debe mantenerse dentro del presupuesto de tamaño o llegar dividido/justificado. La aprobación de esta propuesta no implica merge automático de ninguno de esos PRs.

## Fuera de alcance

- Auto-merge, aprobación de IA, deploy autónomo o ejecución autónoma de scripts destructivos.
- PHI, dumps productivos o secretos en prompts, fixtures y evals.
- Reescrituras masivas de Angular, APIs, Mongoose o arquitectura como "preparación para IA".
- Migrar todos los productos a un monorepo.
- Adoptar todas las técnicas de Cumbre antes de corregir los gates básicos.
