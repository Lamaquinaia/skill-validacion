# reporte-template.md — plantilla del reporte final

Completá TODOS los campos. El veredicto va primero: quien lee tiene que saber si puede
subir leyendo las primeras 10 líneas. No inventes secciones nuevas ni omitas las vacías
(una sección sin contenido dice "— ninguno —").

```markdown
# Chequeo pre-deploy — {proyecto} — {YYYY-MM-DD}

## VEREDICTO: {APTO PARA DEPLOY | NO APTO}

{Si NO APTO:} **Bloqueantes ({n}):**
1. {título del crítico} — `{archivo:línea}`
2. ...

{Si APTO:} Sin críticos. {n} hallazgos ALTOS para arreglar pronto (no bloquean).

---

## Contexto de la auditoría

| | |
|---|---|
| Modo | {completa / rápida} |
| Rama | {rama} |
| Último commit | {hash corto} — {mensaje} |
| Cambios sin commitear | {sí (n archivos) / no} |
| Stack detectado | {lista} |
| Fuentes | cyber-neo ({ruta del reporte}) · code-review · fases propias {lista} |

## Resumen

| Severidad | Cantidad |
|---|---|
| CRÍTICO | {n} |
| ALTO | {n} |
| MEDIO | {n} |
| BAJO | {n} |

## Hallazgos

{Un bloque por hallazgo, agrupados por severidad, CRÍTICO primero. Formato fijo:}

### [{SEVERIDAD}] {título corto}
- **Qué es:** {una o dos oraciones}
- **Dónde:** `{archivo:línea}` {(+ archivos adicionales si aplica)}
- **Por qué importa:** {impacto concreto — qué puede pasar}
- **Cómo se arregla:** {acción concreta; si hubo clave expuesta, incluye "rotar en el proveedor"}
- **Fuente:** {cyber-neo / code-review / fase N — todas si está deduplicado}

## No verificable desde el repo — checklist manual

{Una entrada por ítem, con el comando exacto:}
- [ ] {qué verificar} → `{comando}` {(dónde: VPS / dashboard)}

## Fases sin hallazgos / no aplicables

| Fase | Estado | Evidencia / razón |
|---|---|---|
| {n} · {nombre} | SIN HALLAZGOS | {qué se inspeccionó: archivos y patrones} |
| {n} · {nombre} | NO APLICA | {razón atada al stack} |

## Inventario de PII (fase 10)

{Solo modo completa; en rápida esta sección dice "no relevado (modo rápido)".}

| Dato | Tabla/lugar | Protección |
|---|---|---|
| {email} | {users} | {hash / plano / gestionado por X} |
```

Reglas de llenado:
- Dedup antes de escribir: mismo `archivo:línea` + mismo problema = un solo bloque,
  severidad más alta, todas las fuentes.
- Ningún hallazgo sin `archivo:línea`. Lo que no tenga evidencia va a "No verificable"
  o a la tabla de fases sin hallazgos.
- Rutas de archivo relativas a la raíz del proyecto.
- El nombre del archivo del reporte: `chequeo-app-{proyecto}-{YYYY-MM-DD}.md` en el
  Escritorio. Si ya existe uno de hoy, sobreescribilo (es la versión más nueva del
  mismo chequeo).
