# Claude Code - Guía de Memoria y Agentes

Guía completa para maximizar la productividad con Claude Code usando memoria inteligente y agentes especializados. Este repositorio incluye configuraciones, ejemplos prácticos y mejores prácticas.

## 🎯 Propósito

Esta guía te ayudará a dominar las funcionalidades avanzadas de Claude Code: sistema de memoria para contexto persistente y agentes especializados para tareas específicas. Aumenta tu productividad hasta 10x con configuraciones optimizadas.

## 📁 Estructura del Repositorio

```
claude-config/
├── agents/                     # 🤖 Agentes especializados listos para usar
│   ├── arquitecto-software/    # Diseño y revisión de arquitecturas
│   ├── backend-java/           # Desarrollo backend Java enterprise
│   ├── nextjs-expert/          # Desarrollo frontend con NextJS
│   ├── general-purpose/        # Agente multipropósito para tareas generales
│   └── custom/                 # Agentes personalizados adicionales
├── memories/                   # 🧠 Memorias contextuales por proyecto
│   ├── project-types/          # Memorias por tipo de proyecto
│   └── frameworks/             # Memorias específicas por framework
├── templates/                  # 📋 Templates y ejemplos
│   └── CLAUDE.md.examples/     # Ejemplos de archivos CLAUDE.md
└── docs/                       # 📖 Guías y documentación
    ├── memory-advanced-tips.md
    └── agents-best-practices.md
```

## 🧠 Sistema de Memoria de Claude Code

La memoria de Claude Code es tu **ventaja competitiva**. Permite que Claude mantenga contexto sobre tu proyecto, estilo de código y preferencias entre sesiones.

### **Tipos de Memoria**

Claude Code soporta **3 tipos** de memoria:

#### 1. **Memoria de Proyecto** (`./CLAUDE.md`) 🎯
- **Qué es**: Instrucciones compartidas para todo el equipo
- **Dónde**: En la raíz de tu proyecto
- **Propósito**: Contexto del proyecto, convenciones, arquitectura

#### 2. **Memoria de Usuario** (`~/.claude/CLAUDE.md`) 👤  
- **Qué es**: Preferencias personales que aplican a todos tus proyectos
- **Dónde**: En tu directorio home
- **Propósito**: Estilo de código personal, herramientas favoritas, atajos

#### 3. **Memoria Local** (`./CLAUDE.local.md`) 🚫
- **Estado**: Obsoleta (no usar)
- **Reemplazada por**: Las dos opciones anteriores

### 🚀 **Tips Avanzados de Memoria**

#### **1. Importación de Archivos** 📂
Puedes importar archivos adicionales usando la sintaxis `@path/to/file`:

```markdown
# En tu CLAUDE.md
@docs/api-conventions.md
@docs/database-schema.md
@team-guidelines/coding-standards.md
```

#### **2. Búsqueda Recursiva** 🔍
Claude Code busca archivos CLAUDE.md **recursivamente** hacia arriba en el árbol de directorios. Esto significa:
- Si estás en `/proyecto/frontend/src/`, buscará CLAUDE.md en cada nivel hasta encontrar uno
- Útil para proyectos con múltiples módulos o microservicios

#### **3. Adición Rápida de Memorias** ⚡
Inicia cualquier entrada con `#` para agregar rápidamente memorias:
```bash
claude # "Usar siempre TypeScript strict mode"
```

#### **4. Comando /memory** 📝
Edita directamente archivos de memoria:
```bash
/memory  # Edita CLAUDE.md del proyecto
/memory --user  # Edita tu CLAUDE.md personal
```

### 📋 **Mejores Prácticas para Memoria**

#### **✅ Sé Específico**
```markdown
❌ "Usar buenas prácticas"
✅ "Usar ESLint config @company/react con reglas:
   - no-unused-vars: error
   - prefer-const: warn
   - max-line-length: 100"
```

#### **✅ Usa Markdown Estructurado**
```markdown
## Arquitectura del Proyecto
### Backend
- Framework: NestJS con TypeORM
- Base de datos: PostgreSQL 14+
- Autenticación: JWT + Refresh tokens

### Frontend  
- Framework: Next.js 14 con App Router
- Estado: Zustand para estado global
- Estilos: Tailwind CSS + shadcn/ui
```

#### **✅ Revisa y Actualiza Periódicamente**
- Revisa tu memoria mensualmente
- Elimina información obsoleta
- Actualiza versiones de dependencias
- Añade nuevas convenciones del equipo

## 🤖 Sistema de Sub-Agentes

Los **sub-agentes** son tu equipo de especialistas virtuales. Cada uno tiene expertise específico y puede manejar tareas complejas de manera autónoma.

### **¿Por Qué Usar Sub-Agentes?**

- **🎯 Especialización**: Cada agente es experto en su dominio
- **🧠 Contexto Separado**: No contamina la conversación principal
- **⚡ Eficiencia**: Herramientas específicas para cada tarea
- **🔒 Seguridad**: Acceso limitado a herramientas por agente

### **Creación de Sub-Agentes**

#### **Comando Básico**
```bash
/agents  # Lista agentes disponibles
/agents create codigo-reviewer  # Crea nuevo agente
```

#### **Configuración de Agente**
```markdown
---
name: codigo-reviewer
description: Especialista en revisión de código y refactoring
model: sonnet
color: blue
tools: ["Read", "Grep", "Edit"]
---

# System Prompt del Agente
Eres un senior code reviewer especializado en:
- Identificar code smells y antipatrones
- Sugerir mejoras de performance
- Verificar estándares de seguridad
- Proponer refactoring cuando sea necesario
```

### **Agentes Incluidos en este Repositorio**

#### **🎯 [general-purpose](./claude-config/agents/general-purpose/)**
- **Rol**: Coordinador central y desarrollador polivalente
- **Cuándo usar**: Análisis inicial, coordinación entre especialistas
- **Fortalezas**: Adaptabilidad, debugging, investigación técnica

#### **🏗️ [arquitecto-software](./claude-config/agents/arquitecto-software/)**  
- **Rol**: Arquitecto Senior especializado en sistemas escalables
- **Cuándo usar**: Diseño de arquitectura, revisión de patrones, escalabilidad
- **Dominios**: E-commerce, FinTech, HealthTech, IoT, SaaS

#### **☕ [backend-java](./claude-config/agents/backend-java/)**
- **Rol**: Backend Developer Java Enterprise
- **Cuándo usar**: APIs REST, microservicios, integración de sistemas
- **Stack**: Spring Boot, Quarkus, Jakarta EE, PostgreSQL

#### **⚛️ [nextjs-expert](./claude-config/agents/nextjs-expert/)**
- **Rol**: Frontend Developer NextJS especializado
- **Cuándo usar**: SPAs, SSR/SSG, optimización frontend
- **Stack**: Next.js 14+, React 18+, TypeScript, Tailwind CSS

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
# Para tareas generales y coordinación
claude --agent general-purpose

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
    general-purpose (coordinador)
           ↕️
    arquitecto-software
           ↕️
    backend-java ↔ nextjs-expert  
           ↕️
    data-specialists
```

### **Flujos de Trabajo Recomendados**

#### **Para nuevos proyectos:**
1. **general-purpose**: Análisis inicial y coordinación
2. **arquitecto-software**: Diseño inicial de arquitectura
3. **backend-java**: Implementación de APIs y lógica de negocio
4. **nextjs-expert**: Desarrollo de interfaz de usuario

#### **Para debugging y troubleshooting:**
1. **general-purpose**: Análisis del problema y triage
2. **Agente específico**: Solución detallada por área (backend/frontend)

#### **Para revisión técnica:**
1. **general-purpose**: Coordinación y preparación de contexto
2. **arquitecto-software**: Revisión de arquitectura general
3. **Agente específico**: Revisión detallada por área

## 📖 Guías de Uso

### **Configuración Inicial**
1. Clona este repositorio en tu directorio de configuraciones Claude
2. Revisa los agentes disponibles y sus especializaciones
3. Selecciona las memorias apropiadas para tus proyectos
4. Configura hooks y settings según tus necesidades

### **Mejores Prácticas**
- **Especialización**: Usa el agente más específico para cada tarea
- **Coordinación**: Usa general-purpose como punto de entrada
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

## 📊 Estado del Proyecto

**Versión**: 1.0.0  
**Última actualización**: Agosto 2025  
**Commits recientes**:
- ✅ Actualización de prompts base y memorias
- ✅ Generación de agentes personalizados
- ✅ Agente de propósitos generales implementado
- ✅ Agentes especializados (arquitecto, backend-java, nextjs-expert)

---

**Mantenido por**: Desarrollador de herramientas Claude Code  
**Contacto**: Para contribuciones y mejoras, crear issues en el repositorio