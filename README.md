# GTA VI Mobile — Parodia para Android

Este repositorio contiene una broma visual no oficial con una pantalla de instalación simulada. La app no descarga el juego, no solicita permisos y no modifica el dispositivo.

## Crear el APK desde GitHub Actions

1. Crea un repositorio en GitHub y sube **todo el contenido** de esta carpeta, incluida la carpeta oculta `.github`.
2. Abre la pestaña **Actions** del repositorio.
3. Selecciona **Build Android APK**.
4. Pulsa **Run workflow** (o espera a que termine la ejecución automática tras subir cambios a `main`).
5. Cuando el flujo termine correctamente, abre la ejecución y descarga el artefacto **GTA-VI-Mobile-debug-APK**.
6. Descomprime el artefacto ZIP de GitHub para obtener `app-debug.apk`.

## Nota
El APK generado es de depuración (debug), apropiado para pruebas e instalación manual. No es una versión firmada para publicar en Google Play. Para compartirlo con amigos, deja claro que es una parodia y que no es un producto oficial de Rockstar Games.
