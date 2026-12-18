# Complete DevOps, DevSecOps, Azure DevOps & SRE Real-World Hands-On Guide

A single, end-to-end master practice workbook combining:
1. **Part 1:** Azure DevOps Architect & SME Curriculum (Modules 1–9 + 8-Week Study Plan + 6 Enterprise Azure DevOps Scenarios)
2. **Part 2:** Copy-Paste Step-by-Step Hands-On Labs (Labs 0–9: FastAPI App, Branch Policies, OIDC, Key Vault RBAC, Hardened Docker, CI+DevSecOps+SBOM, Terraform+OPA+Drift, Canary CD, Observability & Cleanup)
3. **Part 3:** Startup vs. Enterprise DevOps, DevSecOps & SRE Real-World Projects (6 Guided Projects + Break/Fix Chaos Drills)
4. **Part 4:** Day-to-Day Operational & Migration Practices (Pipeline Creation, Fixing Broken Pipelines, Key Vault Migration, Adding Security Tools & Migrating Security Tools)

---
# Real-World Hands-On Azure DevOps Architect & SME Curriculum

A practical, production-grade learning path and hands-on lab guide to master **Azure DevOps (ADO)** from Day-0 setup to Enterprise DevSecOps, IaC, Kubernetes/PaaS delivery, governance, and SRE automation.

---

## Prerequisites & Lab Environment Setup

- **Azure Subscription** (Free/Pay-As-You-Go or Visual Studio sandbox) + **Entra ID** access.
- **Azure DevOps Organization** (Free tier supports 5 users + 1,800 free CI/CD minutes/month).
- **Local Tools:** `git`, `az` CLI (`az extension add --name azure-devops`), `docker`, `terraform` (or `bicep`), `kubectl`, `helm`, `trivy`, `gitleaks`.
- **Target Sample App (Build Once, Reuse Across All Labs):** A real 2-tier app (e.g., Python FastAPI or .NET 8 / Node.js API + PostgreSQL/Cosmos DB + `/healthz` & `/readyz` endpoints + unit tests).

---

## Module 1: Organization, Governance & Azure Repos (Day-0 Foundation)

### Concepts to Master
- Organization vs. Project topology (single-project mono-org vs. multi-project isolation).
- **Entra ID integration**, Security Groups, RBAC inheritance, and least-privilege permissions.
- **Trunk-Based Development** vs. GitFlow; branch policies, `CODEOWNERS`/auto-reviewers, build validation, linked work items, and commit signing.
- **Azure Boards** agile delivery: Epics -> Features -> User Stories -> Tasks, PR auto-linking (`AB#123`), and delivery plans.

### Hands-On Labs
1. **Lab 1.1 â€” Org & Project Bootstrap as Code:** Create an ADO project, teams, repos, and branch policies via `az devops` CLI or the **Azure DevOps Terraform Provider (`microsoft/azuredevops`)**.
2. **Lab 1.2 â€” Repo Hardening:** Protect `main` with mandatory PR reviewers (min 2), required CI build validation, comment resolution, squash-only merges, and no direct pushes.
3. **Lab 1.3 â€” Shift-Left Local Hooks:** Add `.pre-commit-config.yaml` (`gitleaks`, linter, `hadolint`, `tflint`) and test blocking a fake secret before it reaches Azure Repos.

---

## Module 2: Secure Identity, Service Connections & Secrets Management

### Concepts to Master
- **Workload Identity Federation (OIDC) Service Connections** (modern zero-secret standardâ€”replacing legacy client-secret service principals).
- **Azure Key Vault RBAC** (replacing legacy Access Policies) linked via **Variable Groups** (`AzureKeyVault@2` task vs. dynamic runtime fetch).
- Service connection security: restrict access to specific pipelines and protected environments only.

### Hands-On Labs
1. **Lab 2.1 â€” Zero-Secret OIDC Connection:** Create an Azure Resource Manager service connection using **Workload Identity Federation** scoped to a single Resource Group (`rg-app-dev`).
2. **Lab 2.2 â€” Key Vault Integration:** Provision an Azure Key Vault (RBAC mode), assign `Key Vault Secrets User` to the OIDC managed identity, and consume secrets securely in a pipeline without echoing values in logs.
3. **Lab 2.3 â€” Least-Privilege Pipeline Guardrail:** Lock the service connection so only approved YAML pipelines on `main` can use it.

---

## Module 3: Modular YAML Pipelines & Enterprise CI

### Concepts to Master
- Multi-stage YAML architecture: Stages -> Jobs -> Steps, `trigger`, `pr`, `paths` filters, `schedules`.
- **Reusable YAML Templates:** `step`, `job`, `stage`, and **`extends` compliance templates** (enforcing org-wide security checks that app teams cannot bypass).
- Runtime `parameters` vs. `variables`, expressions (`${{ }}`, `$[ ]`, `$( )`), matrix builds, dependency & Docker BuildKit caching.
- **Agents & Runners:** Microsoft-hosted vs. Self-hosted Linux/Windows agents vs. **Managed DevOps Pools** (modern replacement for VMSS agent pools).

### Hands-On Labs
1. **Lab 3.1 â€” Modular CI Pipeline:** Build a multi-stage CI pipeline for your sample app with lint, unit tests, code coverage publishing (`PublishTestResults@2`, `PublishCodeCoverageResults@2`), and a **coverage gate** (fail if `< 80%`).
2. **Lab 3.2 â€” Central Template Repo:** Create a second repo `ado-platform-templates` containing a reusable `extends` template; consume it from your app repo pinned to a Git tag/SHA.
3. **Lab 3.3 â€” Private Networking with Managed DevOps Pools:** Deploy a **Managed DevOps Pool** injected into an Azure VNet to run private builds/deploys against private endpoints.

---

## Module 4: Containerization & Azure Artifacts (Build Once, Deploy Many)

### Concepts to Master
- Hardened multi-stage `Dockerfile` (minimal/distroless base pinned by `@sha256:`, non-root `USER`, `HEALTHCHECK`, `.dockerignore`).
- **Azure Container Registry (ACR):** Tasks, geo-replication, private endpoints, immutable tags, and **SemVer + Git SHA** (`v1.2.3-sha.a1b2c3d`) + `@sha256:` digest promotion.
- **Azure Artifacts:** Private NuGet/npm/PyPI/Maven feeds, **Upstream Sources** (defending against dependency confusion), retention views (`@Local`, `@Prerelease`, `@Release`).

### Hands-On Labs
1. **Lab 4.1 â€” Hardened Image Build & Push:** Build and push a non-root multi-stage container image to ACR using OIDC; output the immutable image digest (`@sha256:...`).
2. **Lab 4.2 â€” Private Package Feed:** Publish a shared internal library to **Azure Artifacts**, configure Upstream Sources, and consume it in CI using `PipAuthenticate@1` / `npmAuthenticate@0` / `NuGetAuthenticate@1`.

---

## Module 5: Enterprise DevSecOps & Software Supply Chain in ADO

### Concepts to Master
- **PR-Fast Gates (<2â€“3 min) vs. Nightly Deep Scans.**
- **Microsoft Defender for DevOps (MSDO)** & **GitHub Advanced Security for Azure DevOps (GHAzDO)** (Secret Scanning + Push Protection, CodeQL, Dependency Scanning).
- OSS & Commercial Scanners in ADO: `Gitleaks`, `Semgrep`, `Trivy`, `Snyk`, `Aikido Security`, `SonarQube / SonarCloud`, `Checkov`, `Hadolint`, `OWASP ZAP`.
- **Supply Chain Integrity:** CycloneDX SBOM (`Syft`), keyless **Cosign / Notation** image signing, **SLSA provenance**, SARIF publishing, and **EPSS/CISA KEV/VEX** triage with expiry-bound `.trivyignore`.

### Hands-On Labs
1. **Lab 5.1 â€” Shift-Left PR Gate:** Add Gitleaks + Semgrep + Trivy FS + Hadolint to a PR pipeline; publish SARIF results and verify a deliberate vulnerable dependency blocks the PR.
2. **Lab 5.2 â€” Supply Chain Signing:** Generate a CycloneDX SBOM (`syft`), scan the ACR image (`trivy image`), sign the image digest with **Notation / Cosign**, and archive SBOM + scan reports as pipeline artifacts.
3. **Lab 5.3 â€” Policy-as-Code Gate:** Add **OPA / Conftest** (for Terraform plan JSON & K8s manifests) and **PSRule for Azure** (for Bicep) as a blocking CI stage.
4. **Lab 5.4 â€” Automated Dependency Patching:** Configure a scheduled **Renovate** pipeline in ADO to auto-open PRs for outdated dependencies, base images, and Terraform providers.

---

## Module 6: Infrastructure as Code (Terraform & Bicep) Pipelines

### Concepts to Master
- **Terraform (`>= 1.10+`) with AzureRM v4+ / AzAPI v2+:** Remote state in Azure Storage using `use_oidc = true` & `use_azuread_auth = true`, ephemeral/write-only secrets, modular environments (`dev`, `qa`, `prod`), `import`/`moved` blocks.
- **Azure Bicep:** **Azure Verified Modules (`br/public:avm/...`)**, `.bicepparam`, **Azure Deployment Stacks**, `what-if` preview.
- **FinOps & Drift:** `Infracost` PR cost comments, Azure Budget alerts, mandatory tags (`owner`, `env`, `cost-center`, `managed-by`), scheduled nightly drift-detection pipeline.

### Hands-On Labs
1. **Lab 6.1 â€” Terraform PR Plan & Approved Apply:** Build a 2-stage IaC pipeline: PR runs `fmt`, `validate`, `tflint`, `checkov`, `plan`, `conftest`, and `infracost` (posted as PR comment); merge to `main` pauses at an **ADO Environment manual approval gate** before `terraform apply`.
2. **Lab 6.2 â€” Bicep + Deployment Stacks:** Deploy an Azure resource group using Bicep AVM modules + `az stack group create` with deny-settings protecting critical resources from accidental deletion.
3. **Lab 6.3 â€” Automated Drift Detection:** Create a nightly scheduled pipeline running `terraform plan -detailed-exitcode` that creates an Azure Boards Work Item or Teams/Slack alert if drift is detected.

---

## Module 7: Continuous Delivery (CD), Environments & Progressive Rollouts

### Concepts to Master
- **ADO Environments & Checks:** Manual approvals, Branch Control, Business Hours, **Exclusive Lock** (preventing concurrent deployments), Required Template check, and Invoke REST API / Azure Function gates.
- **Deployment Targets:**
  - **Azure Container Apps (ACA):** Revision-based traffic splitting (Canary/Blue-Green).
  - **AKS (Kubernetes):** Helm/Kustomize + **GitOps (Argo CD / Flux)** + Kyverno image signature verification + External Secrets Operator (ESO) + Pod Security Standards (`Restricted`).
  - **Azure Functions / App Service:** Deployment slots with auto-swap + smoke tests.
  - **VMs (Hybrid/On-Prem):** ADO Environment VM resource / Managed DevOps Pool pulling signed immutable images from ACR.
- **Safe Database Migrations:** Expand-and-contract migrations (Flyway / Liquibase / Alembic / EF Core) as a separate pre-deploy stage.

### Hands-On Labs
1. **Lab 7.1 â€” Multi-Environment Promotion (`Dev -> QA -> Prod`):** Promote the **exact same `@sha256:` image digest** across `dev`, `qa`, and `prod` ADO Environments with manual approval + branch control on `prod`.
2. **Lab 7.2 â€” Canary / Blue-Green + Auto-Rollback:** Deploy to **Azure Container Apps** (or App Service Slots / AKS Argo Rollouts) at 10% traffic â†’ run automated smoke & `k6` load checks â†’ shift to 100% on pass or **auto-rollback** on failure.
3. **Lab 7.3 â€” GitOps on AKS:** Push updated image digest to a GitOps config repo and let **Argo CD / Flux** reconcile AKS with **Kyverno** blocking any unsigned or root container.

---

## Module 8: Observability, SRE, Compliance & Enterprise Governance

### Concepts to Master
- **OpenTelemetry (OTel)** -> **Azure Monitor / Application Insights**, structured JSON logging with PII redaction, and service diagnostics (APIM, Functions, AKS, ACA).
- **SLIs, SLOs, Error Budgets & Burn-Rate Alerts** deployed as code (Terraform/Bicep) routed to Teams/Slack/PagerDuty/ServiceNow.
- **Enterprise ADO Governance & Compliance:**
  - **Audit Log Streaming** from Azure DevOps -> **Microsoft Sentinel** / Azure Event Hubs / Splunk.
  - **Segregation of Duties (SoD)**, Entra ID Conditional Access + **PIM** (Just-In-Time admin), and immutable WORM audit evidence storage (ISO 27001 / SOC 2 / CIS / NIST).
  - **DORA Metrics** tracking (Deployment Frequency, Lead Time, Change Failure Rate, MTTR).

### Hands-On Labs
1. **Lab 8.1 â€” Observability & Alerts-as-Code:** Instrument your app with OpenTelemetry -> App Insights, deploy an Availability Test + multi-window error-rate alert rule via Terraform/Bicep, and trigger a simulated failure to test alerting.
2. **Lab 8.2 â€” Release Gate Tied to App Insights:** Configure an ADO Environment **Query Azure Monitor Alerts** post-deployment gate that automatically halts promotion if active SEV1/SEV2 alerts fire.
3. **Lab 8.3 â€” Audit & Compliance Pipeline:** Enable ADO Audit Log streaming to Log Analytics/Sentinel and create an automated release-evidence stage archiving SBOM, Cosign attestation, SARIF, and approval records to an immutable Azure Storage container.

---

## Module 9: Final Real-World Architect Capstone Project

Combine Modules 1â€“8 into one production-grade reference repository:
1. **Day-0:** Bootstrap ADO project, branch policies, OIDC service connections, and Azure remote state via IaC.
2. **CI + DevSecOps:** Centralized `extends` YAML template enforcing Gitleaks, Semgrep/CodeQL, Trivy, OPA/Conftest, unit test coverage, Syft SBOM, and keyless Cosign/Notation signing.
3. **IaC + FinOps:** Modular Terraform/Bicep deploying a Zero-Trust landing zone (VNet, Private Endpoints, Key Vault RBAC, ACR, AKS/ACA, PostgreSQL, App Insights, Budget Alerts) with `Infracost` PR diffs and nightly drift detection.
4. **CD + SRE:** Immutable digest promotion across `dev -> qa -> prod` with DB migration stage, Canary rollout + `k6` smoke tests + automatic rollback, OTel dashboards-as-code, and immutable compliance evidence archiving.

---

## Recommended 8-Week Hands-On Study Plan

| Week | Focus Modules | Deliverable |
| :--- | :--- | :--- |
| **Week 1** | Modules 1 & 2 | Hardened ADO Org/Repo + Zero-Secret OIDC + Key Vault RBAC |
| **Week 2** | Module 3 | Reusable `extends` YAML templates + Coverage Gate + Managed DevOps Pool |
| **Week 3** | Module 4 | Hardened multi-stage Dockerfile + ACR digest + Azure Artifacts feed |
| **Week 4** | Module 5 | Full DevSecOps PR/Nightly gates + SARIF + SBOM + Cosign + Renovate |
| **Week 5** | Module 6 | Terraform/Bicep PR Plan + OPA/PSRule + `Infracost` + Drift pipeline |
| **Week 6** | Module 7 | Multi-env CD + DB migrations + Canary/GitOps + Auto-rollback |
| **Week 7** | Module 8 | OpenTelemetry + Alerts-as-Code + ADO Audit Streaming + WORM evidence |
| **Week 8** | Module 9 | Complete End-to-End Enterprise Capstone + Architecture Diagram & Runbooks |


---

## Real-World Project-Based Practices (6 Enterprise Scenarios)

Build these 6 real-world projects to move from "knowing YAML" to **Enterprise Azure DevOps Architect & SME** mastery. Every project includes a **Break/Fix Troubleshooting Drill** to simulate real production incidents.

---

### Project 1: Microservices E-Commerce on AKS with GitOps & Zero-Trust Admission
- **Real-World Scenario:** A retail company runs 3 microservices (`auth-api`, `orders-api`, `payments-api`) in a monorepo and needs fast independent builds, zero static secrets, and GitOps deployments to AKS.
- **Tech Stack:** Azure Repos (monorepo), ADO Multi-Stage YAML (`paths:` filters), ACR, AKS, Helm/Kustomize, **Argo CD**, **Kyverno**, **External Secrets Operator (ESO)**, Key Vault RBAC, Trivy + Syft + Notation.
- **Hands-On Tasks:**
  1. Configure path-filtered CI pipelines so editing `services/orders/**` builds, tests, and scans *only* `orders-api`.
  2. Sign every container image with **Notation/Cosign** and attach a CycloneDX SBOM.
  3. Create a separate `k8s-gitops-config` repo; have ADO CD update the `@sha256:` image digest via automated PR (`dev` auto-merge, `prod` manual approval).
  4. Enforce **Kyverno** policies in AKS blocking `:latest`, root containers, and unsigned images; pull DB creds dynamically via **ESO** from Key Vault.
- **Break/Fix Chaos Drill:** Push an unsigned image or a pod running as `root` â†’ verify Kyverno blocks admission and Argo CD flags `Degraded/OutOfSync` â†’ fix and reconcile.

---

### Project 2: Zero-Trust FinTech API (Private VNet + Managed DevOps Pools + WAF + Compliance)
- **Real-World Scenario:** A regulated financial client forbids public internet access to databases, Key Vault, ACR, and container hosts, and requires SOC 2 / ISO 27001 audit evidence on every release.
- **Tech Stack:** **Managed DevOps Pools** (VNet-injected), Azure Front Door + WAF, Azure APIM, Azure Container Apps (internal VNet), Private Endpoints, Private PostgreSQL, **Microsoft Defender for DevOps (MSDO)**, Sentinel Audit Streaming, WORM Storage.
- **Hands-On Tasks:**
  1. Deploy a private VNet landing zone via Terraform (Private Endpoints for ACR, Key Vault, PostgreSQL, Storage; public access disabled).
  2. Provision an Azure **Managed DevOps Pool** in the private VNet and route all CI/CD + Terraform jobs through it.
  3. Put **Azure Front Door + WAF** â†’ **APIM** (rate limiting + JWT validation) in front of the private API.
  4. Enforce an org-level **`extends` YAML security template** (Gitleaks, Snyk/Aikido/Trivy, Checkov, OPA) and archive signed SBOM + SARIF + PR approval logs to an immutable WORM Storage container.
- **Break/Fix Chaos Drill:** Simulate a private DNS resolution failure between the Managed DevOps Pool and ACR â†’ diagnose with `nslookup`/Private DNS Zone links and restore pipeline runs.

---

### Project 3: Multi-Region HA SaaS Platform with Terraform, Bicep AVM, FinOps & DR Drill
- **Real-World Scenario:** A SaaS platform needs Active-Passive multi-region failover (`eastus` + `westus2`), PR-level cloud cost visibility, and automated drift detection.
- **Tech Stack:** Terraform (`>= 1.10+`, AzureRM v4+) + **Bicep Verified Modules (AVM)** + Deployment Stacks, **`Infracost`**, OPA/Conftest, PSRule for Azure, Azure Traffic Manager / Front Door, Azure Budgets.
- **Hands-On Tasks:**
  1. Build reusable IaC modules deploying identical stacks in `eastus` (primary) and `westus2` (DR) with geo-replicated ACR and DB read-replica.
  2. Configure PR pipelines to post **`Infracost` monthly cost diff** comments and block PRs violating OPA/PSRule FinOps tag or TLS 1.2+ policies.
  3. Add a nightly scheduled **Drift Detection** pipeline (`terraform plan -detailed-exitcode`) that auto-opens an Azure Boards bug when manual portal changes occur.
  4. Run a **Non-Prod Auto-Shutdown** scheduled pipeline scaling `dev`/`qa` down after 8 PM and back up at 8 AM.
- **Break/Fix Chaos Drill:** Manually edit a tag or NSG rule in the Azure Portal â†’ verify nightly drift pipeline catches it â†’ reconcile via IaC. Then simulate a primary region outage and execute DR failover.

---

### Project 4: Legacy Hybrid VM & SQL App Modernization (Zero-Downtime Slots + DB Migrations)
- **Real-World Scenario:** An enterprise has a legacy .NET / Java app deployed manually to VMs with risky manual SQL scripts and wants automated zero-downtime releases.
- **Tech Stack:** ADO Environments (VM targets + Approval/Exclusive Lock), **Flyway / Liquibase / EF Core**, Azure Key Vault automated rotation, Azure App Service Deployment Slots, `k6` smoke/load tests.
- **Hands-On Tasks:**
  1. Phase 1 (Hybrid): Register a VM in an ADO Environment, pull a signed container/package from ACR/Azure Artifacts (never build on the VM), inject secrets from Key Vault, and validate health checks.
  2. Phase 2 (DB Safety): Add a dedicated pre-deployment **expand-and-contract DB migration** stage using a separate `db_migration_user` role (never run DDL from the app user).
  3. Phase 3 (Modernize): Migrate to **Azure App Service** with a `staging` deployment slot â†’ run automated `k6` smoke tests against staging â†’ swap to `production` with zero downtime and auto-swap rollback on 5xx spikes.
- **Break/Fix Chaos Drill:** Introduce a failing health endpoint in `staging` slot â†’ confirm pipeline aborts slot swap and production stays 100% healthy.

---

### Project 5: Serverless Event-Driven Platform (Functions + Service Bus + OpenTelemetry + SRE)
- **Real-World Scenario:** An order-processing backend uses Azure Functions triggered by Service Bus queues and suffers from blind spots, silent dead-letter queues, and alert fatigue.
- **Tech Stack:** Azure Functions, Azure Service Bus, Cosmos DB, **Bicep Deployment Stacks**, **OpenTelemetry (OTel)** -> Application Insights, Alerts-as-Code, ADO Environment Azure Monitor Release Gate.
- **Hands-On Tasks:**
  1. Deploy Function App + Service Bus + Cosmos DB using **Bicep AVM + Deployment Stacks** (with deny-settings protecting Service Bus & Cosmos DB from deletion).
  2. Instrument Functions with **OpenTelemetry** propagating `trace_id` from HTTP trigger â†’ Service Bus message â†’ downstream processor, with structured JSON logs and PII redaction.
  3. Deploy **Alerts-as-Code** for Dead-Letter Queue (DLQ) depth and multi-window SLO error-budget burn rate.
  4. Add an ADO Environment **Query Azure Monitor Alerts** gate that automatically blocks `qa -> prod` promotion if active alerts are firing.
- **Break/Fix Chaos Drill:** Send poison messages to Service Bus â†’ verify DLQ alert fires, trace the exact failing `trace_id` in App Insights, and confirm the ADO prod release gate blocks promotion until resolved.

---

### Project 6: Enterprise AI / LLM RAG Service DevSecOps (2026 Flagship Project)
- **Real-World Scenario:** A company is launching an internal/customer-facing LLM RAG API on Azure and needs automated prompt/model quality gates, token-cost caps, and OWASP LLM security in Azure DevOps.
- **Tech Stack:** Azure AI Foundry / Azure OpenAI, Azure APIM (AI Gateway token rate limiting), Azure Container Apps, Python/FastAPI, Prompt Eval Suite in ADO CI, Trivy/Snyk/Aikido, **AI-BOM**, Application Insights.
- **Hands-On Tasks:**
  1. Version system prompts and model configs in Git alongside application code and maintain an `ai-bom.json` inventory (models, versions, vector DB, data sources).
  2. Add an **Automated Prompt & Security Eval Stage** in ADO CI testing golden Q&A accuracy, hallucination thresholds, and prompt-injection payloads before merging PRs.
  3. Configure **Azure APIM AI Gateway** policies enforcing per-client token-per-minute (TPM) quotas, monthly spend alerts, and input/output PII redaction.
  4. Promote the containerized RAG API across `dev -> qa -> prod` with Canary rollout and token-latency/cost dashboards in Azure Monitor.
- **Break/Fix Chaos Drill:** Inject a prompt-injection regression or exceed the TPM quota â†’ verify CI eval gate blocks the bad prompt and APIM cleanly returns `429 Too Many Requests` without runaway LLM spend.


---

# Azure DevOps Real-World Hands-On Step-by-Step Lab Guide

Follow these labs sequentially on **Windows PowerShell** (or Bash) to build a complete, production-grade **Azure DevOps + DevSecOps + IaC + CD + Observability** project from scratch.

---

## Lab 0: Environment Setup & Sample App (15 mins)

### Step 0.1 â€” Verify Local Tools & Login
```powershell
# Check installed tools
foreach ($c in 'git','az','docker','terraform','python') { "$c=$((Get-Command $c -EA 0) -ne $null)" }

# Install Azure DevOps CLI extension & login
az extension add --name azure-devops
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"

# Configure default Azure DevOps org (create free org at https://dev.azure.com first)
$ORG_URL = "https://dev.azure.com/<YOUR_ORG_NAME>"
$PROJECT = "AzureOps-RealWorld"
az devops configure --defaults organization=$ORG_URL project=$PROJECT
```

### Step 0.2 â€” Create Local Sample App (FastAPI + Health Endpoints + Unit Tests)
```powershell
mkdir C:\labs\azureops-app; cd C:\labs\azureops-app
git init -b main
mkdir app, tests, devops\docker, devops\policies, devops\terraform, .azuredevops\pipelines
```

Create `app/main.py`:
```python
from fastapi import FastAPI
import os

app = FastAPI(title="AzureOps Demo API")

@app.get("/healthz")
def healthz():
    return {"status": "ok"}

@app.get("/readyz")
def readyz():
    return {"ready": True, "env": os.getenv("APP_ENV", "local")}

@app.get("/api/v1/info")
def info():
    return {"service": "azureops-demo", "version": os.getenv("APP_VERSION", "0.1.0")}
```

Create `requirements.txt`:
```text
fastapi==0.115.6
uvicorn==0.34.0
pytest==8.3.4
httpx==0.28.1
ruff==0.8.4
```

Create `tests/test_main.py`:
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_healthz():
    res = client.get("/healthz")
    assert res.status_code == 200
    assert res.json()["status"] == "ok"

def test_readyz():
    res = client.get("/readyz")
    assert res.status_code == 200
    assert res.json()["ready"] is True
```

Test locally:
```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ruff check app tests
pytest -q
```

---

## Lab 1: Bootstrap Azure DevOps Project, Repo & Shift-Left Hooks (15 mins)

### Step 1.1 â€” Create ADO Project & Repo via CLI
```powershell
az devops project create --name $PROJECT --visibility private --source-control git --process Agile
az repos create --name "azureops-demo-api"

# Push initial code
git remote add origin "$ORG_URL/$PROJECT/_git/azureops-demo-api"
git add .
git commit -m "feat: initial FastAPI app with health endpoints and tests"
git push -u origin main
```

### Step 1.2 â€” Enforce Branch Protection on `main`
```powershell
$REPO_ID = (az repos show --repository "azureops-demo-api" --query id -o tsv)

# Require minimum 1 reviewer (use 2 in team prod) & disallow self-approval
az repos policy approver-count create --repository-id $REPO_ID --branch main --enabled true --blocking true --minimum-approver-count 1 --creator-vote-counts false

# Require linked Azure Boards work items & comment resolution
az repos policy work-item-linking create --repository-id $REPO_ID --branch main --enabled true --blocking true
az repos policy comment-required create --repository-id $REPO_ID --branch main --enabled true --blocking true
```

### Step 1.3 â€” Add Local Shift-Left Pre-Commit Secret Gate
Create `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: detect-private-key
      - id: check-yaml
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.2
    hooks:
      - id: gitleaks
```
Test it locally: `pip install pre-commit; pre-commit install; pre-commit run --all-files`.

---

## Lab 2: Zero-Secret OIDC Service Connection & Key Vault RBAC (20 mins)

### Step 2.1 â€” Provision Base Azure Resources (Resource Groups, ACR, Key Vault RBAC)
```powershell
$LOC = "eastus"
$SUFFIX = Get-Random -Minimum 1000 -Maximum 9999
$RG_DEV = "rg-azureops-dev"
$ACR_NAME = "acrazureops$SUFFIX"
$KV_NAME = "kv-azureops-$SUFFIX"

az group create --name $RG_DEV --location $LOC --tags owner=devops env=dev cost-center=lab managed-by=cli
az acr create --resource-group $RG_DEV --name $ACR_NAME --sku Basic --admin-enabled false
az keyvault create --resource-group $RG_DEV --name $KV_NAME --location $LOC --enable-rbac-authorization true --enable-purge-protection true

# Grant yourself Key Vault Secrets Officer to seed an initial secret
$MY_OID = (az ad signed-in-user show --query id -o tsv)
$KV_ID = (az keyvault show --name $KV_NAME --resource-group $RG_DEV --query id -o tsv)
az role assignment create --assignee $MY_OID --role "Key Vault Secrets Officer" --scope $KV_ID
az keyvault secret set --vault-name $KV_NAME --name "APP-API-KEY" --value "demo-secret-rotated-2026"
```

### Step 2.2 â€” Create Zero-Secret OIDC Service Connection in Azure DevOps
1. Open **Azure DevOps â†’ Project Settings â†’ Service connections â†’ New service connection â†’ Azure Resource Manager**.
2. Select **Workload Identity federation (automatic)** *(Recommended â€” zero client secrets to expire or leak)*.
3. Scope to **Subscription** + **Resource Group (`rg-azureops-dev`)**.
4. Name it: `sc-azure-dev-oidc`.
5. Click **Save**, then open the service connection â†’ **Manage Service Principal** â†’ copy its App/Object ID and grant it:
   - `AcrPush` on `$ACR_NAME`
   - `Key Vault Secrets User` on `$KV_NAME`
   - `Contributor` on `$RG_DEV`

```powershell
$SP_APP_ID = "<APP_ID_FROM_SERVICE_CONNECTION>"
$ACR_ID = (az acr show --name $ACR_NAME --resource-group $RG_DEV --query id -o tsv)
az role assignment create --assignee $SP_APP_ID --role "AcrPush" --scope $ACR_ID
az role assignment create --assignee $SP_APP_ID --role "Key Vault Secrets User" --scope $KV_ID
```

---

## Lab 3: Hardened Containerization (15 mins)

Create `devops/docker/.dockerignore`:
```text
.git
.venv
__pycache__
tests
devops/terraform
*.md
```

Create `devops/docker/Dockerfile` (multi-stage, non-root numeric UID, `HEALTHCHECK`):
```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
RUN groupadd -g 10001 appgroup && useradd -u 10001 -g appgroup -s /sbin/nologin appuser
WORKDIR /app
COPY --from=builder /install /usr/local
COPY app ./app
USER 10001:10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')" || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Verify locally (if Docker is installed):
```powershell
docker build -f devops/docker/Dockerfile -t azureops-demo:local .
docker run -d --name demo-test -p 8000:8000 azureops-demo:local
Invoke-RestMethod http://127.0.0.1:8000/healthz
docker rm -f demo-test
```

---

## Lab 4 & 5: Modular CI + DevSecOps + Supply Chain Pipeline (30 mins)

### Step 4.1 â€” Create Reusable CI + DevSecOps YAML (`.azuredevops/pipelines/ci-devsecops.yml`)
```yaml
trigger:
  branches:
    include: [main]
pr:
  branches:
    include: [main]

variables:
  pythonVersion: '3.12'
  acrName: '<YOUR_ACR_NAME>'        # e.g., acrazureops1234
  imageRepo: 'azureops-demo-api'
  serviceConnection: 'sc-azure-dev-oidc'
  imageTag: 'v1.0.$(Build.BuildId)-$(Build.SourceVersion)'

stages:
  # 1. Fast PR Gate: Lint, Unit Tests & Coverage
  - stage: TestAndQuality
    displayName: 'CI: Lint, Test & Coverage'
    jobs:
      - job: UnitTests
        pool: { vmImage: 'ubuntu-latest' }
        steps:
          - task: UsePythonVersion@0
            inputs: { versionSpec: '$(pythonVersion)' }
          - script: |
              pip install -r requirements.txt pytest-cov
              ruff check app tests
              pytest --junitxml=test-results.xml --cov=app --cov-report=xml --cov-fail-under=80
            displayName: 'Lint & Run Unit Tests (80% Coverage Gate)'
          - task: PublishTestResults@2
            condition: always()
            inputs: { testResultsFormat: 'JUnit', testResultsFiles: 'test-results.xml' }
          - task: PublishCodeCoverageResults@2
            inputs: { summaryFileLocation: 'coverage.xml' }

  # 2. Shift-Left Security Gates (Secrets, SAST, SCA, Dockerfile)
  - stage: DevSecOpsGates
    displayName: 'DevSecOps: Secrets, SAST, SCA'
    dependsOn: []
    jobs:
      - job: SecurityScans
        pool: { vmImage: 'ubuntu-latest' }
        steps:
          - script: |
              curl -sSfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
              trivy fs --scanners vuln,secret,misconfig --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 .
            displayName: 'Trivy FS (Vulns, Secrets, Misconfig)'

  # 3. Build, Scan Container, Generate CycloneDX SBOM & Push to ACR (main only)
  - stage: BuildAndPublish
    displayName: 'Build, SBOM & Push Immutable Image'
    dependsOn: [TestAndQuality, DevSecOpsGates]
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - job: DockerBuildPush
        pool: { vmImage: 'ubuntu-latest' }
        steps:
          - task: AzureCLI@2
            displayName: 'OIDC ACR Login, Build, Scan, SBOM & Push'
            inputs:
              azureSubscription: '$(serviceConnection)'
              scriptType: 'bash'
              scriptLocation: 'inlineScript'
              inlineScript: |
                set -euo pipefail
                az acr login --name $(acrName)
                FULL_IMG="$(acrName).azurecr.io/$(imageRepo):$(imageTag)"
                docker build -f devops/docker/Dockerfile -t "$FULL_IMG" .

                # Install Trivy & Syft
                curl -sSfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
                curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

                # Scan container image & generate CycloneDX SBOM
                trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$FULL_IMG"
                syft "$FULL_IMG" -o cyclonedx-json=sbom.cdx.json

                # Push & capture immutable @sha256 digest
                docker push "$FULL_IMG"
                DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$FULL_IMG")
                echo "Immutable Digest: $DIGEST"
                echo "$DIGEST" > $(Build.ArtifactStagingDirectory)/image-digest.txt
                cp sbom.cdx.json $(Build.ArtifactStagingDirectory)/
          - publish: $(Build.ArtifactStagingDirectory)
            artifact: release-metadata
```

### Step 4.2 â€” Register Pipeline & Attach as PR Build Validation
```powershell
az pipelines create --name "ci-devsecops" --repository "azureops-demo-api" --repository-type tfsgit --branch main --yml-path ".azuredevops/pipelines/ci-devsecops.yml"
```
Then in **Azure DevOps â†’ Repos â†’ Branches â†’ `main` â†’ Branch Policies â†’ Build Validation**, add `ci-devsecops` as a **Required** check.

---

## Lab 6: Terraform IaC Pipeline + OPA Policy + Drift Detection (30 mins)

### Step 6.1 â€” Bootstrap Remote State (Azure Storage with Entra ID Auth)
```powershell
$STG_NAME = "sttfstate$SUFFIX"
az storage account create --name $STG_NAME --resource-group $RG_DEV --location $LOC --sku Standard_LRS --min-tls-version TLS1_2 --allow-blob-public-access false
az storage container create --name "tfstate" --account-name $STG_NAME --auth-mode login
az role assignment create --assignee $SP_APP_ID --role "Storage Blob Data Contributor" --scope (az storage account show -n $STG_NAME -g $RG_DEV --query id -o tsv)
```

### Step 6.2 â€” Minimal Modular Terraform (`devops/terraform/main.tf`)
```hcl
terraform {
  required_version = ">= 1.10.0"
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 4.0" }
  }
  backend "azurerm" {
    resource_group_name  = "rg-azureops-dev"
    storage_account_name = "<YOUR_STG_NAME>"
    container_name       = "tfstate"
    key                  = "azureops-dev.tfstate"
    use_oidc             = true
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  features {}
  use_oidc = true
}

resource "azurerm_log_analytics_workspace" "law" {
  name                = "law-azureops-dev"
  location            = "eastus"
  resource_group_name = "rg-azureops-dev"
  sku                 = "PerGB2018"
  retention_in_days   = 30
  tags                = { owner = "devops", env = "dev", "cost-center" = "lab", "managed-by" = "terraform" }
}

resource "azurerm_application_insights" "appi" {
  name                = "appi-azureops-dev"
  location            = "eastus"
  resource_group_name = "rg-azureops-dev"
  workspace_id        = azurerm_log_analytics_workspace.law.id
  application_type    = "web"
  tags                = { owner = "devops", env = "dev", "cost-center" = "lab", "managed-by" = "terraform" }
}

resource "azurerm_container_app_environment" "cae" {
  name                       = "cae-azureops-dev"
  location                   = "eastus"
  resource_group_name        = "rg-azureops-dev"
  log_analytics_workspace_id = azurerm_log_analytics_workspace.law.id
  tags                       = { owner = "devops", env = "dev", "cost-center" = "lab", "managed-by" = "terraform" }
}
```

### Step 6.3 â€” OPA Policy Gate (`devops/policies/terraform.rego`)
```rego
package main
import rego.v1

required_tags := {"owner", "env", "cost-center", "managed-by"}

deny contains msg if {
  some rc in input.resource_changes
  some a in rc.change.actions
  a in {"create", "update"}
  tags := object.get(rc.change.after, "tags", null)
  tags != null
  some req in required_tags
  not tags[req]
  msg := sprintf("FinOps violation: %s missing tag '%s'", [rc.address, req])
}
```

### Step 6.4 â€” IaC Pipeline (`.azuredevops/pipelines/iac-terraform.yml`)
- **Stage 1 (`PlanAndPolicy`):** Runs `terraform fmt -check`, `terraform init`, `terraform validate`, `terraform plan -out=tfplan`, `terraform show -json tfplan > plan.json`, and `conftest test plan.json -p devops/policies`.
- **Stage 2 (`ApplyDev`):** Uses `deployment` job targeting ADO Environment `infra-dev` (configure **Manual Approval** + **Exclusive Lock** under **Pipelines â†’ Environments â†’ `infra-dev` â†’ Approvals and checks**).
- **Nightly Drift Check:** Add a `schedules:` cron (`0 4 * * *`) running `terraform plan -detailed-exitcode`; exit code `2` signals drift and alerts your team.

---

## Lab 7: Multi-Environment CD, Canary Rollout & Auto-Rollback (25 mins)

1. In **Azure DevOps â†’ Pipelines â†’ Environments**, create `app-dev`, `app-qa`, and `app-prod`.
2. On `app-prod`, add **Checks**:
   - **Approvals** (add yourself as approver)
   - **Branch control** (`refs/heads/main` only)
   - **Exclusive lock** (prevents overlapping prod deploys)
3. Deploy the **exact immutable `@sha256:` digest** from `release-metadata/image-digest.txt` to **Azure Container Apps** using revision traffic splitting:
   ```bash
   # Deploy new revision at 10% Canary traffic
   az containerapp update --name ca-azureops-api --resource-group rg-azureops-dev \
     --image "$IMMUTABLE_DIGEST" --revision-suffix "r$(Build.BuildId)"
   az containerapp ingress traffic set --name ca-azureops-api --resource-group rg-azureops-dev \
     --revision-weight latest=10

   # Smoke check -> promote to 100% or rollback on failure
   if curl -sf "https://$APP_FQDN/healthz"; then
     az containerapp ingress traffic set --name ca-azureops-api --resource-group rg-azureops-dev --revision-weight latest=100
   else
     echo "Smoke test failed â€” rolling back to previous revision!"
     az containerapp ingress traffic set --name ca-azureops-api --resource-group rg-azureops-dev --revision-weight latest=0
     exit 1
   fi
   ```

---

## Lab 8: Observability, Alerts-as-Code & Compliance Evidence (20 mins)

1. **Application Insights Release Gate:** On ADO Environment `app-prod`, add **Check â†’ Query Azure Monitor Alerts** so promotion automatically fails if any active `Sev0`/`Sev1` alert is firing.
2. **ADO Audit Log Streaming:** Go to **Organization Settings â†’ Auditing â†’ Streams â†’ New Stream â†’ Azure Monitor Log** and point it to `law-azureops-dev` (or Sentinel).
3. **Immutable Audit Evidence:** Add a final CD step uploading `sbom.cdx.json`, `trivy` SARIF, and `image-digest.txt` to an Azure Storage container with an **Immutability Policy (WORM)** enabled.

---

## Lab 9: End-to-End Verification & Cleanup (Zero Surprise Bills!)

### Verification Checklist
- [ ] Direct push to `main` is blocked by branch policy.
- [ ] PR with a fake secret is blocked by `gitleaks` / `trivy`.
- [ ] PR with `<80%` unit test coverage fails `TestAndQuality`.
- [ ] Merging to `main` builds a non-root container, generates CycloneDX SBOM, pushes `@sha256:` digest to ACR via **OIDC** (zero static secrets).
- [ ] Terraform plan passes OPA/Conftest tag checks and pauses at `infra-dev` approval before `apply`.
- [ ] CD promotes the exact digest across environments with Canary + health check + rollback.

### Cleanup Azure Resources After Practice
```powershell
az group delete --name rg-azureops-dev --yes --no-wait
```


---

# Real-World Startup vs. Enterprise DevOps, DevSecOps & SRE Projects (With Step-by-Step Guides)

Six hands-on, production-realistic projects split into **Startup (Speed, Low Cost, Lean Security)** and **Enterprise (Zero-Trust, Governance, SRE at Scale)**â€”each with an actionable step-by-step guide and a real-world failure/chaos drill.

---

# PART A: STARTUP PROJECTS (Speed, <$30â€“$100/mo, Zero-Ops)

---

## Startup Project 1 (DevOps + FinOps): Zero-Ops SaaS Launchpad with Ephemeral PR Previews

### Business Scenario
A 3-developer seed-stage startup needs to ship a SaaS API + frontend daily on a **<$30/mo** cloud budgetâ€”with zero dedicated ops staff, automatic PR preview URLs for product review, scale-to-zero idle savings, and hard budget alerts.

### Stack
GitHub Actions (or Azure DevOps) â€¢ OIDC Auth â€¢ **Azure Container Apps** (or GCP Cloud Run) with `minReplicas: 0` â€¢ Managed Postgres â€¢ **Cloudflare** (Free WAF/CDN/TLS) â€¢ Budget Alerts.

### Step-by-Step Hands-On Guide
1. **Configure Scale-to-Zero Hosting (Cut Non-Prod Cost by ~80%):**
   ```powershell
   az containerapp create --name saas-api-dev --resource-group rg-startup-dev `
     --environment cae-startup-dev --image "<ACR>/saas-api:latest" `
     --target-port 8000 --ingress external --min-replicas 0 --max-replicas 3 `
     --cpu 0.25 --memory 0.5Gi
   ```
2. **Automate Ephemeral PR Preview Environments:**
   - On `pull_request: [opened, synchronize]`, deploy a tagged revision (`pr-${{ github.event.number }}`) and post the preview URL as a PR comment.
   - On `pull_request: [closed]`, automatically delete/deactivate the preview revision so orphaned environments never burn money:
   ```yaml
   # On PR close cleanup step
   - name: Teardown PR Preview
     run: |
       az containerapp revision deactivate \
         --name saas-api-dev --resource-group rg-startup-dev \
         --revision "saas-api-dev--pr-${{ github.event.number }}" || true
   ```
3. **Add a Hard \$30 Monthly Budget Alert:**
   ```powershell
   az consumption budget create --budget-name "startup-dev-cap" --amount 30 `
     --category cost --time-grain monthly --start-date "2026-01-01" --end-date "2027-01-01" `
     --resource-group rg-startup-dev
   ```
4. **Put Cloudflare in Front:** Point your domain CNAME to the Container App FQDN, enable **Proxied (Orange Cloud)**, **Full (Strict) SSL**, **Always Use HTTPS**, and a basic Rate-Limiting rule (100 req/min/IP).

### Break/Fix Drill
Open a PR â†’ verify preview URL works â†’ close PR â†’ verify revision deactivates and scales to 0 replicas within 5 minutes.

---

## Startup Project 2 (DevSecOps): SOC 2 Type I Readiness in One Weekend (\$0â€“Low Cost)

### Business Scenario
Your startup just landed its first enterprise deal, and the buyer's security team demands proof of **SOC 2 Type I** DevSecOps controls (no secrets in Git, PR reviews, automated vulnerability scanning, least-privilege CI, and audit evidence) before signing.

### Stack
`.pre-commit-config.yaml` (`gitleaks`) â€¢ Branch Protection / Rulesets â€¢ **Snyk** or **Aikido Security** (free/starter tier) + **Trivy** + **Semgrep** â€¢ Dependabot/Renovate â€¢ OIDC â€¢ Automated Evidence Export.

### Step-by-Step Hands-On Guide
1. **Lock Down SCM (CC8.1 Change Management):**
   - Enable branch protection/rulesets on `main`: require PR, min 1 reviewer, dismiss stale reviews, require status checks, block force push.
   - Enable **Secret Scanning + Push Protection** in repo settings.
2. **Add Single-Job Fast PR Security Gate (<2 min):**
   ```yaml
   - name: Secrets + SAST + SCA + IaC Gate
     run: |
       gitleaks detect --source . --redact --exit-code 1
       trivy fs --scanners vuln,secret,misconfig --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 .
       semgrep scan --config p/owasp-top-ten --error
   ```
   *(Optionally connect **Aikido Security** or **Snyk** to consolidate SAST/SCA/IaC/AutoFix PRs into one dashboard.)*
3. **Track Accepted Risks with Expiry (`.trivyignore`):**
   ```text
   # CVE-2026-12345 | Reason: Dev-only test dep, unreachable in prod | Owner: @cto | Ticket: SEC-12 | exp:2026-09-30
   CVE-2026-12345
   ```
4. **Generate Automated Auditor Evidence Bundle (on every release):**
   ```bash
   mkdir -p audit-evidence
   git log -n 20 --pretty=format:"%H | %an | %ad | %s" > audit-evidence/commits.txt
   trivy fs --format json -o audit-evidence/trivy-report.json .
   syft . -o cyclonedx-json=audit-evidence/sbom.cdx.json
   ```
   Upload `audit-evidence/` as a 90-day CI artifact (or S3/Blob archive).

### Break/Fix Drill
Commit a dummy AWS key (`AKIAIOSFODNN7EXAMPLE`) on a feature branch â†’ verify pre-commit + CI `gitleaks` blocks it â†’ test remediating a flagged vulnerable package via Renovate/Dependabot PR.

---

## Startup Project 3 (SRE): 99.9% Uptime & Incident Response Starter Kit

### Business Scenario
After a launch-day crash with zero logs and a 3-hour manual recovery, build a lean SRE foundation in one day: structured JSON logs, automated load testing, fast alerting, and 1-command rollback.

### Stack
Structured JSON Logging (PII-scrubbed) â€¢ `/healthz` + `/readyz` â€¢ **`k6`** Load Testing â€¢ Sentry / App Insights / Grafana Cloud Free â€¢ Slack/Teams Webhook â€¢ Blameless Postmortem Template.

### Step-by-Step Hands-On Guide
1. **Add Structured JSON Logging with Correlation IDs:**
   - Log every request with `timestamp`, `level`, `trace_id`, `path`, `status_code`, `latency_ms`â€”never log `Authorization`, `password`, `token`, or emails/PII.
2. **Create a `k6` Load & Smoke Test (`tests/load/smoke.js`):**
   ```javascript
   import http from 'k6/http';
   import { check, sleep } from 'k6';

   export const options = {
     vus: 20,
     duration: '30s',
     thresholds: {
       http_req_failed: ['rate<0.01'],     // <1% error rate (SLO)
       http_req_duration: ['p(95)<300'],   // p95 latency < 300ms
     },
   };

   export default function () {
     const res = http.get(`${__ENV.TARGET_URL}/healthz`);
     check(res, { 'status is 200': (r) => r.status === 200 });
     sleep(0.5);
   }
   ```
   Run locally or in staging CI: `k6 run -e TARGET_URL=https://<your-staging-url> tests/load/smoke.js`.
3. **Configure 3 Essential Alerts (Zero Noise):**
   - Synthetic uptime check failing from 2+ regions for 2 minutes.
   - HTTP 5xx error rate `> 2%` over 5 minutes.
   - `p95` latency `> 1000ms` over 5 minutes.
4. **Create `devops/docs/runbooks/rollback.md`:** Document the exact 1-command rollback (`az containerapp ingress traffic set ...` or `kubectl rollout undo`) and a 5-section blameless postmortem template (*Summary, Timeline, Root Cause, What Went Well, Action Items with Owners*).

### Break/Fix Drill
Deploy a deliberately broken build that sleeps 2 seconds or returns `500` on 10% of requests â†’ run `k6` â†’ verify threshold fails CI and triggers automated rollback.

---

# PART B: ENTERPRISE PROJECTS (Zero-Trust, Governance, Scale)

---

## Enterprise Project 1 (DevOps + Platform Engineering): Internal Developer Portal (IDP) & Golden Path Templates

### Business Scenario
A 200-engineer enterprise has 50+ microservices with inconsistent CI pipelines, security bypasses, and 3-week new-service onboarding. Build a self-service **Golden Path** that provisions a fully compliant microservice in 5 minutes.

### Stack
Central `platform-templates` repo (ADO **`extends` templates** / GitHub **Org Required Workflows**) â€¢ Terraform Verified Modules / Bicep AVM â€¢ **Backstage** (or Port) Scaffolder â€¢ Automated Repo + OIDC Bootstrap.

### Step-by-Step Hands-On Guide
1. **Create a Central Compliance Template (`platform-templates/extends/secure-app.yml`):**
   ```yaml
   # App teams MUST extend this template; they cannot disable security stages
   parameters:
     - name: appName
       type: string
     - name: buildSteps
       type: stepList
   stages:
     - stage: BuildAndTest
       jobs:
         - job: Build
           pool: { vmImage: 'ubuntu-latest' }
           steps: ${{ parameters.buildSteps }}
     - stage: MandatorySecurity
       dependsOn: [BuildAndTest]
       jobs:
         - job: OrgSecurityGates
           pool: { vmImage: 'ubuntu-latest' }
           steps:
             - script: |
                 gitleaks detect --source . --redact --exit-code 1
                 trivy fs --severity CRITICAL,HIGH --exit-code 1 .
               displayName: 'Org-Enforced Security Gates'
   ```
2. **Enforce Required Template on Prod Environment:**
   - In **Azure DevOps â†’ Environments â†’ `prod` â†’ Checks â†’ Required Template**, require `platform-templates/extends/secure-app.yml@refs/tags/v1.0.0`. (Any pipeline *not* extending it is automatically blocked from deploying to prod!)
3. **Create a Golden Path Scaffolder (`template.yaml` for Backstage / CLI generator):**
   - Parameters: `serviceName`, `ownerTeam`, `tier`, `cloudRegion`.
   - Actions: creates repo from cookiecutter, attaches branch protection, creates OIDC service connection via Terraform, wires `extends` pipeline, and opens Day-0 PR.

### Break/Fix Drill
Create a rogue app pipeline that skips `extends: secure-app.yml` and tries to deploy to `prod` â†’ confirm ADO Environment **Required Template** check rejects the deployment automatically.

---

## Enterprise Project 2 (DevSecOps + Supply Chain): Full SLSA + Cosign + Kyverno + Secret-Leak Incident Drill

### Business Scenario
A regulated enterprise (PCI-DSS / ISO 27001 / HIPAA) mandates cryptographic proof that *only* CI-built, vulnerability-free, signed images run in Kubernetes, plus a rehearsed secret-leak incident response.

### Stack
**Syft** (CycloneDX SBOM) â€¢ **Sigstore `cosign`** (keyless OIDC) â€¢ **SLSA v1.0+** provenance â€¢ **Kyverno** admission controller â€¢ **OPA/Conftest** â€¢ SIEM forwarding â€¢ `git-filter-repo`.

### Step-by-Step Hands-On Guide
1. **Build, Generate SBOM & Keyless-Sign Image in CI:**
   ```bash
   IMG="acrenterprise.azurecr.io/checkout-api"
   docker build -f devops/docker/Dockerfile -t "$IMG:v1.2.0" .
   docker push "$IMG:v1.2.0"
   DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMG:v1.2.0")

   # Generate & attach CycloneDX SBOM + keyless OIDC signature
   syft "$DIGEST" -o cyclonedx-json=sbom.cdx.json
   cosign sign --yes "$DIGEST"
   cosign attest --yes --predicate sbom.cdx.json --type cyclonedx "$DIGEST"
   ```
2. **Enforce Deploy-Time Verification in Kubernetes (`devops/policies/kyverno-verify.yaml`):**
   ```yaml
   apiVersion: kyverno.io/v1
   kind: ClusterPolicy
   metadata:
     name: verify-signed-images
   spec:
     validationFailureAction: Enforce
     rules:
       - name: check-cosign-signature
         match:
           any:
             - resources: { kinds: ["Pod"] }
         verifyImages:
           - imageReferences: ["acrenterprise.azurecr.io/*"]
             attestors:
               - entries:
                   - keyless:
                       subject: "https://github.com/<ORG>/*"
                       issuer: "https://token.actions.githubusercontent.com"
   ```
3. **Rehearse the 5-Step Secret-Leak Incident Playbook (On a Test Repo):**
   - Commit a fake rotated test token into commit history, push it, then execute the real remediation sequence:
     1. **Revoke** the token at the provider first.
     2. **Rotate** a new token directly into Key Vault / Secrets Manager.
     3. **Scrub Git history:** `git filter-repo --replace-text expressions.txt --force` and force-push.
     4. **Audit blast radius** in Azure Activity / CloudTrail / SIEM logs from leak time to revocation time.
     5. **Verify prevention:** confirm SCM push protection + `gitleaks` now blocks re-introduction.

### Break/Fix Drill
Deploy a pod using an unsigned image (`kubectl run rogue --image=nginx:latest`) â†’ verify **Kyverno** immediately rejects admission â†’ deploy the Cosign-signed `@sha256:` image and confirm it starts cleanly.

---

## Enterprise Project 3 (SRE + AIOps): Multi-Window Burn-Rate SLOs, Chaos Engineering & Auto-Healing

### Business Scenario
An enterprise checkout service suffers from **500 noisy alerts/week** and **90-minute manual MTTR**. Replace static CPU/5xx alerts with Google-SRE **multi-window burn-rate SLOs**, inject controlled chaos, and trigger automated rollback/self-healing.

### Stack
**OpenTelemetry (OTel)** â€¢ Prometheus/Grafana (or Azure Monitor/Log Analytics) â€¢ **Multi-Window Burn-Rate Alerts-as-Code** â€¢ **Chaos Mesh** (or Azure Chaos Studio / AWS FIS) â€¢ **Argo Rollouts** (or ACA Canary) â€¢ PagerDuty / ServiceNow.

### Step-by-Step Hands-On Guide
1. **Define Your SLO & Error Budget:**
   - **SLI:** `% of valid HTTP requests returning non-5xx within 500ms`.
   - **SLO:** `99.9%` over a 30-day rolling window â†’ **Error Budget = 43.2 minutes/month**.
2. **Deploy Multi-Window Burn-Rate Alerting (Alerts-as-Code, Eliminates Alert Fatigue):**
   - **Fast Burn (Page SEV1):** Consumes 2% of 30-day budget in 1 hour (`burn rate > 14.4x` across both `5m` and `1h` windows).
   - **Slow Burn (Ticket SEV2):** Consumes 5% of 30-day budget in 6 hours (`burn rate > 6x` across both `30m` and `6h` windows).
   ```yaml
   # Prometheus AlertRule snippet (Alerts-as-Code)
   - alert: CheckoutHighErrorBudgetBurn
     expr: |
       (sum(rate(http_requests_total{service="checkout",status=~"5.."}[5m])) / sum(rate(http_requests_total{service="checkout"}[5m])) > (14.4 * 0.001))
       and
       (sum(rate(http_requests_total{service="checkout",status=~"5.."}[1h])) / sum(rate(http_requests_total{service="checkout"}[1h])) > (14.4 * 0.001))
     for: 2m
     labels: { severity: sev1, team: checkout-sre }
     annotations:
       summary: "Checkout burning 30d error budget >14.4x (fast burn)"
       runbook_url: "https://internal-docs/runbooks/checkout-rollback"
   ```
3. **Run Controlled Chaos Engineering (`devops/chaos/pod-kill.yaml` for Chaos Mesh):**
   ```yaml
   apiVersion: chaos-mesh.org/v1alpha1
   kind: PodChaos
   metadata:
     name: checkout-pod-kill-drill
     namespace: qa
   spec:
     action: pod-kill
     mode: one
     selector:
       namespaces: ["qa"]
       labelSelectors: { app: "checkout-api" }
   ```
4. **Wire Event-Driven Auto-Healing:**
   - Connect the `SEV1` burn-rate webhook to an **Azure Function / Logic App / Argo Rollouts AnalysisTemplate** that automatically aborts the active Canary rollout, shifts 100% traffic back to the stable revision, and opens a ServiceNow/Jira incident with the last 50 error log lines + `trace_id`s attached.

### Break/Fix Drill
Inject 5% synthetic HTTP 500 errors during a Canary rollout (or run `checkout-pod-kill-drill`) â†’ verify the fast-burn alert fires within ~5 minutes, **auto-rollback** restores 100% traffic to the stable revision in <2 minutes, and a ticket + runbook link is auto-created.

---

## Practice Progression Map

| Track | Start Here | Goal |
| :--- | :--- | :--- |
| **Startup Track** | Startup Projects `1 â†’ 2 â†’ 3` | Ship fast, <$30/mo, SOC 2 ready, 99.9% uptime |
| **Enterprise Track** | Enterprise Projects `1 â†’ 2 â†’ 3` | Golden Path IDP, SLSA/Cosign/Kyverno, Burn-Rate SRE + Chaos Auto-Healing |



---

# PART 4: DAY-TO-DAY OPERATIONAL & MIGRATION PRACTICES

These 5 labs mirror the exact tickets DevOps & DevSecOps engineers get assigned every week in real companies.

---

## Operational Practice 1: Pipeline Creation & Classic-to-YAML Migration

### Real-World Scenario
A team still uses legacy **Classic UI Build/Release pipelines** (or Jenkins Freestyle jobs) with manual clicks, hardcoded variables, and no Git version control. Migrate them to a clean, modular, OIDC-authenticated **Multi-Stage YAML Pipeline**.

### Step-by-Step Hands-On Guide
1. **Export & Audit Existing Classic Pipeline:**
   - In ADO Classic Build → **View YAML** on each task to capture exact commands, build arguments, and artifact paths.
   - Inventory all Classic Variables and classify them: **Non-secret config** → YAML/env files; **Secrets** → Azure Key Vault RBAC.
2. **Design Target Multi-Stage YAML Architecture:**
   - Split into decoupled stages: `Build_Test` → `Security_Gates` → `Package_Push` → `Deploy_Dev` → `Deploy_QA` → `Deploy_Prod` (with ADO Environment approvals & Exclusive Lock).
3. **Replace Legacy Patterns:**
   - Replace client-secret Service Principals with **OIDC Workload Identity Federation**.
   - Replace hardcoded agent demands with **Managed DevOps Pools** or pinned `ubuntu-24.04` images.
   - Add dependency caching (`Cache@2`) and `paths:` triggers to cut build times by 40%–60%.
4. **Parallel Shadow Validation:** Run the new YAML pipeline alongside the Classic pipeline for 3–5 commits, compare artifact checksums/outputs, then disable (don't immediately delete) the Classic pipeline.

---

## Operational Practice 2: Fixing Broken Pipelines (6 Real-World Troubleshooting Labs)

Intentionally break a working pipeline with each fault below, inspect the logs, and practice diagnosing & fixing it fast:

| # | Common Real-World Failure | Root Cause to Spot in Logs | Exact Fix |
| :--- | :--- | :--- | :--- |
| **1** | `403 AuthorizationFailed` on ACR/KV/Deploy | OIDC Service Principal missing scoped RBAC role (`AcrPush`, `Key Vault Secrets User`, `Contributor`) or wrong subscription context | Assign least-privilege RBAC on target resource scope; verify `az account show` in pipeline |
| **2** | YAML variable evaluates empty (`""`) | Wrong expression syntax: `${{ }}` (compile-time) used for runtime output variable instead of `$(var)` or `$[dependencies...]` | Use `echo "##vso[task.setvariable variable=img;isOutput=true]$VAL"` and reference via `$[stageDependencies...]` |
| **3** | Build breaks suddenly with zero code change | Unpinned base image (`python:3.12`), unpinned dependency (`fastapi>=0.100`), or unpinned CI task/action | Pin lockfiles (`npm ci`, `requirements.txt` exact versions), base images by `@sha256:`, and actions by 40-char SHA |
| **4** | `Error acquiring the state lock` in Terraform | Previous pipeline was cancelled mid-apply leaving a stale lease on Azure Storage blob / S3 lockfile | Confirm no active `apply` is running → break blob lease (`az storage blob lease break`) or `terraform force-unlock <LOCK_ID>` |
| **5** | Container starts then exits (`CrashLoopBackOff` / exit 137 / permission denied) | Non-root `USER 10001` cannot write to `/app/tmp` (read-only FS) or OOMKilled (exit 137) | Mount `emptyDir` for `/tmp`, `chown` writable dirs in Dockerfile, and tune memory `requests`/`limits` |
| **6** | Private VNet / Self-Hosted Agent timeout reaching ACR/KV | Missing Private DNS Zone link or NSG blocking outbound 443 to `*.azurecr.io` / `*.vaultcore.azure.net` | Run `nslookup` from agent, link Private DNS Zones to agent VNet, and allow outbound HTTPS to private endpoints |

---

## Operational Practice 3: Migrating Azure Key Vault (Zero Downtime)

### Scenario A — In-Place Migration: Legacy Access Policies → Azure RBAC
1. **Audit current Access Policies:**
   ```powershell
   az keyvault show --name <OLD_KV> --query "properties.accessPolicies[].{ObjectId:objectId,Secrets:permissions.secrets,Keys:permissions.keys,Certs:permissions.certificates}" -o table
   ```
2. **Pre-assign equivalent Azure RBAC roles** *before* flipping the switch (zero downtime!):
   - `Get/List` secrets → `Key Vault Secrets User`
   - `Set/Delete` secrets → `Key Vault Secrets Officer`
   - Certificates → `Key Vault Certificates Officer`
3. **Enable RBAC mode:**
   ```powershell
   az keyvault update --name <OLD_KV> --resource-group <RG> --enable-rbac-authorization true
   ```
4. **Verify:** Trigger CI/CD pipeline + app restart and confirm zero `403 Forbidden` errors in Key Vault Diagnostic Logs.

### Scenario B — Migrating Secrets Between Key Vaults (Cross-Sub / Cross-Region / Standard → Premium HSM)
1. **Provision Target Key Vault** with RBAC, Soft-Delete, Purge Protection, and Private Endpoint enabled.
2. **Migrate Secrets via Script (Never Echo Values to Console/Logs):**
   ```powershell
   $SRC_KV = "<SOURCE_KV>"
   $DST_KV = "<TARGET_KV>"
   $names = az keyvault secret list --vault-name $SRC_KV --query "[?attributes.enabled].name" -o tsv
   foreach ($n in $names) {
     $val = az keyvault secret show --vault-name $SRC_KV --name $n --query "value" -o tsv
     az keyvault secret set --vault-name $DST_KV --name $n --value $val --output none
     Write-Host "Migrated secret: $n"
   }
   ```
3. **Zero-Downtime Cutover:**
   - Update ADO Variable Groups / External Secrets Operator (`SecretStore`) / App Service Key Vault references to `$DST_KV` in `dev → qa → prod`.
   - Monitor `$SRC_KV` diagnostic logs for 7–14 days until read count drops to `0`, then lock/decommission `$SRC_KV`.

---

## Operational Practice 4: Adding a Security Tool to an Existing Pipeline (Zero-Disruption Rollout)

### Real-World Scenario
A live product has 15 active developers and zero security scanners. Turning on hard-blocking SAST/SCA on Day 1 will break every PR and cause developer revolt.

### The Proven 3-Phase Rollout Lab
1. **Phase 1 — Shadow / Audit Mode (Week 1):**
   - Add **Gitleaks + Trivy + Semgrep** (or **Snyk / Aikido Security**) with `continueOnError: true` (or `--exit-code 0`) and upload **SARIF** to ADO Advanced Security / Defender for DevOps / GitHub Code Scanning.
   - Triage existing findings using **Reachability + EPSS + CISA KEV**: fix P0s immediately, document true false positives in `.trivyignore` with owner + ticket + expiry date.
2. **Phase 2 — Diff-Only PR Blocking (Week 2):**
   - Block PRs **only on newly introduced** secrets (`gitleaks` hard-fail) and new **Critical/High** reachable vulnerabilities—legacy debt stays tracked in backlog SLAs (P1: 7d, P2: 30d).
3. **Phase 3 — Full Enforcement + AutoFix (Week 3+):**
   - Enable blocking IaC/Container gates (`trivy image --ignore-unfixed`, `conftest`) and turn on automated remediation PRs (**Renovate/Dependabot**, **Snyk DeepCode AI**, or **Aikido AutoFix**).

---

## Operational Practice 5: Migrating Security Tools (e.g., Legacy Sonar/Veracode/Checkmarx → Snyk / Aikido / GHAS / Trivy+Semgrep)

### Real-World Scenario
Management is consolidating 4 noisy, expensive legacy scanners into a modern low-noise platform (e.g., **Aikido Security**, **Snyk**, **GHAS**, or **Semgrep + Trivy**) without creating a security blind spot or losing compliance history.

### Step-by-Step Hands-On Migration Guide
1. **Inventory Coverage & Compliance Mapping:**
   - List every capability the old tool(s) covered (SAST, SCA, Secrets, IaC, Containers, DAST, SARIF, ISO/SOC2 reports) and verify 1:1 coverage in the target tool.
2. **Run Parallel Shadow Mode (1–2 Sprints):**
   - Keep the old scanner active while running the new tool in audit mode on the same repos/PRs.
   - Compare detection accuracy, false-positive rate, and PR execution time (target `<2–3 min`).
3. **Migrate Suppressions & Baselines Cleanly:**
   - Export active false positives / accepted risks from the old tool → convert into the new tool's VEX / `.trivyignore` / `.snyk` / Aikido ignore rules **only if still valid**, adding an **expiration date** to every migrated exception.
4. **Update Central Dashboards, SARIF & Compliance Evidence:**
   - Switch SARIF category uploads, Defender for DevOps / SIEM feeds, and `devops/docs/compliance-map.md` to the new tool.
   - Archive final historical scan reports from the old tool to immutable WORM storage (so auditors have continuous 12-month history).
5. **Cutover & Decommission:**
   - Switch PR branch policy required checks from the old tool to the new tool, revoke old scanner API tokens/service connections, and remove legacy pipeline stages.
