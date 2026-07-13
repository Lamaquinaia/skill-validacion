# fases.md — checklists de las fases 3 a 10

Instrucciones para el auditor (vos o el subagente asignado). Cada chequeo dice QUÉ buscar,
DÓNDE y cómo decidir severidad. Todo hallazgo cita `archivo:línea` de un archivo abierto
de verdad. Lo que no aplica al stack detectado se cierra como **NO APLICA** con la razón.
Lo que no se puede ver desde el repo se cierra como **NO VERIFICABLE DESDE EL REPO** con
el comando manual exacto.

Convención: los patrones son regex para la Grep tool (ripgrep). Excluí siempre
`node_modules/`, `.next/`, `dist/`, `build/`, `.venv/`, lockfiles.

---

## FASE 3 · Base de datos

**3.1 Credenciales de DB en repo o bundle**
- Grep en código fuente (NO en `.env`, ese es legítimo):
  `(postgres(ql)?|mysql|mongodb(\+srv)?|redis)://[^\s"']*:[^\s"']*@`
  → cadena de conexión con password hardcodeada = **CRÍTICO**.
- `SUPABASE_SERVICE_ROLE|service_role` en archivos client-side (componentes con
  `"use client"`, `pages/` sin `/api`, código que se bundlea al browser) = **CRÍTICO**:
  la service role key saltea RLS.

**3.2 RLS (si hay Supabase/Postgres con acceso directo desde el cliente)**
- Listá las tablas: grep `CREATE TABLE` en `supabase/migrations/`, `migrations/`,
  `prisma/migrations/`.
- Grep `ENABLE ROW LEVEL SECURITY` y `CREATE POLICY`: toda tabla sin RLS habilitado,
  accesible con la anon key desde el cliente = **CRÍTICO**. Tabla con RLS pero sin
  ninguna policy (queda inaccesible o abierta según config) = **ALTO**, revisar intención.
- Sin Supabase ni acceso directo del cliente a la DB → NO APLICA (la app server-side
  media todo), pero anotá qué archivo demuestra eso.

**3.3 Permisos del usuario de la app**
- Grep en migrations/seeds/config: `GRANT ALL|SUPERUSER|WITH ADMIN`. Usuario de conexión
  `postgres`/`root` en configs o compose = **ALTO**.
- Si la DB es gestionada (Supabase cloud) y no hay roles custom → NO VERIFICABLE:
  `→ revisar en el dashboard de Supabase: Settings → Database → Roles`.

**3.4 Exposición de red de la DB**
- `docker-compose*`: puerto de DB publicado al host (`"5432:5432"`, `"6379:6379"`,
  `"27017:27017"`, `"3306:3306"`) sin bind a localhost = **ALTO** (CRÍTICO si el VPS no
  tiene firewall confirmado). Correcto: `"127.0.0.1:5432:5432"` o sin `ports:` (red interna).
- `listen_addresses = '*'` o `0.0.0.0` en configs de Postgres commiteadas = **ALTO**.
- DB gestionada → NO VERIFICABLE: `→ verificar allowlist de IPs en el dashboard del proveedor`.

**3.5 Backups y restore probado**
- Buscá en repo: scripts con `pg_dump`, cron de backup, docs de restore. Si existen,
  citalos; si no, hallazgo **ALTO** ("sin evidencia de backups") solo si la DB es
  self-hosted. DB gestionada → NO VERIFICABLE:
  `→ Supabase: dashboard → Database → Backups (verificar que estén activos)`
  `→ VPS: crontab -l | grep -i dump  &&  probar un restore en una DB temporal`
- El restore probado NUNCA es verificable desde el repo: siempre va al checklist manual.

**3.6 Migraciones destructivas sin guardarraíl**
- Grep en migrations: `DROP TABLE|DROP COLUMN|TRUNCATE|DELETE FROM(?!.*WHERE)`.
  Migración destructiva que corre automática en deploy sin backup previo = **ALTO**.

**3.7 SQL injection**
- Grep interpolación en queries:
  - JS/TS: `(query|execute|raw)\s*\(\s*[\`"'].*\$\{` y `"SELECT .* " ?\+`
  - Python: `(execute|executemany)\s*\(\s*f["']` y `% ?\(.*\)\s*\)` en strings SQL
- Query armada con input del usuario sin parametrizar = **CRÍTICO**. Con valores
  internos no controlados por el usuario = **MEDIO**.

---

## FASE 4 · Autenticación y autorización

**4.1 Endpoints sin auth**
- Enumerá TODOS los endpoints: `app/api/**/route.{ts,js}`, `pages/api/**`, rutas
  Express/Fastify, webhooks de n8n. Armá la lista completa.
- Por cada uno, verificá que el handler (o el `middleware.ts` que lo cubre — revisá el
  `matcher`) chequee sesión/token: `getServerSession|auth\(\)|getUser\(|verify(Jwt|Token)|
  currentUser|requireAuth`.
- Endpoint que muta datos o lee datos privados sin chequeo = **CRÍTICO**. Endpoint
  público intencional (webhook con secret, healthcheck) → anotalo como verificado, no
  como hallazgo. Webhook de n8n sin header secret ni validación de firma = **ALTO**.

**4.2 IDOR (ownership)**
- En cada handler que recibe un id (`params.id`, `req.query.id`, `req.body.id`): ¿la
  query filtra por el usuario autenticado (`.eq('user_id', user.id)`,
  `WHERE ... AND user_id = $n`) o confía en RLS? Si busca solo por id y devuelve/muta
  el recurso = **CRÍTICO** (cambiás el ID en la URL y ves datos de otro).

**4.3 Sesiones y JWT**
- Secret débil o hardcodeado: grep `(JWT_SECRET|SESSION_SECRET|AUTH_SECRET)\s*[:=]\s*["']`
  en código y `.env.example` con valor real tipo `secret|changeme|123` = **CRÍTICO** si
  se usa en prod.
- Expiración: `expiresIn|maxAge` — token sin expiración o > 30 días sin refresh = **ALTO**.
- Cookies de sesión: `httpOnly: true` y `secure: true` (o framework que lo maneja —
  NextAuth/Supabase lo hacen solo: verificá versión y anotalo). Cookie de sesión
  accesible por JS = **ALTO**.

**4.4 Roles y escalada**
- Grep `role` en handlers de escritura: ¿el rol viene del server (DB/token verificado)
  o del client (`req.body.role`, claim sin verificar)? Rol tomado del input = **CRÍTICO**.
- Rutas/páginas admin: ¿protegidas por chequeo de rol server-side o solo escondidas en
  la UI? Solo UI = **ALTO**.

---

## FASE 5 · Infraestructura y SSH

Si el deploy es 100% Vercel/serverless y no hay VPS ni Docker → toda la fase es
**NO APLICA** (infra gestionada), salvo 5.5 (claves commiteadas), que corre siempre.

**5.1 SSH del VPS** — NO VERIFICABLE DESDE EL REPO (salvo que haya scripts de provisión
o `cloud-init`/ansible commiteados: revisalos y citá líneas). Checklist manual:
```bash
# en el VPS:
sudo sshd -T | grep -iE 'passwordauthentication|permitrootlogin|pubkeyauthentication|port'
# esperado: passwordauthentication no · permitrootlogin no · pubkeyauthentication yes
sudo systemctl status fail2ban
```

**5.2 Firewall / puertos expuestos** — desde el repo solo se ve `docker-compose`
(ver 3.4) y docs. Manual:
```bash
sudo ufw status verbose        # o: sudo iptables -L -n
ss -tlnp                       # qué escucha en 0.0.0.0
```
Puertos de servicios internos (5432, 6379, 3000, 5678-n8n) que el compose publica sin
`127.0.0.1:` = **ALTO** acá también si no se marcó en 3.4.

**5.3 Contenedores**
- `Dockerfile` sin instrucción `USER` (corre como root) = **MEDIO** (ALTO si el
  contenedor expone servicios al mundo).
- Imagen base con tag `latest` o versión EOL = **MEDIO**.
- Secrets horneados en la imagen: `ENV .*(KEY|SECRET|PASSWORD|TOKEN)=` con valor real,
  `COPY .env`, o `ARG` de secret usado en build = **CRÍTICO** (queda en las layers).

**5.4 TLS**
- Con Vercel → NO APLICA (certificados gestionados).
- Con VPS: buscá config de caddy/traefik/nginx/certbot en el repo y citala. Renovación
  automática = NO VERIFICABLE, manual:
```bash
sudo certbot renew --dry-run   # o verificar el resolver ACME de caddy/traefik
curl -vI https://TU-DOMINIO 2>&1 | grep -iE 'expire|issuer'
```

**5.5 Material sensible commiteado (corre siempre)**
- Glob: `**/id_rsa*`, `**/*.pem`, `**/*.key`, `**/*.p12`, `**/credentials.json`,
  `**/token.json`. Clave privada trackeada por git = **CRÍTICO** + rotar ya.

---

## FASE 6 · Superficie web

**6.1 Headers de seguridad**
- Next.js: buscá `headers()` en `next.config.*` o `vercel.json`; VPS: config de
  nginx/caddy; Express: `helmet`.
- Sin ninguno de: CSP, HSTS, `X-Frame-Options`/`frame-ancestors`,
  `X-Content-Type-Options: nosniff` → **MEDIO** (ALTO si la app maneja sesiones y no
  tiene ni HSTS ni CSP). Citá el archivo de config donde faltan.

**6.2 CORS**
- Grep: `Access-Control-Allow-Origin.*\*|cors\(\s*\)|origin:\s*['"]\*`.
- `*` en API autenticada = **ALTO**. `*` en API pública de solo lectura = **BAJO**,
  anotalo igual.

**6.3 Rate limiting**
- Grep deps y código: `rate-limit|ratelimit|@upstash/ratelimit|limiter`.
- Login, registro, formularios públicos y endpoints que mandan mail/WhatsApp sin
  límite = **ALTO** (brute force / abuso de costo). Endpoints internos = **MEDIO**.

**6.4 XSS / sanitización**
- Grep: `dangerouslySetInnerHTML|innerHTML\s*=|v-html|document\.write|eval\(`.
- Render de contenido del usuario sin sanitizar (markdown con `marked`/`remark` sin
  `DOMPurify`/`rehype-sanitize`) = **ALTO** (CRÍTICO si es contenido entre usuarios).
- Con valor estático controlado = **BAJO**, anotá por qué.

**6.5 Uploads**
- Sin endpoints de upload (`formData`, `multer`, `busboy`, `upload`) → NO APLICA.
- Si hay: ¿valida tipo por contenido (magic bytes) o solo extensión? ¿límite de tamaño?
  ¿dónde se guarda — carpeta servida estáticamente que permite ejecutar (`.php`, `.svg`
  con scripts)? Sin validación de tipo ni tamaño = **ALTO**; archivo ejecutable servido
  desde el mismo host = **CRÍTICO**.

---

## FASE 7 · Secretos y variables de entorno

(cyber-neo ya escanea secretos en el working tree — el diferencial de esta fase es git,
la frontera pública/privada y la rotación. La consolidación deduplica.)

**7.1 .env fuera de git**
```bash
git ls-files | grep -iE '(^|/)\.env($|\.)' | grep -v '\.example'
```
- `.env` real trackeado = **CRÍTICO**. Verificá además que `.gitignore` cubra `.env`
  y variantes (`.env.local`, `.env.production`); si no las cubre = **ALTO**.

**7.2 Historial de git**
```bash
git log --all --oneline --diff-filter=AM -- '.env' '.env.*' ':!*.example'
```
- Si alguna vez hubo un `.env` real commiteado (aunque hoy esté borrado), las claves
  siguen en la historia = **CRÍTICO** → rotar todas las claves de ese archivo. Listá
  los commits.

**7.3 Frontera pública/privada (Next.js)**
- Grep `NEXT_PUBLIC_` en `.env*` y código: ¿alguna con nombre/valor sensible
  (`SECRET`, `SERVICE_ROLE`, `DATABASE`, key privada)? = **CRÍTICO** (va al bundle).
- Inverso: var privada (`process.env.X` sin `NEXT_PUBLIC_`) leída dentro de un
  componente `"use client"` — en runtime es `undefined`, pero si el build la inlinea
  (config custom) se filtra = **ALTO**. Sin Next.js → NO APLICA, buscá el equivalente
  (`VITE_`, `REACT_APP_`, `PUBLIC_`).

**7.4 Rotación**
- Por cada clave que haya aparecido en 7.1/7.2/hallazgos de cyber-neo: ¿hay evidencia
  de rotación posterior (commit, doc)? Si no → el "cómo se arregla" del hallazgo DEBE
  decir "rotar en el proveedor", no solo "sacar del repo". Sacar del repo sin rotar no
  cierra nada.

---

## FASE 8 · Escalabilidad y performance

**8.1 N+1**
- Grep queries dentro de loops: `for|\.map\(|\.forEach\(` con `await .*(query|select|
  findUnique|findFirst|fetch)\(` en el cuerpo. N+1 en listados principales = **MEDIO**
  (ALTO si la tabla crece con usuarios).

**8.2 Índices**
- En migrations: columnas usadas en `WHERE`/`JOIN`/`ORDER BY` frecuentes (FKs,
  `user_id`, `created_at`, emails de búsqueda) sin `CREATE INDEX` = **MEDIO**. Citá la
  migration de la tabla y la query que la usa.

**8.3 Connection pooling**
- `new (Pool|Client|PrismaClient)\(` dentro de un handler/request (en vez de módulo
  singleton) = **ALTO** en serverless (agota conexiones).
- Supabase + serverless: ¿la connection string usa el pooler (puerto 6543 /
  `pooler.supabase.com`)? Directa al 5432 desde funciones = **MEDIO**.

**8.4 Jobs largos en el request**
- Procesamiento pesado (archivos, mails masivos, scraping, generación de PDFs) inline
  en el handler sin cola/worker = **MEDIO** (ALTO si supera el timeout del hosting —
  Vercel: 10-60s). n8n como cola externa cuenta como resuelto: anotalo.

**8.5 Caché**
- Datos poco cambiantes re-consultados en cada request sin `revalidate`/cache headers/
  memoización = **BAJO-MEDIO** según costo de la query.

**8.6 Límites y 10x**
- `docker-compose` sin `mem_limit`/`cpus` en servicios = **BAJO** (MEDIO si conviven
  varios servicios en el mismo VPS). Comportamiento real bajo carga = NO VERIFICABLE:
  `→ npx autocannon -c 50 -d 30 https://STAGING  (nunca contra prod)`

---

## FASE 9 · Deploy, rollback y observabilidad

**9.1 Build limpio (chequeo ejecutable — corré el comando de verdad)**
- `npm run build` / `pnpm build` / `uv run pytest` + build según stack. **Build roto =
  CRÍTICO automático** (pegá las primeras líneas del error). Warnings de tipos/lint →
  **BAJO** con conteo.

**9.2 Env vars completas en el hosting**
- Extraé todas las `process.env.X`/`os.environ` usadas en código y compará contra
  `.env.example`. Var usada y no documentada = **MEDIO**. Las cargadas en el hosting =
  NO VERIFICABLE: `→ vercel env ls  (o dashboard del proveedor)`.

**9.3 Rollback**
- Vercel → rollback instantáneo de la plataforma: anotalo como cubierto.
- VPS/Docker: ¿las imágenes se taggean por versión o todo es `latest`? Solo `latest`
  sin tag anterior = **ALTO** (no hay a dónde volver). ¿Hay script/doc de rollback?
  Probado = NO VERIFICABLE: va al checklist manual.

**9.4 Logs, alertas y error tracking**
- Grep deps: `sentry|logtail|axiom|posthog|datadog|highlight`. Nada de error tracking
  ni alertas = **ALTO** con la frase "hoy no te enterás si se cae". Uptime monitoring
  externo = NO VERIFICABLE: `→ verificar monitor en UptimeRobot/BetterStack o crear uno`.

**9.5 Datos sensibles en logs**
- Grep: `console\.(log|error)\(.*\b(password|token|secret|authorization|req\.body|
  headers)\b` y `logger.*\b(password|token)\b` = **ALTO** (los logs viven en el hosting
  y en terceros).

---

## FASE 10 · Datos personales y cumplimiento

**10.1 Inventario de PII**
- En schema/migrations/modelos: columnas de email, teléfono, DNI/CUIT, dirección,
  nombre completo, datos de pago. Armá la tabla: dato → tabla → ¿cifrado/hasheado?
  Esto va al reporte aunque no haya hallazgo.

**10.2 Protección**
- Passwords: grep cómo se guardan — `bcrypt|argon2|scrypt` bien; hash casero, MD5/SHA1
  o texto plano = **CRÍTICO**. Con Supabase Auth/NextAuth+provider → gestionado, anotalo.
- Datos de pago crudos (número de tarjeta) en la DB propia = **CRÍTICO** (eso va en el
  procesador: MercadoPago/Stripe).

**10.3 Retención y borrado**
- ¿Existe endpoint/proceso para borrar la cuenta y los datos de un usuario? Si no hay
  nada = **MEDIO** (Ley 25.326 da derecho de supresión; para PyMEs argentinas alcanza
  con poder borrarlo a pedido — anotá cómo se haría).

**10.4 Terceros que reciben datos**
- Grep SDKs/requests salientes: analytics (GA, Meta pixel, PostHog), mailing, WhatsApp
  API, logging. Listá: tercero → qué dato recibe. PII innecesaria a analytics (email en
  eventos) = **MEDIO**.
