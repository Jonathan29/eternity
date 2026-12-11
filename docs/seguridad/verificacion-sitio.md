# Verificación del endurecimiento del sitio

Fecha: 2026-11-17. Trabajo sobre `main` de `C:\Source\eternity\site`, sin cambios iniciales. Se leyeron las tareas completas 3.4, 10.1, 10.2 y 10.3 y los requisitos/diseño correspondientes a 2.6, 7.2, 7.3, 7.4 y 7.6 en la spec de `biblia-app`. Ese repositorio solo se leyó; su `tasks.md` no se modificó.

## Medición inicial

Ya existían el build con lista explícita de 14 archivos, CSP en el layout, SRI, guardia anti-enmarcado en `deletion.js` y detector de sumideros HTML. Las 19 pruebas originales, `actionlint` y `node scripts/check-site.mjs --static` pasaron. El escaneo con la configuración anterior también dio cero hallazgos.

Faltaba igualar la configuración de gitleaks a la app, ajustar el workflow a rangos entrantes, comprobar el host exacto de Supabase y probar por separado el fallo del comando con cada sumidero. La primera prueba de navegador falló por `net::ERR_NETWORK_ACCESS_DENIED` al cargar jsDelivr y Google Fonts. La copia del SDK ya disponible en `.local/supabase.js` coincide con el SRI publicado; se añadió una opción de prueba para usarla sin acceso externo.

## 3.4 — Escaneo del sitio

**Hecho cuando:** «`actionlint` pasa en el sitio y el escaneo inicial termina sin hallazgos o con su lista redactada».

**Cumplido en local.** Configuración copiada sin cambios desde la app; workflow equivalente para push/PR y ejecución semanal completa. `actionlint` sale con 0 y sin diagnósticos. `gitleaks git . --config .gitleaks.toml '--log-opts=--all --full-history' --redact=100 --no-banner --ignore-gitleaks-allow --report-format=json --report-path=.local/gitleaks-redacted.json` sale con 0: seis commits, ningún hallazgo no excluido. La salida completa redactada, las referencias y las pruebas del escáner están en [escaneo-inicial.md](escaneo-inicial.md).

## 10.1 — Archivos servidos

**Hecho cuando:** «`dist/` no contiene `README.md`, `VERIFICACION.md`, `scripts/`, `tests/` ni `package*.json` (la publicación la hace el dueño)».

**Cumplido en el artefacto local.** Se conservó `scripts/build-static.mjs`. La prueba de publicación introduce residuos con esos nombres antes de ejecutar el build y verifica la lista exacta final, incluido el único recurso de `assets/`. Quedan 14 archivos: seis HTML, cinco CSS/JS, `robots.txt`, `.nojekyll` y `assets/seed.svg`. `node scripts/build-static.mjs` terminó con salida 0: `Built dist/ with 14 served files. No deployment performed.` La inspección recursiva final confirmó 14 archivos y cero rutas prohibidas. El workflow existente prepara el artefacto de Pages desde `dist/`. La publicación corresponde al dueño y no se realizó.

## 10.2 — CSP y enmarcado

**Hecho cuando:** «las seis páginas de `dist/` llevan la CSP, la baja local sigue funcionando y una página de prueba que la enmarca no muestra el formulario».

**CSP y protección verificadas; integración real con Supabase local pendiente.** Se conservaron `layout.mjs`, `security-policy.mjs` y la guardia de `deletion.js`. Las pruebas comprueban la CSP antes de los recursos en inicio, privacidad, términos, normas, baja y 404; scripts del propio origen y URL exacta del SDK de jsDelivr con SRI; estilos/fuentes de Google; conexiones al propio origen y a `https://lzzmtqtccponmupulndv.supabase.co`, contrastado con `config.js`. No se admiten comodines, scripts inline ni eval.

Orden ejecutada con el servidor `node scripts/serve.mjs` en loopback:

```powershell
node tests/browser-security.mjs --sdk-file .local/supabase.js
```

Salida 0. Se verificaron: SDK real con SHA-384/SRI; flujo simulado Auth → estado → desafío → baja → cierre de sesión; confirmación explícita y contraseña borrada; ausencia de sesión persistente; bloqueo de script inline y conexión no aprobada; formulario oculto, deshabilitado y sin handler de envío en páginas de prueba con iframe del mismo origen y de otro puerto/origen; override local 55321; formularios cerrados sin JavaScript. Las respuestas de Auth/privacidad se interceptaron en el proceso: **ninguna conexión real al backend**. En este modo Google Fonts se sustituye por CSS vacío; la prueba no acredita su descarga. Una copia de SDK alterada fue rechazada con salida 1 por SRI.

**Pendiente para el equipo:** ejecutar `node tests/local-e2e.mjs <ruta-del-worktree-APP>` con Docker, la pila local 55321/55322 y el lock compartido que exige el script (incluido su marcador OWNER), junto al servidor estático. No se ejecutó ese archivo ni se inició la pila local, por instrucción expresa ante la ausencia de Docker. El flujo con respuestas simuladas no prueba una baja real en la base de datos. Tampoco se verificó la descarga externa del SDK/fuentes en este entorno restringido.

## 10.3 — Sumideros HTML

**Hecho cuando:** «pasa hoy y falla con una muestra».

**Cumplido.** `node scripts/check-site.mjs --static` sale con 0: `PASS: no HTML sinks or eval in site source.` Se mantuvieron el detector y su integración en `check-site.mjs`. La prueba ahora inyecta por separado `innerHTML`, `outerHTML`, `insertAdjacentHTML` y `document.write` en archivos temporales de `assets/`: cada ejecución real del comando falla con código 1, archivo, línea y sumidero, sin imprimir el contenido. También se conserva la prueba de `eval`. Los archivos se retiran al terminar.

## Verificación conjunta y textos legales

- `node --test tests/deletion-client.test.mjs tests/html-sinks.test.mjs tests/publication.test.mjs`: **23 pruebas, 23 pasan, 0 fallan**. La suite ejecuta `scripts/build-static.mjs` y comprueba los seis HTML del artefacto.
- `node scripts/check-site.mjs`: salida 0; **12 comprobaciones página/tema**, sin desbordamiento a 360 px, axe WCAG AA, enlaces, selector de tema y capturas. Las capturas quedan ignoradas en `test-results/`.
- `git diff --exit-code -- privacidad.html terminos.html normas.html legal-build.json`: salida 0, sin cambios. No se ejecutó `scripts/build-legal.mjs`.
- El generador legal toma los tres Markdown del directorio que se le indique; no se regeneraron desde `biblia-app/design/legal/documentos/`. Según `legal-build.json`, las tres páginas actuales siguen en **`beta-2026-10-25`**, política **`ve-beta-2026-10-25`**, vigentes desde el 25 de octubre de 2026. Están por detrás de **`beta-2026-11-16`**, publicada ayer según el dueño. Esa publicación remota no se consultó ni se cambió.

`git diff --check` terminó con 0; Git solo avisó de la normalización CRLF→LF de la copia TOML. Se validó UTF-8 con decodificación estricta en los diez archivos de esta entrega. El servidor de pruebas se cerró; no quedaron muestras inyectadas ni `config.local.js`.

## Archivos de esta entrega

Modificados: `.gitleaks.toml`, `.github/workflows/secret-scan.yml`, `scripts/scan-secrets.mjs`, `scripts/test-secret-scanner.mjs`, `tests/publication.test.mjs`, `tests/html-sinks.test.mjs`, `tests/browser-security.mjs` y `README.md`. Creados: este documento y `docs/seguridad/escaneo-inicial.md`. `dist/` y los informes/capturas temporales están ignorados. Documentación en español; identificadores/comentarios de código en inglés; archivos UTF-8.

Sin commits, push ni despliegues. No se alteraron ramas, textos legales ni archivos de `biblia-app`. La ejecución remota de los workflows y la publicación quedan para el dueño.
