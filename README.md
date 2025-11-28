# DevOps Project Roadmap

*From zero to possible senior level*

You do not need to finish every single thing perfectly, but if you can do most of these projects and show them well on GitHub, you will look very strong.

---

## 0. Groundwork Projects

### 0.1 Linux Survival Kit

* **Goal**: Be very comfortable with a remote Linux server
* **What to build**:

  * A single VPS that runs a simple web app (any stack you like)
* **Tasks**:

  * Create users, SSH keys, groups, permissions
  * Set up firewall with `ufw`
  * Use `systemd` to run your app as a service
  * Use `nginx` as reverse proxy with HTTPS (Let us Encrypt)

---

### 0.2 Git and Collaboration Playground

* **Goal**: Show you can work in a team
* **What to build**:

  * One repo with a fake team workflow
* **Tasks**:

  * Use branches, pull requests, reviews, tags and releases
  * Write a clear `CONTRIBUTING.md`
  * Protect `main` branch and require status checks

---

### 0.3 Scripting Toolkit

* **Goal**: Automate boring work
* **What to build**:

  * A repo called something like `devops-scripts`
* **Tasks**:

  * Bash or Python scripts to

    * Set up a new server
    * Backup a folder or database
    * Rotate logs
  * Add simple tests where possible
  * Add a clean README

---

## 1. Junior DevOps Projects

### 1.1 Dockerise a Web App

* **Goal**: Learn container basics
* **What to build**:

  * Take any app you have and run it in Docker
* **Tasks**:

  * Write a `Dockerfile`
  * Use `docker-compose` for app plus database
  * Use environment variables for config
  * Push images to Docker Hub or GitHub Container Registry

---

### 1.2 Simple CI Pipeline

* **Goal**: Basic CI for tests and build
* **What to build**:

  * GitHub Actions or GitLab CI for the app above
* **Tasks**:

  * Run tests on every push and pull request
  * Build Docker image on push to `main`
  * Store build artefacts

---

### 1.3 One Click VM Deploy

* **Goal**: Basic CD to a single server
* **What to build**:

  * A pipeline that deploys your Docker app to a VPS
* **Tasks**:

  * On push to `main`

    * Build image
    * Push to registry
    * SSH into server and pull latest image
    * Restart container with zero or low downtime
  * Document rollback steps

---

### 1.4 Logs and Basic Monitoring

* **Goal**: See what your app is doing
* **What to build**:

  * Simple monitoring stack for your app
* **Tasks**:

  * Collect logs from app and `nginx` into one place
  * Add basic metrics

    * CPU, memory, request count, error count
  * Show one or two dashboards

---

## 2. Intermediate DevOps Projects

### 2.1 Terraform Cloud Starter

* **Goal**: Create cloud resources with code
* **What to build**:

  * Small Terraform project on AWS, Azure or GCP
* **Tasks**:

  * Define network, subnets, security groups
  * Create one or two VMs
  * Output IPs and connection data
  * Add `terraform fmt`, `validate` and `plan` in CI

---

### 2.2 Ansible Server Config

* **Goal**: Configure servers in a repeatable way
* **What to build**:

  * Ansible playbooks to set up app servers
* **Tasks**:

  * Install Docker, `nginx`, monitoring agent
  * Create users, SSH keys, basic hardening
  * Use inventories for `dev`, `staging`, `prod`

---

### 2.3 Terraform plus Ansible Full Flow

* **Goal**: Infra as code from zero to running app
* **What to build**:

  * Terraform to create VMs
  * Ansible to configure them and deploy app
* **Tasks**:

  * Run `terraform apply` to create infra
  * Run `ansible-playbook` to install and deploy
  * Document the full flow with one diagram

---

### 2.4 Production Like CI/CD

* **Goal**: Multi stage pipeline
* **What to build**:

  * CI/CD with at least three stages
* **Tasks**:

  * `build and test` on all branches
  * `deploy to staging` on merge to `develop`
  * `deploy to production` on tag or manual approval
  * Add notifications to Slack or email

---

### 2.5 App Health Monitoring and Alerts

* **Goal**: Detect problems before users complain
* **What to build**:

  * Monitoring and alerting for app on VM or containers
* **Tasks**:

  * Metrics: response time, error rate, throughput
  * Dashboards for infra and app
  * Alerts for high error rate or downtime

---

## 3. Kubernetes Focused Projects

### 3.1 Local Kubernetes Lab

* **Goal**: Learn core Kubernetes objects
* **What to build**:

  * Run app on `minikube` or `kind`
* **Tasks**:

  * Deployment, Service, Ingress
  * ConfigMaps and Secrets
  * Rolling updates and rollbacks
  * Use `kubectl` daily

---

### 3.2 Production Style Cluster

* **Goal**: Work with a managed Kubernetes service
* **What to build**:

  * App deployed to EKS, AKS or GKE
* **Tasks**:

  * Use Terraform to create cluster and node groups
  * Use `Ingress` with HTTPS
  * Use separate namespaces for `dev` and `prod`

---

### 3.3 GitOps Deployment

* **Goal**: Cluster driven by Git
* **What to build**:

  * GitOps with Argo CD or Flux
* **Tasks**:

  * One repo for app code
  * One repo for Kubernetes manifests or Helm charts
  * When manifests repo changes, cluster updates itself
  * Show sync history and rollback

---

### 3.4 Observability in Kubernetes

* **Goal**: See inside cluster and apps
* **What to build**:

  * Full observability stack on the cluster
* **Tasks**:

  * Metrics: Prometheus plus Grafana
  * Logs: Loki or ELK stack
  * Traces: optional, but a plus
  * Dashboards for

    * Cluster health
    * App health
    * Ingress traffic

---

## 4. Security and Reliability Projects

### 4.1 Secure CI/CD

* **Goal**: Add basic security to pipelines
* **What to build**:

  * Security checks in existing CI pipelines
* **Tasks**:

  * Dependency scanning for known CVEs
  * Docker image scanning
  * Secrets check so no keys get into Git

---

### 4.2 Secrets Management

* **Goal**: Handle secrets in a safe way
* **What to build**:

  * Use cloud secret manager or HashiCorp Vault
* **Tasks**:

  * Store DB passwords and API keys
  * Use short lived tokens where possible
  * Integrate with app in Kubernetes or on VM

---

### 4.3 High Availability Setup

* **Goal**: Keep app up during failures
* **What to build**:

  * Simple app with high availability
* **Tasks**:

  * At least two instances across zones
  * Load balancer in front
  * Health checks and automatic restart
  * Show what happens if one node fails

---

### 4.4 Backup and Restore Plan

* **Goal**: Prove you can recover from disaster
* **What to build**:

  * Backup system for database and files
* **Tasks**:

  * Daily backups to object storage
  * Script to restore backup into new environment
  * Test restore and document time to recover

---

## 5. Senior Level Portfolio Projects

### 5.1 Multi Service Platform

* **Goal**: Design and run a small platform
* **What to build**:

  * 3 to 5 microservices on Kubernetes or VMs
* **Tasks**:

  * API gateway or ingress
  * Central logging and shared monitoring
  * Shared CI templates for all services
  * Blue green or canary deployments for at least one service

---

### 5.2 Cost Aware Infrastructure

* **Goal**: Balance cost and reliability
* **What to build**:

  * Infra with cost monitoring and rightsizing
* **Tasks**:

  * Tag all resources for cost tracking
  * Use smaller instances or autoscaling where suitable
  * Show monthly cost estimate and how you cut it down

---

### 5.3 DevEx and Internal Tools

* **Goal**: Make life easier for developers
* **What to build**:

  * Internal CLI or web dashboard for common DevOps tasks
* **Tasks**:

  * One command to deploy to staging
  * One command to see logs for a service
  * Simple UI for checking status of services and pipelines

---

### 5.4 Full Case Study

* **Goal**: Look like a senior who sees the whole picture
* **What to build**:

  * One flagship project that combines most of the above
* **Content**:

  * Problem you solved
  * Architecture diagram
  * Tech choices and why
  * CI/CD design
  * Infra as code
  * Monitoring and alerts
  * Security and backup plan
  * What you would improve with more time

---

If you like, next step I can take one of your current apps and map it to this list so you know which projects to tackle first and reuse as much code as possible.
