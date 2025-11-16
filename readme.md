# ProShop E-Commerce Platform

## Project Overview

ProShop is a full-stack **MERN** (MongoDB, Express.js, React, Node.js) e-commerce application with a comprehensive DevOps pipeline, cloud-native infrastructure, and enterprise-grade monitoring stack. The project demonstrates modern software development practices, combining application development with enterprise-level DevOps methodologies, containerization, orchestration, cloud deployment strategies, and observability using **Prometheus** and **Grafana**.

![alt text](<Pro shop.drawio (1).drawio.svg>)

---

## Application Stack

### Frontend

* **React.js** with Redux Toolkit for state management
* **React Router** for client-side routing
* **React Bootstrap** for responsive UI components
* **RTK Query** for efficient data fetching and caching
* **PayPal SDK** integration for payment processing

### Backend

* **Node.js** with Express.js framework
* **MongoDB** with Mongoose ODM
* **JWT** (JSON Web Tokens) for authentication
* **bcrypt.js** for password hashing
* **Multer** for file upload handling
* Cookie-based session management
* **prom-client** for Prometheus metrics exposition

---

## Core Features

* Full shopping cart functionality with persistent storage
* User authentication and authorization (JWT-based)
* Product catalog with search, pagination, and filtering
* Product reviews and rating system
* Admin dashboard for product, user, and order management
* PayPal payment integration
* Order tracking and delivery status management
* Image upload and management system

---

## DevOps Technology Stack

### 1. Containerization

* Docker multi-stage builds for optimized production images
* Docker Compose for local development orchestration
* Layer caching optimization for faster builds
* Production-ready container images with minimal attack surface

### 2. Container Orchestration

* Kubernetes for production-grade orchestration
* StatefulSets for MongoDB and Prometheus with persistent storage
* Deployments for stateless application components
* Services (ClusterIP, NodePort) for networking
* ConfigMaps & Secrets for secure configuration
* Persistent Volume Claims for database and metrics data
* DaemonSets for node-level monitoring (node-exporter)

### 3. Infrastructure as Code (IaC)

* Terraform for AWS infrastructure provisioning:

  * AWS EKS cluster creation
  * VPC with public/private subnets across availability zones
  * NAT Gateways for secure outbound access
  * Security Groups and least-privilege policies
  * IAM Roles & Policies (IRSA)
  * S3 backend for Terraform state management
  * DynamoDB for state locking
  * AWS Load Balancer Controller via Helm
  * EBS volumes for Prometheus & Grafana persistence

### 4. CI/CD Pipeline

* GitLab CI/CD with multi-stage pipeline:

  * Install → Test → Build → Security Scan → Push → Deploy → Notify
  * Dependency caching for faster builds
  * Parallel job execution for frontend and backend
  * Conditional execution (feature branch vs main)
  * Artifact management (Docker images & reports)
  * Automated Kubernetes manifest updates (GitOps style)

### 5. Security Scanning

* **Trivy**: container vulnerability scanning (image + filesystem)
* **npm audit**: Node.js dependency scanning (frontend & backend)
* **Gitleaks**: secret scanning in repository
* **NJSScan**, **Semgrep**, **Retire.js**, **tfsec** for additional code & IaC security

### 6. Configuration Management

* **Ansible**:

  * Cross-platform deployment (Debian/Ubuntu, RHEL/CentOS/Fedora)
  * Docker installation and configuration
  * Docker Compose stack deployment
  * Idempotent playbooks and environment-specific variables

### 7. Monitoring & Observability

* **Prometheus**:

  * Metrics collection and storage (time-series database)
  * Pull-based model, service discovery
  * PromQL queries and Alertmanager integration
* **Grafana**:

  * Multi-datasource dashboards (Kubernetes, Node exporter, MongoDB)
  * Custom dashboards for application metrics
  * Alerting and GitOps-managed provisioning

