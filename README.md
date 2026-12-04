# DevOps CI/CD Pipeline

Fully automated commit-to-deployment pipeline built with Jenkins, Maven, SonarQube, Nexus, Docker, and Kubernetes on Ubuntu Jammy VM.

---

## Pipeline Overview


"C:\Users\srush\OneDrive\Pictures\cicd automation 2.jpeg"
---

## SonarQube Analysis Stage

![SonarQube Analysis](diagrams/sonarqube-stage.png)

---

## Pipeline Stages

| Stage | Tool | What it does |
|---|---|---|
| Build | Maven | `mvn clean install`, archives WAR |
| Unit Test | Maven | `mvn test` |
| Integration Test | Maven | `mvn verify` |
| Code Analysis | Checkstyle | Static style checks |
| Quality Gate | SonarQube | Aborts pipeline if quality fails |
| Artifact Upload | Nexus | Publishes versioned artifact |

---

## Tech Stack

- **CI/CD:** Jenkins
- **Build:** Maven
- **Code Quality:** SonarQube + Checkstyle
- **Artifact Registry:** Nexus Repository Manager
- **Containerization:** Docker
- **Orchestration:** Kubernetes (Ubuntu Jammy VM)

---

## Infrastructure

- Deployed on Ubuntu Jammy VM
- Docker containers for isolated environments
- Kubernetes manifests for orchestration with HPA and load-balanced services
- Prometheus + Grafana for monitoring
