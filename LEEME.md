# Control de Finca — convertir a APK con GitHub

Este proyecto compila la app en un APK de Android usando GitHub Actions (gratis).

## Pasos
1. Crea una cuenta en https://github.com y un repositorio nuevo (por ejemplo `control-finca`, puede ser privado).
2. Sube **todo el contenido de esta carpeta** al repositorio, incluida la carpeta oculta `.github`.
   - En computadora: en el repositorio toca **Add file → Upload files** y arrastra todos los archivos y carpetas.
   - Si `.github` no se sube, crea el archivo a mano: **Add file → Create new file**, escribe el nombre `.github/workflows/build-apk.yml` y pega el contenido del archivo del mismo nombre.
3. Entra en la pestaña **Actions**. La compilación arranca sola al subir los archivos (si no, elige "Construir APK" → **Run workflow**). Tarda unos 5 a 10 minutos.
4. Cuando termine con una marca verde, abre esa ejecución y baja hasta **Artifacts**. Descarga **control-finca-apk**, descomprímelo y obtendrás `app-debug.apk`.
5. Pasa el APK al celular o la tablet e instálalo (Android pedirá permitir instalar apps de esta fuente).

## Para actualizar la app
Reemplaza `www/index.html` en el repositorio por la versión nueva. GitHub vuelve a compilar y genera un APK nuevo.
Antes de instalar la versión nueva sobre la anterior, guarda la copia de seguridad de cada finca desde Ajustes.

## Notas
- Es un APK de pruebas (debug), apto para instalar directamente. Para publicar en Google Play se necesita firmarlo como versión release.
- En la app instalada, las copias de seguridad abren el menú de compartir de Android para guardarlas en Archivos, Drive o WhatsApp.
- Los datos viven dentro de la app. Si desinstalas la app o borras sus datos, se pierden: guarda copias.
