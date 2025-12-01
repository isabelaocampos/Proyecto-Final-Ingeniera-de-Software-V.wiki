## 1\. Visión General de la Arquitectura

Para el aprovisionamiento de recursos en la nube, se implementó una estrategia de Infraestructura como Código (IaC) utilizando **Terraform**. El diseño sigue los principios de **Inmutabilidad y Modularidad**, permitiendo la replicación exacta de entornos (Desarrollo, Staging, Producción) con una intervención manual mínima.

La infraestructura se despliega sobre **Microsoft Azure** en la región **Canada Central**, seleccionada estratégicamente tras un análisis de disponibilidad para superar las restricciones de cuota de vCPU y servicios PaaS en suscripciones académicas.

### 1.1 Diagrama de Flujo de Terraform

<img width="1000" height="500" alt="Image" src="https://github.com/user-attachments/assets/23be560b-0465-4f2e-8102-fcc540d94ded" />

## 2\. Estructura del Proyecto (Modularidad)

Se refactorizó el código monolítico inicial hacia una arquitectura modular para cumplir con los principios de DRY (*Don't Repeat Yourself*) y *Separation of Concerns*.

**Árbol de Directorios:**

```plaintext
infra/terraform/
├── modules/                  # Módulos Reutilizables
│   └── aks-environment/      # Módulo "Core" de la infraestructura
│       ├── main.tf           # Definición de recursos (AKS, ACR, MySQL, VNet)
│       ├── variables.tf      # Inputs del módulo (parámetros flexibles)
│       └── outputs.tf        # Outputs del módulo (conexiones, credenciales)
├── main.tf                   # Root Module (Orquestador de entornos)
```

## 3\. Componentes de Infraestructura (El Stack Tecnológico)

El módulo `aks-environment` aprovisiona y configura los siguientes recursos de Azure de manera atómica:

### A. Cómputo (AKS - Azure Kubernetes Service)

  * **Recurso:** `azurerm_kubernetes_cluster`
  * **Identidad:** `SystemAssigned` (Managed Identity) para eliminar la gestión manual de Service Principals y rotación de claves.
  * **Node Pool (FinOps):** Configuración de instancias "Burstable" (`Standard_B4ms` o `B2ms`). Estas instancias acumulan créditos de CPU en reposo para gastarlos durante picos de despliegue, optimizando el rendimiento bajo restricciones de presupuesto.
  * **Observabilidad Cloud-Native:** Integración nativa habilitada para **Azure Managed Prometheus** y **Azure Managed Grafana**. Se delegó la recolección de métricas y logs a la plataforma (SaaS) para evitar la saturación de RAM en el clúster que causaría un stack ELK autohospedado.

### B. Registro de Contenedores (ACR)

  * **Recurso:** `azurerm_container_registry`
  * **SKU:** Basic (Costo-eficiente).
  * **Seguridad:** Implementación automática de `azurerm_role_assignment` otorgando el permiso **AcrPull** a la identidad del AKS. Esto elimina la necesidad de gestionar secretos de imagen (`imagePullSecrets`) inseguros en los manifiestos de Kubernetes.

### C. Base de Datos (PaaS - MySQL Flexible Server)

  * **Recurso:** `azurerm_mysql_flexible_server`
  * **Motor:** MySQL 8.0 (Requerido para compatibilidad con el dialecto de Spring Boot 2.7+).
  * **Networking:** Reglas de firewall (`azurerm_mysql_flexible_server_firewall_rule`) configuradas para permitir acceso exclusivo desde la red de Azure.
  * **Capacidad "Scale to Zero":** Se seleccionó una configuración que soporta la detención total del servicio, permitiendo al pipeline de operaciones apagar la base de datos junto con el clúster para maximizar el ahorro de costos.

## 4\. Gestión de Múltiples Ambientes (Workspaces)

Para manejar los entornos de **Dev**, **Stage** y **Prod** con una sola base de código, se utilizaron **Terraform Workspaces**.

**Estrategia de Configuración Dinámica:**
En el archivo raíz `main.tf`, se implementó un mapa de variables locales (`locals`) que ajusta la capacidad según el workspace activo:

```hcl
# Lógica de dimensionamiento por ambiente
locals {
  env = terraform.workspace

  env_settings = {
    dev  = { node_count = 1, vm_size = "Standard_B2ms" } # Ahorro máximo
    prod = { node_count = 2, vm_size = "Standard_B4ms" } # Alta disponibilidad y RAM
  }

  selected_conf = lookup(local.env_settings, local.env)
}
```

*Flujo:* `terraform workspace select dev` despliega la versión ligera, mientras que `prod` escala los recursos automáticamente.

## 5\. Gestión del Estado (Backend Remoto)

Para garantizar la consistencia en el trabajo colaborativo y CI/CD, el archivo de estado (`terraform.tfstate`) **NO** se almacena localmente.

  * **Backend:** Azure Blob Storage.
  * **Resource Group:** `tfstate-rg` (Aislado del ciclo de vida de la aplicación).
  * **Beneficio:** Habilita el **State Locking**, impidiendo que dos despliegues simultáneos corrompan la infraestructura.

<!-- end list -->

```hcl
backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "tfstate2025icesi"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
}
```

## 6\. Retos y Soluciones (Lecciones Aprendidas)

La implementación en un entorno restringido requirió ingeniería creativa para asegurar la estabilidad:

| Desafío | Impacto | Solución Técnica Implementada |
| :--- | :--- | :--- |
| **Restricción de Región** | Error `ProvisionNotSupported` para MySQL/AKS en US East/West. | Migración programática de toda la infraestructura a **Canada Central** mediante variables de Terraform. |
| **Arranque Lento (Timeouts)** | Los microservicios Java tardaban +100s en iniciar por la CPU limitada ("Throttling"), causando `CrashLoopBackOff`. | Ajuste de los **Liveness/Readiness Probes** en Kubernetes a modo "tolerante" (300s delay) y extensión de timeouts en el Pipeline de CI/CD. |
| **Gestión de Memoria** | El stack ELK propuesto inicialmente consumía \>2GB RAM, provocando desalojo de pods (`OOMKilled`). | **Pivote arquitectónico** hacia Azure Monitor + Managed Prometheus (SaaS), liberando recursos críticos para la lógica de negocio. |
| **Seguridad sin Dominio** | Imposibilidad de generar certificados SSL comerciales. | Implementación de **PKI Interna** con certificados autofirmados inyectados como Kubernetes Secrets, habilitando HTTPS en el Ingress. |