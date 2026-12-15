# 🚀 DevOps Mega Project – End-to-End DevSecOps & GitOps on AWS

An end-to-end DevOps project implementing Infrastructure as Code, CI/CD automation, DevSecOps practices, containerization, Kubernetes orchestration, and GitOps deployment on AWS.

This project uses Terraform to provision AWS infrastructure and an EC2 instance, Jenkins for CI/CD automation, Docker for containerization, SonarQube and Trivy for security and code quality, AWS EKS for Kubernetes orchestration, and ArgoCD for GitOps-based deployment.

---

## 📌 Project Overview

The objective of this project is to implement a real-world DevOps workflow by integrating infrastructure provisioning, continuous integration, security scanning, containerization, Kubernetes deployment, and monitoring.

The project covers the complete application delivery lifecycle, from AWS infrastructure provisioning to automated application deployment on Amazon EKS.

## 🎯 Project Objectives

- Provision AWS infrastructure using Terraform.
- Create and configure EC2 instances for DevOps tools.
- Automate CI/CD pipelines using Jenkins.
- Implement Jenkins Shared Libraries.
- Integrate security scanning into CI/CD.
- Perform static code analysis using SonarQube.
- Build and publish Docker images.
- Create and manage AWS EKS clusters.
- Implement GitOps using ArgoCD.
- Deploy and manage applications using Kubernetes.
- Monitor Kubernetes infrastructure using Prometheus and Grafana.

---

## 🏗️ Project Architecture

![observe](screenshots/devsecops.png)

```text
                  DEVELOPER
                      |
                      v
                   GitHub
                      |
                      v
             TERRAFORM (IaC)
                      |
                      v
                AWS INFRASTRUCTURE
                      |
                      v
                 EC2 INSTANCE
                      |
          +-----------+------------+
          |           |            |
          v           v            v
        Jenkins   SonarQube      Trivy
          |
          v
      Jenkins CI Pipeline
          |
    +-----+---------+
    |       |       |
    v       v       v
  Trivy   OWASP   SonarQube
  Scan    Scan    Analysis
    |       |       |
    +-------+-------+
            |
            v
        Quality Gate
            |
            v
       Docker Build
            |
            v
        Docker Hub
            |
            v
      Jenkins CD Pipeline
            |
            v
      GitOps Repository
            |
            v
          ArgoCD
            |
            v
         AWS EKS
            |
            v
       Kubernetes Pods
            |
       +----+-----+
       |          |
       v          v
    Frontend   Backend
                  |
                  v
               MongoDB
                  |
                  v
                Redis

       MONITORING
           |
      +----+----+
      |         |
   Prometheus Grafana
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Compute | Amazon EC2 |
| Kubernetes Service | Amazon EKS |
| Cluster Management | eksctl |
| Version Control | Git, GitHub |
| CI/CD | Jenkins |
| Pipeline Automation | Jenkins Shared Libraries |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Code Quality | SonarQube |
| Security Scanning | Trivy |
| Dependency Scanning | OWASP Dependency-Check |
| GitOps | ArgoCD |
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana |
| Application | MERN Stack |
| Database | MongoDB |
| Caching | Redis |

---

# ☁️ 1. Infrastructure Provisioning Using Terraform

Terraform is used to provision the AWS infrastructure required to host the DevOps environment.

Instead of manually creating the infrastructure through the AWS Console, Terraform automates the provisioning process using Infrastructure as Code (IaC).

### Infrastructure Components

- AWS VPC.
- Public and private subnets.
- Internet Gateway.
- Route tables and associations.
- Security groups.
- EC2 instance.
- S3 remote Terraform state backend.
- DynamoDB state locking.

### Terraform Workflow

```text
Terraform Configuration
         |
         v
    terraform init
         |
         v
   terraform validate
         |
         v
    terraform plan
         |
         v
   terraform apply
         |
         v
   AWS Infrastructure
         |
         v
      EC2 Instance
         |
         v
   Install DevOps Tools
```

### Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Review infrastructure changes:

```bash
terraform plan
```

Create AWS infrastructure:

```bash
terraform apply
```

View Terraform-managed resources:

```bash
terraform state list
```

Destroy infrastructure when required:

```bash
terraform destroy
```

### Purpose of Terraform in This Project

Terraform provides a repeatable and automated way to create the AWS infrastructure.

The Terraform-created EC2 instance is used as the DevOps server to configure and run tools such as:

- Jenkins
- SonarQube
- Trivy
- kubectl
- eksctl
- Helm
- ArgoCD CLI

---

# 🖥️ 2. EC2 Instance Configuration

After provisioning the EC2 instance using Terraform, connect to the instance through SSH.

Update the packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Git:

```bash
sudo apt install git -y
```

Install Docker:

```bash
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
```

Verify Docker:

```bash
docker --version
```

---

# ⚙️ 3. Jenkins Installation

Install Java:

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre -y

java -version
```

Add the Jenkins repository:

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Install Jenkins:

```bash
sudo apt update
sudo apt install jenkins -y
```

Start Jenkins:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Check Jenkins status:

```bash
sudo systemctl status jenkins
```

Jenkins runs on port 8080 by default.

---

# ☸️ 4. Kubernetes CLI Installation

Install kubectl:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify installation:

```bash
kubectl version --client
```

---

# 🚀 5. eksctl Installation

Install eksctl to manage Amazon EKS clusters:

```bash
curl --silent --location \
"https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
| tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin
```

Verify:

```bash
eksctl version
```

---

# ☸️ 6. AWS EKS Cluster Creation

Create an EKS cluster without a managed node group:

```bash
eksctl create cluster \
--name=wanderlust \
--region=us-east-2 \
--version=1.30 \
--without-nodegroup
```

Associate the IAM OIDC provider:

```bash
eksctl utils associate-iam-oidc-provider \
--region us-east-2 \
--cluster wanderlust \
--approve
```

### Create EKS Worker Node Group

```bash
eksctl create nodegroup \
--cluster=wanderlust \
--region=us-east-2 \
--name=wanderlust \
--node-type=c7i-flex.large \
--nodes=1 \
--nodes-min=1 \
--nodes-max=2 \
--node-volume-size=29 \
--ssh-access \
--ssh-public-key=eks-nodegroup-key1
```

Verify cluster:

```bash
kubectl get nodes
kubectl get pods -A
```

---

# 🔐 7. SonarQube Installation

Run SonarQube using Docker:

```bash
docker run -d \
--name SonarQube-Server \
-p 9000:9000 \
-v sonarqube_data:/opt/sonarqube/data \
-v sonarqube_extensions:/opt/sonarqube/extensions \
-v sonarqube_logs:/opt/sonarqube/logs \
sonarqube:community
```

Verify:

```bash
docker ps
```

SonarQube runs on port 9000.

---

# 🛡️ 8. Trivy Installation

Install Trivy using the installation script:

```bash
curl -sfL \
https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh \
| sudo sh -s -- -b /usr/local/bin v0.77.0
```

Verify:

```bash
trivy --version
```

Trivy is used in Jenkins to scan application filesystems and container images for vulnerabilities.

---

# 🔄 9. ArgoCD Installation

Create the ArgoCD namespace:

```bash
kubectl create namespace argocd
```

Install ArgoCD:

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Install ArgoCD CLI:

```bash
sudo curl --silent --location \
-o /usr/local/bin/argocd \
https://github.com/argoproj/argo-cd/releases/download/v2.4.7/argocd-linux-amd64

sudo chmod +x /usr/local/bin/argocd
```

Check services:

```bash
kubectl get svc -n argocd
```

Expose ArgoCD using NodePort:

```bash
kubectl patch svc argocd-server \
-n argocd \
-p '{"spec":{"type":"NodePort"}}'
```

Retrieve initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d; echo
```

### Connect ArgoCD to EKS

Login:

```bash
argocd login <ARGOCD_SERVER>:<NODEPORT> --username admin
```

Add the EKS cluster:

```bash
argocd cluster add awsforeks@wanderlust.us-east-2.eksctl.io \
--name wanderlust-eks-cluster
```

---

# 📊 10. Prometheus and Grafana Installation

Install Helm:

```bash
curl -fsSL -o get_helm.sh \
https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

chmod 700 get_helm.sh

bash get_helm.sh
```

Add Prometheus Helm repository:

```bash
helm repo add prometheus-community \
https://prometheus-community.github.io/helm-charts

helm repo update
```

Create monitoring namespace:

```bash
kubectl create namespace monitoring
```

Install Prometheus and Grafana:

```bash
helm install stable prometheus-community/kube-prometheus-stack \
-n monitoring
```

Verify pods:

```bash
kubectl get pods -n monitoring
```

Verify services:

```bash
kubectl get svc -n monitoring
```

Expose Prometheus using NodePort:

```bash
kubectl patch svc stable-kube-prometheus-sta-prometheus \
-n monitoring \
-p '{"spec":{"type":"NodePort"}}'
```

Expose Grafana using NodePort:

```bash
kubectl patch svc stable-grafana \
-n monitoring \
-p '{"spec":{"type":"NodePort"}}'
```

Retrieve Grafana password:

```bash
kubectl get secret -n monitoring stable-grafana \
-o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

Prometheus is used for metrics collection, while Grafana provides dashboards and visualization.

---

# 🔄 11. Jenkins CI/CD Pipeline

The Jenkins pipeline automates the application build, security scanning, Docker image creation, and image publishing process.

The pipeline uses a Jenkins Shared Library:

```groovy
@Library('Shared') _
```

### CI Pipeline Stages

| Stage | Description |
|---|---|
| Parameter Validation | Validates Docker image tags |
| Workspace Cleanup | Cleans Jenkins workspace |
| Git Checkout | Clones application source code |
| Trivy Scan | Filesystem vulnerability scanning |
| OWASP Scan | Dependency vulnerability analysis |
| SonarQube Analysis | Static code analysis |
| Quality Gate | Validates code quality |
| Environment Setup | Configures application environment |
| Docker Build | Builds frontend and backend images |
| Docker Push | Publishes images to Docker Hub |

### Docker Images

```text
logaomajay/wanderlust-frontend-beta
logaomajay/wanderlust-backend-beta
```

### Pipeline Parameters

```text
FRONTEND_DOCKER_TAG
BACKEND_DOCKER_TAG
```

Jenkins uses these parameters to manage Docker image versions.

---

# 🐳 12. Docker Containerization

The application frontend and backend are containerized separately.

Key implementations:

- Separate Dockerfiles for frontend and backend.
- Docker image versioning.
- Automated Docker builds.
- Docker Hub authentication.
- Automated image publishing.
- Environment variable configuration.

---

# 🔁 13. GitOps Deployment Using ArgoCD

The project uses GitOps principles for continuous application deployment.

### Deployment Workflow

1. Jenkins builds frontend and backend Docker images.
2. Jenkins pushes images to Docker Hub.
3. Deployment configuration is updated in the GitOps repository.
4. ArgoCD monitors the Git repository.
5. ArgoCD detects configuration changes.
6. ArgoCD synchronizes the Kubernetes resources.
7. Kubernetes deploys the updated application.

### Verify ArgoCD Applications

```bash
kubectl get applications -n argocd
```

### Verify Kubernetes Resources

```bash
kubectl get nodes

kubectl get pods -A

kubectl get deployments -A

kubectl get services -A
```

---

# 📈 14. Monitoring and Observability

Prometheus and Grafana are used to monitor the Kubernetes environment.

**Prometheus**
- Collects Kubernetes metrics.
- Monitors cluster resources.
- Provides metrics for querying.

**Grafana**
- Visualizes infrastructure metrics.
- Provides monitoring dashboards.
- Helps analyze resource utilization.

---

## 📂 Repository Structure

```text
devops-mega-project/
│
├── Assets/
│   └── screenshots/
│
├── Automations/
│   ├── updatebackendnew.sh
│   └── updatefrontendnew.sh
│
├── GitOps/
│   └── GitOps configurations
│
├── backend/
│   ├── Dockerfile
│   └── Application files
│
├── database/
│   └── Database configurations
│
├── frontend/
│   ├── Dockerfile
│   └── Application files
│
├── kubernetes/
│   └── Kubernetes manifests
│
├── Jenkinsfile
├── docker-compose.yml
├── package.json
├── package-lock.json
└── README.md
```



## 🧠 Challenges and Learnings

Through this project, I gained practical experience in:

- Provisioning AWS infrastructure using Terraform.
- Configuring remote Terraform state management.
- Managing EC2 instances and security groups.
- Installing and configuring DevOps tools on EC2.
- Creating and managing Amazon EKS clusters.
- Building Jenkins CI/CD pipelines.
- Implementing Jenkins Shared Libraries.
- Integrating security scanning into CI/CD.
- Configuring SonarQube quality gates.
- Managing Docker images and registries.
- Implementing GitOps using ArgoCD.
- Deploying applications on Kubernetes.
- Monitoring Kubernetes clusters using Prometheus and Grafana.
- Troubleshooting infrastructure, networking, and deployment issues.

---

## 📸 Project Screenshots

![AWS Infrastructure](screenshots/terra1.png)
![jenkins](screenshots/j1.png)
![jenkins](screenshots/j2.png)
![jenkins](screenshots/j10.png)
![jenkins](screenshots/j11.png)
![docker](screenshots/dockerhub.png)
![docker](screenshots/git1.png)
![sonar](screenshots/sonar.png)
![argo](screenshots/argo.png)
![argo](screenshots/argocd2.png)
![expose](screenshots/web.png)
![expose](screenshots/web1.png)
![observe](screenshots/promutus1.png)
![observe](screenshots/grafana2.png)
![observe](screenshots/grafana3.png)
![observe](screenshots/grafana4.png)
![observe](screenshots/grafana5.png)


## 👨‍💻 Author

**Ajay**

DevOps Engineer | AWS | Terraform | Jenkins | Docker | Kubernetes | DevSecOps | GitOps

GitHub: [Ajaylogaom1](https://github.com/Ajaylogaom1)

Project Repository:

[DevOps Mega Project](https://github.com/Ajaylogaom1/devops-mega-project)

---

This project is licensed under the MIT License.

⭐ If you find this project useful, consider giving this repository a star!
