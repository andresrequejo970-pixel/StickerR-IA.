# StickerR IA — Android

Aplicación Android nativa para crear stickers animados a partir de videos.

## Funciones incluidas en esta primera entrega

- Selección de videos desde la galería mediante Android Storage Access Framework.
- Vista previa nativa con Media3 ExoPlayer.
- Recorte por rango de inicio y fin (máximo 10 segundos).
- Presets rápidos de 1, 2, 3, 5, 8 y 10 segundos.
- Generación de WebP animado de 512 × 512 con libwebp JNI.
- Límite objetivo de 500 KB: realiza un segundo intento con menos FPS y calidad si supera el tamaño.
- Exportación MP4 con pista de audio mediante Media3 Transformer.
- Guardado de WebP en `Pictures/StickerRIA` y MP4 en `Movies/StickerRIA`.
- Compartición de archivos mediante el selector nativo de Android.
- Importación por URL HTTPS directa a un archivo de video público (no extrae videos desde páginas de TikTok, Instagram o YouTube).

## Requisitos

- Android Studio compatible con Android Gradle Plugin 8.13.x.
- JDK 17.
- Android SDK Platform 36.
- Android 10 (API 29) o superior.

## Abrir y compilar

1. Descomprime el proyecto.
2. Abre la carpeta `StickerR_IA_Android` desde Android Studio.
3. Espera a que Gradle sincronice y descargue dependencias.
4. Conecta el teléfono Android con depuración USB o usa un emulador.
5. Ejecuta la configuración `app`.

Para generar APK debug:

```bash
gradle :app:assembleDebug
```

El APK estará en:

```text
app/build/outputs/apk/debug/app-debug.apk
```

También se incluye un flujo de GitHub Actions (`.github/workflows/build-apk.yml`). Al subir el proyecto a un repositorio GitHub y ejecutar la acción, se compila el APK y queda disponible como artefacto descargable en Actions.

## Arquitectura y decisiones técnicas

- Kotlin + Android nativo.
- Media3 ExoPlayer para previsualización.
- Media3 Transformer para recorte/exportación MP4. Transformer hace el trabajo de conversión en segundo plano y puede reutilizar muestras comprimidas cuando el formato de entrada y salida coincide.
- `MediaMetadataRetriever` extrae fotogramas para la animación.
- `com.aureusapps.android:webp-android:1.1.2` aporta el encoder WebP animado basado en libwebp.
- OkHttp descarga únicamente URLs directas HTTPS; los enlaces de páginas sociales no son URLs directas de video.

## Alcance pendiente, no simulado

Esta primera entrega implementa el flujo de selección, recorte, creación WebP, MP4 y compartir. Todavía no incluye:
- Eliminación de fondo con IA (requiere integrar un modelo local o servicio de IA).
- Texto, filtros, zoom y reposicionamiento interactivo del encuadre.
- Gestor de paquetes de stickers con integración oficial de WhatsApp.
- Historial persistente y biblioteca interna de stickers.
- Descarga de videos desde páginas de TikTok, Instagram o YouTube.

No se debe afirmar que una imagen WebP incluye sonido: el WebP animado es silencioso. El MP4 exportado conserva el audio.

## Licencias de dependencias

Consulta las licencias de cada dependencia antes de distribuir públicamente la aplicación. La dependencia `webp-android` declara licencia MIT.
