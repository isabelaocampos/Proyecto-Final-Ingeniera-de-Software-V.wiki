# Metodología de Desarrollo Ágil (Scrum-ban)

## 1. Enfoque Metodológico
Para el desarrollo del proyecto *Ecommerce Microservices*, el equipo ha adoptado una metodología híbrida **Scrum-ban**. Este enfoque combina la estructura iterativa y temporal de **Scrum** (Sprints, Roles, Incrementos) con la flexibilidad y gestión visual del flujo de trabajo de **Kanban**.

**Justificación:**
* **Equipo Reducido:** Al ser un equipo de dos personas, la burocracia completa de Scrum es innecesaria. Kanban nos permite un flujo continuo ("Continuous Flow").
* **Entregas Incrementales:** Necesitamos cumplir con hitos académicos específicos (Iteraciones), por lo que mantenemos el concepto de Sprint.
* **Roles Especializados:** La división de tareas entre "Infraestructura/Integración" y "Calidad/Código" requiere una gestión visual clara de dependencias.

---

## 2. Herramientas de Gestión
Para garantizar la trazabilidad y organización, utilizamos las siguientes herramientas:

* [cite_start]**Gestión de Proyecto:** [GitHub Projects (Tablero Kanban)](https://github.com/features/issues)[cite: 10].
* **Control de Versiones:** Git + GitHub (GitFlow).
* **Comunicación Síncrona/Asíncrona:** Discord y WhatsApp para Daily Stand-ups y resolución de bloqueos.

---

## 3. Definición de Roles

Aunque el equipo es pequeño, hemos definido responsabilidades claras para cubrir todas las áreas del ciclo de vida del software (SDLC):

| Rol Ágil | Rol Técnico | Responsabilidades Principales |
| :--- | :--- | :--- |
| **Product Owner / QA Lead** | Code Guardian | Definición de Historias de Usuario, Criterios de Aceptación, Estrategia de Pruebas (Unit/E2E/Load), Documentación Técnica y FinOps. |
| **Scrum Master / Tech Lead** | Integrator & DevOps | Gestión del tablero, eliminación de impedimentos técnicos, Configuración de Infraestructura Cloud (Azure/Terraform) y Despliegues. |

---

## 4. Planificación de Iteraciones (Sprints)

Cumpliendo con los requisitos del proyecto, el desarrollo se ha dividido en iteraciones de ciclo corto para asegurar feedback temprano ("Fail Fast").

### Sprint 1: Optimización y Estabilización (Iteración 1)
* **Objetivo:** Lograr un entorno de desarrollo local estable que funcione bajo restricciones de hardware (8GB - 16GB RAM).
* **Entregables Clave:**
    * Refactorización de Dockerfiles (Alpine Linux).
    * Configuración de Base de Datos en Memoria (H2).
    * Configuración de Config Server en modo Native (Offline).
* **Estado:** ✅ Completado.

### Sprint 2: Infraestructura Cloud, Calidad y CI/CD (Iteración 2)
* **Objetivo:** Automatizar el ciclo de entrega y desplegar la arquitectura en la nube con altos estándares de calidad.
* **Entregables Clave:**
    * Infraestructura como Código (Terraform) en Azure.
    * Pipelines de CI/CD (GitHub Actions).
    * Pruebas Automatizadas (Unitarias, E2E, Seguridad y Carga).
* **Estado:** 🔄 En Progreso.

---

## 5. Artefactos del Proceso

### A. Historias de Usuario
Todas las tareas en el **Backlog** siguen el formato estándar para asegurar que aporten valor:
> *"Como **[Rol]**, quiero **[Funcionalidad/Mejora]**, para **[Beneficio/Valor]**."*

### B. Definition of Done (DoD) - Criterios de Aceptación
Para que una tarjeta se mueva a la columna **"Done"**, debe cumplir estrictamente con:
1.  ✅ **Código:** Compila sin errores y sigue los estándares del proyecto.
2.  ✅ **Pruebas:** Los tests unitarios e integrales asociados pasan exitosamente (Verde en CI).
3.  ✅ **Calidad:** Cobertura de código aceptable (mínimo definido en SonarQube/JaCoCo) y sin vulnerabilidades críticas (Trivy/OWASP).
4.  ✅ **Revisión:** Pull Request aprobado por el par (Code Review).
5.  ✅ **Documentación:** README o Wiki actualizados si hubo cambios de arquitectura.

---

## 6. Flujo del Tablero (Workflow)

Nuestro tablero en GitHub Projects refleja el ciclo de vida de cada tarea:

1.  **Backlog:** Repositorio de todas las ideas, deuda técnica y requisitos pendientes.
2.  **Ready for Sprint:** Tareas seleccionadas y detalladas para la iteración actual.
3.  **In Progress:** Tareas activamente en desarrollo (Rama `feature/` creada).
4.  **In Review / QA:** Pull Request abierto. El código está siendo validado por los pipelines automáticos y revisión humana.
5.  **Done:** Código fusionado en `develop` y funcionalidad verificada.

---

## 7. Rituales Adaptados

* **Daily Stand-up (Asíncrono):** Reporte diario en el canal de comunicación respondiendo:
    * *¿Qué terminé ayer?*
    * *¿Qué haré hoy?*
    * *¿Tengo algún bloqueo (ej. error de RAM, fallo en Azure)?*
* **Sprint Review & Demo:** Al finalizar cada hito importante (ej. lograr desplegar en Azure), se realiza una demostración de funcionalidad cruzada.