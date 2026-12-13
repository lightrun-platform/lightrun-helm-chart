# Lightrun Helm Chart

The `lightrun` Helm chart provides a reliable and efficient way to deploy and manage Lightrun on Kubernetes. It includes all the essential components for a smooth setup and can scale seamlessly to support large deployments.
## Architecture Overview
### Diagram
![Diagram](docs/images/architecture-diagram.excalidraw.png "diagram")
### Components

| Component                                           | Description                                                                                                    |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| [**Router**](docs/components/router/index.md)       | Directs traffic into the cluster.                                                                              |
| [**Frontend**](docs/components/frontend.md)         | Serves the user interface.                                                                                     |
| [**Backend**](docs/components/backend.md)           | Acts as the control plane for Lightrun.                                                                        |
| [**Crons**](docs/components/crons.md)               | Handles background processing tasks such as scheduled jobs and batch operations.                |
| [**Artifacts**](docs/components/artifacts.md)       | Serves Lightrun artifacts.                                                                                     |
| [**Keycloak**](docs/components/keycloak.md)         | Manages authentication.                                                                                        |
| [**Redis**](docs/components/redis.md)               | Handles caching and pub/sub channels (can be local or external).                                               |
| [**MySQL**](docs/components/database.md)            | Stores application data (can be local or external).                                                            |
| [**RabbitMQ**](docs/components/rabbitmq.md)         | [**Optional**] Manages the event message queue, primarily for sending telemetry to Lightrun (local or external). |
| [**Datastreamer**](docs/components/datastreamer.md) | [**Optional**] Sends audit logs to various SIEM systems.                                                         |
| [**Runtime Collector**](docs/components/runtime-collector.md) | [**Optional**] Collects runtime intelligence data; uses ClickHouse for storage (local or external). |
| [**ClickHouse**](docs/components/clickhouse.md) | [**Optional**] Stores Runtime Collector data (can be local or external). |
| [**Privacy Filter**](docs/components/privacy-filter.md) | [**Optional**] Redacts PII from text; receives requests over RabbitMQ (requires RabbitMQ to be enabled).          |

## Getting Started
### **Quick Start Installation**

If you just want to get Lightrun up and running with default settings, start with our [Quick Start Guide](docs/installation/quickstart.md). This guide covers all the essential steps for a basic installation.

For a **production-ready deployment**, refer to the [Step-by-Step Planning for Production](#step-by-step-planning-for-production) section to ensure security, scalability, and best practices.

---
### **Step-by-Step Planning for Production**

To ensure a smooth and secure production deployment of Lightrun, follow these key planning steps:

#### **1. Capacity Planning**

- Assess expected resource usage (CPU, memory, storage) and plan for scalability.
  For more information, see [Capacity Planning](docs/installation/capacity_planning.md).
    
#### **2. Compatibility**

- Review the Compatibility matrix for the supported tools.
  For more information, see [Compatibility](docs/installation/compatibility_matrix.md).
 
#### **3. Secrets**

- Decide whether to use Helm-managed secrets or an external secrets manager.
  For more information, see [Secrets Management](docs/installation/secrets.md).

#### **4. System Configuration**

- Obtain the system configuration file and signature from Lightrun.
  [More info on System Configuration](docs/advanced/system_config.md)
    
#### **5. Lightrun Certificate**

- Plan how Lightrun certificate will be issued and managed for secure communications.
  For more information, see [Certificate](docs/installation/certificate.md).
    
#### **6 Database**

> [!TIP]
> Use external managed database

- Choose a local or an external database.
  For more information, see [Database Setup](docs/components/database.md).
    
#### **7. Router**

- Decide how external traffic will reach the Lightrun router (Ingress, Gateway API, Service, OpenShift Route).
  For more information, see [Router](docs/components/router/index.md).
  For Kubernetes Gateway API (Gateway/HTTPRoute) with examples per platform, see [Gateway API](docs/components/router/gateway_api.md#examples-by-platform).

#### **8. Container Images Registry**

- Choose where to store and manage container images (e.g., private registry, Docker Hub, Azure Container Registry, AWS ECR).
   For more information, see [Container Image Registry](docs/installation/container_image_registry.md).

#### **9. Redis**

> [!TIP] 
> Use external managed redis
- Determine if Redis will be local or external.
  For more information, see [Redis Setup](docs/components/redis.md).

#### **10. [Optional] RabbitMQ**

- Determine if RabbitMQ is needed for sending telemetry to Lightrun.
  For more information, see [RabbitMQ](docs/components/rabbitmq.md).

#### **11. [Optional] ClickHouse**

> [!TIP]
> We recommend using an **External ClickHouse**. Options are:
> - Managed [ClickHouse Cloud](https://clickhouse.com/cloud)
> - A ClickHouse Operator
> - A ClickHouse Helm chart
> - Any other managed ClickHouse solution
>
> [Local ClickHouse](docs/components/clickhouse.md#local-clickhouse) deployment is suitable for development or smaller installations. For production, verify that your resources and persistence settings meet your requirements.

- If Runtime Collector is enabled, determine if ClickHouse will be local or external.
  For more information, see [ClickHouse Setup](docs/components/clickhouse.md).

#### **12. [Optional] Network Policy**

- Establish network policies to restrict access between services and prevent unauthorized communication.
  For more information, see [Network Policy](docs/advanced/network_policy.md).

#### **13. [Optional} Internal TLS Communication**

- Decide whether internal TLS is necessary for secure component communication.
  For more information, see [Internal TLS](docs/advanced/internal_tls.md).

#### **14. Choose Your Deployment Option**

Decide where to run your Kubernetes cluster based on your infrastructure needs. Consider whether you'll deploy all services locally (including RabbitMQ, Redis, MySQL, and ClickHouse) or use managed cloud services.

##### **Supported Kubernetes Platforms**

Select your preferred cloud provider for deployment:

- **[Azure Kubernetes Service (AKS)](docs/installation/cloud/aks.md)**
- **[Amazon EKS](docs/installation/cloud/eks.md)**
- **[Google Kubernetes Engine (GKE)](docs/installation/cloud/gke.md)**
- **[OpenShift](docs/installation/cloud/openshift.md)**

#### **14. Set up Monitoring and Alerting system**

Review the [Monitoring and Alerting guide](docs/monitoring_and_alerting_guide.md).

## Troubleshooting

When you open a support ticket, Lightrun support may ask for a sysdump of your installation: a zip with the logs, Kubernetes resources and configuration of Lightrun, with secrets redacted. See [Collect a Sysdump for Lightrun Support](docs/sysdump.md).

## Known Issues and Limitations

## Release Notes

- Check the [versions mapping documentation](docs/installation/versions_mapping.md) for version compatibility.  
- Check the [release strategy](docs/release_strategy.md) for the meaning of major, minor, and patch versions.
- See the [changelog](CHANGELOG.md) for a detailed history of changes and improvements in each release.

