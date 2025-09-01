# PROJECT_PLAN.md

## 1. Autenticación de Usuarios (ID: autenticacion-usuarios)
Esta característica permitirá a los usuarios registrarse e iniciar sesión de forma segura en la aplicación.

### Archivos a crear/modificar:
- `backend/src/auth/auth.controller.ts`: Lógica para registro, login y manejo de tokens.
- `backend/src/auth/auth.service.ts`: Lógica de negocio para la autenticación, verificación de credenciales y generación de JWT.
- `backend/src/auth/jwt.strategy.ts`: Estrategia de Passport.js para la validación de tokens JWT.
- `backend/src/auth/auth.module.ts`: Módulo de NestJS para encapsular la autenticación.
- `backend/src/users/users.module.ts`: Modificaciones para integración con autenticación.
- `backend/src/users/users.service.ts`: Métodos para encontrar y crear usuarios, utilizados por el servicio de autenticación.
- `backend/src/users/user.entity.ts`: Definición del esquema de usuario (password hashed, roles).
- `frontend/src/pages/Auth.tsx`: Página para el formulario de login y registro.
- `frontend/src/components/AuthForm.tsx`: Componente reutilizable para formularios de autenticación.
- `frontend/src/services/auth.service.ts`: Cliente HTTP para interactuar con la API de autenticación del backend.
- `frontend/src/context/AuthContext.tsx`: Contexto de React para manejar el estado de autenticación global.

## 2. Persistencia de Datos (ID: persistencia-datos)
Configuración de la base de datos y modelos iniciales para almacenar información.

### Archivos a crear/modificar:
- `backend/src/config/database.config.ts`: Configuración de la conexión a la base de datos (PostgreSQL, MySQL, etc.).
- `backend/src/shared/base.entity.ts`: Clase base para entidades con campos comunes (ID, createdAt, updatedAt).
- `backend/src/migrations/initial_schema.ts`: Migración inicial para crear tablas esenciales (ej. `users`).
- `backend/package.json`: Añadir dependencias de ORM (TypeORM, Prisma) y driver de base de datos.

## 3. API Backend (ID: api-backend)
Estructura principal del API RESTful que servirá datos y lógica de negocio a las aplicaciones cliente.

### Archivos a crear/modificar:
- `backend/src/app.module.ts`: Módulo raíz de NestJS, donde se importan otros módulos.
- `backend/src/main.ts`: Punto de entrada de la aplicación backend, configuración global de la API.
- `backend/src/config/env.config.ts`: Carga y validación de variables de entorno.
- `backend/src/shared/filters/http-exception.filter.ts`: Filtro global para manejar excepciones HTTP de manera uniforme.
- `backend/src/shared/pipes/validation.pipe.ts`: Pipe global para validación de DTOs.

## 4. Gestión de Perfiles de Usuario (ID: gestion-perfiles-usuario)
Permite a los usuarios ver y actualizar su información de perfil.

### Archivos a crear/modificar:
- `backend/src/users/users.controller.ts`: Endpoints para obtener y actualizar perfiles de usuario.
- `backend/src/users/users.service.ts`: Lógica de negocio para la gestión de perfiles.
- `backend/src/users/dto/update-user.dto.ts`: DTO para la actualización de datos de usuario.
- `frontend/src/pages/Profile.tsx`: Página para mostrar y editar el perfil del usuario logueado.
- `frontend/src/components/UserProfile.tsx`: Componente para visualizar los detalles del perfil.
- `frontend/src/components/EditProfileForm.tsx`: Componente de formulario para editar el perfil.
- `frontend/src/services/user.service.ts`: Cliente HTTP para interactuar con la API de perfiles.

## 5. Creación y Gestión de Grupos (ID: creacion-gestion-grupos)
Funcionalidad para que los usuarios creen, gestionen y se unan a grupos de trabajo o colaboración.

### Archivos a crear/modificar:
- `backend/src/groups/groups.controller.ts`: Endpoints para crear, obtener, actualizar y eliminar grupos, así como gestionar miembros.
- `backend/src/groups/groups.service.ts`: Lógica de negocio para la gestión de grupos y sus miembros.
- `backend/src/groups/group.entity.ts`: Definición del esquema de grupo y relación con usuarios.
- `backend/src/groups/dto/create-group.dto.ts`: DTO para la creación de un nuevo grupo.
- `backend/src/groups/dto/update-group.dto.ts`: DTO para la actualización de un grupo.
- `backend/src/groups/groups.module.ts`: Módulo NestJS para la gestión de grupos.
- `backend/src/users/user.entity.ts`: Añadir relación con grupos (muchos a muchos).
- `frontend/src/pages/Groups.tsx`: Página principal para listar y gestionar grupos.
- `frontend/src/components/GroupList.tsx`: Componente para mostrar una lista de grupos.
- `frontend/src/components/GroupForm.tsx`: Formulario para crear o editar grupos.
- `frontend/src/components/GroupMembers.tsx`: Componente para gestionar los miembros de un grupo.
- `frontend/src/services/group.service.ts`: Cliente HTTP para interactuar con la API de grupos.

## 6. Gestión de Tareas (ID: gestion-tareas)
Permite a los usuarios crear, ver, actualizar y eliminar tareas dentro de los grupos.

### Archivos a crear/modificar:
- `backend/src/tasks/tasks.controller.ts`: Endpoints CRUD para tareas.
- `backend/src/tasks/tasks.service.ts`: Lógica de negocio para la gestión de tareas.
- `backend/src/tasks/task.entity.ts`: Definición del esquema de tarea (título, descripción, estado).
- `backend/src/tasks/dto/create-task.dto.ts`: DTO para la creación de tareas.
- `backend/src/tasks/dto/update-task.dto.ts`: DTO para la actualización de tareas.
- `backend/src/tasks/tasks.module.ts`: Módulo NestJS para la gestión de tareas.
- `backend/src/groups/group.entity.ts`: Añadir relación con tareas (uno a muchos).
- `frontend/src/pages/TaskDetail.tsx`: Página para ver los detalles de una tarea específica.
- `frontend/src/components/TaskList.tsx`: Componente para mostrar una lista de tareas.
- `frontend/src/components/TaskForm.tsx`: Formulario para crear o editar tareas.
- `frontend/src/services/task.service.ts`: Cliente HTTP para interactuar con la API de tareas.

## 7. Asignación de Tareas (ID: asignacion-tareas)
Extensión de la gestión de tareas para permitir asignar tareas a miembros de un grupo.

### Archivos a crear/modificar:
- `backend/src/tasks/task.entity.ts`: Añadir campo `assigneeId` y relación con `User`.
- `backend/src/tasks/dto/create-task.dto.ts`: Incluir `assigneeId` opcional.
- `backend/src/tasks/dto/update-task.dto.ts`: Permitir actualizar `assigneeId`.
- `backend/src/tasks/tasks.service.ts`: Lógica para asignar/remover asignación de tareas.
- `frontend/src/components/TaskForm.tsx`: Añadir selector de usuario para asignar tareas (dropdown con miembros del grupo).
- `frontend/src/components/TaskCard.tsx`: Mostrar el nombre del usuario asignado a la tarea.
- `frontend/src/pages/TaskDetail.tsx`: Visualización y edición del asignado.

## 8. Establecimiento de Fechas Límite y Prioridad (ID: fechas-limite-prioridad)
Permite definir fechas límite y niveles de prioridad para las tareas.

### Archivos a crear/modificar:
- `backend/src/tasks/task.entity.ts`: Añadir campos `dueDate` (Date) y `priority` (Enum: Low, Medium, High).
- `backend/src/tasks/dto/create-task.dto.ts`: Incluir `dueDate` y `priority`.
- `backend/src/tasks/dto/update-task.dto.ts`: Permitir actualizar `dueDate` y `priority`.
- `backend/src/tasks/tasks.service.ts`: Lógica para manejar fechas límite y prioridad.
- `frontend/src/components/TaskForm.tsx`: Añadir selectores de fecha y prioridad.
- `frontend/src/components/TaskCard.tsx`: Mostrar fecha límite y prioridad de forma visual.
- `frontend/src/utils/date.utils.ts`: Utilidades para formateo de fechas.

## 9. Recordatorios Automáticos (ID: recordatorios-automaticos)
Sistema que envía recordatorios de tareas próximas o vencidas.

### Archivos a crear/modificar:
- `backend/src/reminders/reminders.module.ts`: Módulo para la gestión de recordatorios.
- `backend/src/reminders/reminders.service.ts`: Lógica para generar y gestionar recordatorios (ej. 24h antes de la fecha límite).
- `backend/src/reminders/scheduled-tasks.service.ts`: Servicio con tareas programadas (cron jobs) para verificar fechas límite.
- `backend/src/tasks/tasks.service.ts`: Integración para marcar tareas como recordadas o generar recordatorios al crear/actualizar.
- `backend/src/notifications/notifications.service.ts`: (Modificar) Servicio para enviar los recordatorios a través del sistema de notificaciones.
- `backend/src/reminders/reminder.entity.ts`: Entidad opcional para registrar recordatorios enviados o pendientes.

## 10. Sistema de Notificaciones (In-app y Push) (ID: sistema-notificaciones)
Implementación de un sistema robusto para notificaciones dentro de la aplicación y notificaciones push.

### Archivos a crear/modificar:
- `backend/src/notifications/notifications.controller.ts`: Endpoints para obtener notificaciones de un usuario.
- `backend/src/notifications/notifications.service.ts`: Lógica para crear, almacenar y enviar notificaciones.
- `backend/src/notifications/notification.entity.ts`: Definición del esquema de notificación (mensaje, tipo, usuario, leída).
- `backend/src/notifications/notification-gateway.ts`: WebSocket Gateway para enviar notificaciones en tiempo real a la app (in-app).
- `backend/src/notifications/push-notification.service.ts`: Servicio para integrar con plataformas de notificaciones push (Firebase Cloud Messaging, etc.).
- `frontend/src/components/NotificationCenter.tsx`: Componente de UI para mostrar notificaciones in-app.
- `frontend/src/components/NotificationBell.tsx`: Icono de campana con contador de notificaciones no leídas.
- `frontend/src/services/notification.service.ts`: Cliente HTTP y WebSocket para interactuar con la API de notificaciones.
- `frontend/src/utils/websocket.ts`: Utilidades para la conexión WebSocket.

## 11. Interfaz de Usuario (Web/Móvil) (ID: interfaz-usuario-frontend)
Desarrollo de la interfaz de usuario principal que integra todas las funcionalidades.

### Archivos a crear/modificar:
- `frontend/src/App.tsx`: Componente raíz de la aplicación.
- `frontend/src/index.tsx`: Punto de entrada del frontend.
- `frontend/src/routes/AppRouter.tsx`: Configuración de rutas de navegación (React Router).
- `frontend/src/components/layout/Header.tsx`: Componente de encabezado global (navbar, logo, usuario).
- `frontend/src/components/layout/Sidebar.tsx`: Componente de barra lateral de navegación.
- `frontend/src/components/layout/Footer.tsx`: Componente de pie de página (opcional).
- `frontend/src/styles/global.css`: Estilos CSS globales para la aplicación.
- `frontend/src/styles/theme.ts`: Definición de temas (si se usa un sistema de diseño).
- `frontend/public/index.html`: Plantilla HTML principal.

## 12. Pruebas Automatizadas (ID: pruebas-automatizadas)
Implementación de pruebas unitarias, de integración y end-to-end para asegurar la calidad del software.

### Archivos a crear/modificar:
- `backend/test/*.spec.ts`: Archivos de pruebas para controladores, servicios y módulos del backend.
- `frontend/src/**/*.test.tsx`: Archivos de pruebas para componentes, hooks y páginas del frontend.
- `backend/jest.config.js`: Configuración de Jest para el backend.
- `frontend/jest.config.js`: Configuración de Jest para el frontend.
- `backend/package.json`: Scripts de prueba para el backend (`test`, `test:e2e`).
- `frontend/package.json`: Scripts de prueba para el frontend (`test`, `test:coverage`).
- `cypress/integration/**/*.spec.ts`: Archivos de pruebas end-to-end con Cypress (si se elige).

## 13. Despliegue y Operaciones (DevOps) (ID: despliegue-devops)
Configuración de la infraestructura y automatización para el despliegue continuo y monitoreo de la aplicación.

### Archivos a crear/modificar:
- `Dockerfile` (backend): Contenedorización del servicio backend.
- `Dockerfile` (frontend): Contenedorización del servicio frontend.
- `.dockerignore`: Archivo para ignorar en la construcción de imágenes Docker.
- `docker-compose.yml`: Orquestación de contenedores (backend, frontend, base de datos).
- `.github/workflows/ci-cd.yml`: Flujo de trabajo CI/CD para GitHub Actions (build, test, deploy).
- `kubernetes/*.yaml`: Manifiestos de Kubernetes para despliegue en clúster (opcional).
- `scripts/deploy.sh`: Scripts para automatizar el despliegue manual o dentro del CI/CD.
- `README.md`: Documentación de cómo configurar y desplegar el proyecto.
- `Procfile`: (Si se usa Heroku u otro PaaS) Define los procesos de la aplicación.
