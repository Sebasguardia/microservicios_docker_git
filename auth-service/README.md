# 🔒 Auth Service (Servicio de Autenticación y Usuarios)

Este microservicio es responsable de toda la **gestión de usuarios** y la **seguridad** de la aplicación.

## Responsabilidades Clave:

* **Registro y Login:** Manejar la creación de nuevas cuentas y la autenticación de usuarios existentes.
* **Autorización (Tokens):** Generar, validar y revocar tokens de acceso (por ejemplo, JWT).
* **Datos de Usuario:** Almacenar y gestionar la información básica de los usuarios (excepto aquella que es responsabilidad de otros servicios).
* **Permisos:** Definir y validar los roles y permisos de los usuarios dentro del sistema.