# Estrategia de Pruebas y Calidad (Testing Pyramid)

## 1. Visión General
Para garantizar la fiabilidad de la arquitectura de microservicios sin comprometer la velocidad de desarrollo ni saturar los recursos de infraestructura (8GB RAM local / Azure Student), hemos implementado una estrategia de pruebas optimizada basada en la **Pirámide de Pruebas** y el enfoque **"Shift-Left Testing"**.

El objetivo es detectar errores en las fases más tempranas del ciclo de vida (CI) mediante herramientas ligeras y automatizadas.

```mermaid
pyramid
    "Manual / Exploratorio"
    "E2E (Flujos Críticos)"
    "Integración (API Contract)"
    "Unitarias (Lógica de Negocio)"
```

2\. Niveles de Prueba Implementados
-----------------------------------

### A. Pruebas Unitarias (Base de la Pirámide)

Se centran en validar la lógica de negocio de forma aislada, sin levantar el contexto completo de Spring ni bases de datos.

*   **Tecnología:** JUnit 5 + Mockito.
    
*   **Enfoque:**
    
    *   Uso de @ExtendWith(MockitoExtension.class) para ejecución ultrarrápida.
        
    *   Simulacro (Mocking) de repositorios y clientes externos.
        
*   **Cobertura:** Enfocada en Servicios (@Service) y utilidades.
    
*   **Ubicación:** src/test/java/\*\*/service/\*Test.java
    

### B. Pruebas de Integración (Capa Media)

Validan que los componentes del sistema (Controladores, Repositorios, Base de Datos) interactúen correctamente.

*   **Tecnología:** @SpringBootTest + H2 Database (In-Memory).
    
*   **Enfoque:**
    
    *   Uso de base de datos volátil H2 para no depender de contenedores Docker pesados durante los tests.
        
    *   Validación de mapeo ORM y respuestas HTTP correctas.
        
*   **Ubicación:** src/test/java/\*\*/controller/\*Test.java
    

### C. Pruebas End-to-End Ligeras (Cúspide)

Validan flujos completos de usuario a través de múltiples capas del sistema.

*   **Decisión Técnica (Resource-Aware):** Se descartó el uso de herramientas pesadas basadas en navegador (Selenium/Cypress) debido a su alto consumo de RAM.
    
*   **Solución Implementada:** Pruebas de flujo con **MockMvc**.
    
*   **Escenario Crítico Validado:**
    
    1.  Creación de Usuario.
        
    2.  Generación de Orden de Compra.
        
    3.  Verificación de persistencia y consulta de la Orden.
        
*   **Beneficio:** Ejecución rápida en pipelines de CI sin requerir entorno gráfico.
    

3\. Pruebas No Funcionales
--------------------------

### A. Rendimiento y Carga (Estrategia FinOps)

Para cumplir con los requisitos de estrés sin incurrir en costos elevados de nube (Azure Credits) ni saturar el clúster limitado, se adoptó una estrategia de **"Smoke Testing Distribuido"**.

*   **Herramienta:** [Locust](https://locust.io/) (Python).
    
*   **Configuración del Escenario:**
    
    *   **Usuarios Virtuales:** 20 concurrentes.
        
    *   **Tasa de Crecimiento:** 1 usuario/segundo.
        
    *   **Duración:** 2 minutos (Time-boxed).
        
*   **Objetivo:** Validar que el API Gateway enruta correctamente bajo concurrencia y que los Pods no entran en estado de error (_CrashLoopBackOff_).
    
*   **Script:** locustfile.py (en raíz del repositorio).
    

### B. Seguridad Dinámica (DAST)

Implementación de escaneo activo de vulnerabilidades sobre la infraestructura desplegada.

*   **Herramienta:** OWASP ZAP (Zed Attack Proxy).
    
*   **Implementación:** Pipeline de GitHub Actions (security-scan.yml).
    
*   **Objetivo:** Atacar la URL pública del Gateway en Azure para detectar:
    
    *   Cabeceras de seguridad faltantes.
        
    *   Exposición de información sensible.
        
    *   Vulnerabilidades de inyección básicas.
        

4\. Automatización y Quality Gates (CI/CD)
------------------------------------------

La calidad no es opcional. Hemos configurado barreras automáticas en **GitHub Actions** que impiden la fusión de código defectuoso.

### Reportes de Cobertura

*   **Herramienta:** JaCoCo (Java Code Coverage).
    
*   **Política:** Se generan reportes HTML/XML en cada ejecución.
    
*   **Regla de Bloqueo:** El pipeline falla si la cobertura de instrucciones en los microservicios _Core_ (Product/Order) es inferior al **20%**.
    
    *   _Nota:_ Se excluyen explícitamente los microservicios de infraestructura (Gateway, Discovery) del cálculo para evitar falsos positivos.
        

### Pipeline de Calidad (quality-gate.yml)

Este flujo de trabajo se ejecuta en cada _Push_ y _Pull Request_:

1.  🏗️ **Build:** Compilación limpia con Maven.
    
2.  🧪 **Test:** Ejecución de Unitarias + Integración.
    
3.  📊 **Coverage:** Análisis JaCoCo.
    
4.  🛡️ **Scan:** Análisis de vulnerabilidades estáticas (Trivy).
    

> _Esta estrategia garantiza que solo el código que cumple con los estándares de calidad, seguridad y rendimiento llegue a la rama main._