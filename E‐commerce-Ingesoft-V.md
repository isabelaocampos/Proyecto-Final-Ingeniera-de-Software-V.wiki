# 🚀 Proyecto Final: Arquitectura de Microservicios E-commerce

Bienvenido a la documentación oficial del proyecto. Este repositorio contiene la implementación de una arquitectura de microservicios resiliente, desplegada en **Azure Kubernetes Service (AKS)**, siguiendo prácticas modernas de **DevOps**, **FinOps** y **Shift-Left Testing**.

---

## 🎯 Enlaces Rápidos (Quick Links)

| Recurso | Descripción | Enlace |
| :--- | :--- | :--- |
| **🌐 Aplicación en Vivo** | Acceso al Gateway público (Azure) | [http://4.239.160.144:8080](http://4.239.160.144:8080) |
| **📊 Tablero de Gestión** | Seguimiento de Sprints y Tareas | [Ver GitHub Project](https://github.com/users/isabelaocampos/projects/TU_NUMERO_DE_PROYECTO) |
| **🔁 Pipeline CI/CD** | Estado de los despliegues | [Ver GitHub Actions](https://github.com/isabelaocampos/Proyecto-Final-Ingeniera-de-Software-V/actions )) |

---

## 📚 Índice de Documentación

Hemos estructurado la documentación en 4 pilares fundamentales para facilitar la auditoría del proyecto:

### 1. 🧠 Gestión y Metodología (10%)
Definición de cómo trabajamos, cómo organizamos el código y cómo gestionamos el ciclo de vida.
* **[[Metodología de trabajo]]**: Detalle de nuestros Sprints, roles (Code Guardian vs Integrator) y rituales.
* **[[Estrategia de Branching ]]**: Normas de uso de ramas `main`, `develop`, `feature` y políticas de protección.

### 2. 🏗️ Arquitectura y Diseño (10%)
Decisiones técnicas que sustentan la solución.
* **[[Catálogo de Patrones de Diseño]]**: Documentación de patrones implementados (Circuit Breaker, Rate Limiter, Discovery, Gateway).
* **[[Arquitectura y Diagramas]]**: Diagramas de despliegue en Azure AKS.

### 3. 🛡️ Calidad y Pruebas (15%)
Estrategia "Shift-Left" para asegurar la calidad sin comprometer recursos.
* **[[Estrategia de Pruebas (Testing Pyramid)]]**: Detalle de pruebas Unitarias, E2E ligeras, Seguridad (OWASP) y Rendimiento (Locust).
* **Reportes de Calidad**:
    * 📉 [Reporte de Cobertura (JaCoCo)](../../actions) (Ver en Artifacts del Pipeline)
    * 🛡️ [Reporte de Seguridad (OWASP ZAP)](../../actions)

### 4. 💰 Operaciones y FinOps (20% + Bonos)
Cómo operamos la plataforma de manera eficiente y económica.
* **[[Infraestructura como Código (Terraform)]]**: Explicación de los scripts de aprovisionamiento.
* **[[Costos de Infraestructura]]**: Análisis de costos, ahorros logrados (H2, Alpine) y proyección de producción.

---

## 🛠️ Stack Tecnológico

* **Core:** Java 11, Spring Boot 2.7, Spring Cloud.
* **Datos:** H2 (Dev/Test), PostgreSQL (Prod).
* **Infraestructura:** Docker, Kubernetes (AKS), Terraform.
* **Observabilidad:** Zipkin, Sleuth, Spring Boot Actuator.
* **Calidad:** JUnit 5, Mockito, Locust, OWASP ZAP, JaCoCo.

---

## 👥 Equipo de Desarrollo

| Miembro | Rol Principal | Enfoque |
| :--- | :--- | :--- |
| **Valentina Gonzalez** | **Code Guardian (QA & DevOps)** | Calidad, Seguridad, Automatización, Documentación y Estrategia FinOps. |
| **Isabella Ocampo** | **Integrator (Cloud Lead)** | Integración de Microservicios, Terraform, Despliegue en Azure AKS. |