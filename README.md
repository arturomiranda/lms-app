# License Management System (LMS) 🔑

Sistema centralizado para la administración, generación y control de licencias de software, usuarios y recursos de infraestructura.

## 🛠️ Stack Tecnológico

* **Runtime:** [Node.js v22.21.1](https://nodejs.org/) (WSL / Ubuntu).
* **Framework:** [Express.js](https://expressjs.com/).
* **Base de Datos:** [Velneo](https://velneo.com) ó [PostgreSQL](https://www.postgresql.org/) (Recomendado para integridad relacional entre clientes/distribuidores).
* **ORM:** [Prisma](https://www.prisma.io/) o [Sequelize](https://sequelize.org/) para gestión de modelos.
* **Seguridad:** [JSON Web Tokens (JWT)](https://jwt.io/) para validación de sesiones y firmas digitales para claves de activación.
* **Documentación:** [Swagger/OpenAPI](https://swagger.io/) para el consumo de la API de validación.

---

## 📌 Requerimientos del Sistema

### 1. Control de Activos (Licencias)
* **Generación de Claves:** Algoritmo para crear Números de Serie y Claves de Activación únicas y seguras.
* **Vigencia Anual:** Sistema de cálculo de fechas de expiración con estados (Activa, Vencida, Suspendida).
* **Parámetros de Uso:** Control estricto de:
    * Número de usuarios permitidos.
    * Límite de espacio en Base de Datos (GB/MB).
    * Módulos habilitados (ej. Acceso a CFDI, Acceso a Reportes).

### 2. Gestión de Entidades
* **Datos del Cliente:** Perfil completo, RFC, razón social y contacto técnico.
* **Red de Distribuidores:** Registro de distribuidores autorizados, comisiones y trazabilidad de ventas (quién vendió qué licencia).
* **Historial de Activaciones:** Registro de en qué hardware o IP se ha activado cada licencia.

### 3. API de Validación (Servicio Externo)
* **Endpoint de Verificación:** Interfaz para que aplicaciones externas validen el estado de la licencia en tiempo real.
* **Alertas de Consumo:** Notificaciones automáticas cuando el usuario está cerca de agotar su espacio de BDD o su vigencia.

---
