# Estrategia de Pruebas

## 1. Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación
Vinilos

### 1.2. Versión
1.0

### 1.3. Descripción
Vinilos es una aplicación móvil Android para la consulta de un catálogo de música en vinilo. Permite explorar álbumes con información de género musical, sello discográfico, pistas y comentarios, así como artistas —músicos solistas y bandas— con sus biografías, álbumes asociados y premios obtenidos. La estrategia de pruebas se centrará en las funcionalidades de la interfaz gráfica (GUI), verificando la correcta interacción del usuario con las pantallas principales de la aplicación.

### 1.4. Funcionalidades Core

| Funcionalidad | Descripción |
|---|---|
| **Listado de Álbumes** | Permite consultar el catálogo completo de álbumes disponibles. Muestra tarjetas con imagen, nombre y artista de cada álbum. Soporta estados de carga, error y lista vacía. |
| **Detalle de Álbum** | Permite visualizar la información completa de un álbum seleccionado: género, fecha de lanzamiento, sello discográfico, lista de intérpretes (performers), pistas (tracks) y comentarios asociados. |
| **Listado de Artistas** | Permite consultar el catálogo de artistas/músicos registrados. Muestra tarjetas con imagen y nombre de cada artista. Soporta estados de carga, error y lista vacía. |
| **Detalle de Artista** | Permite visualizar la información completa de un artista seleccionado: biografía, álbumes asociados y premios/reconocimientos obtenidos. |

### 1.5. Diagrama de Componentes

> <img width="778" height="442" alt="image" src="https://github.com/user-attachments/assets/7bf78a65-ef96-4bc7-a5fa-2bfe71034070" />

### 1.6. Diagrama de Contexto

> <img width="830" height="773" alt="image" src="https://github.com/user-attachments/assets/8c66ea35-42c8-4e94-a7d6-8d2588c498df" />

### 1.7. Diagrama de clases

> <img width="1318" height="1880" alt="image" src="https://github.com/user-attachments/assets/44396e98-e937-4efd-9a1e-8fe039ac39aa" />

### 1.8. Diagrama de paquetes
> <img width="1569" height="1227" alt="image" src="https://github.com/user-attachments/assets/d91bc0d0-fd60-40b7-bee4-fa740abb48d3" />

### 1.8. Modelo de GUI

> [Aquí se puede visualizar el modelo GUI](https://github.com/mmatallanar-ua/misw4203-tsdc-vinilos/wiki/Dise%C3%B1o-de-UX-UI)

---

## 2. Contexto de la Estrategia de Pruebas

### 2.1. Objetivos

| ID | Objetivo |
|---|---|
| **OBJ-01** | Validar que el 100% de las funcionalidades core (listado y detalle de álbumes, listado y detalle de artistas) operen correctamente, registrando al menos un caso de prueba por funcionalidad. |
| **OBJ-02** | Detectar y documentar al menos el 90% de los defectos funcionales y visuales encontrados en la GUI durante la semana de pruebas, clasificándolos por severidad. |
| **OBJ-03** | Diseñar e implementar escenarios de prueba automatizados con Espresso/Compose Testing cubriendo los flujos principales de interacción del usuario. |
| **OBJ-04** | Validar los flujos completos de navegación del usuario (por ejemplo: listado de álbumes → detalle de álbum, listado de artistas → detalle de artista), asegurando la correcta secuencia y coherencia funcional. |
| **OBJ-05** | Ejecutar pruebas unitarias sobre ViewModels, repositorios y casos de uso para garantizar la correcta lógica de negocio de la aplicación. |

### 2.2. Duración de la Iteración de Pruebas

- **Duración Total:** 1 semana
- **Fecha inicio iteración:** Por definir
- **Fecha fin iteración:** Por definir
- **Jornada laboral:** 8 horas diarias por ingeniero
- **Equipo:** Grupo 3

### 2.3. Presupuesto de Pruebas

El presupuesto total estimado para la estrategia de pruebas es de **8 USD**, correspondiente al despliegue del backend en AWS durante la semana de pruebas.

#### 2.3.1. Recursos Humanos

El equipo Grupo 3 está conformado por ingenieros con conocimientos en desarrollo Android, Kotlin y automatización de pruebas con JUnit, MockK y Espresso/Compose Testing. Los integrantes cuentan con formación en ingeniería de sistemas o carreras afines y experiencia práctica en el stack tecnológico del proyecto.

#### 2.3.2. Recursos Computacionales

Se utilizarán los equipos ya disponibles por los integrantes del equipo (sin costo adicional):

**Computadores de desarrollo:**
- PC HP — 16 GB RAM, AMD Ryzen 7000
- Apple MacBook Pro (M3) — 36 GB RAM
- Apple Mac Pro (M3) — 18 GB RAM
- Apple MacBook Pro (M4 Pro) — 24 GB RAM
- 8 PCs Mac Pro

**Dispositivos físicos para pruebas:**
- Samsung Galaxy S22 Ultra — 12 GB RAM (Android)
- Xiaomi Poco X7 (Android)
- Oppo A79 — 8+4 GB RAM, 256 GB almacenamiento (Android)

#### 2.3.3. Recursos Económicos

| Recurso | Proveedor | Uso | Costo Estimado (USD) | Descripción |
|---|---|---|---|---|
| CI/CD Pipeline | GitHub Actions | Durante toda la semana | 0 | Ejecución automatizada de pruebas en cada push (plan gratuito) |
| Gestión de Proyecto | Jira / GitHub Issues | Durante toda la semana | 0 | Gestión de casos de prueba e incidencias (plan gratuito) |
| Almacenamiento de reportes | Google Drive / GitHub | Durante toda la semana | 0 | Almacenamiento de capturas, logs y reportes de pruebas |
| Servidor backend | AWS EC2 t3.small + RDS t3.micro | Durante toda la semana | 8 | Despliegue del backend NestJS + PostgreSQL para pruebas sobre entorno real |
| **Total** | | | **8** | |

### 2.4. TNT (Técnicas, Niveles y Tipos) de Pruebas

| ID | Nivel | Tipo | Técnicas | Técnicas de Diseño | Objetivo |
|---|---|---|---|---|---|
| OBJ-01 | Sistema | Funcional, caja negra | Automatización con Espresso / Compose Testing | Page Object Model (POM), partición de equivalencia, valores límite | Validar cada funcionalidad core mediante casos de prueba automatizados sobre la GUI. |
| OBJ-02 | Sistema | Funcional, exploratoria | Ejecución manual y automatizada | Exploración guiada, checklist de pantallas | Identificar y documentar defectos funcionales y visuales en la interfaz. |
| OBJ-03 | Sistema | Funcional, integración | Automatización con Espresso / Compose Testing | Flujos de usuario, escenarios de navegación | Validar la navegación entre pantallas y la integración entre componentes (lista → detalle). |
| OBJ-04 | Sistema | Funcional, caja negra | Automatización con Espresso / Compose Testing | Flujos completos de usuario | Validar los flujos completos de interacción: listado → selección → detalle, con correcta carga de datos. |
| OBJ-05 | Unidad | Funcional, caja blanca | JUnit 4 + MockK + Turbine | Pruebas unitarias de ViewModels, repositorios y casos de uso | Asegurar la correcta lógica de negocio y manejo de estados (loading, success, error) en cada capa. |

### 2.5. Distribución de Esfuerzo

Se aplicará un enfoque de pirámide de automatización: base sólida de pruebas unitarias, complementada con pruebas de integración y pruebas de UI automatizadas para los flujos críticos.

| Actividad | Tipo de Prueba | Días | Descripción |
|---|---|---|---|
| Planeación y diseño de casos | Planeación | 1 | Definición de alcance, escenarios y datos de prueba |
| Pruebas unitarias (ViewModels, repositorios, use cases) | Unitaria / Caja blanca | 2-3 | Ejecución y revisión de pruebas unitarias existentes; nuevos casos si aplica |
| Pruebas de UI automatizadas (Listado y Detalle de Álbumes) | Funcional / Caja negra | 2-4 | Automatización con Espresso / Compose Testing |
| Pruebas de UI automatizadas (Listado y Detalle de Artistas) | Funcional / Caja negra | 2-4 | Automatización con Espresso / Compose Testing |
| Pruebas de integración y flujos de navegación | Funcional / Integración | 3-5 | Validación de flujos lista → detalle |
| Pruebas exploratorias manuales | Exploratoria | 4-5 | Revisión visual, estados de error, edge cases |
| Consolidación de resultados y reportes | Cierre / Documentación | 6-7 | Análisis de métricas, registro de defectos, recomendaciones |

### 2.5.1. Asignación Detallada por Ingeniero (Sprint de 1 Semana)

**Equipo:** 4 Ingenieros — 1 funcionalidad core por ingeniero

| Ingeniero | Tarea Específica | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Ing. 1** | Planeación y diseño de casos (Listado Álbumes) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Listado Álbumes) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Listado Álbumes) | | | ■ | ■ | | | |
| | Pruebas exploratorias (Listado Álbumes) | | | | ■ | ■ | | |
| | Consolidación y reporte | | | | | | ■ | ■ |
| **Ing. 2** | Planeación y diseño de casos (Detalle Álbum) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Detalle Álbum) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Detalle Álbum) | | | ■ | ■ | | | |
| | Pruebas integración (Listado → Detalle Álbum) | | | | ■ | ■ | | |
| | Consolidación y reporte | | | | | | ■ | ■ |
| **Ing. 3** | Planeación y diseño de casos (Listado Artistas) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Listado Artistas) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Listado Artistas) | | | ■ | ■ | | | |
| | Pruebas exploratorias (Listado Artistas) | | | | ■ | ■ | | |
| | Consolidación y reporte | | | | | | ■ | ■ |
| **Ing. 4** | Planeación y diseño de casos (Detalle Artista) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Detalle Artista) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Detalle Artista) | | | ■ | ■ | | | |
| | Pruebas integración (Listado → Detalle Artista) | | | | ■ | ■ | | |
| | Consolidación y reporte | | | | | | ■ | ■ |

### 2.6. Herramientas y Tecnologías

| Categoría | Herramienta | Versión | Uso |
|---|---|---|---|
| Pruebas Unitarias | JUnit 4 | 4.13.x | Framework base de pruebas unitarias |
| Mocking | MockK | Latest | Mocking de dependencias en pruebas unitarias |
| Testing de Flows | Turbine | Latest | Verificación de StateFlow en ViewModels |
| Pruebas de UI | Espresso / Compose Testing | Latest | Pruebas instrumentadas de la interfaz gráfica |
| Inyección de Dependencias | Hilt (Test) | Latest | Configuración del grafo de DI en pruebas |
| CI/CD | GitHub Actions | — | Ejecución automatizada del pipeline de pruebas |
| Gestión de Proyecto | Jira / GitHub Issues | Cloud | Gestión de casos de prueba e incidencias |
| Control de Versiones | Git | Latest | Control de código y scripts de prueba |
| IDE | Android Studio | Latest | Desarrollo y ejecución local de pruebas |

---

## 3. Fases del Proyecto

### Fase 1: Planeación (Día 1)
- Definición del alcance y objetivos de la semana.
- Revisión y ajuste de entornos de prueba (emuladores, dispositivos físicos).
- Asignación de responsabilidades por funcionalidad.
- Definición de datos de prueba (datos mock del API).

### Fase 2: Ejecución de Pruebas Unitarias (Días 2–3)
- Revisión y ejecución de pruebas unitarias existentes (ViewModels, repositorios, casos de uso).
- Identificación de casos no cubiertos y creación de pruebas adicionales si aplica.
- Registro de resultados en herramienta de gestión.

### Fase 3: Ejecución de Pruebas de UI e Integración (Días 2–5)
- Automatización y ejecución de pruebas de interfaz para Listado de Álbumes y Listado de Artistas.
- Automatización y ejecución de pruebas de interfaz para Detalle de Álbum y Detalle de Artista.
- Validación de flujos de navegación completos (lista → detalle).
- Registro y seguimiento de defectos encontrados.

### Fase 4: Pruebas Exploratorias (Días 4–5)
- Revisión manual de la interfaz gráfica en distintos tamaños de pantalla.
- Validación de estados especiales: carga, error de red, lista vacía.
- Documentación de hallazgos visuales y funcionales.

### Fase 5: Consolidación (Días 6–7)
- Análisis de resultados y métricas.
- Generación de reporte de defectos clasificado por severidad.
- Documentación de recomendaciones.
- Reporte final consolidado.

### 3.1. Criterios de Éxito

- **Cobertura de Funcionalidades:** 100% de las funcionalidades core con al menos un caso de prueba ejecutado.
- **Detección de Defectos:** Al menos el 90% de los defectos funcionales y visuales documentados y clasificados.
- **Automatización:** Escenarios de UI automatizados para los 4 flujos principales (listado álbumes, detalle álbum, listado artistas, detalle artista).
- **Pruebas Unitarias:** 100% de los tests unitarios existentes pasando sin errores.
- **Navegación:** Todos los flujos de navegación lista → detalle validados correctamente.

### 3.2. Gestión de Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Inestabilidad del API backend durante las pruebas | Media | Alto | Uso de datos mock en pruebas unitarias y de UI; servidor local en `localhost` |
| Fallas en emuladores de Android Studio | Media | Medio | Pruebas en dispositivos físicos como alternativa |
| Tiempo insuficiente para cubrir todos los casos | Media | Medio | Priorización de flujos críticos (happy path) en los primeros días |
| Incompatibilidades de versión entre librerías de prueba | Baja | Medio | Revisión de dependencias en `build.gradle.kts` al inicio; pruebas piloto en el día 1 |
| Cambios en el código fuente durante la semana de pruebas | Baja | Alto | Fijar rama de pruebas; coordinar con el equipo para no hacer merges durante la ejecución |

---

## 4. Métricas y Reportes

### 4.1. Métricas a Recolectar

- Número de casos de prueba diseñados y ejecutados.
- Tasa de éxito/fallo de pruebas (unitarias y de UI).
- Número de defectos encontrados clasificados por severidad (crítico, alto, medio, bajo).
- Cobertura de funcionalidades (% de funcionalidades con al menos un caso ejecutado).
- Tiempo de ejecución del pipeline de pruebas.
- Tasa de automatización vs. pruebas manuales.

### 4.2. Reportes a Generar

- Reporte diario de avance (estado de casos ejecutados y defectos registrados).
- Reporte de cobertura de pruebas unitarias.
- Reporte de defectos con severidad, descripción y evidencia (capturas de pantalla).
- Reporte final consolidado con métricas, hallazgos y recomendaciones.

---

## 5. Conclusión

Esta estrategia de pruebas para Vinilos v1.0 cubre las funcionalidades core de la aplicación: listado y detalle de álbumes, y listado y detalle de artistas. Con un enfoque de pirámide de automatización, el equipo Grupo 3 garantizará una cobertura completa en una semana de trabajo, combinando pruebas unitarias sobre la lógica de negocio (ViewModels, repositorios, casos de uso) con pruebas de UI automatizadas sobre los flujos principales, complementadas con pruebas exploratorias manuales para identificar defectos visuales y de usabilidad.
