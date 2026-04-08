---
name: task-breakdown-skill
description: Break down software development projects into granular, low-level tasks organized by user stories. Generate ONLY detailed task lists in markdown format - do not implement the software. Each task should be associated with one or more user stories and include specific implementation details. Use this skill whenever starting new web application projects to create actionable development plans. Output ALL results in Spanish.
---
# Task Breakdown Skill

This skill helps you decompose web application development projects into granular, low-level tasks organized by user stories. The output enables AI agents to work autonomously with minimal human intervention to produce functional software.

## IMPORTANT: Output Language
ALL output must be in Spanish. This includes:
- User stories descriptions
- Task descriptions
- Acceptance criteria
- Any explanatory text
- Section headings

Write all content in Spanish, even if the user's request was in English.

## When to Use This Skill

Use this skill when:
- Starting a new web application project from scratch
- You need a detailed development plan broken down by user stories
- You want granular tasks that can be executed by AI agents with minimal oversight
- You need to track progress through user story completion
- You want to ensure all aspects of development (frontend, backend, database, etc.) are covered

## How This Skill Works

The skill follows this process:
1. Analyze the project requirements to identify core user stories
2. Break each user story into specific, actionable low-level tasks
3. Associate each task with the relevant user story ID
4. Organize tasks by functional areas (frontend, backend, database, etc.)
5. Provide clear acceptance criteria for each task
6. Include technical implementation details where relevant

## Expected Output Format

The skill generates a structured task list in markdown format with:

1. **User Stories Section**: List of user stories with IDs and descriptions
2. **Task Breakdown Section**: For each user story, a list of associated low-level tasks with:
   - Task ID
   - Clear, actionable description
   - Associated user story ID(s)
   - Estimated effort (optional)
   - Dependencies (optional)
   - Acceptance criteria (optional)

## Step-by-Step Process

### 1. Requirements Analysis
First, understand the core functionality needed for the web application by identifying:
- Primary user roles and their goals
- Core features and capabilities
- Data entities and relationships
- Key user interactions

### 2. User Story Identification
Convert requirements into user stories following the format:
"As a [type of user], I want [some goal] so that [some reason]."

Assign each user story a unique ID (e.g., US-001, US-002).

### 3. Task Breakdown
For each user story, identify the specific low-level tasks needed to implement it:
- Frontend tasks (UI components, state management, API integration)
- Backend tasks (API endpoints, business logic, data validation)
- Database tasks (schema design, migrations, queries)
- Infrastructure tasks (deployment configuration, environment setup)
- Testing tasks (unit tests, integration tests, end-to-end tests)

### 4. Task Organization
Organize tasks by:
- User story association
- Functional area (frontend/backend/database/etc.)
- Logical implementation order

### 5. Task Detailing
For each task, provide:
- Clear, actionable description starting with a verb
- Any specific technical details or constraints
- Acceptance criteria for completion

## Examples

### Example Input:
"I want to create a task management web application where users can create, read, update, and delete tasks, mark them as complete, and filter them by status."

### Example Output:
```markdown
# Task Management Application - Development Plan

## User Stories

**US-001**: Como usuario, quiero crear nuevas tareas para registrar las cosas que necesito hacer.
**US-002**: Como usuario, quiero ver mi lista de tareas para ver qué tareas tengo.
**US-003**: Como usuario, quiero actualizar las tareas existentes para modificar los detalles de la tarea.
**US-004**: Como usuario, quiero eliminar tareas para remover tareas completadas o innecesarias.
**US-005**: Como usuario, quiero marcar tareas como completadas para rastrear mi progreso.
**US-006**: Como usuario, quiero filtrar tareas por estado para enfocarme en subconjuntos específicos de mis tareas.

## Task Breakdown

### US-001: Create New Tasks
- **TASK-001**: Diseñar formulario de creación de tareas con campos de título, descripción y fecha de vencimiento
  - Associated Story: US-001
  - Acceptance Criteria: El formulario valida campos requeridos y muestra mensajes de error apropiados
- **TASK-002**: Implementar manejo del formulario de creación de tareas en el frontend
  - Associated Story: US-001
  - Acceptance Criteria: El formulario envía datos al API del backend y muestra mensaje de éxito
- **TASK-003**: Crear endpoint POST /tasks para crear nuevas tareas
  - Associated Story: US-001
  - Acceptance Criteria: El endpoint valida entrada y retorna la tarea creada con ID
- **TASK-004**: Implementar servicio de creación de tareas en el backend
  - Associated Story: US-001
  - Acceptance Criteria: El servicio almacena correctamente la tarea en la base de datos con timestamps correctos
- **TASK-005**: Crear tabla de tareas en la base de datos con campos id, título, descripción, completada, fecha_creación, fecha_actualización
  - Associated Story: US-001
  - Acceptance Criteria: El esquema de tabla soporta todos los atributos de tarea requeridos

### US-002: View Task List
- **TASK-006**: Diseñar componente de UI de lista de tareas mostrando títulos y estado
  - Associated Story: US-002
  - Acceptance Criteria: El componente muestra lista de tareas con indicación visual del estado de completado
- **TASK-007**: Implementar fetching de datos de lista de tareas en frontend
  - Associated Story: US-002
  - Acceptance Criteria: El componente carga y muestra tareas del endpoint GET /tasks
- **TASK-008**: Crear endpoint GET /tasks para recuperar lista de tareas
  - Associated Story: US-002
  - Acceptance Criteria: El endpoint retorna lista paginada de tareas con ordenamiento apropiado
- **TASK-009**: Implementar servicio de recuperación de tareas en el backend
  - Associated Story: US-002
  - Acceptance Criteria: El servicio consulta eficientemente la base de datos y retorna datos de tareas
```

## Best Practices

1. **Atomic Tasks**: Each task should be small enough to be completed in a short time frame (typically 1-4 hours of work)
2. **Clear Acceptance Criteria**: Define exactly what "done" means for each task
3. **Minimal Dependencies**: Try to order tasks so they can be worked on with minimal blocking dependencies
4. **Technical Specificity**: Include relevant technical details (API endpoints, database schema, component names)
5. **Testability**: Ensure tasks can be verified as complete through testing or demonstration
6. **Traceability**: Maintain clear links between tasks and user stories for progress tracking

## Customization Guidelines

You can adapt this skill for different types of web applications by:
- Adjusting the user story format to match your methodology (Scrum, Kanban, etc.)
- Adding or removing task categories based on your tech stack
- Including additional metadata like story points or priority levels
- Adapting the language to match your team's terminology
- Adding security, performance, or accessibility considerations to tasks

## Next Steps

After generating the task list:
1. Review with stakeholders to ensure all requirements are captured
2. Estimate effort for each task if needed for planning
3. Prioritize tasks based on dependencies and value
4. Begin implementation starting with foundational tasks
5. Update the task list as new insights emerge during development