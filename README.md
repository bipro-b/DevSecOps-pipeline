---

# Full Stack MERN APP – CI/CD DevSecOps on AWS EKS

![CI](./images/ci.png)
![CD](./images/cd.png)
![Blue Ocean](./images/blue-ocean.png)
![ArgoCD](./images/argo.png)
![Grafana](./images/grafana.png)
![Security](./images/security.png)

---

## 📘 Project Overview

This project implements a complete **DevSecOps pipeline** for a Full Stack MERN application using modern CI/CD, security scanning, GitOps, and Kubernetes automation.

🎥 **Project Walkthrough Video:**
👉 [https://youtu.be/ER1emEkOhMk?si=dvyDM45B0tOG3sXV](https://youtu.be/ER1emEkOhMk?si=dvyDM45B0tOG3sXV)

---

## 🚀 Tech Stack Used

* **GitHub** – Version Control
* **Docker** – Containerization
* **Jenkins** – Continuous Integration
* **ArgoCD** – GitOps & Continuous Deployment
* **OWASP Dependency-Check** – Dependency Vulnerability Scan
* **SonarQube** – Code Quality & Static Analysis
* **Trivy** – Filesystem & Image Vulnerability Scanner
* **AWS EKS** – Managed Kubernetes Cluster
* **Helm** – Monitoring Setup (Grafana + Prometheus)

---

## 📋 Pre-Requisites

> Deployment Region Used: **us-west-2 (Oregon)** — you can use your preferred region.

### 1. Create Master/Build Machine (Manual or Terraform)

* **1 EC2 instance (t2.large, 2vCPU, 8GB RAM, 30GB storage)**
* This machine will host Jenkins, eksctl, SonarQube, Trivy, and will create/operate EKS.

### 2. Open All Required Security Group Ports

| Port Range    | Source    | Description      |
| ------------- | --------- | ---------------- |
| 22            | 0.0.0.0/0 | SSH              |
| 443           | 0.0.0.0/0 | HTTPS            |
| 30000 – 32767 | 0.0.0.0/0 | NodePort         |
| 25            | 0.0.0.0/0 | SMTP             |
| 3000 – 10000  | 0.0.0.0/0 | Registered Ports |
| 6443          | 0.0.0.0/0 | Kubernetes API   |
| 80            | 0.0.0.0/0 | HTTP             |
| 465           | 0.0.0.0/0 | SMTPS            |

---

## 🐳 Install & Configure Docker

```bash
sudo apt update
sudo apt-get install docker.io -y
sudo usermod -aG docker ubuntu && newgrp docker
sudo reboot
# OR
sudo chmod 777 /var/run/docker.sock
```

---

# 🏗️ Install & Configure Jenkins (Master Machine)

### Remove cached Jenkins repo if exists

```bash
sudo rm -f /etc/apt/sources.list.d/jenkins.list
sudo rm -f /usr/share/keyrings/jenkins-keyring.asc
```

### Install Java + Jenkins

```bash
sudo apt update -y
sudo apt install fontconfig openjdk-17-jre -y

sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update -y
sudo apt install jenkins -y
```

### Get Jenkins initial admin password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Install **Suggested Plugins**.

---

# 🔐 Configure AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install
aws configure
```

---

# 🔑 IAM Role for EC2 (mega-ec2-role)

Create IAM Role → attach **AdministratorAccess** → attach to EC2 instance.

---

# ☸️ Create AWS EKS Cluster (Using eksctl)

### Install kubectl

```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin
```

### Install eksctl

```bash
curl --silent --location \
"https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
| tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
```

### Create cluster

```bash
eksctl create cluster --name=mega --region=us-west-2 --version=1.30 --without-nodegroup
```

### Add Node Group (2 nodes)

```bash
eksctl create nodegroup --cluster=mega --region=us-west-2 \
--name=mega --node-type=t2.large --nodes=2 --nodes-min=2 --nodes-max=2 \
--node-volume-size=29 --ssh-access --ssh-public-key=eks-nodegroup-key
```

---

# 🔍 Install SonarQube

```bash
docker pull sonarqube:community

docker run -d --name sonarqube -p 9000:9000 \
-e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true sonarqube:community
```

Login at **http://<EC2-IP>:9000**
Default: **admin / admin**

---

# 🛡️ Install Trivy

```bash
sudo apt update -y && sudo apt install -y wget curl apt-transport-https gnupg lsb-release

curl -fsSL https://aquasecurity.github.io/trivy-repo/deb/public.key | \
sudo gpg --dearmor -o /usr/share/keyrings/trivy-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/trivy-archive-keyring.gpg] \
https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | \
sudo tee /etc/apt/sources.list.d/trivy.list > /dev/null

sudo apt update -y
sudo apt install -y trivy
```

---

# 📧 Configure Email Notifications

Follow:
[https://docs.google.com/document/d/1dFRT_RP4yhHcCMiZug1mMVc3XWnDap8g4iMR8XLIAHw/view](https://docs.google.com/document/d/1dFRT_RP4yhHcCMiZug1mMVc3XWnDap8g4iMR8XLIAHw/view)

---

# 🔧 Install Jenkins Plugins

* OWASP Dependency-Check
* SonarQube Scanner
* Docker
* Pipeline: Stage View
* Blue Ocean

---

# 🏛️ Configure SonarQube Token & Webhook

Add token → Jenkins credentials → System → SonarQube Server
Webhook in SonarQube:

```
http://<JENKINS-IP>:8080/sonarqube-webhook
```

---

# 🔐 Add GitHub PAT in Jenkins

Kind: **Username with password**

---

# 🚀 Install ArgoCD on EKS

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch svc argocd-server -n argocd \
-p '{"spec": {"type": "NodePort"}}'
```

Get password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-o jsonpath="{.data.password}" | base64 -d
```

---

# 🔗 Connect Repo & Cluster in ArgoCD

ArgoCD GUI → Repositories → Add
Terminal:

```bash
argocd login <ARGOCD-IP:NODEPORT> --username admin
argocd cluster add <kubectl-context-name> --name mega-ekscluster
```

---

# 🧩 Create ArgoCD Application

* Source: GitHub Repo
* Path: `kubernetes/`
* Auto-Sync, Prune, Self Heal = **Enabled**
* Destination: EKS Cluster
* Namespace: **mega**

---

# 🌐 Open NodePort Services on Worker Nodes

```
backend: 31100
frontend: 31000
```

---

# 🧪 Jenkins Shared Library

```
Repo: https://github.com/bipro-b/jenkins-shared-library
```

---

# 🔄 Setup CI Pipeline & CD Pipeline

Jenkins → New Item → Pipeline
Use Jenkinsfile from repo.

---

# 📡 Monitoring Setup (Prometheus + Grafana via Helm)

Install Helm:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

Add repos & install:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
kubectl create namespace prometheus
helm install stable prometheus-community/kube-prometheus-stack -n prometheus
```

Expose Prometheus & Grafana via NodePort by editing svc:

```bash
kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus
kubectl edit svc stable-grafana -n prometheus
```

Grafana admin password:

```bash
kubectl get secret --namespace prometheus \
stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

---

# 🧹 Clean Up (Highly Recommended)

```bash
eksctl delete cluster --name=mega --region=us-west-2
# Then delete the Master EC2 instance
```

---

