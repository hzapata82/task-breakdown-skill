# Task Breakdown Skill

Skill para OpenCode que descompone proyectos de desarrollo de software en tareas de bajo nivel organizadas por historias de usuario.

## Descripción

Esta skill genera listas de tareas detalladas en formato markdown para el desarrollo de aplicaciones web. Cada tarea está asociada a una o más historias de usuario y incluye criterios de aceptación específicos.

**Usa esta skill cuando:**
- Iniciar un nuevo proyecto de aplicación web desde cero
- Necesitar un plan de desarrollo detallado desglosado por historias de usuario
- Querer tareas granulares que puedan ser ejecutadas por agentes IA con supervisión mínima
- Necesitar rastrear el progreso a través de la completion de historias de usuario

## Características

- Análisis de requisitos para identificar historias de usuario centrales
- Desglose de cada historia de usuario en tareas específicas de bajo nivel
- Asociación de cada tarea con IDs de historias de usuario
- Organización por áreas funcionales (frontend, backend, base de datos, etc.)
- Criterios de aceptación claros para cada tarea
- Detalles de implementación técnica donde es relevante

## Uso

### Con OpenCode:

1. Instala la skill:
```bash
opencode skill install task-breakdown-skill.skill
```

2. Usa la skill describiendo tu proyecto:
```
Quiero crear una plataforma de blog donde usuarios puedan crear cuentas, 
escribir posts, comentar y dar like. Usuarios pueden seguir otros usuarios 
y ver un feed de posts de quienes siguen.
```

### Output

La skill genera un documento markdown con:

1. **Sección de Historias de Usuario**: Lista de historias con IDs y descripciones
2. **Sección de Desglose de Tareas**: Para cada historia, lista de tareas de bajo nivel con:
   - ID de tarea
   - Descripción clara y accionable
   - ID(s) de historia(s) de usuario asociada(s)
   - Esfuerzo estimado (opcional)
   - Dependencias (opcional)
   - Criterios de aceptación (opcional)

### Ejemplo de Output

```markdown
# Blog Platform - Plan de Desarrollo

## Historias de Usuario

**US-001**: Como usuario, quiero crear una cuenta e iniciar sesión para acceder a funciones personalizadas.

## Desglose de Tareas

### US-001: Autenticación de Usuario
- **TASK-001**: Diseñar formulario de registro con campos de nombre de usuario, email y contraseña
  - Historia Asociada: US-001
  - Criterios de Aceptación: El formulario valida formato de email y fuerza de contraseña
- **TASK-002**: Implementar manejo del formulario de registro en frontend
  - Historia Asociada: US-001
  - Criterios de Aceptación: El formulario envía datos al endpoint /api/register
```

## Requisitos

- OpenCode instalado
- Acceso a un modelo de lenguaje compatible

## Idioma

Todo el output se genera en español, incluyendo:
- Descripciones de historias de usuario
- Descripciones de tareas
- Criterios de aceptación
- Cualquier texto explicativo
- Encabezados de secciones

## Instalación

```bash
# Descarga el archivo .skill
opencode skill install task-breakdown-skill.skill
```

## Contribuir

Si encuentras issues o tienes sugerencias, por favor abre un issue en el repositorio.

## Licencia

MIT
