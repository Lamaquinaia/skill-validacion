# Skill de Validación — chequeo-app

Skill de [Claude Code](https://claude.com/claude-code) para **auditoría pre-deploy**: un único punto de control antes de subir una app a producción. Orquesta herramientas existentes ([cyber-neo](https://github.com/Hainrixz/cyber-neo) y `/code-review`), agrega los chequeos que faltan (base de datos, auth, infraestructura, superficie web, secretos, performance, deploy, PII) y consolida todo en un reporte priorizado con veredicto **APTO / NO APTO**.

Regla central: cada hallazgo cita `archivo:línea` verificable, o la fase se cierra explícitamente como SIN HALLAZGOS (con evidencia), NO APLICA (según stack) o NO VERIFICABLE DESDE EL REPO (con el comando manual exacto). Sin humo.

## Instalación

### 1. Clonar la skill

**Mac/Linux:**

```bash
git clone https://github.com/Lamaquinaia/skill-validacion.git ~/.claude/skills/chequeo-app
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/Lamaquinaia/skill-validacion.git "$HOME\.claude\skills\chequeo-app"
```

(la carpeta destino tiene que llamarse `chequeo-app` para que la skill se registre con ese nombre)

### 2. Instalar la dependencia: cyber-neo

`/chequeo-app` usa cyber-neo para la fase de seguridad automatizada. **Ojo:** el README de cyber-neo dice que alcanza con clonar, pero su repo tiene el SKILL.md anidado y el clone directo NO registra la skill. Instalala así:

**Mac/Linux:**

```bash
mkdir -p ~/.claude/skills-repos
git clone https://github.com/Hainrixz/cyber-neo.git ~/.claude/skills-repos/cyber-neo
ln -s ~/.claude/skills-repos/cyber-neo/skills/cyber-neo ~/.claude/skills/cyber-neo
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills-repos" | Out-Null
git clone https://github.com/Hainrixz/cyber-neo.git "$HOME\.claude\skills-repos\cyber-neo"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\cyber-neo" -Target "$HOME\.claude\skills-repos\cyber-neo\skills\cyber-neo"
```

Para actualizar cyber-neo más adelante: `git -C ~/.claude/skills-repos/cyber-neo pull`

### 3. Reiniciar Claude Code

Cerrá y abrí la sesión para que registre las dos skills.

## Uso

| Comando | Qué hace |
|---|---|
| `/chequeo-app` | Auditoría completa pre-deploy (fases 0–11, subagentes en paralelo) |
| `/chequeo-app rapido` | Solo los bloqueantes de seguridad (fases 1, 3, 4 y 7) |
| `/chequeo-app fix` | Arregla los CRÍTICO + ALTO del último reporte, explicando cada cambio antes |

El reporte queda en tu Escritorio: `chequeo-app-{proyecto}-{fecha}.md`, con el veredicto arriba de todo y los bloqueantes listados. Con ≥1 hallazgo CRÍTICO el veredicto es NO APTO — no hay "casi apto".

## Qué cubre

- **Fase 0** · Preflight: stack, git, gate de dependencias
- **Fase 1** · Seguridad automatizada (cyber-neo: secretos, dependencias, SAST, supply chain, configuración)
- **Fase 2** · Calidad de código (code-review)
- **Fase 3** · Base de datos: credenciales, RLS, permisos, exposición de red, backups, migraciones destructivas, SQL injection
- **Fase 4** · Auth: endpoints sin auth, IDOR, sesiones/JWT, roles y escalada
- **Fase 5** · Infra: SSH, firewall, contenedores, TLS, claves commiteadas
- **Fase 6** · Superficie web: headers, CORS, rate limiting, XSS, uploads
- **Fase 7** · Secretos: .env, historial de git, frontera pública/privada, rotación
- **Fase 8** · Performance: N+1, índices, pooling, jobs, caché
- **Fase 9** · Deploy: build, env vars, rollback, observabilidad, logs
- **Fase 10** · PII y cumplimiento
- **Fase 11** · Reporte consolidado con veredicto

## Actualizar

```bash
git -C ~/.claude/skills/chequeo-app pull
```

---

Hecho por [La Máquina IA](https://github.com/Lamaquinaia).
