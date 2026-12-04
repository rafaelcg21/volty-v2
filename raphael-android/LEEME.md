# RAPHAEL para Android

Esta carpeta es un proyecto Capacitor que envuelve el juego (`www/index.html`) en una app Android.
No se pudo compilar el APK en el entorno donde se generó (no hay Android SDK ni Internet), así que
el APK se compila con GitHub Actions. El flujo no está probado todavía.

## Opción A: sin instalar nada (GitHub Actions)
1. Crea un repositorio nuevo en github.com y sube TODO el contenido de esta carpeta
   (incluida la carpeta oculta `.github`).
2. Abre la pestaña **Actions**, elige **Build APK** y pulsa **Run workflow**.
3. Cuando termine (unos 5-10 min), entra en la ejecución y descarga el artefacto **raphael-apk**.
   Descomprime el zip: dentro está `app-debug.apk`.
4. Pásalo al celular, abre el archivo y permite "instalar apps de orígenes desconocidos" si te lo pide.

## Opción B: Android Studio
1. Instala Node 20 y JDK 17, y ejecuta `npm install` y `npx cap add android`.
2. Copia `overrides/MainActivity.java` a `android/app/src/main/java/com/raphael/game/`.
3. En `android/app/src/main/AndroidManifest.xml` añade `android:screenOrientation="sensorLandscape"` a `<activity`.
4. Ejecuta `npx cap sync android`, abre la carpeta `android` en Android Studio y usa
   **Build > Build APK(s)**.

## Para actualizar el juego
Reemplaza `www/index.html` por la versión nueva y vuelve a compilar.
El APK de depuración sirve para pruebas personales. Para Google Play hace falta firmarlo en modo release.
