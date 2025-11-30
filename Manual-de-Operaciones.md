# Manual de Operaciones Básico

Este documento describe los procedimientos técnicos para el despliegue, monitoreo y mantenimiento de la arquitectura de microservicios *Ecommerce*.

---

## 1. Prerrequisitos del Sistema

### Entorno Local (Desarrollador)
Para operar el sistema localmente, se requieren las siguientes herramientas instaladas:
* **Java JDK:** Versión 11 (Eclipse Temurin recomendado).
* **Docker Desktop:** Con soporte para WSL2 (Windows) o nativo (Mac/Linux).
* **Maven:** Versión 3.8+ (o usar el wrapper `./mvnw`).
* **Hardware Mínimo:**
    * *Modo Completo:* 16 GB RAM.
    * *Modo Lite (Híbrido):* 8 GB RAM (Ejecutando infraestructura en Docker y servicios en IDE).

### Entorno Cloud (Azure)
* **Cuenta Activa:** Azure for Students o Pay-As-You-Go.
* **CLI Tools:** `az` (Azure CLI), `kubectl`, `terraform`.

---

## 2. Despliegue Local (Ambiente de Desarrollo)

### A. Preparación de Artefactos
Antes de levantar los contenedores, es necesario compilar los microservicios y generar los archivos JAR optimizados.

```bash
# En la raíz del proyecto
./mvnw clean package -DskipTests
```

> _Nota: Se usa -DskipTests para agilizar la construcción de imágenes. Las pruebas deben correrse por separado._

### B. Ejecución (Estrategia Según Hardware)

Opción 1: Modo Completo (Equipos > 16GB RAM)

Levanta toda la arquitectura (10+ contenedores).

```Bash 
docker-compose up -d --build   
```

Opción 2: Modo "Lite" (Equipos 8GB RAM)

Estrategia para desarrollo en equipos limitados. Solo se levanta la infraestructura base ("El Cerebro") y el desarrollador ejecuta el microservicio específico en su IDE.

```Bash
# Levantar solo Discovery, Config y Zipkin  
docker-compose up -d service-discovery-container cloud-config-container zipkin-container   
```

### C. Verificación de Estado

Acceder a los paneles de control locales:

*   **Eureka Dashboard:** [http://localhost:8761](https://www.google.com/search?q=http://localhost:8761&authuser=1) (Verificar servicios registrados).
    
*   **Zipkin Tracing:** [http://localhost:9411](https://www.google.com/search?q=http://localhost:9411&authuser=1).
    
*   **API Gateway:** [http://localhost:8080](https://www.google.com/search?q=http://localhost:8080&authuser=1).
    

3\. Despliegue en Nube (Azure AKS)
----------------------------------

El despliegue en producción se maneja mediante **Infraestructura como Código (Terraform)** y Pipelines.

### A. Aprovisionamiento de Infraestructura

```Bash
cd infra/terraform  az login  terraform init  terraform apply -auto-approve   `
```
_Este comando crea el Resource Group, el Clúster AKS y configura la red._

### B. Conexión al Clúster

```Bash
az aks get-credentials --resource-group proyecto-final-rg --name ecommerce-cluster  kubectl get nodes   
```

### C. Despliegue de Aplicaciones

El despliegue es automático vía **GitHub Actions** al hacer merge a main. Para forzar un despliegue manual de los manifiestos Kubernetes:

```Bash
kubectl apply -f k8s/   
```
4\. Procedimientos de Mantenimiento (FinOps)
--------------------------------------------

### Estrategia de Ahorro de Costos

Dado que el entorno utiliza créditos educativos, es crítico seguir este protocolo al finalizar la jornada de trabajo:

1.  Bashterraform destroy -auto-approve_Impacto:_ Elimina el cobro por cómputo (AKS/VMs), manteniendo solo el cobro marginal por almacenamiento del estado.
    
2.  Bashdocker system prune -f_Impacto:_ Recupera espacio en disco eliminando imágenes intermedias viejas.
    

## 5. Troubleshooting (Solución de Problemas Comunes)

Esta sección detalla los errores más frecuentes encontrados durante la operación del sistema y sus soluciones probadas.

### A. Problemas de Conectividad y Red

| Síntoma / Error en Logs | Causa Probable | Solución |
| :--- | :--- | :--- |
| **`Connection refused to localhost:8761`** | El microservicio está intentando conectarse a `localhost` dentro de su propio contenedor, en lugar de buscar al contenedor de Eureka. | Verificar en `docker-compose.yml` que la variable de entorno sea correcta: <br>`EUREKA_CLIENT_SERVICE_URL_DEFAULTZONE=http://service-discovery:8761/eureka/` |
| **Microservicio no aparece en Eureka** | El servicio arrancó antes que el Config Server estuviera listo o hubo un *timeout*. | Reiniciar solo el contenedor afectado para que reintente el registro: <br>`docker restart <nombre-del-contenedor>` |
| **`UnknownHostException`** | Docker no está resolviendo los nombres de los servicios. | Asegurarse de que todos los servicios estén en la misma red definida: <br>`networks: [microservices_network]` |

### B. Problemas de Ejecución y Recursos

| Síntoma / Error en Logs | Causa Probable | Solución |
| :--- | :--- | :--- |
| **Container Exit Code 137 (OOMKilled)** | El contenedor excedió el límite de memoria RAM asignado (300MB/350MB). | 1. Aumentar el límite en `docker-compose.yml`. <br>2. Asegurar que el flag de Java esté activo: `-XX:+UseSerialGC` (Recolector de basura ligero). |
| **`BindException: Address already in use`** | El puerto (8080, 8761, etc.) ya está ocupado por otro proceso en la máquina host. | Identificar el proceso: `netstat -ano | findstr :PUERTO` (Windows) o `lsof -i :PUERTO` (Linux) y detenerlo. |
| **Lentitud extrema en local** | El host tiene 8GB de RAM o menos y está usando Swap. | Cambiar a **Modo Lite**: Apagar los contenedores de negocio y correr solo `service-discovery`, `cloud-config` y `zipkin`. Correr el servicio a desarrollar desde el IDE. |

### C. Problemas de Base de Datos y Tests

| Síntoma / Error en Logs | Causa Probable | Solución |
| :--- | :--- | :--- |
| **`SQLSyntaxErrorException` en Tests** | Flyway está intentando ejecutar scripts de migración MySQL en la base de datos H2 (memoria) durante los tests. | Desactivar Flyway en el perfil de pruebas. Verificar `src/test/resources/application.yml`: <br>`spring.flyway.enabled=false` |
| **Datos no persisten al reiniciar** | Comportamiento esperado en entorno de Desarrollo (Dev). | Se utiliza H2 (`jdbc:h2:mem:testdb`) por estrategia de FinOps y ahorro de recursos. Para persistencia, activar perfil `prod` conectado a Azure PostgreSQL. |

6\. URLs del Sistema en Producción
----------------------------------

*   **API Gateway (Punto de Entrada):** http://4.239.160.144:8080
    
*   **Swagger UI (Documentación API):** http://4.239.160.144:8080/swagger-ui.html (Si está habilitado).
    
*   **Monitor de Salud:** http://4.239.160.144:8080/actuator/health

## 7. Procedimientos Avanzados de Infraestructura (Cloud-Native)

### A. Gestión de Base de Datos (PaaS)
Debido a la migración a **Azure MySQL Flexible Server**, el manejo de datos en producción difiere del entorno local (H2).
* **Reset de Datos:** Para reiniciar la base de datos en producción, se debe ejecutar el pod temporal de "Seed Data":
  ```bash
  kubectl apply -f k8s/jobs/seed-data-job.yaml
  ```
*   **Migraciones:** Flyway está desactivado en producción (SPRING\_FLYWAY\_ENABLED: false) para evitar bloqueos. Los cambios de esquema se aplican manualmente o mediante scripts SQL validados.
    

### B. Ciclo de Vida del Clúster (Scale to Zero)

Para optimización de costos (FinOps), el clúster se apaga fuera de horario laboral.

*   **Apagar Todo:**Ejecutar el workflow de GitHub Actions: ops-control -> Scale Down._Acción:_ Detiene nodos AKS y pausa la instancia de MySQL.
    
*   **Encender Todo:**Ejecutar el workflow: ops-control -> Scale Up.
    

### C. Observabilidad y Monitoreo

El acceso a logs y métricas no se realiza vía kubectl logs en producción, sino a través de la plataforma centralizada:

1.  **Logs:** Ir a **Azure Monitor > Containers > Logs**.
    
2.  **Métricas:** Ir a **Azure Managed Grafana** (Dashboard unificado).
    
3.  **Tracing:** Acceder a la URL interna de Zipkin para ver el grafo de dependencias.