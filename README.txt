YAPE LECTOR - PROYECTO ANDROID

La pantalla principal incluye un dibujo local de una moneda Yape habladora y un control para ENCENDER/APAGAR la lectura.
El interruptor guarda su estado en el teléfono. Al apagarlo, el servicio deja de anunciar notificaciones aunque el permiso de acceso siga concedido en Android.

La lectura se limita a notificaciones identificadas como Yape que contengan el patrón de confirmación de pago recibido. No procesa ni almacena códigos de seguridad.
La voz utiliza el motor de texto a voz del teléfono en español (Perú), con tono más grave y velocidad ajustada. El timbre exacto depende de las voces instaladas; no clona la voz de un personaje o actor.

Para compilar: ejecutar el workflow de GitHub Actions incluido en .github/workflows/build-apk.yml.
Después de instalar el APK, conceder acceso a notificaciones desde el botón de la aplicación. En Xiaomi, permitir segundo plano y batería sin restricciones si el sistema lo ofrece.
