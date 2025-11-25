# Estrategia de Branching y Flujo de Trabajo

Este documento define la estrategia de control de versiones y colaboración utilizada por el equipo para el desarrollo del proyecto de microservicios. Hemos adoptado **GitFlow** como modelo de ramificación para garantizar un ciclo de vida de desarrollo ordenado, permitiendo la integración continua (CI) y la entrega continua (CD) sin comprometer la estabilidad del código.

## 🌳 Modelo de Ramas (GitFlow)

El repositorio se estructura en torno a dos ramas infinitas y ramas de soporte temporales.

### 1. Ramas Principales

* **`main`** (Producción):
    * Contiene el código fuente oficial y estable.
    * **Regla:** Nadie sube código directamente aquí ("Direct pushes prohibited").
    * Todo cambio llega vía **Pull Request** desde `develop` o `hotfix`.
    * Despliega automáticamente al entorno de Producción (Azure AKS).

* **`develop`** (Desarrollo/Integración):
    * Es la rama de integración principal. Contiene las últimas funcionalidades terminadas y probadas.
    * Sirve como base para crear nuevas funcionalidades.
    * Despliega automáticamente al entorno de Pruebas (CI Pipeline).

### 2. Ramas de Soporte (Temporales)

* **`feature/*`** (Características):
    * **Origen:** `develop`
    * **Destino:** `develop`
    * **Convención de nombre:** `feature/nombre-funcionalidad` (ej. `feature/auth-service`, `feature/circuit-breaker`).
    * Se utilizan para desarrollar nuevas características o historias de usuario específicas.

* **`fix/*`** (Correcciones):
    * **Origen:** `develop`
    * **Destino:** `develop`
    * **Convención de nombre:** `fix/descripcion-error` (ej. `fix/user-login-error`).
    * Se utilizan para corregir errores detectados durante el desarrollo antes de llegar a producción.

---

## 🔄 Flujo de Trabajo (Workflow)

Para mantener la calidad del código y la estabilidad de la arquitectura, seguimos estos pasos estrictos:

### Paso 1: Creación de Rama
Nunca trabajamos sobre `main` o `develop` localmente.
```bash
git checkout develop
git pull origin develop
git checkout -b feature/mi-nueva-tarea
```
### Paso 2: Commits Semánticos

Utilizamos la convención de **Conventional Commits** para mantener un historial limpio y facilitar la generación automática de Release Notes.

*   feat: Una nueva característica (ej. feat: add product controller).
    
*   fix: Una corrección de un bug (ej. fix: update resilience4j version).
    
*   docs: Cambios solo en documentación (ej. docs: update readme).
    
*   style, refactor, test, chore: Otros cambios técnicos.
    

### Paso 3: Pull Request (PR)

Una vez terminada la tarea:

1.  Hacer push de la rama feature/.
    
2.  Abrir un **Pull Request (PR)** en GitHub hacia develop.
    
3.  **Quality Gate:** El pipeline de CI (GitHub Actions) se ejecutará automáticamente.
    
    *   Si los tests fallan ❌: No se permite el merge.
        
    *   Si la cobertura es baja ❌: No se permite el merge.
        
4.  **Code Review:** Otro miembro del equipo debe revisar y aprobar los cambios.
    

### Paso 4: Fusión (Merge)

Una vez aprobado y con el pipeline en verde ✅, se realiza el "Squash and Merge" a develop. La rama feature/ se elimina automáticamente.

🛡️ Políticas de Protección de Ramas
------------------------------------

Para asegurar la integridad del código ("Code Guardian"), hemos configurado las siguientes reglas en GitHub:

1.  **Require pull request reviews before merging:** Mínimo 1 aprobación requerida.
    
2.  **Require status checks to pass before merging:** Los siguientes checks son obligatorios:
    
    *   Build & Test (Maven Compilation).
        
    *   Security Vulnerability Scan (Trivy/OWASP).
        
    *   Test & Coverage Analysis (JaCoCo).