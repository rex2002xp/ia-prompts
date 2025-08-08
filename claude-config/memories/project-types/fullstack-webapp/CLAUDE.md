# Full-Stack Web Application Context

## 📋 Project Overview
**Project Type**: Full-Stack Web Application  
**Architecture**: [Monorepo, separate repos, serverless]  
**Primary Purpose**: [E-commerce, SaaS, content management, etc.]  
**Target Users**: [Customers, internal team, partners]  
**Deployment**: [Production URL, staging environment]

## 🛠️ Tech Stack

### Frontend
**Framework**: [React, Vue, Angular, NextJS]  
**State Management**: [Redux, Zustand, Pinia, etc.]  
**Styling**: [Tailwind CSS, Styled Components, etc.]  
**Build Tool**: [Vite, Next.js, Webpack]

### Backend
**Runtime**: [Node.js, Python, Java, etc.]  
**Framework**: [Express, FastAPI, Spring Boot, etc.]  
**Database**: [PostgreSQL, MongoDB, MySQL]  
**Authentication**: [JWT, OAuth, Auth0, etc.]

### Infrastructure
**Hosting**: [Vercel, AWS, Google Cloud, etc.]  
**Database Hosting**: [AWS RDS, MongoDB Atlas, etc.]  
**CDN**: [Cloudflare, AWS CloudFront]  
**File Storage**: [AWS S3, Cloudinary]

## 🏗️ Project Structure

### Monorepo Structure
```
project-root/
├── apps/
│   ├── frontend/           # Frontend application
│   └── backend/            # Backend API
├── packages/
│   ├── shared/             # Shared utilities and types
│   └── ui-components/      # Shared UI components
├── docs/                   # Project documentation
└── infrastructure/         # Deployment configs
```

### Separate Repos Structure
```
Frontend Repository: [URL]
Backend Repository: [URL]
Shared Libraries: [URL if applicable]
```

## 🔗 API & Data Flow
**API Base URL**: [Backend API URL]  
**Authentication Flow**: [Login process, token management]  
**Data Format**: [JSON, GraphQL, etc.]  
**Real-time**: [WebSockets, SSE, polling]

### Key API Endpoints
- `POST /auth/login` - User authentication
- `GET /api/users/profile` - User profile data
- `GET /api/[resource]` - Main resource endpoints
- `POST /api/[resource]` - Resource creation
- [Add key endpoints]

## 🗄️ Database Design
**Primary Database**: [PostgreSQL, MongoDB, etc.]  
**Schema Design**: [Relational, document-based]  
**Migration Strategy**: [Version control, deployment process]

### Core Entities
- **Users**: Authentication, profiles, permissions
- **[MainEntity]**: Core business logic entity
- **[Relations]**: Key relationships and constraints
- [Add main entities and relationships]

### Database Schema
```sql
-- Key table definitions or references to schema files
-- Users table, main entities, relationships
```

## 🔐 Authentication & Security
**Auth Provider**: [Custom JWT, Auth0, Firebase Auth]  
**Session Management**: [Stateless JWT, server sessions]  
**Role-Based Access**: [User roles, permissions]  
**Security Headers**: [CORS, CSP, security middleware]

### User Roles & Permissions
- **Admin**: Full system access
- **User**: Standard user permissions
- **[CustomRole]**: Specific business role permissions

## 🎨 Design System & UI/UX
**Design Tool**: [Figma, Sketch]  
**Component Library**: [Custom, Material-UI, etc.]  
**Design System**: [Brand guidelines, component specs]  
**Responsive Strategy**: [Mobile-first, breakpoints]

### Key UI Components
- Navigation and routing
- Forms and validation
- Data tables and lists
- Modal and overlay patterns
- Loading and error states

## 🔧 Development Workflow

### Local Development
**Frontend**: `cd apps/frontend && npm run dev`  
**Backend**: `cd apps/backend && npm run dev`  
**Full Stack**: `npm run dev` (from root)  
**Database**: [Local setup, Docker Compose]

### Environment Variables
```env
# Frontend
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_AUTH_DOMAIN=

# Backend
DATABASE_URL=
JWT_SECRET=
API_PORT=

# Shared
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

## 🔍 Performance Considerations

### Frontend Performance
**Bundle Size**: [Current size, optimization targets]  
**Core Web Vitals**: [LCP, FID, CLS metrics]  
**Caching Strategy**: [Browser cache, CDN]

### Backend Performance
**Database Optimization**: [Indexing, query performance]  
**API Response Times**: [Target times, bottlenecks]  
**Scaling Strategy**: [Horizontal, vertical scaling]

## 🤝 Team & Communication

### Team Structure
**Full-Stack Developers**: [Names, responsibilities]  
**Frontend Specialists**: [UI/UX focus areas]  
**Backend Specialists**: [API, database focus]  
**DevOps/Infrastructure**: [Deployment, monitoring]

### Communication Channels
**Daily Standups**: [Meeting schedule, format]  
**Code Reviews**: [Review process, standards]  
**Documentation**: [Wiki, shared docs location]

## 📖 Additional Resources
- [Project Documentation]: [Confluence, Notion, etc.]
- [Design System]: [Figma, style guide]
- [API Documentation]: [Swagger, Postman collections]
- [Team Playbooks]: [Development standards, processes]

---
**Last Updated**: 08/08/2025  
**Project Version**: [Version number]  
**Maintained by**: [Team/Person responsible]