# Project Workflow

## 1. AWS Infrastructure

The project infrastructure is hosted on AWS EC2.

| Instance | Responsibility |
|---|---|
| Jenkins-Machine | CI/CD pipeline execution |
| SonarQube-Server | Frontend code analysis |
| K8S-Workstation | Kubernetes cluster management using KOPS |
| Monitoring-Server | Prometheus and Grafana |

The Kubernetes cluster consists of one control plane and two worker nodes.

## 2. Source Code and CI/CD

Application source code is maintained in GitHub.

Jenkins is configured with separate pipelines for Frontend and Backend inside the `Prod Env` folder.

### Frontend Pipeline

1. Clone source code from GitHub main branch.
2. Perform SonarQube analysis.
3. Install dependencies using `npm install`.
4. Run OWASP Dependency-Check.
5. Perform Trivy filesystem scanning.
6. Build the Frontend Docker image.
7. Push the image to Docker Hub.
8. Scan the Docker image using Trivy.
9. Deploy the Frontend to Kubernetes.

**Image:** `salmansk7719/frontend:latest`

### Backend Pipeline

1. Clone source code from GitHub main branch.
2. Install dependencies using `npm install`.
3. Perform Trivy filesystem scanning.
4. Build the Backend Docker image.
5. Push the image to Docker Hub.
6. Scan the Docker image using Trivy.
7. Deploy the Backend to Kubernetes.

**Image:** `salmansk7719/backend:latest`

## 3. Kubernetes Cluster

KOPS is used to provision and manage the Kubernetes cluster on AWS.

The cluster is managed from the K8S-Workstation EC2 instance.

**Cluster configuration:**
- Cluster name: `test.k8s.local`
- Region: `ap-south-1`
- Control plane: 1
- Worker nodes: 2
- Application namespace: `three-tier`

Jenkins connects to Kubernetes using a kubeconfig stored in Jenkins Credentials.

## 4. MongoDB Deployment

MongoDB is deployed manually using Kubernetes YAML manifests.

MongoDB deployment is completed before Backend deployment.

Resources created:

- Secret: `mongo-sec`
- Persistent Volume: `mongo-pv`
- Persistent Volume Claim: `mongo-volume-claim`
- Deployment: `mongodb`
- Service: `mongodb-svc`

The PVC is checked for `Bound` status before proceeding.

## 5. Backend Deployment

After MongoDB is running, the Backend Jenkins pipeline is executed.

The Backend is deployed inside the `three-tier` namespace and exposed through NodePort `30002`.

## 6. Frontend Deployment

After Backend deployment, the Backend API endpoint is configured in the Frontend Deployment manifest.

Environment variable:

`REACT_APP_BACKEND_URL`

Configured URL format:

`http://<NODE-PUBLIC-IP>:30002/api/tasks`

The updated manifest is committed to the GitHub main branch before executing the Frontend pipeline.

The Frontend is deployed through Jenkins and exposed through NodePort `30080`.

## 7. Application Verification

The application is accessed through the Kubernetes worker node public IP.

**Frontend:**

`http://<NODE-PUBLIC-IP>:30080`

To-Do tasks are created through the application and checked in MongoDB.

Database verification:

- Database: `todo`
- Collection: `tasks`

## 8. Infrastructure Monitoring

Prometheus and Grafana are configured separately on the Monitoring-Server.

Node Exporter is installed on seven infrastructure hosts:

1. Monitoring-Server
2. Jenkins-Machine
3. SonarQube-Server
4. K8S-Workstation
5. Kubernetes Control Plane
6. Kubernetes Worker 1
7. Kubernetes Worker 2

Prometheus collects its own metrics and scrapes all seven Node Exporter endpoints.

**Total targets:** 8

Grafana uses Prometheus as its data source and displays the Node Exporter Full dashboard (ID: `1860`).

Metrics include CPU, memory, disk, network, system load and uptime.

Monitoring is limited to Linux host-level metrics; Kubernetes pod-level and application log monitoring are not included in this implementation.

## 9. Final Project Flow

```text
GitHub Source Code
        |
        v
   Jenkins CI/CD
        |
        v
Code Analysis and Security Scanning
        |
        v
    Docker Build
        |
        v
     Docker Hub
        |
        v
 Kubernetes Deployment
        |
        v
 React Frontend
        |
        v
 Node.js Backend
        |
        v
      MongoDB

Infrastructure Monitoring:
Node Exporter → Prometheus → Grafana
```