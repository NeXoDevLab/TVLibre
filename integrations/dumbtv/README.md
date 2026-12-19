# dumbtv Home integrado en TVLibre

Código de [dumbtv](https://github.com/humblemuzzu/dumbtv), bajo MIT. Conserva su autoría,
paquete `tv.dumbtv.home` y mecanismo de inicio. La adaptación añade recursos españoles,
extrae textos Java a recursos y usa versión local `1.14-es` (código 16).

Consulta [UPSTREAM.json](UPSTREAM.json) para la revisión de origen y [LICENSE](LICENSE)
para la licencia completa. No se incluye ninguna clave de firma ni APK precompilado en Git.

Desde la raíz de TVLibre: `bash scripts/build-launcher.sh`. Requisitos y migración en
[la guía de launchers](../../docs/LAUNCHERS.md). La compilación no instala nada en un TV.

`guard_label` permanece como `dumbtv home button` para que el diagnóstico del servicio
original e integrado pueda reconocerlo; su descripción y los menús sí están traducidos.
No añadas permiso de internet ni dependencias como parte de una traducción.

## Actualización del código integrado

dumbtv 1.14 mejora el retorno a Home al despertar tras una suspensión larga y reduce la memoria que ocupan los iconos y banners. Guard conserva en memoria sus últimos 40 eventos de diagnóstico. El modo arte y la supervisión DNS son opcionales. El catálogo español apunta al APK 1.13-es de la release 0.3.0 hasta que se publique una compilación 1.14-es con la firma de distribución. Consulta las [notas de dumbtv 1.14](https://github.com/humblemuzzu/dumbtv/releases/tag/launcher-v1.14).
