# Revisión de fuentes — 7 de diciembre de 2026

Base de TVLibre: `bf3dc12` (0.2.0). La comparación usa revisiones fijadas, no presupone que todo cambio externo sea apropiado para los perfiles propios.

| Fuente | Referencia anterior | Referencia revisada | Resultado |
|---|---|---|---|
| dumbtv | 1.10, `b35f3ad` | 1.13, `c958e1b` (30/11/2026) | Integración del código del launcher, recursos y pruebas |
| CleanYourTV | `ddc3b2c` | `65397b9` (06/12/2026) | Revisión de capacidades, precauciones y documentación; sin importar masivamente listas |
| Guía JLCareglio | Referencia conceptual inicial | Página consultada el 07/12/2026 | Evaluación de recomendaciones frente a las protecciones de TVLibre |

## dumbtv: mejoras incorporadas

- Modo arte opcional, también disponible como salvapantallas; color de 32 bits y teclas de volumen que llegan al sistema.
- Fondos aurora y vídeo opcionales; mejoras de iconos sin banner y relleno de mosaicos configurable.
- Entrada elegida al despertar y cambio por inactividad configurable; minutos localizados y pausa mediante configuración.
- Registros de Guard para investigar fallos de Home al despertar. Son diagnóstico: no prueban que el fallo esté corregido en todos los firmwares.
- Mejor manejo de enlaces de biblioteca y convivencia con las pantallas de Amazon.
- Pruebas Java de arte y paleta aurora añadidas a las comprobaciones del proyecto.

La fusión conserva los recursos españoles y `filter_watch=off`. No inicia una VPN por instalar el launcher. Se conservan las licencias y las atribuciones MIT.

**Fuentes y binarios se distinguen:** el código integrado pasa a 1.13-es; el APK español del catálogo sigue siendo el 1.10-es publicado y verificado. La compilación de comprobación utiliza una clave temporal, no se distribuye como actualización. Publicar 1.13-es exige la clave original, comprobar su certificado y fijar el nuevo hash junto a su release. El APK oficial 1.13 sí se referencia con el hash publicado por su autor.

Fuente: [comparación completa de dumbtv](https://github.com/humblemuzzu/dumbtv/compare/b35f3ade7b92d03357ce191844525b3448e57285...c958e1b78bdc64441fd2d5e14a5954e1b909818d), [release 1.13](https://github.com/humblemuzzu/dumbtv/releases/tag/launcher-v1.13).

## CleanYourTV: cambios aprovechables y trabajo siguiente

El proyecto ha ampliado ejemplos por dispositivo, herramientas y módulos. Su README actual documenta `stock_home_redirect` en AFTKM con Fire OS 8: ya no corresponde describir toda su integración Fire TV como limpieza exclusivamente. Se actualizan el catálogo y la guía de launchers de TVLibre, sin declarar soporte propio para esa ruta.

Sus herramientas permiten contrastar una lista tras cambios de firmware, analizar paquetes offline, auditar candidatos de voz/ACR y comprobar si ADB quedó cerrado. TVLibre ya aporta análisis offline, verificación de diarios y recuperación por identidad; una posible ampliación es una auditoría de privacidad que muestre evidencia y permisos, sin desactivar automáticamente Alexa.

Precauciones que conserva TVLibre: no desactivar el inicio de Google para ampliar compatibilidad, no confundir permiso de micrófono con grabación y no importar listas de otro hardware por similitud de nombre. Los informes externos no equivalen a pruebas propias.

La comparación de GitHub indica 1.325 commits y devuelve un máximo de 300 archivos. Se revisaron además el README, la guía del launcher y privacidad actuales; **no es una auditoría exhaustiva de todos los archivos modificados**, ni se incorporan sus herramientas por el mero número de cambios.

Fuentes: [CleanYourTV fijado](https://github.com/Gathin23/cleanyourtv/tree/65397b9bf05da6f33154af22911903c77cd23034), [privacidad](https://github.com/Gathin23/cleanyourtv/blob/65397b9bf05da6f33154af22911903c77cd23034/docs/privacy.md).

## Guía JLCareglio

La versión consultada propone Projectivy, NetGuard, DNS opcional, bloqueo OTA y limpieza agresiva. TVLibre ya referencia las alternativas de launcher y filtrado. Se mantienen como elecciones separadas: bloquear actualizaciones, borrar datos o sustituir listas completas de accesibilidad no se incorporan al perfil predeterminado.

No se adopta su afirmación de riesgo nulo o reversibilidad total por restablecimiento de fábrica: ese procedimiento borra datos y no equivale al diario reversible de TVLibre.

Fuente: [guía original](https://gist.github.com/JLCareglio/881ab7feaa8013f838bec02c706b47a3). Las recomendaciones de documentos externos son material de revisión, no órdenes de ejecución.

## Validación

Compilación Android y verificación de firma temporal; 37 pruebas Python; 12 suites Java; comprobación de perfiles, enlaces, traducciones y sintaxis. No se conectó ni modificó ningún televisor. Home físico, despertar y reproducción en hardware quedan pendientes para esta versión del launcher.
