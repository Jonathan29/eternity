# Escaneo inicial del historial del sitio

Fecha de verificación: 2026-11-17. Repositorio: `C:\Source\eternity\site`, rama `main`, HEAD `046fded9c95cd97f62f4984301755ef71f36b2b5`. No se hicieron commits, fetch, push ni despliegues.

## Alcance y configuración

- `gitleaks version`: `8.30.1`; `actionlint -version`: `1.7.11`.
- `git rev-parse --is-shallow-repository`: `false`.
- `git rev-list --count --all`: `6` commits alcanzables. Se escanearon todas las referencias disponibles en este clon; no se consultó el remoto.
- Referencias: ramas locales `main`, `gh-pages` y `impl/site-security`, y sus tres referencias `origin/*`.
- `.gitleaks.toml` es una copia idéntica en bytes de `C:\Source\eternity\biblia-app\.gitleaks.toml`. SHA-256 de ambos: `0ca472ce9b94e97e3f543ede4cc18346309b04631799bedbe1190f3160507184`.
- Se conserva la única exclusión previa de `.gitleaksignore`: la huella exacta de la credencial publicable histórica de `config.js` (commit `36257be69a8fbe790594257fff844a09edc89938`, regla `generic-api-key`, línea 4). Su motivo ya está documentado allí; no se añadieron excepciones.

## Orden y salida redactada

Ejecutado desde la raíz del sitio, con salida 0:

```powershell
gitleaks git . --config .gitleaks.toml '--log-opts=--all --full-history' --redact=100 --no-banner --ignore-gitleaks-allow --report-format=json --report-path=.local/gitleaks-redacted.json
```

Salida real, sin códigos de color:

```text
9:11AM INF 6 commits scanned.
9:11AM INF scanned ~215087 bytes (215.09 KB) in 385ms
9:11AM INF no leaks found
```

Informe JSON redactado: `[]`. **Cero hallazgos no excluidos**; no hay valores de credenciales que trasladar al informe consolidado de la tarea 13.3. El historial de Git no incluye los cambios aún sin commit de esta entrega.

## Workflow y controles adicionales

`.github/workflows/secret-scan.yml` conserva permisos `contents: read` y checkout completo sin persistir credenciales. Revisa los rangos entrantes en push/PR y todo el historial semanalmente o por ejecución manual. Instala gitleaks 8.30.1 con comprobación de checksum y usa siempre `--redact=100`. El escaneo no valida credenciales contra proveedores.

| Orden ejecutada | Resultado |
| --- | --- |
| `actionlint` | Salida 0, sin diagnósticos; valida ambos workflows del sitio. |
| `node scripts/scan-secrets.mjs` | Salida 0: `Secret scan (--all --full-history): 0 findings (values redacted).` |
| `node scripts/scan-secrets.mjs gitleaks HEAD~1..HEAD` | Salida 0: rango incremental sin hallazgos. |
| `node scripts/test-secret-scanner.mjs` | Salida 0: nueve muestras sintéticas rechazadas con código 1 y fuente limpia aceptada con 0; Supabase, JWT, API.Bible, PostHog, FCM/APNs, Google y PEM. Los valores se omiten. |

El workflow queda validado en local. No se ejecutó GitHub Actions ni se crearon commits temporales, conforme a la restricción del dueño.

Ver el resto de criterios y los pendientes en [verificacion-sitio.md](verificacion-sitio.md).
