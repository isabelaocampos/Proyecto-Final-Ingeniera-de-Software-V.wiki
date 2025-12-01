# 👁️ Ingeniería de Observabilidad y Monitoreo (10%)

Este documento detalla la estrategia SRE (Site Reliability Engineering) implementada para garantizar la fiabilidad del sistema distribuido. La arquitectura se diseñó bajo el principio de **"SaaS Offloading"** para mitigar la contención de recursos en la suscripción académica.

---

## 1. Arquitectura de Decisión (ADR)
**Desafío:** El despliegue de un stack ELK tradicional *in-cluster* requiere >4GB de RAM, lo que provocaría el desalojo (*Eviction*) de pods de negocio en nodos B-series.

**Solución:** Se implementó una **arquitectura híbrida**:

**Logs & Métricas:** Delegados a servicios PaaS (Azure Monitor & Managed Prometheus).

**Tracing:** Mantenido *in-cluster* (Zipkin) para baja latencia.

---

## 2. Pilares de Observabilidad

### 2.1. Métricas y Telemetría (Time Series Analysis)
**Tecnología:** Azure Managed Prometheus + Grafana.

Implementamos un **Scraping Agent** ligero que recolecta métricas de `/actuator/prometheus` y las envía al servicio gestionado.
* **Visualización:** Dashboards federados que correlacionan el consumo de recursos (CPU/RAM) con el rendimiento de la JVM.

*Figura 1: Panel de control de recursos del clúster visualizando métricas en tiempo real.*
![Image](https://github.com/user-attachments/assets/8d01c842-3139-4bf3-92ef-f61b5b9a5407)

### 2.2. Gestión de Logs Centralizada
**Tecnología:** Azure Monitor Container Insights.

Se sustituyó el patrón de *Sidecar logging* por un **DaemonSet** de agente de nodo que captura los flujos `stdout`/`stderr` directamente del Docker Engine.
* **Consulta:** Uso de **KQL (Kusto Query Language)** para análisis de excepciones sin impactar el rendimiento del clúster.


*Figura 2: Agregación de logs distribuidos en Container Insights.*
<img width="1280" height="426" alt="image" src="https://github.com/user-attachments/assets/6e092834-bcf6-4273-be85-7f8cc30a03d7" />


### 2.3. Trazabilidad Distribuida (Distributed Tracing)
**Tecnología:** Zipkin (In-cluster).

Implementación del patrón de **Context Propagation** usando Spring Cloud Sleuth para inyectar *Trace IDs* y *Span IDs*. Esto nos permite generar el mapa de dependencias de la red en tiempo real.

*Figura 3: Grafo de dependencias de servicio generado mediante tráfico real.*
![Image](https://github.com/user-attachments/assets/e83692bd-b43b-4105-bfd7-d23083faf1af)
---

## 3. Estrategia de Salud (Self-Healing)

Configuración de sondas en `all-deployments.yaml` para garantizar la disponibilidad:

| Tipo de Sonda | Objetivo | Configuración |
| :--- | :--- | :--- |
| **Liveness** | Detectar Deadlocks | Reinicio si falla `/actuator/health/liveness` |
| **Readiness** | Evitar tráfico a servicios cargando | Espera inicial de **300s** (Ajuste por "Arranque Lento") |

---

## 4. Gestión de Incidentes (Alerting)

Se configuraron reglas de alerta basadas en umbrales estáticos para reducir el **MTTD** (Mean Time To Detect).
* **Regla Crítica:** `CPU Usage > 95%` (5 min sostenidos).
* **Acción:** Notificación vía Email al equipo de operaciones.

![Image](https://github.com/user-attachments/assets/2a87fff0-14c7-41de-adf3-a7e830c54e67)

