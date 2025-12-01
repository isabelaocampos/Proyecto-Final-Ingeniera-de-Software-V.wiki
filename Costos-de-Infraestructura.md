# Análisis de Costos de Infraestructura (FinOps)

## 1. Estrategia de FinOps
Para el desarrollo de este proyecto, se implementó una estrategia de **"Cost-Aware Architecture"** (Arquitectura Consciente de Costos). Dado que el despliegue se realiza bajo una suscripción académica (*Azure for Students*), la prioridad fue maximizar el rendimiento utilizando recursos de "Burstable Performance" y automatización de operaciones.

**Principales Ahorros Logrados:**
* **Scale to Zero (Automatización):** Implementación de un pipeline de operaciones (`ops-control.yml`) que detiene (Stop) sincronizadamente el clúster AKS y la Base de Datos MySQL durante horarios no laborales. Esto reduce el costo de cómputo a cero cuando no se está trabajando.
* **Optimización de Base de Datos:** Se aprovisionó **Azure Database for MySQL Flexible Server** en el tier *Burstable (B1ms)*, lo cual es un 75% más económico que las instancias de propósito general y permite la detención de la instancia para ahorrar costos de cómputo.
* **Ambientes Efímeros:** Gracias a la estrategia de infraestructura compartida, el entorno de **Dev** se destruye antes de desplegar **Prod**, evitando pagar por dos clústeres simultáneos.

## 2. Desglose de Costos Reales: Entorno Actual (Dev/Test)
*Datos basados en la facturación real de Azure (Canada Central) al corte del 25 de Noviembre.*

| Categoría | Recurso Principal | Costo Acumulado | Justificación |
| :--- | :--- | :--- | :--- |
| **Almacenamiento** | Managed Disks (Premium SSD) | **$5.40 USD** | Persistencia de datos de MySQL y discos de sistema de los nodos. *Nota: Este costo se mantiene aunque el clúster esté apagado.* |
| **Red (Networking)** | Public IP & Load Balancer | **$4.57 USD** | Costo asociado a la IP estática del Ingress Controller y transferencia de datos. |
| **Cómputo** | AKS Node Pool (Standard_B4ms) | **$3.14 USD** | Costo bajo gracias a la estrategia de apagado nocturno (Ops-Control). |
| **Bases de Datos** | MySQL Flexible Server | **$0.06 USD** | Costo mínimo logrado al mantener la base de datos detenida la mayor parte del tiempo. |
| **TOTAL** | **Costo Real Acumulado** | **$14.61 USD** | Muy por debajo del presupuesto mensual ($100 USD). |

> **Evidencia:** Ver Dashboard de Azure Cost Management en la *Figura 9.3*.
![Image](https://github.com/user-attachments/assets/f8f4f4b8-4bfa-4f0f-9ef6-bfc912e5c57b)

## 3. Proyección de Costos: Entorno de Producción (Escenario Real)
Si esta arquitectura se desplegara para un cliente real con tráfico productivo y alta disponibilidad (SLA 99.9%), los costos estimados serían:

| Recurso | SKU Recomendado | Justificación | Costo Mensual (Est.) |
| :--- | :--- | :--- | :--- |
| **AKS Cluster** | Standard_D2s_v3 (3 Nodos) | Alta Disponibilidad y redundancia de zona. | $208.00 USD |
| **Database** | Azure MySQL Flexible (General Purpose) | Soporte para IOPS altos y backups geo-redundantes. | $135.00 USD |
| **Observabilidad** | Azure Monitor + Grafana Enterprise | Retención de logs a 90 días y métricas avanzadas. | $45.00 USD |
| **Seguridad** | App Gateway WAF v2 | Protección Layer 7 contra ataques web. | $120.00 USD |
| **TOTAL** | **Infraestructura Empresarial** | **Escenario Productivo** | **~$508.00 USD** |

## 4. Comparativa de Ahorro
La implementación de la arquitectura de estudiante (Canada Central + Burstable Tiers + Scale to Zero) versus la arquitectura de producción recomendada representa un **ahorro real del 97%** en costos operativos durante la fase de desarrollo e implementación.
