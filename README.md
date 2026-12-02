# GitOps-Based Kubernetes Deployment Using ArgoCD

A hands-on GitOps project that automates Kubernetes application deployment using **GitHub, Docker, Helm, Kubernetes, and ArgoCD**.

The project demonstrates how application changes committed to a GitHub repository can be automatically detected and deployed to a Kubernetes cluster through ArgoCD.

## Project Overview

This project implements a GitOps workflow where GitHub acts as the single source of truth for Kubernetes application configuration.

Whenever the application image version is updated in the Git repository, ArgoCD detects the change and synchronizes the desired configuration with the Kubernetes cluster.

It also demonstrates version updates, rolling deployments, application health checks, and Git-based rollback.

## Architecture

```mermaid
flowchart LR
    A[Developer] --> B[GitHub Repository]
    B --> C[ArgoCD]
    C --> D[Helm Chart]
    D --> E[Kubernetes Cluster]
    E --> F[Deployment]
    F --> G[Pods]
    G --> H[NGINX Web Application]
    I[Docker Hub] --> G
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Git & GitHub | Source code and version control |
| Docker | Containerization |
| Docker Hub | Container image registry |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Helm | Kubernetes application packaging |
| ArgoCD | GitOps continuous delivery |
| NGINX | Web application server |
| PowerShell | Command-line operations |

## Project Structure

```text
gitops-argocd-project/
│
├── application/
│   ├── index.html
│   └── Dockerfile
│
├── helm/
│   └── webapp/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
│
├── argocd/
│   └── application.yaml
│
├── screenshots/
│
├── .gitignore
└── README.md
```

## Implementation Workflow

### 1. Application and Docker Image

- Created a simple static web application using HTML.
- Created a Dockerfile using the NGINX Alpine image.
- Built and tested the Docker image locally.
- Pushed application images to Docker Hub.

### 2. Kubernetes Deployment Using Helm

- Created a Helm chart for the web application.
- Configured Kubernetes Deployment and Service resources.
- Configured two application replicas.
- Added readiness and liveness probes.
- Defined CPU and memory resource requests and limits.

### 3. ArgoCD GitOps Integration

- Installed ArgoCD in the Minikube cluster.
- Created an ArgoCD Application manifest.
- Connected ArgoCD to the GitHub repository.
- Configured automated synchronization.
- Enabled automatic pruning and self-healing.
- Configured the application to deploy into the `gitops-demo` namespace.

### 4. Application Version Update

- Updated the application from v1 to v2.
- Built and pushed the v2 Docker image.
- Updated the image tag in the Helm values file.
- Committed and pushed the changes to GitHub.
- ArgoCD detected the new Git revision and synchronized the deployment.
- Verified that Kubernetes deployed the v2 image.

### 5. Git-Based Rollback

- Used Git revert to reverse the application version update.
- Pushed the rollback commit to GitHub.
- ArgoCD detected the updated repository state.
- Kubernetes automatically returned the application to v1.
- Verified the rollback through the running deployment and browser.

## Key Configuration

**ArgoCD automated sync:**

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  syncOptions:
    - CreateNamespace=true
```

**Application deployment:**

- Kubernetes namespace: `gitops-demo`
- Deployment: `gitops-webapp-webapp`
- Replicas: 2
- Container image: `swaroop56/gitops-webapp`
- Application server: NGINX
- Service type: NodePort

## Screenshots

Screenshots demonstrating the deployment and GitOps workflow are available in the `screenshots/` directory.

Add screenshots using the following format after saving them with the corresponding filenames:

```markdown
![ArgoCD Dashboard](screenshots/01-argocd-dashboard.png)

![Kubernetes Pods](screenshots/02-kubernetes-pods.png)

![Application Version 1](screenshots/03-application-v1.png)

![Application Version 2](screenshots/04-application-v2.png)

![GitHub Commit History](screenshots/06-github-commits.png)
```

## Key Outcomes

- Implemented a GitOps-based Kubernetes deployment workflow.
- Integrated GitHub with ArgoCD.
- Deployed a containerized web application using Helm.
- Configured automated synchronization and self-healing.
- Successfully deployed application versions v1 and v2.
- Demonstrated Git-based rollback and verified the restored v1 deployment.
- Managed a two-replica Kubernetes application.

## Future Enhancements

- Integrate Prometheus and Grafana for monitoring.
- Add automated testing and CI using Jenkins or GitHub Actions.
- Implement ingress and HTTPS.
- Extend the deployment to a cloud-based Kubernetes environment.

## Author

**Jyothi Swaroop Makina**

- GitHub: https://github.com/Swaroop-93
- LinkedIn: https://www.linkedin.com/in/jyothi-swaroop-makina-3a158a35b

