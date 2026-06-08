# GitOps


# Enterprise GitOps Delivery Platform: vprofile on AWS EKS

This project establishes an enterprise-grade, zero-trust GitOps and DevSecOps delivery platform designed to automate the provisioning, validation, and deployment of a microservices-based Java application (`vprofile`) onto Amazon Elastic Kubernetes Service (AWS EKS).

By strictly adhering to the principle of **Separation of Concerns**, the architecture decouples infrastructure, application source code, and deployment configurations into three isolated Git repositories. This setup enforces security boundaries, limits the blast radius of changes, and achieves a fully declarative "Infrastructure as Code" (IaC) and "Operations as Code" model.

---

## 🛠️ Technology Stack & Core Competencies

### 1. Version Control & Orchestration
* **GitHub (3-Repo Topology)**: Serves as the single source of truth for infrastructure, application code, and deployment manifests.
* **GitHub Actions**: Acts as the decentralized CI/CD runner engine executing security checks, builds, and configuration updates.

### 2. Infrastructure as Code & Cloud Provider
* **Terraform**: Orchestrates immutable cloud infrastructure, managing VPCs, IAM roles, and the EKS cluster.
* **Amazon Web Services (AWS)**: The cloud provider hosting the compute, network, and container registry layers (EKS, EC2, ECR, S3, DynamoDB).

### 3. Continuous Delivery & GitOps
* **Argo CD**: A declarative, GitOps continuous delivery tool for Kubernetes that continuously reconciles the cluster's state with the Helm repository.
* **Helm**: Package manager used to templatize application manifests (`values.yaml`, deployments, services).

### 4. DevSecOps & Quality Gates
* **SonarQube**: Conducts Static Application Security Testing (SAST), code quality analysis, and quality gate enforcement.
* **Checkstyle**: Enforces Java code compilation formatting and standards during the early CI phase.
* **Docker**: Facilitates multi-stage builds to create optimized, minimal, and secure container images.

### 🔗 Technical Interconnection Matrix

```text
[ Developer ] 
      │ (PR / Merge)
      ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        GITHUB (Source of Truth)                        │
│                                                                        │
│  ┌──────────────────────┐  ┌────────────────────┐  ┌────────────────┐  │
│  │ vprofile-infra       │  │ vprofile-app       │  │ vprofile-helm  │  │
│  │ (Terraform Blueprint)│  │ (Java Source Code) │  │ (Helm Charts)  │  │
│  └──────────┬───────────┘  └─────────┬──────────┘  └───────▲────────┘  │
└─────────────┼────────────────────────┼─────────────────────┼───────────┘
              │                        │ (Build & Push)      │ (Update Tag)
              │ (Applies Infra)        │                     │
              ▼                        ▼                     │
┌────────────────────────────────────────────────────────────┼───────────┐
│                        AMAZON WEB SERVICES (AWS)           │           │
│                                                            │           │
│  ┌──────────────────────┐            ┌───────────┐         │           │
│  │ Terraform Pipeline   │            │ Amazon    │         │           │
│  │ (Provisions Cluster) │            │ ECR       │         │           │
│  └──────────┬───────────┘            └─────▲─────┘         │           │
│             │                              │               │           │
│             ▼                              │ (Pulls Image) │           │
│  ┌─────────────────────────────────────────┼───────────────┘           │
│  │             Amazon EKS Cluster          │                           │
│  │                                         │                           │
│  │   ┌─────────────────────────────────────┴─┐                         │
│  │   │ Argo CD Controller                    │                         │
│  │   │ (Watches vprofile-helm Repo via Git)  │                         │
│  │   └─────────────────┬─────────────────────┘                         │
│  │                     │ (Auto-Reconciles / Deploys)                   │
│  │                     ▼                                               │
│  │   ┌───────────────────────────────────────┐                         │
│  │   │ vprofile Java Application Pods        │                         │
│  │   └───────────────────────────────────────┐                         │
│  └─────────────────────────────────────────────────────────────────────┘
```

The system components are heavily decoupled but deeply integrated using secure handshakes:

* **GitHub Actions to AWS (OIDC)**: Eliminates long-lived AWS Access Keys. GitHub Actions assumes short-lived IAM roles via OpenID Connect (OIDC) to talk to AWS ECR and EKS.
* **Argo CD to GitHub**: Argo CD uses a read-only deploy key or GitHub App connection to poll the `vprofile-helm` repository for state changes every three minutes (or via instant webhooks).
* **Pipeline to SonarQube**: The CI runner communicates with a dedicated SonarQube instance hosted on AWS EC2 via secure tokens to transmit analysis reports and wait for Quality Gate approvals.

---

## 🔄 End-to-End Pipeline Workflow

### Phase 1: Infrastructure Provisioning (`vprofile-infra`)
1. **Code Commit**: Platform engineers modify Terraform code in `vprofile-infra`.
2. **Validation**: GitHub Actions runs `terraform plan` on Pull Requests to validate changes.
3. **Deployment**: Upon merging to `main`, the pipeline executes `terraform apply`.
4. **State Management**: Terraform safely locks and stores state files inside an Amazon S3 Bucket with concurrency protection via DynamoDB. This builds out the base networking (VPC), IAM roles, and the target AWS EKS cluster.

### Phase 2: Code Validation & Quality Gates (`vprofile-app` PR Flow)
1. **Feature Branch**: A developer commits Java code changes to a feature branch and opens a Pull Request (PR) to the `main` branch.
2. **Continuous Integration Trigger**: The PR automatically fires up the verification GitHub Actions workflow.
3. **Build & Unit Test**: The runner triggers Maven to compile the Java code and execute unit tests.
4. **Linting & Style**: Code passes through Checkstyle analysis to maintain enterprise standard formats.
5. **Security Scanning (SAST)**: Code is pushed to the SonarQube Server (hosted on an EC2 instance). SonarQube runs deep security scanning for vulnerabilities, code smells, and bugs.
6. **Quality Gate Check**: The pipeline halts and waits. If SonarQube yields a "Passed" status, the PR is unblocked for manual review. If it fails, the delivery pipeline breaks immediately.

### Phase 3: Packaging & Artifact Delivery (`vprofile-app` Merge Flow)
1. **Code Merge**: The verified PR is approved and merged into the `main` branch.
2. **Containerization**: A fresh GitHub Actions runner triggers a multi-stage Docker build. This compiles the Java project inside a build container and transfers only the final compiled artifact to a minimal base image, reducing vulnerabilities.
3. **Registry Push**: The runner logs into Amazon Elastic Container Registry (ECR) using short-lived credentials and pushes the newly minted Docker image, tagged with the unique GitHub commit SHA.
4. **Manifest Update**: The pipeline executes an automated script that checks out the third repository (`vprofile-helm`), locates the `values.yaml` file, overwrites the old image tag with the new commit SHA tag, and commits the change back to GitHub.

### Phase 4: GitOps Reconciliation (`vprofile-helm` to EKS)
1. **Detection**: The Argo CD Controller running inside the EKS cluster detects a Git mutation in the `vprofile-helm` repository (the image tag updated by Phase 3).
2. **Diff Generation**: Argo CD identifies a discrepancy between the cluster's live state and the target state defined in Git.
3. **Automated Pull & Rollout**: Argo CD initiates a cluster update. It pulls down the new configurations and tells Kubernetes to download the corresponding container image from Amazon ECR.
4. **Zero-Downtime Deployment**: EKS triggers a rolling update, spawning new application pods while gracefully shutting down old ones, completing the zero-touch pipeline.
