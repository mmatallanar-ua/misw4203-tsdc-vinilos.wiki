# ⚙️ Flujo de Trabajo
 
> Metodología Scrum adaptada para desarrollo de aplicaciones móviles.
 
---
 
## Justificación
 
Se adopta **Scrum** como marco de trabajo principal, adaptado a las restricciones académicas del curso (equipo de cuatro personas, ciclos de dos semanas, entregables iterativos). Scrum permite entregar incrementos verificables cada sprint, gestionar el backlog de manera visual, y ejecutar retrospectivas alineadas con las coevaluaciones del curso. Es además el framework más utilizado en equipos de desarrollo de aplicaciones móviles en la industria.
 
---
 
## Roles del Equipo
 
| Rol | Responsabilidad Principal | Rotación |
|---|---|---|
| **Scrum Master** | Facilita ceremonias, elimina bloqueos y verifica el cumplimiento de los acuerdos del contrato. | Cada sprint |
| **Developer (×4)** | Implementación, pruebas, revisión de pares y documentación técnica de las funcionalidades. | Permanente |
 
---
 
## Estructura del Sprint
 
| Parámetro | Valor |
|---|---|
| Duración del sprint | 2 semanas |
| Inicio | Lunes |
| Cierre | Domingo |
| Herramienta de backlog | GitHub Projects |
| Repositorio | GitHub con Git Flow |
 
---
 
## Herramientas de Gestión
 
| Propósito | Herramienta |
|---|---|
| Gestión del backlog y tareas | GitHub Projects |
| Repositorio de código fuente | GitHub |
| Comunicación asíncrona | Slack / WhatsApp |
| Videollamadas y reuniones | Microsoft Teams |
| Documentación compartida | Microsoft OneDrive / GitHub Wiki |
| Control de versiones | Git + GitHub Flow |
 
---
 
## Proceso de Toma de Decisiones
 
Las decisiones del equipo seguirán el siguiente orden de preferencia:
 
1. **Consenso** — primera opción; se busca acuerdo entre todos antes de avanzar.
2. **Votación simple** — si no hay consenso en 10 min, decide la mayoría (3 de 4).
3. **Escalamiento al docente** — solo en casos de conflicto irresuelto que afecte el proyecto.
 
---
 
## Gestión del Repositorio (Git Flow)
 
| Rama | Propósito | Política |
|---|---|---|
| `main` | Código estable y entregable. | Solo merges revisados y aprobados. |
| `release/x.y.z` | Preparar una nueva versión del sistema para pasarla a producción. | Se crea desde `develop` y al finalizar se hace merge en `main`. |
| `develop` | Base para la creación de nuevas ramas y centralización del código en desarrollo. | Todos los features se integran aquí. |
| `feature/hxxx-descripción` | Desarrollar nuevas funcionalidades asociadas a un requerimiento o historia de usuario (HXXX). | Una rama por historia de usuario. |
| `hotfix/x.y.z` | Corregir errores críticos detectados en producción. | Se crea desde `main` y al finalizar se hace merge en `main` y en `develop`. |
 
- Pull Requests obligatorios con **al menos 1 aprobación** antes de merge a `develop`.
- Validaciones con **GitHub Actions**: se compilará el código y se ejecutarán pruebas unitarias. No se podrá realizar merge del Pull Request si la validación no es exitosa.