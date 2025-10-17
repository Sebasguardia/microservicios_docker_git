# 📧 Email Service (Servicio de Notificaciones por Correo)

Este microservicio es un componente de apoyo dedicado únicamente a la **ejecución y envío de correos electrónicos transaccionales** o de notificación.

## Responsabilidades Clave:

* **Envío Asíncrono:** Recibir solicitudes de otros servicios (por ejemplo, `auth-service` para una confirmación de registro) y gestionar su envío.
* **Plantillas:** Manejar las plantillas de correo electrónico (olvido de contraseña, bienvenida, notificaciones, etc.).
* **Manejo de Proveedor:** Interfaz con el proveedor de correo electrónico (SendGrid, AWS SES, etc.).