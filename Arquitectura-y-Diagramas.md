# Arquitectura Detallada del Sistema

Este documento presenta la visión técnica de la arquitectura de microservicios implementada, detallando la infraestructura física en la nube, el diseño lógico de componentes y los flujos de automatización (DevOps).

---

## 1. Infraestructura Cloud (Azure AKS - Producción)

La solución ha sido desplegada en **Microsoft Azure** utilizando una estrategia *Cloud-Native*. Para superar restricciones de cuota y optimizar costos en la suscripción académica, se seleccionó la región **Canada Central**.

### Diagrama de Infraestructura

<img width="1000" height="500" alt="Image" src="https://github.com/user-attachments/assets/23be560b-0465-4f2e-8102-fcc540d94ded" />

### Componentes Clave:
* **Región:** Canada Central (Seleccionada por disponibilidad de SKUs).
* **Cómputo (AKS):** Clúster de Kubernetes gestionado con nodos de la serie `Standard_B4ms` (Burstable), optimizados para cargas de trabajo variables y bajo costo.
* **Base de Datos (PaaS):** Migración de H2 (local) a **Azure Database for MySQL Flexible Server** para garantizar persistencia y alta disponibilidad en producción.
* **Seguridad Perimetral:**
    * **Azure Load Balancer:** Punto único de entrada con IP pública estática.
    * **Ingress Controller:** Gestión de terminación TLS/HTTPS con certificados gestionados internamente.
* **Seguridad de Datos:**
    * **Kubernetes Secrets:** Inyección segura de credenciales de base de datos y APIs (eliminación de texto plano).
    * **Microsoft Defender:** Escaneo activo de vulnerabilidades en el registro de contenedores (ACR).
* **Observabilidad:** Stack completo con **Azure Monitor** (Logs centralizados) y **Managed Grafana** para métricas de rendimiento.

---

## 2. Arquitectura Lógica y Patrones de Diseño

El sistema sigue el patrón de arquitectura de microservicios, desacoplando las responsabilidades de negocio en servicios independientes y resilientes.

### Diagrama de Componentes C
<img width="1000" height="500" alt="Image" src="https://github.com/user-attachments/assets/3193f429-a5d7-41b2-8e22-c65178aeb1d6" />

### Patrones Implementados:
1.  **API Gateway (Spring Cloud Gateway):** Actúa como fachada única para los clientes, enrutando peticiones y ocultando la topología interna de la red.
2.  **Service Discovery (Netflix Eureka):** Permite que los microservicios se localicen dinámicamente sin configuración de IPs estáticas, facilitando el escalado horizontal.
3.  **External Configuration (Config Server - Native Mode):** Centralización de la configuración (`.yml`) fuera del código fuente. Se implementó en modo "Nativo" para reducir dependencias externas (Git) durante el arranque.
4.  **Distributed Tracing (Zipkin):** Rastreo de peticiones a través de múltiples microservicios para detección de cuellos de botella y latencia.
5.  **Resiliencia (Resilience4j):**
    * **Circuit Breaker:** En `Product-Service` para evitar fallos en cascada.
    * **Rate Limiter:** En `Order-Service` para proteger la base de datos transaccional de picos de tráfico.
    * **Retry Pattern:** En servicios críticos para manejar fallos de red transitorios.

---

## 3. Estrategia DevOps: CI/CD y FinOps

La automatización es el núcleo de la operación del proyecto, garantizando calidad en cada entrega y eficiencia en costos.

### Diagrama de Pipelines
<img width="2500" height="600" alt="Image" src="https://github.com/user-attachments/assets/6cac9e97-60c6-4bf5-b59d-2cfbadde5dc4" />

### Flujos Automatizados (GitHub Actions):
* **Pipeline de Integración (CI - Quality Gate):**
    * Se activa en cada `push`.
    * Ejecuta compilación Maven.
    * Corre pruebas unitarias y genera reportes de cobertura (**JaCoCo**).
    * Realiza escaneo de seguridad estático (**Trivy**) y dinámico (**OWASP ZAP** contra Azure).
    * **Regla:** Si la cobertura es <20% o hay vulnerabilidades críticas, el despliegue se detiene.
* **Pipeline de Despliegue (CD):**
    * Construye imágenes Docker optimizadas (**Alpine Linux**).
    * Publica en Azure Container Registry (ACR).
    * Actualiza los manifiestos en el clúster AKS.
* **Pipeline de Operaciones (FinOps - Ops Control):**
    * **Estrategia "Scale to Zero":** Un cron job automático apaga el clúster AKS y pausa la base de datos MySQL fuera del horario laboral (8:00 PM), reduciendo los costos operativos en un **80%** (de 720h a ~40h mensuales).

---

## 4. Estrategia de Ramas (GitFlow)

Para gestionar el trabajo colaborativo sin conflictos, se implementó estrictamente el modelo GitFlow.

### Diagrama de Flujo de Trabajo
<img width="1000" height="600" alt="Image" src="https://github.com/user-attachments/assets/ecf1f479-af8c-4cb9-8131-dee52d177fc4" />

### Normas de Gobernanza:
* **`main`:** Rama protegida. Solo recibe código listo para producción vía Pull Request. Despliegue automático a Producción.
* **`develop`:** Rama de integración continua. Despliegue automático a entorno de pruebas.
* **`feature/*`:** Ramas temporales para desarrollo de historias de usuario.
* **Protección:** Se requiere obligatoriamente 1 aprobación de code review y que todos los checks de CI (Tests/Seguridad) estén en verde para poder fusionar código.