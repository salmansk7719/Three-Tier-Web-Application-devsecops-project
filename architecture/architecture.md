
# System Architecture

## Project

**Three-Tier Microservices DevSecOps Project**

## Architecture Diagram

![Three-Tier Microservices Architecture](architecture.png)

## 1. AWS Infrastructure

The project infrastructure is hosted on AWS in the `ap-south-1` region.

Four EC2 instances are used for different responsibilities:

| EC2 Instance | Responsibility |
|---|---|
| Jenkins-Machine | CI/CD pipeline execution |
| SonarQube-Server | Source code analysis |
| K8S-Workstation | Kubernetes cluster management using KOPS |
| Monitoring-Server | Prometheus and Grafana |

## 2. CI/CD and Security Architecture

GitHub is used to maintain the application source code.

Jenkins manages separate Frontend and Backend pipelines.

The pipelines integrate the following tools:

- **SonarQube:** Frontend source-code analysis.
- **OWASP Dependency-Check:** Frontend dependency scanning.
- **Trivy:** Filesystem and Docker image vulnerability scanning.
- **Docker:** Application image creation.
- **Docker Hub:** Container image storage.
- **Kubernetes:** Application deployment.

Both application pipelines build and push Docker images before deploying them to Kubernetes.

## 3. Kubernetes Architecture

The Kubernetes cluster is provisioned and managed using KOPS.

| Configuration | Value |
|---|---|
| Cluster Name | `test.k8s.local` |
| Control Plane | 1 |
| Worker Nodes | 2 |
| Namespace | `three-tier` |

The application components run inside the `three-tier` namespace:

| Component | Technology | Service |
|---|---|---|
| Frontend | React.js | NodePort `30080` |
| Backend | Node.js / Express.js | NodePort `30002` |
| Database | MongoDB | Internal Service `27017` |

## 4. MongoDB Architecture

MongoDB is deployed manually using Kubernetes YAML manifests.

The deployment includes:

- Secret: `mongo-sec`
- Persistent Volume: `mongo-pv`
- Persistent Volume Claim: `mongo-volume-claim`
- Deployment: `mongodb`
- Service: `mongodb-svc`

MongoDB uses persistent storage for application data.

## 5. Application Access Flow

The application follows this request flow:

1. The end user accesses the React Frontend through the worker node public IP and NodePort `30080`.
2. The Frontend communicates with the Backend API through NodePort `30002`.
3. The Backend processes requests and interacts with MongoDB.
4. The response is returned to the user through the Frontend.

**Frontend URL:**

`http://<NODE-PUBLIC-IP>:30080`

**Backend API URL:**

`http://<NODE-PUBLIC-IP>:30002/api/tasks`

## 6. Monitoring Architecture

Prometheus and Grafana are configured on a separate Monitoring EC2 instance.

- **Node Exporter:** Exposes Linux host metrics.
- **Prometheus:** Collects metrics from seven Node Exporter endpoints and its own endpoint.
- **Grafana:** Visualizes the collected metrics.

Total Prometheus targets: **8**

The Grafana Node Exporter Full dashboard (ID `1860`) displays CPU, memory, disk, network, system load and uptime metrics.

This architecture covers infrastructure-level monitoring, not Kubernetes pod-level or application log monitoring.