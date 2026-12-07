# Production-Grade Deployment of 3-Tier Microservices Architecture on Kubernetes with DevSecOps

## Project Overview

This project focuses on deploying a 3-Tier To-Do application on AWS using Kubernetes and implementing a DevSecOps workflow.

The infrastructure includes Jenkins-based CI/CD pipelines, automated security scanning, containerized application deployment, and infrastructure monitoring.

The application consists of three components:

- **Frontend:** React.js
- **Backend:** Node.js and Express.js
- **Database:** MongoDB

Frontend and Backend deployments are automated through Jenkins pipelines, while MongoDB is deployed manually on Kubernetes using YAML manifests.

## Architecture

![Project Architecture](architecture/architecture.webp)

The application components run inside the Kubernetes cluster in the `three-tier` namespace.

**Application flow:**

User → React Frontend → Node.js/Express Backend → MongoDB

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Infrastructure | AWS EC2, AWS S3 |
| CI/CD | Jenkins |
| Code Analysis | SonarQube |
| Dependency Scanning | OWASP Dependency-Check |
| Security Scanning | Trivy |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes, KOPS |
| Application | React.js, Node.js, Express.js |
| Database | MongoDB |
| Monitoring | Prometheus, Node Exporter, Grafana |

## AWS Infrastructure

| EC2 Instance | Instance Type | Storage | Purpose |
|---|---|---:|---|
| Jenkins-Machine | t2.large | 20 GB | CI/CD |
| SonarQube-Server | t2.medium | 15 GB | Code analysis |
| K8S-Workstation | t2.medium | 20 GB | Kubernetes management |
| Monitoring-Server | t2.medium | 20 GB | Infrastructure monitoring |

### Kubernetes Cluster

| Configuration | Value |
|---|---|
| Cluster | `test.k8s.local` |
| Provisioning | KOPS |
| Region | `ap-south-1` |
| Availability Zones | `ap-south-1a`, `ap-south-1b` |
| Control Plane | 1 |
| Worker Nodes | 2 |
| Node Instance Type | t2.medium |
| KOPS State Store | `salmanbucketkops` |

## CI/CD Implementation

Jenkins is used to manage separate Frontend and Backend pipelines.

### Frontend Pipeline

1. Clone source code from GitHub
2. SonarQube Analysis
3. Build Frontend using `npm install`
4. OWASP Dependency-Check
5. Trivy Filesystem Scan
6. Docker Build and Push
7. Trivy Docker Image Scan
8. Deploy to Kubernetes

**Docker Image:** `salmansk7719/frontend:latest`

### Backend Pipeline

1. Clone source code from GitHub
2. Build Backend using `npm install`
3. Trivy Filesystem Scan
4. Docker Build and Push
5. Trivy Docker Image Scan
6. Deploy to Kubernetes

**Docker Image:** `salmansk7719/backend:latest`

### Security Integration

- SonarQube is integrated into the Frontend pipeline for source-code analysis.
- OWASP Dependency-Check scans Frontend dependencies.
- Trivy performs filesystem and Docker image vulnerability scans in both pipelines.

## Kubernetes Deployment

The Kubernetes cluster is provisioned and managed using KOPS.

Application components are deployed in the `three-tier` namespace.

### MongoDB

MongoDB is deployed manually using Kubernetes YAML manifests before Backend deployment.

| Resource | Name |
|---|---|
| Secret | `mongo-sec` |
| Persistent Volume | `mongo-pv` |
| Persistent Volume Claim | `mongo-volume-claim` |
| Deployment | `mongodb` |
| Service | `mongodb-svc` |
| Image | `mongo:4.4.6` |
| Port | `27017` |

The Persistent Volume Claim is verified to be in `Bound` state before proceeding with Backend deployment.

### Application Services

| Component | Service Port | Access |
|---|---:|---|
| Frontend | 30080 | NodePort |
| Backend | 30002 | NodePort |
| MongoDB | 27017 | Internal Service |

## Application Access

**Frontend URL:**

`http://<NODE-PUBLIC-IP>:30080`

**Backend API URL configured in Frontend:**

`http://<NODE-PUBLIC-IP>:30002/api/tasks`

The application is tested by creating To-Do tasks and verifying the stored records in MongoDB.

Database verification uses the `todo` database and `tasks` collection.

## Infrastructure Monitoring

Prometheus and Grafana are deployed on a separate Monitoring EC2 instance.

**Monitoring components:**

- Prometheus collects infrastructure metrics.
- Node Exporter exposes Linux host metrics.
- Grafana visualizes metrics through dashboards.

Node Exporter is configured on seven hosts:

1. Monitoring Server
2. Jenkins Machine
3. SonarQube Server
4. Kubernetes Workstation
5. Kubernetes Control Plane
6. Kubernetes Worker 1
7. Kubernetes Worker 2

Prometheus monitors its own endpoint and all seven Node Exporter endpoints, giving a total of eight targets.

**Grafana Dashboard:** Node Exporter Full — Dashboard ID `1860`

Metrics include CPU, memory, disk, network, system load and uptime.

This implementation covers Linux host-level monitoring, not Kubernetes pod-level monitoring or application log monitoring.

## Project Verification

- Jenkins Frontend and Backend pipelines executed.
- SonarQube analysis performed for Frontend.
- OWASP Dependency-Check and Trivy scans executed.
- Docker images pushed to Docker Hub.
- KOPS cluster validation completed.
- Kubernetes worker nodes reached `Ready` state.
- MongoDB deployment and service verified.
- MongoDB PVC reached `Bound` state.
- Frontend and Backend deployed on Kubernetes.
- To-Do application accessed through NodePort.
- Application records verified in MongoDB.
- Prometheus targets reported `UP`.
- Grafana dashboard displayed infrastructure metrics.

## Repository Structure

```text
3-tier-microservices-devsecops/
│
├── Application-Code/
├── architecture/
├── docs/
├── Jenkins-Pipeline-code/
├── Kubernetes-Manifest-file/
├── screenshots/
└── README.md
```

## Application Source Code

[Three-Tier-Web-Application – GitHub](https://github.com/salmansk7719/Three-Tier-Web-Application)
