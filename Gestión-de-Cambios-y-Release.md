# Gestión de Cambios y Notas de Lanzamiento

Esta sección documenta el proceso formal de control de cambios (Change Management) y el registro histórico de versiones del proyecto.

## 1. Proceso de Gestión de Cambios (Change Management)

Para garantizar la estabilidad del entorno productivo, todo cambio en el código o infraestructura sigue este flujo estricto de aprobación:

1.  **Solicitud:** Se crea un *Issue* en GitHub describiendo la necesidad (Feature/Bugfix).
2.  **Desarrollo Aislado:** Se trabaja en una rama `feature/` o `fix/`.
3.  **Verificación Automatizada:** El pipeline de CI debe pasar exitosamente (Tests + Seguridad + Cobertura).
4.  **Revisión de Pares (Peer Review):** Se requiere la aprobación de un Code Owner (Integrator o Code Guardian) en el Pull Request.
5.  **Aprobación de Despliegue:** Solo tras la fusión a `main`, el pipeline de CD despliega a producción.
6.  **Trazabilidad:** Cada cambio en producción está vinculado a un Commit SHA y un PR cerrado.

---

## 2. Release Notes (Historial de Versiones)

### [v1.0.0] - Release Candidate - 2025-11-26
**Versión final para sustentación del proyecto.**

#### 🚀 Nuevas Características (Features)
* Implementación de arquitectura de microservicios completa en Azure AKS.
* Configuración de API Gateway y Service Discovery (Eureka).
* Habilitación de base de datos MySQL Flexible Server (PaaS).
* Estrategia de **FinOps** con pipeline de "Scale to Zero".

#### 🛡️ Seguridad y Calidad
* Integración de escaneo de vulnerabilidades con **Trivy** y **OWASP ZAP**.
* Implementación de **Circuit Breaker** y **Rate Limiter** en servicios críticos.
* Cobertura de pruebas unitarias y E2E automatizadas.

#### 🔧 Infraestructura
* Migración a región **Canada Central** para optimización de cuotas.
* Configuración de monitoreo con Azure Monitor y Zipkin.

---

### [v0.1.0-alpha] - MVP Local - 2025-11-20
**Primera versión estable para desarrollo local.**

* Dockerización optimizada con imágenes Alpine Linux.
* Configuración de base de datos H2 en memoria.
* Configuración de Config Server en modo Native.