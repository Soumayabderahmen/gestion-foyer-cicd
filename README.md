# 🚀 Gestion Foyer – CI/CD Microservices (Spring Boot)

Ce projet met en place un **pipeline CI/CD automatisé** pour une application backend **Spring Boot** conteneurisée, déployée sur **Kubernetes**, avec :
- automatisation des builds & tests (**JUnit**),
- analyse qualité (**SonarQube**),
- conteneurisation (**Docker**),
- déploiement (**Kubernetes**),
- supervision (**Prometheus** & **Grafana**).

> Repo orienté DevOps/DevSecOps : Jenkins Pipeline as Code + manifests Kubernetes.

---

## ✅ Fonctionnalités
- Pipeline **Jenkins** versionné via `Jenkinsfile`
- Build Spring Boot (Maven) + tests JUnit
- Analyse qualité avec SonarQube
- Build image Docker via `Dockerfile`
- Déploiement Kubernetes via manifests YAML (backend + DB)
- Stack locale possible via `docker-compose.yml`
- Préparation dashboard Kubernetes + RBAC Jenkins (YAML)

---

## 🧱 Technologies
- **Backend** : Spring Boot (Java), Maven, JUnit
- **CI/CD** : Jenkins (Pipeline as Code)
- **Qualité** : SonarQube
- **Container** : Docker, Docker Compose
- **Orchestration** : Kubernetes (Deployments, ConfigMap, Secrets, PV/PVC, RBAC)
- **Monitoring** : Prometheus, Grafana

---

## 📁 Structure du repository
- `src/` : code source Spring Boot :contentReference[oaicite:1]{index=1}
- `pom.xml` : configuration Maven :contentReference[oaicite:2]{index=2}
- `Dockerfile` : build image backend :contentReference[oaicite:3]{index=3}
- `docker-compose.yml` : exécution locale (services) :contentReference[oaicite:4]{index=4}
- `Jenkinsfile` : pipeline CI/CD Jenkins :contentReference[oaicite:5]{index=5}
- `backend-deployment.yaml` : déploiement backend Kubernetes :contentReference[oaicite:6]{index=6}
- `db-deployment.yaml` : déploiement base de données Kubernetes :contentReference[oaicite:7]{index=7}
- `mysql-configMap.yaml` : configuration MySQL :contentReference[oaicite:8]{index=8}
- `mysql-secrets.yaml` : secrets MySQL :contentReference[oaicite:9]{index=9}
- `mysql-pv-pvc.yaml` : stockage persistant MySQL (PV/PVC) :contentReference[oaicite:10]{index=10}
- `jenkins-role.yaml` : RBAC Jenkins (K8s) :contentReference[oaicite:11]{index=11}
- `dashboard-*.yaml` : ressources dashboard K8s (serviceaccount/clusterrolebinding/adminuser) :contentReference[oaicite:12]{index=12}

---

## ⚙️ Prérequis
- Java 17+ (ou version selon projet)
- Maven
- Docker + Docker Compose
- Un cluster Kubernetes (Minikube / Kind / ou cluster distant)
- Jenkins + plugins (Pipeline, Git, Docker, Kubernetes, SonarQube)
- SonarQube (serveur + token)
- (Optionnel) Prometheus & Grafana

---

## ▶️ Exécution en local (Maven)
```bash
mvn clean test
mvn spring-boot:run
