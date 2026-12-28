# Aviso de Privacidad
**Última actualización:** 28 de diciembre de 2026

## 1. Identidad y Domicilio del Responsable
El responsable del tratamiento de sus datos personales es **José Antonio Godoy López** (en adelante “**YoVerifico**” o el “**Titular**”), con domicilio en **Ciudad de México, México**, en cumplimiento con la **Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)**.  
**Correo de contacto y privacidad:** soporte@yoverifico.com.mx  
**Sitio web oficial:** https://yoverifico.com.mx

## 2. Datos Personales que se Recaban
Para operar la Aplicación en **Android** e **iOS**, YoVerifico podrá recabar y tratar los siguientes datos:

- **Datos de registro y autenticación:** nombre, correo electrónico (o alias privado `@privaterelay.appleid.com` cuando el usuario elija *“Ocultar mi correo”* con **Sign in with Apple**), contraseña (almacenada de forma cifrada mediante hash seguro) e identificadores únicos de proveedores de inicio de sesión (**Google Sign-In** o **Sign in with Apple**).
- **Datos de vehículo:** placa, estado de registro, modelo o año, marca, línea, color, apodo opcional e indicador de placa ecológica.
- **Datos de verificación vehicular:** holograma, fecha de verificación y fecha límite de verificación.
- **Datos de ubicación (opcional, solo en primer plano):** cuando el usuario accede al **Mapa de Verificentros** y otorga el permiso expreso de su dispositivo, la Aplicación consulta su ubicación aproximada o precisa exclusivamente para centrar el mapa y mostrar los centros de verificación cercanos. **YoVerifico no almacena el historial de su ubicación en sus servidores ni realiza rastreo de ubicación en segundo plano.**
- **Identificadores de dispositivo para notificaciones:** tokens generados por **Firebase Cloud Messaging (FCM)** y **Apple Push Notification service (APNs)** para enviar alertas y recordatorios.
- **Datos relacionados con suscripciones y pagos:** identificadores técnicos de transacción, producto contratado y vigencia de los planes adquiridos mediante **Google Play Store** o **Apple App Store**. **YoVerifico no recaba ni almacena números de tarjeta, cuentas bancarias ni datos financieros.**
- **Datos de publicidad, medición y diagnóstico técnico:** datos de interacción con anuncios mediante **Google AdMob**, métricas de uso y rendimiento (**Firebase Analytics** y plataformas de medición publicitaria como **Meta / Facebook App Events**), así como registros técnicos anonimizados de fallos del dispositivo (modelo, sistema operativo y versión de la app) para corregir errores.
- **Datos de Soporte Técnico (Opcional):** información que el usuario proporcione voluntariamente al levantar un ticket o escribir a soporte, como descripciones del problema, capturas de pantalla/fotografías (con permiso de cámara o galería) y datos técnicos del dispositivo.
- **Acceso a Calendario (Opcional):** cuando el usuario decide agendar un recordatorio de verificación, la Aplicación crea un evento directamente en el calendario local de su dispositivo, sin leer ni copiar otros eventos de su calendario.

## 3. Finalidades del Tratamiento
Los datos personales serán utilizados para las siguientes finalidades **primarias**, necesarias para el funcionamiento del servicio:

- Crear, autenticar y administrar la cuenta del usuario (mediante correo electrónico, Google o Sign in with Apple).
- Registrar y gestionar vehículos, calendarios de verificación y reglas de circulación / contingencia ambiental.
- Enviar notificaciones push (FCM/APNs) y alertas por correo electrónico (cuando el plan y las preferencias del usuario lo habiliten).
- Mostrar verificentros cercanos en el mapa cuando el usuario otorgue permiso de ubicación.
- Validar, activar, sincronizar o restaurar suscripciones adquiridas a través de **Google Play Store** o **Apple App Store**.
- Mostrar publicidad en los planes que incluyan anuncios mediante **Google AdMob**.
- Atender y dar seguimiento a solicitudes de soporte técnico, dudas o comentarios.

Finalidades **secundarias** (opcionales):

- Elaboración de estadísticas internas y mejora del producto (incluyendo métricas anonimizadas).
- Encuestas de recomendación de planes y mejora de la experiencia.
- Medición y atribución de campañas publicitarias digitales.

## 4. Transparencia de Rastreo en iOS (App Tracking Transparency — ATT)
En dispositivos **Apple (iOS)**, YoVerifico respeta estrictamente el marco de **App Tracking Transparency (ATT)**:
- La Aplicación **no** activa identificadores de rastreo publicitario ni vincula datos de anuncios con plataformas de terceros sin el consentimiento previo y expreso del usuario en el diálogo nativo de iOS.
- El usuario puede aceptar, rechazar o revocar este permiso en cualquier momento desde **Ajustes de iOS → Privacidad y seguridad → Rastreo** (o dentro de los ajustes específicos de YoVerifico), sin que ello impida el uso normal de la Aplicación.

## 5. Transferencia y Proveedores Tecnológicos
YoVerifico **no vende** sus datos personales. Únicamente comparte datos técnicos mínimos con proveedores de infraestructura y plataformas necesarias para prestar el servicio:

- **Google LLC:** notificaciones push (**Firebase Cloud Messaging**), analítica (**Firebase Analytics**), publicidad (**Google AdMob**), inicio de sesión (**Google Sign-In**), mapas (**Google Maps**) y validación de suscripciones Android (**Google Play Billing**).
- **Apple Inc.:** inicio de sesión y revocación de credenciales (**Sign in with Apple**), notificaciones (**APNs**) y validación/restauración de suscripciones iOS (**App Store / StoreKit**).
- **Proveedores de correo transaccional:** envío de códigos de verificación (OTP), alertas de verificación y avisos de cuenta.
- **Plataformas de medición publicitaria (ej. Meta):** exclusivamente para atribución de instalaciones/eventos y, en dispositivos iOS, únicamente cuando el usuario lo haya autorizado mediante **ATT**.

## 6. Medidas de Seguridad
Implementamos medidas técnicas, administrativas y físicas para proteger los datos personales, incluyendo:

- Cifrado irreversible de contraseñas y cifrado autenticado (**AES-256-GCM**) de tokens sensibles de integración.
- Control de acceso restringido a bases de datos (**PostgreSQL**) y caché (**Redis**).
- Transmisión cifrada de extremo a extremo mediante protocolos seguros (**HTTPS/TLS**).
- Ofuscación automática de tokens y credenciales en registros del servidor.
- Prácticas de seguridad alineadas a estándares internacionales como **ISO/IEC 27001**.

## 7. Derechos ARCO, Revocación y Eliminación Definitiva de Cuenta
Usted tiene derecho de **Acceso, Rectificación, Cancelación y Oposición (ARCO)**, así como a **revocar en cualquier momento** su consentimiento:

- **Eliminación directa e inmediata desde la Aplicación:** puede eliminar permanentemente su cuenta y todos sus datos personales (nombre, correo, vehículos, historial de verificaciones y sesiones) en cualquier momento desde **Mi Cuenta → Eliminar cuenta** dentro de la Aplicación, o mediante el portal web **`https://yoverifico.com.mx/eliminar-cuenta`**.
- **Revocación automática con Apple:** si usted se registró con **Sign in with Apple**, al confirmar la eliminación de su cuenta YoVerifico revocará automáticamente el token de autorización ante Apple.
- **Conservación estrictamente anonimizada (0 PII):** al eliminar una cuenta, YoVerifico podrá conservar únicamente registros estadísticos agregados y completamente anonimizados (como el motivo de baja o características generales del parque vehicular sin placa, NIV, nombre, correo ni vínculo con el usuario) con fines estadísticos y de mejora del servicio.
- **Solicitudes ARCO por correo:** también puede enviar cualquier solicitud ARCO o duda de privacidad a **soporte@yoverifico.com.mx**. Conforme a la **LFPDPPP**, responderemos en un plazo máximo de **20 días hábiles** y, de resultar procedente, haremos efectiva su solicitud dentro de los **15 días hábiles** siguientes.

## 8. Tratamiento de Datos de Soporte Técnico
La información y los archivos adjuntos (incluyendo capturas de pantalla, registros o información técnica del dispositivo) que el usuario proporcione voluntariamente a través de tickets o correos de soporte técnico serán almacenados por un período máximo de **90 (noventa) días naturales** después de que el ticket sea cerrado. Transcurrido dicho plazo, serán eliminados de forma segura, salvo solicitud de eliminación anticipada en **soporte@yoverifico.com.mx**.

## 9. Cambios al Aviso de Privacidad
Este Aviso de Privacidad podrá modificarse en cualquier momento para reflejar cambios legales, operativos o de nuevas funcionalidades. Las actualizaciones se publicarán en la Aplicación y en el sitio web oficial (`https://yoverifico.com.mx/politicas-privacidad`) indicando la nueva fecha de revisión.

## 10. Aceptación y Consentimiento
El hecho de instalar, registrarse y/o utilizar la Aplicación **YoVerifico** constituye la aceptación y el consentimiento del usuario respecto a los términos establecidos en este Aviso de Privacidad. Si no está de acuerdo con alguno de los términos aquí expuestos, deberá abstenerse de utilizar la Aplicación y, en su caso, eliminar su cuenta y desinstalarla.
