# Crear el APK de AUTOESCUELA FÁCIL

Este paquete incluye el código web y la configuración de Capacitor para generar la aplicación Android.
**No incluye un APK ya compilado**: para producirlo hace falta Android SDK/Android Studio y compilar el proyecto en un equipo de desarrollo o servicio de CI.

## Requisitos
- Ordenador Windows, macOS o Linux.
- Node.js LTS y npm.
- Android Studio con Android SDK instalado.

## Pasos
Desde la carpeta del proyecto:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

En Android Studio:
1. Espera a que termine la sincronización de Gradle.
2. Selecciona **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Android Studio mostrará la ubicación del APK generado.

Para una nueva versión de la web:

```bash
cp index.html www/index.html
npx cap sync android
```

Después vuelve a compilar el APK.

## Firma y distribución
Para distribuir la app fuera de pruebas, genera un APK firmado desde **Build > Generate Signed Bundle / APK**. Guarda la clave de firma de forma segura. No compartas el archivo keystore ni sus contraseñas.

## Nota de producto
La app actual es un prototipo funcional. Antes de publicar en Google Play o usarla como herramienta de preparación oficial, hay que completar y validar los temarios, preguntas, accesibilidad, traducción catalana y política de privacidad.

## Compilar el APK desde el móvil con GitHub Actions

Se incluye el flujo `.github/workflows/android-apk.yml` para compilar un APK de prueba en los servidores de GitHub, sin instalar Android Studio en el móvil.

1. Crea una cuenta o inicia sesión en GitHub y crea un repositorio nuevo (por ejemplo, `autoescuela-facil`).
2. Sube al repositorio el contenido de esta carpeta, incluyendo la carpeta oculta `.github/workflows`.
3. Abre la pestaña **Actions** del repositorio y selecciona **Compilar APK Android**.
4. Pulsa **Run workflow** y espera a que el proceso termine correctamente.
5. En la ejecución completada, baja hasta **Artifacts** y descarga `autoescuela-facil-apk-debug`.
6. Descomprime el ZIP descargado y encontrarás `app-debug.apk`. Android puede pedirte permiso para instalar aplicaciones desde esa fuente.

Este APK es de depuración para pruebas. Para publicar en Google Play o distribuir una versión oficial hace falta generar una compilación firmada y gestionar la clave de firma de forma segura.
