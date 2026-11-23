# PQRS Backend API

API REST del sistema PQRS (Peticiones, Quejas, Reclamos y Sugerencias) construida con Node.js, Express, Sequelize y MySQL.

## Tecnologías

- **Node.js** v18+ / **Express** 4
- **Sequelize** (ORM) + **MySQL** / MariaDB
- **JWT** para autenticación
- **Zod** para validación de datos
- **Swagger** para documentación

## Instalación

1. `npm install`
2. Configurar las credenciales de base de datos y `JWT_SECRET` en `.env`.
3. Importar `db/pqrs_system.sql` en MySQL y ejecutar los seeds si es necesario:
   ```bash
   npm run fix:seed        # Resetea contraseñas de admin/juan a 'admin123'
   npm run seed:manager    # Crea rol manager y usuario 'carlos' (carlos123)
   ```
4. Iniciar el servidor: `npm run dev` (o `npm start`)
5. Documentación Swagger: `http://localhost:3000/api-docs`

## Endpoints Principales

- **Auth**: `/api/v1/auth/login`, `/api/v1/auth/me`, `/api/v1/auth/select-role`, `/api/v1/auth/permissions`
- **PQRS**: `/api/v1/pqrs` (CRUD), `/api/v1/pqrs/stats`, `/api/v1/pqrs/:id/status`, `/api/v1/pqrs/:id/assign`
- **Respuestas**: `/api/v1/pqrs/:id/responses`
- **Gestión**: `/api/v1/users`, `/api/v1/roles`, `/api/v1/modules`, `/api/v1/profiles`, `/api/v1/catalogs`
