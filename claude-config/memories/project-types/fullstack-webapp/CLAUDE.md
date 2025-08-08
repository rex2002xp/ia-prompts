# Contexto de Aplicación Web Full-Stack

## 📋 Información General del Proyecto
**Tipo de Proyecto**: Aplicación Web Full-Stack  
**Arquitectura**: [Monorepo, repositorios separados, serverless]  
**Propósito Principal**: [E-commerce, SaaS, gestión de contenido, etc.]  
**Usuarios Objetivo**: [Clientes, equipo interno, socios]  
**Despliegue**: [URL de producción, entorno de staging]

## 🛠️ Stack Tecnológico

### Frontend
**Framework**: [React, Vue, Angular, NextJS]  
**Gestión de Estado**: [Redux, Zustand, Pinia, etc.]  
**Estilos**: [Tailwind CSS, Styled Components, etc.]  
**Herramienta de Build**: [Vite, Next.js, Webpack]

### Backend
**Runtime**: [Node.js, Python, Java, etc.]  
**Framework**: [Express, FastAPI, Spring Boot, etc.]  
**Base de Datos**: [PostgreSQL, MongoDB, MySQL]  
**Autenticación**: [JWT, OAuth, Auth0, etc.]

### Infraestructura
**Hosting**: [Vercel, AWS, Google Cloud, etc.]  
**Hosting de Base de Datos**: [AWS RDS, MongoDB Atlas, etc.]  
**CDN**: [Cloudflare, AWS CloudFront]  
**Almacenamiento de Archivos**: [AWS S3, Cloudinary]

## 🏗️ Estructura del Proyecto

### Estructura Monorepo
```
project-root/
├── apps/
│   ├── frontend/           # Aplicación frontend
│   └── backend/            # API backend
├── packages/
│   ├── shared/             # Utilidades y tipos compartidos
│   └── ui-components/      # Componentes UI compartidos
├── docs/                   # Documentación del proyecto
└── infrastructure/         # Configuraciones de despliegue
```

### Estructura de Repositorios Separados
```
Repositorio Frontend: [URL]
Repositorio Backend: [URL]
Librerías Compartidas: [URL si aplica]
```

## 🔗 API y Flujo de Datos
**URL Base del API**: [URL del API backend]  
**Flujo de Autenticación**: [Proceso de login, gestión de tokens]  
**Formato de Datos**: [JSON, GraphQL, etc.]  
**Tiempo Real**: [WebSockets, SSE, polling]

### Endpoints Principales del API
- `POST /auth/login` - Autenticación de usuario
- `GET /api/users/profile` - Datos de perfil de usuario
- `GET /api/[recurso]` - Endpoints principales de recursos
- `POST /api/[recurso]` - Creación de recursos
- [Agregar endpoints clave]

## 🗄️ Diseño de Base de Datos
**Base de Datos Primaria**: [PostgreSQL, MongoDB, etc.]  
**Diseño de Esquema**: [Relacional, basado en documentos]  
**Estrategia de Migración**: [Control de versiones, proceso de despliegue]

### Entidades Principales
- **Usuarios**: Autenticación, perfiles, permisos
- **[EntidadPrincipal]**: Entidad principal de lógica de negocio
- **[Relaciones]**: Relaciones clave y restricciones
- [Agregar entidades principales y relaciones]

### Database Schema
```sql
-- Key table definitions or references to schema files
-- Users table, main entities, relationships
```

## 🔐 Autenticación y Seguridad
**Proveedor de Auth**: [JWT personalizado, Auth0, Firebase Auth]  
**Gestión de Sesiones**: [JWT sin estado, sesiones de servidor]  
**Acceso Basado en Roles**: [Roles de usuario, permisos]  
**Headers de Seguridad**: [CORS, CSP, middleware de seguridad]

### Roles de Usuario y Permisos
- **Admin**: Acceso completo al sistema
- **Usuario**: Permisos estándar de usuario
- **[RolPersonalizado]**: Permisos específicos de rol de negocio

## 🎨 Sistema de Diseño y UI/UX
**Herramienta de Diseño**: [Figma, Sketch]  
**Librería de Componentes**: [Personalizada, Material-UI, etc.]  
**Sistema de Diseño**: [Guías de marca, especificaciones de componentes]  
**Estrategia Responsiva**: [Mobile-first, breakpoints]

### Componentes UI Principales
- Navegación y enrutamiento
- Formularios y validación
- Tablas de datos y listas
- Patrones de modales y overlays
- Estados de carga y error

## 🔧 Flujo de Desarrollo

### Desarrollo Local
**Frontend**: `cd apps/frontend && npm run dev`  
**Backend**: `cd apps/backend && npm run dev`  
**Full Stack**: `npm run dev` (desde raíz)  
**Base de Datos**: [Setup local, Docker Compose]

### Variables de Entorno
```env
# Frontend
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_AUTH_DOMAIN=

# Backend
DATABASE_URL=
JWT_SECRET=
API_PORT=

# Compartidas
NODE_ENV=
```

## 🧪 Testing Strategy

### Frontend Testing
**Unit Tests**: [Jest, React Testing Library]  
**Component Tests**: [Storybook, visual regression]  
**E2E Tests**: [Cypress, Playwright]

### Backend Testing
**Unit Tests**: [Jest, test database]  
**Integration Tests**: [API endpoint testing]  
**Load Tests**: [Performance testing strategy]

### Full-Stack Testing
**E2E User Flows**: [Authentication, core features]  
**API Contract Testing**: [Frontend-backend integration]

## 🚀 Deployment & CI/CD

### Deployment Strategy
**Frontend**: [Vercel, Netlify, AWS S3]  
**Backend**: [Heroku, AWS ECS, Google Cloud Run]  
**Database**: [Managed service, self-hosted]

### CI/CD Pipeline
```yaml
# Key pipeline steps
- Install dependencies
- Run tests
- Build applications
- Deploy to staging
- Deploy to production
```

### Environment Management
- **Development**: Local development setup
- **Staging**: [Staging URLs and configuration]
- **Production**: [Production URLs and configuration]

## 📊 Monitoring & Analytics

### Application Monitoring
**Error Tracking**: [Sentry, Bugsnag]  
**Performance**: [New Relic, DataDog]  
**Uptime**: [Pingdom, UptimeRobot]

### User Analytics
**Analytics Platform**: [Google Analytics, Mixpanel]  
**User Behavior**: [Hotjar, LogRocket]  
**A/B Testing**: [Testing platform if applicable]

### Logs & Debugging
**Frontend Logs**: [Console, error boundaries]  
**Backend Logs**: [Winston, structured logging]  
**Log Aggregation**: [CloudWatch, Datadog]

## 🎯 Core Features & User Flows

### Main Features
1. **User Registration/Login**: [Authentication flow]
2. **[Core Feature 1]**: [Description and status]
3. **[Core Feature 2]**: [Description and status]
4. **[Core Feature 3]**: [Description and status]

### User Journey
1. **Onboarding**: [New user experience]
2. **Main Workflow**: [Primary user actions]
3. **Advanced Features**: [Power user capabilities]

## ⚠️ Known Issues & Technical Debt

### Current Issues
- [Issue 1]: [Description, impact, timeline]
- [Performance Issue]: [Bottleneck, mitigation]
- [Technical Debt]: [Description, priority]

### Roadmap Items
- [Feature Enhancement]: [Timeline, requirements]
- [Technical Improvement]: [Refactoring, optimization]
- [Infrastructure Update]: [Scaling, modernization]

## 🔍 Consideraciones de Performance

### Performance Frontend
**Tamaño del Bundle**: [Tamaño actual, objetivos de optimización]  
**Core Web Vitals**: [Métricas LCP, FID, CLS]  
**Estrategia de Caching**: [Cache del navegador, CDN]

### Performance Backend
**Optimización de Base de Datos**: [Indexación, performance de queries]  
**Tiempos de Respuesta API**: [Tiempos objetivo, cuellos de botella]  
**Estrategia de Escalado**: [Escalado horizontal, vertical]

## 🤝 Equipo y Comunicación

### Estructura del Equipo
**Desarrolladores Full-Stack**: [Nombres, responsabilidades]  
**Especialistas Frontend**: [Áreas de enfoque UI/UX]  
**Especialistas Backend**: [Enfoque API, base de datos]  
**DevOps/Infraestructura**: [Despliegue, monitoreo]

### Canales de Comunicación
**Daily Standups**: [Horario de reuniones, formato]  
**Code Reviews**: [Proceso de revisión, estándares]  
**Documentación**: [Wiki, ubicación de documentos compartidos]

## 📖 Recursos Adicionales
- [Documentación del Proyecto]: [Confluence, Notion, etc.]
- [Sistema de Diseño]: [Figma, guía de estilos]
- [Documentación de API]: [Swagger, colecciones Postman]
- [Playbooks del Equipo]: [Estándares de desarrollo, procesos]

---
**Última Actualización**: 08/08/2025  
**Versión del Proyecto**: [Número de versión]  
**Mantenido por**: [Equipo/Persona responsable]