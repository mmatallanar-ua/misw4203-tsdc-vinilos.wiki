# 📋 Contrato de Equipo — Proyecto de Curso

> Documento elaborado en la Semana 1. Sujeto a revisión al cierre de cada sprint en la Retrospectiva.

---

## ✅ 1. Cinco Acuerdos de Equipo

### Acuerdo 1 — Puntualidad y Asistencia

Todos los miembros del equipo se conectarán a las reuniones **5 minutos antes** de la hora acordada. En caso de no poder asistir, el integrante notificará al canal oficial con **mínimo 2 horas de anticipación**, justificando su ausencia. Las ausencias reiteradas e injustificadas (más de 2 en el ciclo) serán informadas al docente del curso.

> **Responsables:** Todos los integrantes. Seguimiento a cargo del Scrum Master rotativo.

---

### Acuerdo 2 — Comunicación Oportuna y Transparente

Cualquier bloqueo técnico, duda o retraso debe comunicarse al grupo **dentro de las 24 horas** siguientes de haberse identificado, sin esperar a la reunión semanal. El canal oficial de comunicación asíncrona será **WhatsApp/Slack** y el de comunicación sincrónica será **Google Meet**. El silencio no es una respuesta válida ante un requerimiento del equipo.

> **Responsables:** Cada integrante, de manera individual, frente a sus propias tareas asignadas.

---

### Acuerdo 3 — Calidad del Trabajo Entregado

Ninguna tarea se considera "terminada" hasta que haya sido revisada por al menos **un compañero diferente al autor** (revisión de pares). Los entregables individuales deben cargarse al repositorio con **mínimo 24 horas de anticipación** a la fecha límite para permitir revisión e integración. No se aceptarán contribuciones en la última hora antes del cierre.

> **Responsables:** El autor de la tarea y el par revisor asignado en cada sprint.

---

### Acuerdo 4 — Distribución Equitativa del Trabajo

La carga de trabajo se distribuirá de manera equitativa y será acordada en la reunión de planeación de cada sprint. Si un integrante percibe que la distribución es inequitativa o que no puede cumplir con lo asignado, lo manifestará en esa misma reunión o en el Daily asincrónico del miércoles. Ningún integrante puede monopolizar decisiones técnicas clave sin consenso del equipo.

> **Responsables:** Todos los integrantes. El Scrum Master vela por el balance de la carga en cada planning.

---

### Acuerdo 5 — Ética, Respeto e Integridad Académica

Todo el trabajo entregado debe ser **original y de autoría del equipo**. No se permitirá el uso de código, texto o artefactos de terceros sin la debida referenciación. En las interacciones prevalecerán el respeto y la escucha activa; los desacuerdos técnicos se resolverán con argumentos y, de no llegarse a consenso en 10 minutos, se decidirá por **votación de mayoría simple (3 de 4)**. Las decisiones tomadas en equipo son vinculantes para todos.

> **Responsables:** Todos los integrantes de manera individual y colectiva.

---

## ⚙️ 2. Metodología de Trabajo: Scrum Adaptado para Desarrollo Móvil

### 2.1 Justificación

Se adopta **Scrum** como marco de trabajo principal, adaptado a las restricciones académicas del curso (equipo de cuatro personas, ciclos semanales, entregables iterativos). Scrum permite entregar incrementos verificables cada semana, gestionar el backlog de manera visual, y ejecutar retrospectivas alineadas con las coevaluaciones del curso. Es además el framework más utilizado en equipos de desarrollo de aplicaciones móviles en la industria.

---

### 2.2 Roles del Equipo

| Rol | Responsabilidad Principal | Rotación |
|---|---|---|
| **Product Owner** | Prioriza el backlog y asegura alineación con los requerimientos del curso. | Cada 2 sprints |
| **Scrum Master** | Facilita ceremonias, elimina bloqueos y verifica el cumplimiento de los acuerdos. | Cada 2 sprints |
| **Developer (×2)** | Implementación, pruebas, revisión de pares y documentación técnica. | Permanente |

---

### 2.3 Estructura del Sprint

| Parámetro | Valor |
|---|---|
| Duración del sprint | 1 semana (alineado con las iteraciones del curso) |
| Inicio | Lunes |
| Cierre | Domingo |
| Herramienta de backlog | GitHub Projects |
| Repositorio | GitHub con Git Flow simplificado |

---

### 2.4 Ceremonias Scrum

| Ceremonia | Día y Hora | Duración | Medio | Descripción |
|---|---|---|---|---|
| **Sprint Planning** ⭐ | Lunes — `[19:00]` *(franja obligatoria del curso)* | 60 min | Google Meet | Planificación semanal, asignación de tareas y definición de criterios de aceptación. |
| **Daily Standup** *(asincrónico)* | Miércoles — antes de las 10 PM | 5 min c/u | WhatsApp/Slack | Cada integrante responde: ¿Qué hice? ¿Qué haré? ¿Hay bloqueos? |
| **Sprint Review** | Domingo — `[11:00]` | 30 min | Google Meet | Demostración del incremento y verificación de criterios de aceptación. |
| **Retrospectiva** | Domingo — tras el Review | 20 min | Google Meet | ¿Qué salió bien? ¿Qué mejorar? Revisión del contrato si es necesario. |

> ⭐ La reunión del lunes cumple el **requisito obligatorio del curso** (mínimo 1 hora). El horario exacto se define en la primera semana.

---

### 2.5 Herramientas de Gestión

| Propósito | Herramienta |
|---|---|
| Gestión del backlog y tareas | GitHub Projects |
| Repositorio de código fuente | GitHub |
| Comunicación asíncrona | WhatsApp / Slack |
| Videollamadas y reuniones | Google Meet |
| Documentación compartida | Google Drive / GitHub Wiki |
| Control de versiones | Git + GitHub Flow |

---

### 2.6 Proceso de Toma de Decisiones

1. **Consenso** — primera opción; se busca acuerdo entre todos antes de avanzar.
2. **Votación simple** — si no hay consenso en 10 min, decide la mayoría (3 de 4).
3. **Escalamiento al docente** — solo en casos de conflicto irresuelto que afecte el proyecto.

---

### 2.7 Gestión del Repositorio (Git Flow Simplificado)

| Rama | Propósito | Política |
|---|---|---|
| `main` | Código estable y entregable | Solo merges revisados y aprobados |
| `develop` | Rama de integración continua | Todos los features se integran aquí |
| `feature/nombre` | Desarrollo de funcionalidades | Una rama por historia de usuario / tarea |

- Pull Requests obligatorios con **al menos 1 aprobación** antes de merge a `develop`.
- Commits en inglés y descriptivos: `feat: add login screen validation`

---

## ✍️ 3. Firmas

| Nombre | Fecha |
|---|---|
| [Alejandro Ortiz Perdomo] | [29/03/2026] |
| [Victor Cruz] | [29/03/2026] |
| [Julio Rodriguez] | [29/03/2026] |
| [Miguel Matallana] | [29/03/2026] |