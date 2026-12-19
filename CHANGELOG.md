# Historial de cambios

## 0.4.0 — 2026-12-19

- Fuentes de dumbtv 1.14-es con recuperación de Home tras suspensión larga y menor consumo de memoria al cargar iconos y banners.
- Diagnóstico de Guard con las últimas 40 entradas en memoria.
- APK español 1.14-es con el mismo certificado que 1.13-es. El catálogo fija los APK español y oficial y recoge 72 fichas externas de dispositivos con referencias por firmware.
- Compatibilidad de Fire OS actualizada con la documentación de Amazon y diagnóstico de Cast basado en un informe de CleanYourTV.

## 0.3.0 — 2026-12-07

- Fuentes de dumbtv 1.13-es: modo arte y fondos opcionales, entradas al despertar o por inactividad, mejoras de iconos y registros de Guard.
- Traducción española y DNS opcional conservados; 12 suites Java, incluidas arte y aurora.
- APK 1.13-es firmado con el certificado de distribución previo. El catálogo fija los hashes de la edición española y la oficial 1.13.
- Comparación documentada de las tres fuentes y corrección del alcance de CleanYourTV en Fire OS 8.


## 0.2.0 — 2026-11-15

- dumbtv 1.10-es: Home, suspensión, arranque, Appstore, cuadrícula, iconos,
  todas las apps, posición de filas, biblioteca y exportación de preferencias.
- Protección del emparejamiento móvil y componentes de HDMI, sintonizador y ajustes.
  Perfil equilibrado de 32 candidatos; reparación selectiva con diario reversible.
- Recuperación del efecto automático de accesibilidad de Android tras un corte.
- Servidor ADB seleccionable, análisis offline y búsqueda de diarios por identidad.
- Catálogo de 57 informes externos sin ampliar soporte automáticamente.
- Descargas sin sobrescribir archivos ajenos, firma española conservada y pruebas ampliadas.
- [Guía de novedades y ejemplos](docs/NOVEDADES-0.2.md).

## 0.1.0 — 2026-11-02

- Guía específica para Android TV, Google TV y
  Chromecast con Google TV; los perfiles de limpieza siguen limitados a Fire TV en esta versión.
- CLI Python 3.10+ sin dependencias: diagnóstico, inventario, plan, aplicación, verificación
  y recuperación por sesión.
- Perfil conservador de 8 candidatos y equilibrado de 33, con 70 paquetes protegidos.
- Diario previo a cada escritura, preservación de estados ausentes/default y detección
  de dispositivo distinto, firmware diferente y conflictos posteriores.
- Integración MIT de dumbtv Home 1.6-es, fuentes españolas, catálogo con hashes y scripts
  de compilación. Instalación, activación, prueba Home y reinicio separados.
- Guías completas en español, prompt Codex y modos de revisión/restauración.
- Pruebas de simulación y diagnóstico/plan de solo lectura en AFTSSS. La aplicación y
  restauración del motor nuevo en hardware quedan pendientes de validación.
