# AUTOESCUELA FÁCIL 2.3 — Permiso B

Aplicación educativa independiente para ayudar a estudiar el permiso B con apoyos de accesibilidad cognitiva. Es gratuita en este paquete y no requiere cuenta.

## Incluye
- Temario organizado en 17 bloques alineados con el índice del Manual del Permiso B en Lectura Fácil de la DGT. Los textos son resúmenes propios y no sustituyen el manual.
- Diccionario básico español/catalán.
- 50 preguntas originales de práctica con explicación. No son preguntas oficiales ni una reproducción del banco de examen.
- Simulacro orientativo de 30 preguntas y 30 minutos; su resultado no predice ni garantiza el resultado oficial.
- Modo de práctica tranquila, pistas por categoría, preguntas guardadas y repetición de errores.
- Lectura por voz del dispositivo, controles de tamaño de letra, espaciado y alto contraste.
- Progreso guardado localmente y caché básica para uso sin conexión después de la primera carga.
- Workflow de GitHub Actions para compilar un APK debug.

## Ejecutar en ordenador
1. Instala Node.js 20 o superior.
2. Ejecuta `npm install`.
3. Ejecuta `npm run start`.

## Compilar APK desde GitHub
1. Sube el contenido de esta carpeta a la raíz del repositorio.
2. En GitHub abre **Actions**.
3. Ejecuta **Compilar APK Android**.
4. Descarga el artefacto `autoescuela-facil-permiso-b-apk` y extrae `app-debug.apk`.

El APK debug es para pruebas. Para publicar en Google Play hace falta preparar una versión release, firmarla, probarla y completar las obligaciones de privacidad y publicación.

## Accesibilidad y límites actuales
- El temario y el diccionario tienen contenido en español y catalán. El banco de preguntas y varios textos de interfaz siguen en español; no se debe anunciar todavía como bilingüe completo.
- Los textos son resúmenes educativos. La aplicación no está certificada como Lectura Fácil UNE 153101 ni ha sido validada por una entidad especializada.
- Antes de una difusión pública, se necesita revisión de un profesional de formación vial, revisión lingüística del catalán y pruebas de usabilidad remuneradas/consentidas con personas con discapacidad intelectual y sus apoyos.
- No se recopilan cuentas ni se envían resultados a un servidor. El progreso y las preguntas guardadas permanecen en el almacenamiento local del dispositivo. Si se borran los datos del navegador o se cambia de dispositivo, pueden perderse.
- La app no sustituye autoescuela, evaluación psicofísica, formación práctica ni examen oficial. No determina si una persona puede conducir.

## Material oficial
- DGT — Manual del Permiso B en Lectura Fácil y recursos de accesibilidad: https://www.dgt.es/nuestros-servicios/permisos-de-conducir/accesibilidad/
- DGT — información sobre adaptaciones del examen teórico: https://www.dgt.es/comunicacion/notas-de-prensa/20240926-la-dgt-hace-mas-accesibles-los-examenes-teoricos/
- BOE — Reglamento General de Conductores: https://www.boe.es/buscar/act.php?id=BOE-A-2009-9481

## Licencia y marca
Proyecto independiente. No está afiliado ni respaldado por la DGT. Los nombres y marcas oficiales pertenecen a sus titulares.
