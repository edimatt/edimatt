# Hi, I'm Edoardo 👋

## Senior DevOps & Platform Engineer

**Kubernetes · Linux · Terraform · Ansible · Python · CI/CD**

Senior DevOps Engineer with 18+ years of experience across Linux infrastructure, automation, enterprise data platforms, databases, and software engineering.

I have worked extensively in regulated enterprise environments, building automation, improving deployment processes, supporting critical platforms, and engineering reliable solutions across infrastructure, applications, and data systems.

My current focus is on:

* Platform engineering
* Kubernetes infrastructure
* Infrastructure as Code
* Linux automation
* CI/CD and software delivery
* Python-based operational tooling
* Reliable and secure enterprise platforms

[Download the latest CV](https://github.com/edimatt/cv-as-code/releases/latest/download/cv.pdf)<br>

---

## Featured Projects

### [Kubernetes Homelab Infrastructure with Terraform and libvirt](https://github.com/edimatt/k8s-terraform-cluster-setup)

Terraform infrastructure for provisioning a reproducible two-node Kubernetes homelab on KVM/libvirt, with one control-plane VM and one worker VM.

**Highlights:**

* Terraform and the libvirt provider
* Dedicated NAT network managed as code
* Deterministic MAC addresses and DHCP reservations
* Stable control-plane and worker IP addresses
* DHCP lease verification
* Generated Ansible inventory
* Ubuntu cloud images and cloud-init
* Copy-on-write qcow2 disks
* UEFI virtual machines
* Parameterised compute, storage, image, and networking settings

---

### [Kubernetes Platform Automation with Ansible](https://github.com/edimatt/k8s-ansible-cluster-setup)

Ansible automation that transforms SSH-ready Ubuntu nodes into a two-node Kubernetes platform with networking, ingress, storage, observability, security controls, and validation.

**Highlights:**

* Kubernetes bootstrap with kubeadm
* Automated worker-node joining
* containerd with systemd cgroups
* Cilium networking and L2 LoadBalancer IPAM
* Gateway API support
* ingress-nginx and cert-manager
* Local persistent storage
* Metrics Server and optional monitoring
* Kyverno, Falco, Trivy, and kube-bench
* Firewall and Pod Security controls
* Role-based automation and validation

---

### [Task Manager — From Python Application to Kubernetes Workload](https://github.com/edimatt/task-manager)

A self-hosted task-management application built with FastAPI, a command-line client, and SQLite, used to demonstrate the complete software delivery lifecycle from source code to Linux package, container image, registry, and Kubernetes deployment.

**Highlights:**

* FastAPI service and Python CLI
* Task status, ownership, due dates, notes, and search
* Automated tests and reproducible development with `uv`
* Fedora RPM packaging
* Hardened systemd service
* GitHub Actions CI/CD pipeline
* Artifact flow from source distribution to RPM to container image
* Published images on Docker Hub and GitHub Container Registry
* Non-root container execution
* Kubernetes deployment with persistent storage, resource controls, and health probes

---

## End-to-End Platform Flow

Together, these repositories demonstrate a complete platform-engineering workflow:

```text
Terraform and libvirt
        ↓
Two-node virtual infrastructure
        ↓
Generated Ansible inventory
        ↓
Ansible configuration
        ↓
Kubernetes platform
        ↓
Task Manager build, test and packaging
        ↓
RPM and container image
        ↓
Docker Hub and GHCR
        ↓
Kubernetes workload deployment
```

The projects intentionally separate responsibilities:

* **Terraform** owns virtual infrastructure, storage, networking, stable node identity, and infrastructure outputs.
* **Ansible** owns operating-system configuration, Kubernetes bootstrap, platform services, security controls, and validation.
* **Task Manager** demonstrates application engineering, packaging, CI/CD, container publishing, and deployment onto the platform.

---

## Technical Skills

### Platform Engineering and Infrastructure

* Linux, primarily the RHEL ecosystem
* Kubernetes
* Docker and container runtimes
* Terraform
* Ansible
* Infrastructure automation
* Virtualisation and cloud-init

### DevOps and Automation

* Jenkins
* GitHub Actions
* CI/CD pipeline engineering
* SonarQube
* Splunk
* Control-M
* Release automation
* Operational workflow automation
* Incident and change-management processes

### Programming

* Python
* Bash
* C++
* Java
* SQL and PL/SQL
* Git

### Data Platforms and Databases

* PostgreSQL
* Oracle Database
* PL/SQL
* Apache Spark
* Hadoop
* Data warehousing
* Data-quality controls
* Batch-processing platforms

---

## Selected Engineering Experience

Across my career, I have:

* Built Python automation for incident triage, workflow routing, platform operations, and service restoration.
* Designed CI/CD pipelines with automated testing, quality gates, artifact management, and controlled promotion between environments.
* Implemented statistical and machine-learning-based anomaly detection for enterprise data feeds.
* Developed platform tooling for data transfer, processing, archiving, and operational control.
* Designed large-scale data archiving solutions that significantly reduced storage requirements and operating costs.
* Increased automated test coverage across critical software components.
* Automated infrastructure provisioning and deployment workflows.
* Developed database solutions for data anonymisation, regulatory processing, data acquisition, validation, and quality control.
* Supported Linux, Oracle, Java, data warehouse, and enterprise application platforms.
* Delivered engineering solutions in regulated banking, telecommunications, and energy environments.

---

## Certifications

* Certified Kubernetes Application Developer — The Linux Foundation
* Oracle AI Vector Search Certified Professional
* Oracle PL/SQL Developer Certified Professional
* Oracle Performance Tuning Expert
* Oracle Database Certified Professional

---

## Education

**Master’s Degree in Computer Engineering**

---

## Languages

* Italian — Native
* English — Professional
* French — Professional
* German — Professional
* Spanish — Conversational

---

## Current Direction

I am continuing to deepen my work in:

* Kubernetes platform engineering
* Infrastructure as Code
* Linux systems engineering
* Secure automation
* Platform observability
* AI-assisted operational tooling
* Reliable enterprise software delivery

My portfolio focuses on complete, reproducible engineering systems rather than isolated examples.
