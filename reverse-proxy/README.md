# 🚦 Reverse Proxy (API Gateway / Proxy Inverso)

Este componente actúa como el **punto de entrada unificado** a la arquitectura. Es la única URL que el Frontend y los clientes externos deben conocer.

## Responsabilidades Clave:

* **Enrutamiento (Routing):** Redirigir las peticiones entrantes al microservicio interno correcto (por ejemplo, `/api/auth` a `auth-service`, `/api/blog` a `blog-service`).
* **Terminación SSL:** Manejar la conexión segura (HTTPS).
* **Capa de Seguridad:** Implementar protección básica y limitación de tasas (Rate Limiting).
* **Autenticación de Borde (Opcional):** Validar tokens antes de enviar la solicitud al servicio interno.