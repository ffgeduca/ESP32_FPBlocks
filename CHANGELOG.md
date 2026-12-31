# Registro de cambios (`ESP32_FPBlocks`)

> Autoría y licencia: **ffgeduca · PolyForm Noncommercial 1.0.0 (código) y CC BY-NC-SA 4.0 (documentación)** (ver [LICENSE](LICENSE), [LICENSE-CODE](LICENSE-CODE), [LICENSE-DOCS](LICENSE-DOCS) y [README.md](README.md)). Google Blockly v11.2.2 en `vendor/blockly/` se distribuye bajo su licencia original **Apache License 2.0**.

Historial consolidado de cambios de **FPBlocks · 1.º CFGM IEA IES Justo Millán**. Las *pre-releases* preliminares de la serie `0.1.0-alpha` se han retirado de la pestaña de descargas para evitar el uso de versiones anteriores, conservando aquí su historial completo.

---

## `v0.2.0-alpha.1` · 2026-12-31

- Adopción del esquema de licencia dual de `ffgeduca`: **PolyForm Noncommercial 1.0.0** (`LICENSE-CODE`) para el código fuente y **CC BY-NC-SA 4.0** (`LICENSE-DOCS`) para la documentación y los materiales didácticos, manteniendo el índice informativo `LICENSE` y la licencia **Apache License 2.0** de Google Blockly v11.2.2 en `vendor/blockly/`.
- Creación del archivo `CHANGELOG.md` consolidado con el historial completo de versiones preliminares.
- Exclusión de los archivos de licencia y documentación en los despliegues web de Cloudflare Workers Assets (`.assetsignore`) y Firebase Hosting (`firebase.json`).
- Rotación de versión (`v0.2.0-alpha.1`) y caché del Service Worker (`sw.js`), y regeneración del paquete *offline* `dist/FPBlocks_1CFGM_IEA.html`.

---

## `v0.1.0-alpha.5` · 2026-12-19

- Plantillas de solución docente (`basic_1cfgm` y `workshop_log`) cifradas en `examples/presets.js` con AES-GCM (256 bits) y PBKDF2 (100 000 iteraciones) sin clave almacenada en el código.
- Desbloqueo asíncrono con aviso «Comprobando...» y mensaje de error claro ante clave incorrecta, manteniendo abierto el ejemplo de referencia libre.
- Actualización del paquete *offline* `dist/FPBlocks_1CFGM_IEA.html`.

---

## `v0.1.0-alpha.4` · 2026-12-14

- Actualización de autoría y repositorio remoto a `ffgeduca`.
- Alineación de versión y caché del Service Worker (`sw.js`).

---

## `v0.1.0-alpha.3` · 2026-12-12

- Mejoras táctiles y vista móvil a pantalla completa para Blockly: escala inicial adaptativa en móvil y tableta, zoom táctil con pellizco (`pinch: true`) y `touch-action: none` en el lienzo.
- Paleta de categorías horizontal en pantallas `<= 768 px` y alternancia móvil entre bloques y código sin afectar a la vista de escritorio (`> 900 px`).

---

## `v0.1.0-alpha.2` · 2026-12-12

- Versionado centralizado y autoguardado en `localStorage` (`esp32_fpblocks_app_v1`) con migración retroactiva no destructiva de archivos `.json`.
- PWA instalable con rutas relativas `./`, iconos `any` y `maskable` (`192`/`512`) y banner de actualización controlada.
- Modo oscuro sutil opcional adaptado a Blockly, mejoras *responsive* y de accesibilidad ARIA/teclado.
- Configuración independiente para Cloudflare Workers Assets y Firebase Hosting.

---

## `v0.1.0-alpha.1` · 2026-12-10

- Primera publicación preliminar, renombrado a FPBlocks y generación del paquete 100 % *offline* `dist/FPBlocks_1CFGM_IEA.html`.
