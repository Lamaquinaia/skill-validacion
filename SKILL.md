---
name: chequeo-app
description: Use when el usuario quiere auditar una app antes de subirla a producción — "/chequeo-app", "chequeo pre-deploy", "¿está lista para subir?", "auditá la app antes del deploy" — o cuando pide arreglar los hallazgos del último chequeo ("/chequeo-app fix"). Aplica a cualquier proyecto y stack (Next.js/Vercel, n8n, Python, Postgres/Supabase, Docker/VPS).
---

# Chequeo App — auditoría pre-deploy

Orquestador de auditoría antes de subir a producción. No re-implementa herramientas que ya
existen: corre **cyber-neo** y **code-review**, agrega las fases que ellas no cubren
(DB, auth, infra, superficie web, secretos, performance, deploy, PII) y consolida todo en
UN reporte priorizado con veredicto **APTO / NO APTO**.

## Modos

| Invocación | Qué corre |
|---|---|
| `/chequeo-app` | Auditoría completa: fases 0–11 |
| `/chequeo-app rapido` (o `rápido`) | Fases 0, 1, 3, 4, 7 y 11 — los bloqueantes de seguridad |
| `/chequeo-app fix` | Lee el último reporte y arregla CRÍTICO + ALTO |

## Reglas duras

1. **Auditar ≠ arreglar.** En modo auditoría (completa o rápida) NO se toca el código:
   cero Edit/Write sobre archivos del proyecto, cero commits. Lo único que se escribe es
   el reporte en el Escritorio. "El fix es obvio, lo hago de una" → no: anotalo en el
   reporte; para eso existe el modo `fix`. Excepción única: correr el build (fase 9) está
   permitido — solo genera artefactos (.next/, dist/), no modifica código fuente.
2. **Contrato de hallazgo (anti-humo).** Cada fase cierra en exactamente UNO de estos
   4 estados, sin excepción:
   - **HALLAZGOS (n)** — cada uno con: qué es · `archivo:línea` · por qué importa ·
     cómo se arregla · severidad
   - **SIN HALLAZGOS** — listando qué archivos y patrones se inspeccionaron (evidencia)
   - **NO APLICA** — con la razón atada al stack detectado (ej: "sin Dockerfile → chequeo
     de contenedores no aplica")
   - **NO VERIFICABLE DESDE EL REPO** — con el comando exacto que el usuario debe correr
     a mano para verificarlo (VPS, dashboards, backups)

   Si no podés citar `archivo:línea` de un archivo que realmente abriste, no es un
   hallazgo: es uno de los otros tres estados. Texto genérico sin evidencia no entra
   al reporte.
3. **Severidades:**
   - **CRÍTICO** — explotable hoy o expone datos/credenciales. Bloquea el deploy.
   - **ALTO** — vulnerabilidad real pero requiere condiciones; arreglar antes de crecer.
   - **MEDIO** — falta defensa en profundidad.
   - **BAJO** — mejora recomendada.

## Rutas

- Escritorio: `$HOME/Desktop` (Windows y Unix; en PowerShell `"$HOME\Desktop"`).
- Reporte final: `$HOME/Desktop/chequeo-app-{proyecto}-{YYYY-MM-DD}.md` donde
  `{proyecto}` = nombre de la carpeta raíz del repo.
- Checklists por fase: `fases.md` (en esta misma carpeta de la skill).
- Plantilla del reporte: `reporte-template.md` (ídem).

---

## FASE 0 · Preflight (corre siempre, en todos los modos)

1. **Detectar stack.** Buscá con Glob en la raíz del proyecto: `package.json`,
   `next.config.*`, `vercel.json`, `requirements.txt`, `pyproject.toml`, `Dockerfile`,
   `docker-compose*`, `.env*`, `supabase/`, `prisma/`, `drizzle/`, `migrations/`,
   workflows de n8n (`*.json` con clave `"nodes"`). Armá la lista de stacks activos:
   gobierna qué fases aplican y cuáles quedan NO APLICA.
2. **Gate cyber-neo** (solo modos completa/rápida):
   - Verificá que exista `$HOME/.claude/skills/cyber-neo/SKILL.md`.
   - **No existe** → mostrale al usuario el comando de instalación y **FRENÁ** (no sigas
     con una auditoría parcial):
     ```bash
     mkdir -p ~/.claude/skills-repos
     git clone https://github.com/Hainrixz/cyber-neo.git ~/.claude/skills-repos/cyber-neo
     ln -s ~/.claude/skills-repos/cyber-neo/skills/cyber-neo ~/.claude/skills/cyber-neo
     # Windows PowerShell: usar New-Item -ItemType Junction en vez de ln -s
     ```
     Aclarale que después tiene que reiniciar la sesión de Claude Code para que la skill
     se registre, y que vuelva a correr `/chequeo-app`.
   - **Existe el archivo pero `cyber-neo` no figura en tu lista de skills disponibles** →
     falta reiniciar la sesión. Avisá y frená.
3. **Estado git.** Rama actual, último commit (hash + mensaje), cambios sin commitear.
   Va al encabezado del reporte. Si hay cambios sin commitear, avisá que la auditoría
   corre sobre el working tree tal como está.

En modo `fix`, después del punto 1 saltá directo a la sección "Modo fix".

## FASE 1 · Seguridad automatizada (Cyber Neo)

1. Invocá la skill `cyber-neo` con la Skill tool, args: `.` (raíz del proyecto).
2. Cuando termine, buscá el reporte más nuevo que matchee
   `$HOME/Desktop/cyber-neo-report-{proyecto}-*.md` y leelo completo.
3. Importá cada hallazgo al pool de consolidación conservando severidad y
   `archivo:línea`, con fuente `cyber-neo`.

## FASE 2 · Calidad de código (solo modo completa)

1. ¿Es el primer deploy? Heurística: `git tag` vacío y sin evidencia de producción
   (sin releases, sin URL productiva en README/docs). Si es primer deploy → invocá la
   skill `code-review` sobre **todo el repo**. Si no → sobre los archivos cambiados vs
   la rama principal (merge-base).
2. Importá los hallazgos al pool con fuente `code-review`. Los de calidad pura entran
   como MEDIO/BAJO, salvo bugs de correctness en flujo crítico (pagos, auth, datos) que
   suben a ALTO.

## FASES 3–10 · Chequeos propios

Los checklists concretos (qué grep correr, en qué archivos, criterio de severidad,
cuándo es NO APLICA y qué comandos manuales dar) están en **`fases.md`**. Leelo antes
de despachar.

**Modo completa — 4 subagentes en paralelo** (Agent tool, tipo `general-purpose`, las
4 llamadas en un solo mensaje para que corran concurrentes):

| Subagente | Fases que cubre |
|---|---|
| `db-auth` | 3 (base de datos) y 4 (auth) |
| `infra-web` | 5 (infra/SSH) y 6 (superficie web) |
| `secretos` | 7 (secretos y env vars) |
| `perf-deploy-pii` | 8 (performance), 9 (deploy/observabilidad) y 10 (PII) |

El prompt de cada subagente tiene que incluir: la ruta absoluta del proyecto · el stack
detectado en fase 0 · el texto completo de SUS secciones de `fases.md` · el contrato de
hallazgo y las severidades (regla dura 2 y 3, copiadas literal) · la instrucción de que
son **read-only sobre el código fuente** (solo el build de la fase 9 puede generar
artefactos) · y que devuelvan SOLO los hallazgos en el formato del contrato, cerrando
cada fase en uno de los 4 estados.

**Modo rápida — inline:** corré vos mismo las fases 3, 4 y 7 siguiendo `fases.md`,
sin subagentes.

## FASE 11 · Reporte final

1. Consolidá el pool completo: cyber-neo + code-review + fases 3–10.
2. **Dedup:** mismo `archivo:línea` + mismo problema → un solo hallazgo; queda la
   severidad más alta y se listan todas las fuentes.
3. Escribí el reporte en `$HOME/Desktop/chequeo-app-{proyecto}-{YYYY-MM-DD}.md`
   siguiendo `reporte-template.md`. El veredicto va ARRIBA de todo.
4. **Veredicto binario:** ≥1 CRÍTICO → **NO APTO PARA DEPLOY** (bloqueantes = la lista
   de críticos). 0 críticos → **APTO PARA DEPLOY** (los ALTOS quedan como "arreglar
   pronto"). Build roto = CRÍTICO automático. No existe "casi apto".
5. Mostrale al usuario en el chat: el veredicto, los bloqueantes (si hay) y la ruta del
   reporte. Corto, sin repetir el reporte entero.

## Modo fix

1. Buscá el `chequeo-app-{proyecto}-*.md` más reciente en el Escritorio. Si no hay
   ninguno → decile al usuario que primero corra `/chequeo-app` y frená.
2. Tomá los hallazgos CRÍTICO y después los ALTO, en ese orden. Para cada uno, **ANTES
   de tocar código**: explicá en el chat qué archivo cambia, qué cambia exactamente y
   por qué. Recién después aplicá el cambio. El usuario puede interrumpir en cualquier
   momento.
3. Los hallazgos "NO VERIFICABLE DESDE EL REPO" no se tocan: quedan como checklist
   manual para el usuario.
4. Al final: corré build y tests del proyecto. Después agregá al final del reporte una
   sección `## Fixes aplicados — {YYYY-MM-DD}` con cada hallazgo → qué se cambió
   (`archivo:línea`) → estado (arreglado / pendiente manual / descartado con razón).
5. Sugerile al usuario cerrar con `/chequeo-app rapido` para validar que no quedó nada
   abierto.

## Errores comunes

| Tentación | Qué hacer en cambio |
|---|---|
| "Encontré algo, lo arreglo de una" | Anotalo en el reporte. Arreglar es del modo `fix`. |
| Hallazgo sin `archivo:línea` | No es hallazgo. Es SIN HALLAZGOS, NO APLICA o NO VERIFICABLE. |
| "El VPS/backup seguro está bien" | No lo ves desde el repo → NO VERIFICABLE + comando manual. |
| Repetir hallazgos de cyber-neo en las fases propias | La consolidación deduplica por `archivo:línea`; citá ambas fuentes. |
| Veredicto tibio ("casi apto", "apto con reservas") | Binario. Con ≥1 crítico es NO APTO. |
| Seguir la auditoría sin cyber-neo instalado | El gate de fase 0 frena. Instalación primero. |
