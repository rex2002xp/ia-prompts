# Claude Code Configuration Repository

Repositorio centralizado de configuraciones, agentes personalizados y memorias para Claude Code, diseñado para maximizar la productividad en proyectos de desarrollo de software.

## 🎯 Propósito

Este repositorio contiene configuraciones base versionadas para agentes de Claude Code, memorias específicas por tipos de proyectos y configuraciones personalizadas que mejoran la experiencia de desarrollo en diferentes contextos.

## 📁 Estructura del Repositorio

```
claude-config/
├── agents/                     # Agentes especializados
│   ├── arquitecto-software/    # Diseño y revisión de arquitecturas
│   ├── backend-java/          # Desarrollo backend Java enterprise
│   ├── nextjs-expert/         # Desarrollo frontend con NextJS
│   └── custom/                # Agentes personalizados adicionales
│       ├── devops-specialist/
│       ├── mobile-developer/
│       └── data-engineer/
├── memories/                   # Memorias contextuales
│   ├── project-types/         # Por tipo de proyecto
│   │   ├── react-frontend/
│   │   ├── nodejs-backend/
│   │   ├── python-ml/
│   │   └── fullstack-webapp/
│   └── frameworks/           # Por framework específico
│       ├── nextjs/
│       ├── django/
│       └── spring-boot/
├── settings/                  # Configuraciones globales
│   ├── global/               # Settings compartidos
│   ├── project-specific/     # Por tipo de proyecto
│   └── hooks/               # Scripts y automatizaciones
├── templates/               # Templates reutilizables
│   ├── CLAUDE.md.template
│   ├── project-setup.md
│   └── coding-standards/
└── docs/                   # Documentación
    ├── agent-guide.md
    ├── memory-setup.md
    └── usage-examples.md
```

## 🤖 Agentes Disponibles

### **Agentes Core** (✅ Completados)

#### [arquitecto-software](./agents/arquitecto-software/)
- **Rol**: Arquitecto de Software Senior especializado en sistemas escalables
- **Usa cuando**: Diseño de arquitectura, revisión de sistemas, patrones, escalabilidad
- **Especializa en**: E-commerce, FinTech, HealthTech, IoT, SaaS, Gaming
- **Integra con**: Todos los agentes de desarrollo

#### [backend-java](./agents/backend-java/)
- **Rol**: Senior Backend Developer especializado en Java Enterprise
- **Usa cuando**: APIs REST, microservicios, seguridad backend, integración de sistemas
- **Stack**: Spring Boot, Quarkus, Jakarta EE, PostgreSQL, OAuth2
- **Integra con**: arquitecto-software, nextjs-expert, data-specialists

#### [nextjs-expert](./agents/nextjs-expert/)
- **Rol**: Senior Frontend Developer especializado en NextJS
- **Usa cuando**: SPAs, SSR/SSG, performance frontend, UI/UX implementation
- **Stack**: NextJS 14+, React 18+, TypeScript, Tailwind CSS, Zustand
- **Integra con**: arquitecto-software, backend-java

### **Agentes Personalizados** (🚧 En desarrollo)
- **devops-specialist**: CI/CD, containerización, cloud deployment
- **mobile-developer**: React Native, Flutter, mobile-first development
- **data-engineer**: ETL, analytics, data pipelines, ML integration

## 🧠 Sistema de Memorias

### **Por Tipo de Proyecto**
- **react-frontend/**: Configuraciones para aplicaciones frontend React
- **nodejs-backend/**: APIs y servicios backend con Node.js
- **python-ml/**: Proyectos de machine learning y data science
- **fullstack-webapp/**: Aplicaciones web completas frontend + backend

### **Por Framework**
- **nextjs/**: Configuraciones específicas para proyectos NextJS
- **spring-boot/**: Templates y configuraciones para Spring Boot
- **django/**: Configuraciones para proyectos Django Python

## 🚀 Uso Rápido

### 1. **Seleccionar Agente**
```bash
# Para arquitectura de software
claude --agent arquitecto-software

# Para desarrollo backend Java
claude --agent backend-java

# Para desarrollo frontend NextJS
claude --agent nextjs-expert
```

### 2. **Aplicar Memoria de Proyecto**
Copia el `CLAUDE.md` apropiado a tu proyecto:
```bash
cp claude-config/memories/project-types/react-frontend/CLAUDE.md ./
```

### 3. **Configurar Settings**
Aplica configuraciones globales según tu contexto:
```bash
cp claude-config/settings/global/claude_desktop_config.json ~/.claude/
```

## 🔄 Ecosistema de Agentes

Los agentes están diseñados para trabajar coordinadamente:

```
    arquitecto-software
           ↕️
    backend-java ↔ nextjs-expert  
           ↕️
    data-specialists
```

### **Flujos de Trabajo Recomendados**

#### **Para nuevos proyectos:**
1. **arquitecto-software**: Diseño inicial de arquitectura
2. **backend-java**: Implementación de APIs y lógica de negocio
3. **nextjs-expert**: Desarrollo de interfaz de usuario

#### **Para revisión técnica:**
1. **arquitecto-software**: Revisión de arquitectura general
2. **Agente específico**: Revisión detallada por área (backend/frontend)

#### **Para modernización:**
1. **arquitecto-software**: Estrategia de migración
2. **backend-java**: Modernización de APIs y servicios
3. **nextjs-expert**: Modernización de frontend

## 📖 Guías de Uso

### **Configuración Inicial**
1. Clona este repositorio en tu directorio de configuraciones Claude
2. Revisa los agentes disponibles y sus especializaciones
3. Selecciona las memorias apropiadas para tus proyectos
4. Configura hooks y settings según tus necesidades

### **Mejores Prácticas**
- **Especialización**: Usa el agente más específico para cada tarea
- **Integración**: Combina agentes para proyectos complejos
- **Memorias**: Mantén CLAUDE.md actualizado en cada proyecto
- **Versionado**: Usa tags para versionar configuraciones estables

### **Personalización**
- Modifica agentes existentes según tus necesidades
- Crea nuevos agentes en `agents/custom/`
- Añade memorias específicas de tu dominio
- Configura hooks personalizados en `settings/hooks/`

## 🔧 Contribución

### **Añadir Nuevos Agentes**
1. Crear directorio en `agents/custom/nombre-agente/`
2. Seguir estructura de agentes existentes
3. Incluir sección de "Integración con Otros Agentes"
4. Documentar en README

### **Expandir Memorias**
1. Crear directorio en `memories/project-types/` o `memories/frameworks/`
2. Incluir `CLAUDE.md` con contexto específico
3. Añadir configuraciones y templates relevantes

### **Mejorar Configuraciones**
1. Testear configuraciones en proyectos reales
2. Documentar casos de uso específicos
3. Mantener compatibilidad con versiones de Claude Code

## 📋 Roadmap

### **Próximas Versiones**
- [ ] **v1.1**: Completar agentes personalizados (devops, mobile, data)
- [ ] **v1.2**: Memorias expandidas por dominio (fintech, healthcare, etc.)
- [ ] **v1.3**: Configuraciones cloud-específicas (AWS, GCP, Azure)
- [ ] **v1.4**: Integración con herramientas de CI/CD

### **Features Planeadas**
- Templates de proyecto completos
- Configuraciones de deployment automatizado
- Integración con IDEs populares
- Métricas de productividad

## 🤝 Compatibilidad

- **Claude Code**: v1.0+
- **Sistemas**: macOS, Linux, Windows
- **Proyectos**: Web, Mobile, Desktop, Cloud, ML

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE) para detalles.

---

**Mantenido por**: [Tu nombre/organización]  
**Última actualización**: Diciembre 2024  
**Versión**: 1.0.0