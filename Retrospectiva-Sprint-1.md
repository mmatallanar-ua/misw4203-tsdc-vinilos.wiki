# Retrospectiva — Sprint 1

**Fecha:** 27 de abril de 2026  
**Equipo:** Alejandro, Julio, Miguel, Víctor  
**Enfoque del sprint:** Desarrollo de las primeras 4 Historias de Usuario de Vinilos — Sprint 1  

Las HUs trabajadas fueron:

- HU01 - Consultar catálogo de álbumes  
- HU02 - Consultar la información detallada de un álbum  
- HU03 - Consultar el listado de artistas  
- HU04 - Consultar la información detallada de un artista  

---

## Logros del sprint

> ¿Qué entregamos? ¿Qué hitos alcanzamos?

- Implementación funcional de las 4 primeras Historias de Usuario  
- Construcción de las vistas de listado y detalle para álbumes y artistas  
- Integración inicial con servicios backend para consumo de información  
- Validación de flujos principales de navegación entre listados y detalles  
- Organización inicial de componentes y estructura del proyecto  
- Finalización del desarrollo de las HUs en la primera semana del sprint  

---

## ¿Qué salió bien?

> ¿Qué prácticas, decisiones o dinámicas queremos mantener?

- Buena comunicación entre los integrantes del equipo  
- Desarrollo temprano de las HUs, lo que permitió recibir feedback oportuno del tutor  
- Capacidad de reacción del equipo para ajustar y corregir en la segunda semana del sprint  
- Colaboración activa para resolver bloqueos técnicos  
- Reutilización de componentes y lógica en diferentes pantallas  

---

## ¿Qué podemos mejorar?

> ¿Qué nos frenó o generó fricción? ¿Qué haríamos distinto?

- Uso de una IP pública dinámica para el backend generó retrabajos constantes  
- Se requería actualizar el apuntamiento hacia la nueva IP y reconstruir la aplicación cada vez que cambiaba  
- Falta de un endpoint estable desde el inicio (DNS)  
- Dependencia de configuraciones manuales para mantener la conectividad  
- Falta de estandarización inicial en la forma de consumir servicios  

---

## Bloqueos e impedimentos

> ¿Qué obstáculos encontramos que no pudimos resolver solos?

- El backend estaba desplegado en un servidor con IP pública dinámica, lo que provocaba cambios constantes en la dirección del servicio  
- Cada cambio de IP obligaba a reconfigurar el consumo del servicio y reconstruir la aplicación  
- Impacto en la continuidad de las pruebas y validaciones debido a la inestabilidad del endpoint  

---

## Acciones concretas

> Compromisos del equipo para el próximo sprint. Cada acción debe tener responsable.

| Acción | Responsable | Fecha límite |
|--------|-------------|--------------|
| Implementar un DNS para contar con un endpoint estable del backend | Víctor | Sprint 2 |
| Estandarizar la forma de consumo de APIs en el proyecto | Víctor | Sprint 2 |
| Validar disponibilidad de servicios antes de iniciar desarrollo de HUs | Julio | Sprint 2 |
| Estandarizar componentes visuales para evitar retrabajos | Alejandro | Sprint 2 |
| Definir escenarios de prueba funcional y de desempeño | Miguel | Sprint 2 |

---