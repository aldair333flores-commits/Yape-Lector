YAPE LECTOR - PROYECTO ANDROID

Este ZIP contiene el código fuente Kotlin y un flujo de compilación automática en GitHub Actions.
No contiene todavía un APK compilado.

COMPILACIÓN AUTOMÁTICA DESDE UN TELÉFONO ANDROID
1. Entra a https://github.com/ e inicia sesión o crea una cuenta.
2. Crea un repositorio nuevo (por ejemplo: yape-lector).
3. Sube el CONTENIDO de esta carpeta al repositorio (incluida la carpeta oculta .github).
4. Abre la pestaña Actions y selecciona “Build Yape Lector APK”.
5. Pulsa “Run workflow” si no se ejecutó automáticamente al subir los archivos.
6. Cuando termine correctamente, abre la ejecución y descarga el artefacto “Yape-Lector-debug-APK”.
7. Descomprime el artefacto y abre app-debug.apk en tu Android para instalarlo.

PERMISOS
Al abrir la app, pulsa “Activar acceso a notificaciones” y habilita Yape Lector.
En Xiaomi, permite el inicio automático si aparece esa opción y configura el ahorro de batería para que no restrinja la app.

FUNCIONAMIENTO Y LIMITACIONES
- Procesa notificaciones que identifique como procedentes de Yape.
- Busca el texto “te envió un pago por S/ ...” para leer remitente e importe.
- No pronuncia el código de seguridad.
- No solicita permiso de Internet ni envía notificaciones a un servidor.
- El formato de las notificaciones puede cambiar; debe probarse con pagos reales.
- La lectura con pantalla apagada depende de los permisos y de las restricciones de Android/Xiaomi.
- El APK de depuración generado por GitHub Actions no está firmado para distribución comercial, pero puede instalarse para pruebas.

CORRECCION DE ESTADO DEL PERMISO
La pantalla principal vuelve a consultar Settings.Secure.enabled_notification_listeners
cada vez que la actividad regresa a primer plano (onResume). Compara el componente
YapeNotificationListener exacto y actualiza el texto y el botón según el permiso real.

IMPORTANTE: Este workflow compila directamente los archivos de este proyecto. No descomprime ni usa un ZIP antiguo, para evitar generar un APK sin el logo ni la corrección de permisos. La versión se incrementó a 1.1 (versionCode 2).
