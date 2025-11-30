# Análisis de Costos de Infraestructura (FinOps)

## 1. Estrategia de FinOps
Para el desarrollo de este proyecto, se implementó una estrategia de **"Cost-Aware Architecture"** (Arquitectura Consciente de Costos). Dado que el despliegue se realiza bajo una suscripción académica (*Azure for Students*), la prioridad fue maximizar el rendimiento utilizando recursos de "Burstable Performance" (Serie B) y almacenamiento efímero para desarrollo.

### Principales Ahorros Logrados:
1.  **Base de Datos en Memoria (H2):** Se evitó el aprovisionamiento de *Azure Database for PostgreSQL* ($60+/mes) para los entornos de desarrollo y pruebas, utilizando H2 embebido.
2.  **Imágenes Docker Optimizadas:** El uso de `eclipse-temurin:11-jre-alpine` redujo el tamaño de las imágenes en un 60%, disminuyendo los costos de almacenamiento en *Azure Container Registry* y el ancho de banda de transferencia.
3.  **Entornos Efímeros (IaC):** Gracias a Terraform, la infraestructura se aprovisiona bajo demanda y se destruye al finalizar la sesión de trabajo, reduciendo la facturación de 720 horas/mes a aprox. 40 horas/mes.

---

## 2. Desglose de Costos: Entorno Actual (Dev/Test)
*Estimación basada en la región East US para un despliegue típico de estudiantes.*

| Recurso | SKU / Tier | Configuración | Costo Mensual (Est.) |
| :--- | :--- | :--- | :--- |
| **AKS Cluster (Nodo)** | Standard_B4ms | 1 Nodo (4 vCPU, 16GB RAM) | $61.32 USD |
| **System Disk** | Managed Disk | 32 GB SSD (P4) | $4.80 USD |
| **Container Registry** | Basic | 10 GB Storage | $5.00 USD |
| **Load Balancer** | Standard | 1 Regla (Gateway) | Inc. en AKS |
| **Public IP** | Static | 1 Dirección IP | $3.65 USD |
| **Terraform State** | Blob Storage | Hot Tier (LRS) | < $0.10 USD |
| **Total Mensual (24/7)** | | | **~$74.87 USD** |
| **Costo Real (Uso Efímero)** | *40 horas/mes* | *Encendido bajo demanda* | **~$4.50 USD** |

> **Nota:** El costo real es absorbido por los créditos de *Azure for Students*. La estrategia de apagar el clúster cuando no se usa (Terraform Destroy) es clave para la viabilidad del proyecto.

---

## 3. Proyección de Costos: Entorno de Producción (Escenario Real)
Si esta arquitectura se desplegara para un cliente real con tráfico productivo y alta disponibilidad, los costos serían los siguientes:

| Recurso | SKU Recomendado | Justificación | Costo Mensual (Est.) |
| :--- | :--- | :--- | :--- |
| **AKS Cluster** | Standard_D2s_v3 | 3 Nodos (Alta Disponibilidad) | $208.00 USD |
| **Database** | Azure SQL / Postgres | Flexible Server (Production) | $135.00 USD |
| **Storage** | Azure Storage | Logs & Backups (1TB) | $20.00 USD |
| **Networking** | App Gateway WAF | Seguridad y Balanceo Layer 7 | $35.00 USD |
| **Monitoring** | Azure Monitor | Ingesta de Logs (5GB) | $15.00 USD |
| **Total Producción** | | **Alta Disponibilidad (SLA 99.9%)** | **~$413.00 USD** |

---

## 4. Calculadora de Referencia
Los cálculos fueron realizados utilizando la [Calculadora de Precios de Azure](https://azure.microsoft.com/en-us/pricing/calculator/) con los precios vigentes a Noviembre 2025.

### Comparativa de Ahorro
La decisión de mantener una arquitectura monolítica de despliegue (todos los servicios en 1 nodo potente) versus la arquitectura recomendada de producción representa un **ahorro teórico del 82%** durante la fase de desarrollo.