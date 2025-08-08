# Node.js Backend Project Context

## 📋 Project Overview
**Project Type**: Node.js Backend API  
**Primary Purpose**: [REST API, GraphQL, microservice, etc.]  
**Architecture**: [Monolith, microservices, serverless]  
**Environment**: [Development, staging, production URLs]

## 🛠️ Tech Stack
**Runtime**: Node.js [version]  
**Framework**: [Express, Fastify, NestJS, Koa, etc.]  
**Language**: [JavaScript, TypeScript]  
**Package Manager**: [npm, yarn, pnpm]  
**Database**: [PostgreSQL, MySQL, MongoDB, etc.]

### Key Dependencies
```json
{
  "express": "version",
  "cors": "version",
  "helmet": "version",
  // Add key dependencies here
}
```

## 🏗️ Project Structure
```
src/
├── controllers/        # Route handlers and business logic
├── models/            # Database models and schemas
├── middleware/        # Custom middleware functions
├── routes/            # API route definitions
├── services/          # Business logic and external services
├── utils/             # Utility functions and helpers
├── config/            # Configuration files
└── tests/             # Test files
```

## 🗄️ Database Configuration
**Database Type**: [PostgreSQL, MySQL, MongoDB]  
**ORM/ODM**: [Sequelize, TypeORM, Mongoose, Prisma]  
**Connection String**: [Environment variable name]  
**Migration Strategy**: [Migration files, versioning]

### Key Tables/Collections
- `users` - User management and authentication
- `[entity]` - Description of main entities
- [Add relevant database entities]

### Database Schema
```sql
-- Key table definitions or references to schema files
```

## 🔐 Authentication & Authorization
**Auth Strategy**: [JWT, OAuth 2.0, Passport, etc.]  
**Token Storage**: [Headers, cookies, local storage]  
**Role-Based Access**: [Admin, user, guest roles]  
**Security Middleware**: [Helmet, CORS, rate limiting]

### Auth Endpoints
- `POST /auth/login` - User authentication
- `POST /auth/register` - User registration
- `POST /auth/refresh` - Token refresh
- `GET /auth/profile` - Get user profile

## 📡 API Documentation
**Documentation Tool**: [Swagger/OpenAPI, Postman, etc.]  
**Base URL**: [API base URL]  
**API Version**: [v1, v2, versioning strategy]  
**Documentation URL**: [Link to API docs]

### Core Endpoints
- `GET /api/v1/endpoint` - Description
- `POST /api/v1/endpoint` - Description
- `PUT /api/v1/endpoint/:id` - Description
- `DELETE /api/v1/endpoint/:id` - Description

## 🔧 Development Workflow
**Development Server**: `npm run dev` or `yarn dev`  
**Build Command**: `npm run build` or `yarn build`  
**Test Command**: `npm test` or `yarn test`  
**Lint Command**: `npm run lint` or `yarn lint`

### Environment Variables
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=
JWT_SECRET=
# Add required environment variables
```

## 🧪 Testing Strategy
**Unit Testing**: [Jest, Mocha, etc.]  
**Integration Testing**: [Supertest, test database]  
**E2E Testing**: [Postman collections, automated tests]  
**Coverage Target**: [Percentage or specific areas]

### Test Database
**Test DB Setup**: [Separate test database, in-memory, Docker]  
**Test Data**: [Fixtures, factories, seed data]  
**Cleanup Strategy**: [After each test, test suites]

## 🚀 Deployment & Infrastructure
**Hosting Platform**: [AWS, Google Cloud, Heroku, Digital Ocean]  
**Containerization**: [Docker, Docker Compose]  
**CI/CD Pipeline**: [GitHub Actions, Jenkins, etc.]  
**Environment Management**: [Staging, production configs]

### Docker Configuration
```dockerfile
# Reference to Dockerfile or key configurations
```

## 📊 Monitoring & Logging
**Logging Library**: [Winston, Pino, Morgan]  
**Log Levels**: [error, warn, info, debug]  
**Monitoring Tools**: [New Relic, DataDog, etc.]  
**Health Checks**: [/health endpoint, status monitoring]

### Error Handling
**Error Middleware**: [Global error handler implementation]  
**Error Codes**: [Standardized error response format]  
**Alerting**: [Error notification strategy]

## 🔄 External Integrations
**Payment Processing**: [Stripe, PayPal, etc.]  
**Email Service**: [SendGrid, SES, Nodemailer]  
**File Storage**: [AWS S3, Cloudinary, local storage]  
**Third-party APIs**: [List and purpose]

### API Keys & Secrets
```env
STRIPE_SECRET_KEY=
EMAIL_SERVICE_API_KEY=
# List required API keys (values in environment)
```

## 🎯 Key Features
- [Feature 1]: Description and implementation status
- [Feature 2]: Description and API endpoints
- [Feature 3]: Description and dependencies

## ⚠️ Known Issues & Technical Debt
- [Issue 1]: Description and impact
- [Performance bottleneck]: Description and mitigation
- [Technical debt items]: Priority and timeline

## 🔍 Performance Considerations
**Database Optimization**: [Indexing, query optimization]  
**Caching Strategy**: [Redis, in-memory, CDN]  
**Rate Limiting**: [Requests per minute, endpoint-specific]  
**Connection Pooling**: [Database connections, optimization]

## 📖 Additional Resources
- [API documentation]
- [Database schema diagrams]
- [Team documentation]
- [Related repositories]

## 🤝 Team Context
**Backend Team**: [Team members, responsibilities]  
**Frontend Integration**: [API contracts, data formats]  
**DevOps Team**: [Deployment, infrastructure support]  
**Database Team**: [Schema changes, optimization]

---
**Last Updated**: 08/08/2025  
**Maintained by**: [Team/Person responsible]