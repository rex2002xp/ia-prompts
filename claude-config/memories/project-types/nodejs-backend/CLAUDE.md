# Contexto de Proyecto Node.js Backend

## 📋 Información General del Proyecto
**Tipo de Proyecto**: API Backend Node.js  
**Propósito Principal**: [REST API, GraphQL, microservicio, etc.]  
**Arquitectura**: [Monolito, microservicios, serverless]  
**Entornos**: [URLs de desarrollo, staging, producción]

## 🛠️ Stack Tecnológico
**Runtime**: Node.js [versión]  
**Framework**: [Express, Fastify, NestJS, Koa, etc.]  
**Lenguaje**: [JavaScript, TypeScript]  
**Gestor de Paquetes**: [npm, yarn, pnpm]  
**Base de Datos**: [PostgreSQL, MySQL, MongoDB, etc.]

### Dependencias Principales
```json
{
  "express": "versión",
  "cors": "versión",
  "helmet": "versión",
  // Agregar dependencias clave aquí
}
```

## 🏗️ Estructura del Proyecto
```
src/
├── controllers/        # Controladores de rutas y lógica de negocio
├── models/            # Modelos y esquemas de base de datos
├── middleware/        # Funciones de middleware personalizadas
├── routes/            # Definiciones de rutas API
├── services/          # Lógica de negocio y servicios externos
├── utils/             # Funciones utilitarias y helpers
├── config/            # Archivos de configuración
└── tests/             # Archivos de test
```

## 🗄️ Configuración de Base de Datos
**Tipo de Base de Datos**: [PostgreSQL, MySQL, MongoDB]  
**ORM/ODM**: [Sequelize, TypeORM, Mongoose, Prisma]  
**Cadena de Conexión**: [Nombre de variable de entorno]  
**Estrategia de Migración**: [Archivos de migración, versionado]

### Tablas/Colecciones Principales
- `users` - Gestión de usuarios y autenticación
- `[entidad]` - Descripción de entidades principales
- [Agregar entidades relevantes de base de datos]

### Database Schema
```sql
-- Key table definitions or references to schema files
```

## 🔐 Autenticación y Autorización
**Estrategia de Auth**: [JWT, OAuth 2.0, Passport, etc.]  
**Almacenamiento de Tokens**: [Headers, cookies, almacenamiento local]  
**Acceso Basado en Roles**: [Roles de admin, usuario, invitado]  
**Middleware de Seguridad**: [Helmet, CORS, rate limiting]

### Endpoints de Autenticación
- `POST /auth/login` - Autenticación de usuario
- `POST /auth/register` - Registro de usuario
- `POST /auth/refresh` - Renovación de token
- `GET /auth/profile` - Obtener perfil de usuario

## 📡 Documentación de API
**Herramienta de Documentación**: [Swagger/OpenAPI, Postman, etc.]  
**URL Base**: [URL base del API]  
**Versión de API**: [v1, v2, estrategia de versionado]  
**URL de Documentación**: [Link a documentación API]

### Endpoints Principales
- `GET /api/v1/endpoint` - Descripción
- `POST /api/v1/endpoint` - Descripción
- `PUT /api/v1/endpoint/:id` - Descripción
- `DELETE /api/v1/endpoint/:id` - Descripción

## 🔧 Flujo de Desarrollo
**Servidor de Desarrollo**: `npm run dev` o `yarn dev`  
**Comando de Build**: `npm run build` o `yarn build`  
**Comando de Test**: `npm test` o `yarn test`  
**Comando de Lint**: `npm run lint` o `yarn lint`

### Variables de Entorno
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=
JWT_SECRET=
# Agregar variables de entorno requeridas
```

## 🧪 Estrategia de Testing
**Testing Unitario**: [Jest, Mocha, etc.]  
**Testing de Integración**: [Supertest, base de datos de pruebas]  
**Testing E2E**: [Colecciones Postman, pruebas automatizadas]  
**Objetivo de Cobertura**: [Porcentaje o áreas específicas]

### Base de Datos de Pruebas
**Setup de BD de Test**: [BD de pruebas separada, en memoria, Docker]  
**Datos de Prueba**: [Fixtures, factories, datos semilla]  
**Estrategia de Limpieza**: [Después de cada test, suites de test]

## 🚀 Despliegue e Infraestructura
**Plataforma de Hosting**: [AWS, Google Cloud, Heroku, Digital Ocean]  
**Containerización**: [Docker, Docker Compose]  
**Pipeline CI/CD**: [GitHub Actions, Jenkins, etc.]  
**Gestión de Entornos**: [Configuraciones de staging, producción]

### Docker Configuration
```dockerfile
# Reference to Dockerfile or key configurations
```

## 📊 Monitoreo y Logging
**Librería de Logging**: [Winston, Pino, Morgan]  
**Niveles de Log**: [error, warn, info, debug]  
**Herramientas de Monitoreo**: [New Relic, DataDog, etc.]  
**Health Checks**: [endpoint /health, monitoreo de estado]

### Manejo de Errores
**Middleware de Errores**: [Implementación de manejador global de errores]  
**Códigos de Error**: [Formato estandarizado de respuesta de errores]  
**Alertas**: [Estrategia de notificación de errores]

## 🔄 Integraciones Externas
**Procesamiento de Pagos**: [Stripe, PayPal, etc.]  
**Servicio de Email**: [SendGrid, SES, Nodemailer]  
**Almacenamiento de Archivos**: [AWS S3, Cloudinary, almacenamiento local]  
**APIs de Terceros**: [Lista y propósito]

### API Keys y Secrets
```env
STRIPE_SECRET_KEY=
EMAIL_SERVICE_API_KEY=
# Listar API keys requeridas (valores en variables de entorno)
```

## 🎯 Características Principales
- [Característica 1]: Descripción y estado de implementación
- [Característica 2]: Descripción y endpoints de API
- [Característica 3]: Descripción y dependencias

## ⚠️ Problemas Conocidos y Deuda Técnica
- [Problema 1]: Descripción e impacto
- [Cuello de botella de performance]: Descripción y mitigación
- [Elementos de deuda técnica]: Prioridad y cronograma

## 🔍 Consideraciones de Performance
**Optimización de Base de Datos**: [Índices, optimización de queries]  
**Estrategia de Caching**: [Redis, en memoria, CDN]  
**Rate Limiting**: [Requests por minuto, específico por endpoint]  
**Connection Pooling**: [Conexiones de base de datos, optimización]

## 📖 Recursos Adicionales
- [Documentación de API]
- [Diagramas de esquema de base de datos]
- [Documentación del equipo]
- [Repositorios relacionados]

## 🤝 Contexto del Equipo
**Equipo Backend**: [Miembros del equipo, responsabilidades]  
**Integración Frontend**: [Contratos API, formatos de datos]  
**Equipo DevOps**: [Despliegue, soporte de infraestructura]  
**Equipo de Base de Datos**: [Cambios de esquema, optimización]

---
**Última Actualización**: 08/08/2025  
**Mantenido por**: [Equipo/Persona responsable]