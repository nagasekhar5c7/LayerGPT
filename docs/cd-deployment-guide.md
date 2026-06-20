# LawyerGPT — CD Pipeline & AKS Deployment Guide

## Overview

This document captures the end-to-end process of deploying LawyerGPT to **Azure Kubernetes Service (AKS)** via a **GitHub Actions CD pipeline**, including every issue encountered and how it was resolved.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Phase 1: Azure Infrastructure Setup](#phase-1-azure-infrastructure-setup)
- [Phase 2: Kubernetes Manifests](#phase-2-kubernetes-manifests)
- [Phase 3: Nginx Config Fix](#phase-3-nginx-config-fix)
- [Phase 4: GitHub Secrets & Service Principal](#phase-4-github-secrets--service-principal)
- [Phase 5: CD Pipeline](#phase-5-cd-pipeline)
- [Issues Encountered & Resolutions](#issues-encountered--resolutions)
- [Cost Management](#cost-management)
- [Rollback](#rollback)
- [Scaling](#scaling)
- [Useful Commands](#useful-commands)
- [Quick-Start Checklist](#quick-start-checklist)
- [Deep Dive: Request Flow Through the Cluster](#deep-dive-request-flow-through-the-cluster)
- [Deep Dive: How Frontend and Backend Pods Communicate](#deep-dive-how-frontend-and-backend-pods-communicate)

---

## Prerequisites

### Tools Required

| Tool | Purpose | Install |
|------|---------|---------|
| `az` (Azure CLI) | Manage Azure resources | `brew install azure-cli` |
| `kubectl` | Manage Kubernetes cluster | Installed with `az aks install-cli` |
| `gh` (GitHub CLI) | Monitor CI/CD pipelines | `brew install gh` |
| `docker` | Build container images (local testing) | Docker Desktop |
| `curl` | Test API endpoints | Pre-installed on macOS |

### Accounts Required

| Account | Purpose |
|---------|---------|
| Azure Subscription | Host ACR + AKS |
| GitHub Repository | Host code + CI/CD pipelines |
| OpenAI API Key | LLM responses (GPT-5.5, GPT-4o) |
| Anthropic API Key | LLM responses (Claude Sonnet, Haiku) |

### Azure Login
```bash
az login
az account set --subscription <SUBSCRIPTION_ID>
```

---

## Architecture

```
GitHub (push to main)
        │
        ▼
CI Pipeline (tests + build verification)
        │ (on success)
        ▼
CD Pipeline (build, push, deploy)
        │
        ├── Login to Azure (Service Principal)
        ├── Login to ACR (lawyergptacr.azurecr.io)
        ├── Build & push backend image (tagged with git SHA)
        ├── Build & push frontend image (tagged with git SHA)
        ├── Get AKS credentials
        └── kubectl set image (rolling update)
        │
        ▼
AKS Cluster (lawyergpt-aks)
        ├── lawyergpt-backend  (ClusterIP, port 8000)
        └── lawyergpt-frontend (LoadBalancer, port 80 → public IP)
```

---

## Phase 1: Azure Infrastructure Setup

### Step 1 — Create Resource Group
```bash
az group create --name rg-lawyergpt --location eastus
```

### Step 2 — Create ACR
```bash
az acr create --name lawyergptacr --resource-group rg-lawyergpt --sku Basic
```

### Step 3 — Create AKS Cluster
```bash
az aks create \
  --name lawyergpt-aks \
  --resource-group rg-lawyergpt \
  --node-count 1 \
  --node-vm-size Standard_D2s_v3 \
  --attach-acr lawyergptacr \
  --generate-ssh-keys
```

### Step 4 — Get AKS Credentials
```bash
az aks get-credentials --name lawyergpt-aks --resource-group rg-lawyergpt
```

---

## Phase 2: Kubernetes Manifests

All manifests are in the `k8s/` directory:

| File | Purpose |
|------|---------|
| `namespace.yaml` | `lawyergpt` namespace |
| `secrets.yaml` | API keys (OPENAI, ANTHROPIC) — **git-ignored** |
| `configmap.yaml` | Non-secret env vars (APP_ENV, ChromaDB config, etc.) |
| `pvc.yaml` | 3 PersistentVolumeClaims — ChromaDB (5Gi), SQLite (1Gi), Uploads (2Gi) |
| `backend-deployment.yaml` | Backend pod with volume mounts, probes, fsGroup |
| `backend-service.yaml` | ClusterIP service (internal, port 8000) |
| `frontend-deployment.yaml` | Frontend Nginx pod with probes |
| `frontend-service.yaml` | LoadBalancer service (public IP, port 80) |

### First-Time Bootstrap (One-Time)

Think of AKS as an **empty apartment** — you rented it (created the cluster), but there's nothing inside. These `kubectl apply` commands are **furnishing the apartment** — telling Kubernetes what to run and how.

```bash
kubectl apply -f k8s/namespace.yaml
```
**Creates a separate room** called `lawyergpt`. Keeps your app isolated from other things running on the cluster. Without it, everything goes into `default` — messy.

```bash
kubectl apply -f k8s/secrets.yaml       # edit with real keys first
```
**Puts your API keys in a locked safe** inside the cluster. Your backend pod reads `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` from here. These never go through git — you apply them directly.

```bash
kubectl apply -f k8s/configmap.yaml
```
**Sticks a settings sheet on the wall.** Non-secret configuration: `APP_ENV=production`, `CHROMA_PERSIST_DIR=/app/chroma_db`, `LOG_LEVEL=INFO`, etc. Your backend pod reads these as environment variables.

```bash
kubectl apply -f k8s/pvc.yaml
```
**Plugs in 3 external hard drives** (persistent storage). Without these, data is lost every time a pod restarts:

| PVC | Size | What it stores |
|-----|------|---------------|
| `chroma-data-pvc` | 5 GB | ChromaDB vector embeddings |
| `sqlite-data-pvc` | 1 GB | Conversation database |
| `uploads-pvc` | 2 GB | Uploaded PDF files |

```bash
kubectl apply -f k8s/backend-deployment.yaml
```
**Hires a worker (pod) to run your FastAPI backend.** Tells Kubernetes: which Docker image to pull (from ACR), how much CPU/RAM to give it, which volumes to mount (ChromaDB, SQLite, uploads), which env vars to load (from secrets + configmap), and how to check if it's healthy (liveness/readiness probes).

```bash
kubectl apply -f k8s/backend-service.yaml
```
**Gives the backend a phone number** (internal DNS: `lawyergpt-backend:8000`). Other pods (like frontend) can reach it using this name. Type is `ClusterIP` — **internal only**, not exposed to the internet.

```bash
kubectl apply -f k8s/frontend-deployment.yaml
```
**Hires another worker to run your Nginx frontend.** Serves the React UI and proxies `/api/` requests to the backend.

```bash
kubectl apply -f k8s/frontend-service.yaml
```
**Opens the front door to the internet.** Type is `LoadBalancer` — Azure assigns a **public IP** (like `48.206.251.197`) so users can access your app from a browser.

### How It All Fits Together

```
Internet
    │
    ▼ (port 80)
┌──────────────────────────────────┐
│  frontend-service (LoadBalancer) │ ← public IP
│         │                        │
│  frontend-deployment (Nginx)     │ ← serves UI + proxies /api/
│         │                        │
│  backend-service (ClusterIP)     │ ← internal DNS
│         │                        │
│  backend-deployment (FastAPI)    │ ← runs the app
│     │       │         │          │
│  ChromaDB  SQLite   Uploads     │ ← PVCs (persistent storage)
│                                  │
│  secrets + configmap             │ ← env vars + API keys
│                                  │
│  namespace: lawyergpt            │ ← everything lives here
└──────────────────────────────────┘
```

### Why the CD Pipeline Doesn't Do This

These are **one-time setup** commands. The CD pipeline only updates the Docker **image tag** on each push — it doesn't recreate the namespace, secrets, or storage every time. That's why you run these manually once before the first CD run.

---

## Phase 3: Nginx Config Fix

The frontend Nginx reverse proxy needed to be updated from Docker DNS to Kubernetes CoreDNS.

**File:** `OPS/nginx.conf`

| Setting | Docker (Before) | Kubernetes (After) |
|---------|-----------------|-------------------|
| Resolver | `127.0.0.11` | `kube-dns.kube-system.svc.cluster.local` |
| Backend upstream | `http://lawyergpt-backend:8000` | `http://lawyergpt-backend.lawyergpt.svc.cluster.local:8000` |

---

## Phase 4: GitHub Secrets & Service Principal

### What is a Service Principal?

A Service Principal is like a **robot user account** in Azure — it gives your GitHub Actions CD pipeline permission to access Azure resources (ACR + AKS) without using your personal login.

```
You (human)                          GitHub Actions (robot)
    │                                        │
    ├── az login (email + password + MFA)    ├── az login (Service Principal JSON)
    ├── Full access to everything            ├── Only access to rg-lawyergpt
    └── Interactive (browser popup)          └── Non-interactive (automated)
```

It provides:
- **clientId** — username for the robot
- **clientSecret** — password for the robot
- **tenantId** — which Azure AD directory
- **subscriptionId** — which Azure subscription

### Create Azure Service Principal

```bash
# Get your subscription ID
az account show --query id -o tsv

# Create the service principal (replace <SUBSCRIPTION_ID>)
az ad sp create-for-rbac \
  --name "lawyergpt-github-cd" \
  --role contributor \
  --scopes /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-lawyergpt \
  --json-auth
```

| Flag | Meaning |
|------|---------|
| `--name` | Name of the robot account |
| `--role contributor` | Can create/update/delete resources (but not manage permissions) |
| `--scopes .../rg-lawyergpt` | **Only** has access to `rg-lawyergpt`, nothing else (least privilege) |
| `--json-auth` | Output as JSON for GitHub Actions |

### Add to GitHub

Go to **Repo → Settings → Secrets and variables → Actions → New repository secret**:

| Secret Name | Value |
|-------------|-------|
| `AZURE_CREDENTIALS` | Entire JSON output from above command |

> **Important:** Paste the raw JSON exactly as output — no extra quotes, no removed line breaks. Use `--json-auth` (not the deprecated `--sdk-auth`).

---

## Phase 5: CD Pipeline

**File:** `.github/workflows/cd.yml`

- **Trigger:** Runs automatically after CI passes on `main` branch (`workflow_run` trigger)
- **Steps:** Azure login → ACR login → Build & push both images → AKS deploy → Rollout verification
- **Image tagging:** Each image is tagged with the git SHA for traceability

---

## Issues Encountered & Resolutions

### Issue 1: VM Size Not Available

**Error:**
```
(BadRequest) The VM size of Standard_B2s is not allowed in your subscription in location 'eastus'.
```

**Cause:** `Standard_B2s` is not available in the Azure subscription for the `eastus` region.

**Resolution:** Switched to `Standard_D2s_v3` (2 vCPUs, 8 GB RAM, ~$0.096/hr) which was available in the subscription's allowed VM list.

---

### Issue 2: Insufficient vCPU Quota

**Error:**
```
(ErrCode_InsufficientVCPUQuota) Insufficient vcpu quota requested 4, remaining 0
for family standardBpsv2Family for region eastus.
```

**Cause:** The subscription had zero remaining vCPU quota for the B-series v2 VM family.

**Resolution:** 
- Switched to `Standard_D2s_v3` (different VM family: `standardDv3Family`)
- Reduced node count from 2 to 1 to minimize quota consumption

---

### Issue 3: Azure Login Failed in CD Pipeline

**Error:**
```
Error: Login failed with SyntaxError: Unexpected token 's', "source con"... is not valid JSON.
```

**Cause:** The `AZURE_CREDENTIALS` GitHub secret contained invalid JSON — likely shell output or extra characters were copied instead of just the JSON block.

**Resolution:**
1. Regenerated the service principal credentials using `--json-auth` flag (not the deprecated `--sdk-auth`)
2. Copied the **entire raw JSON** output (including curly braces)
3. Deleted the old GitHub secret and created a new one with the clean JSON
4. Key: Do not wrap the JSON in extra quotes when pasting into GitHub

---

### Issue 4: Incorrect API Key (Placeholder Not Replaced)

**Error (in browser):**
```
Error code: 401 - {'error': {'message': 'Incorrect API key provided: <your-op*********key>.'}}
```

**Cause:** The `k8s/secrets.yaml` was applied with its placeholder values (`<your-openai-api-key>`) instead of real API keys. The `.env` file is git-ignored and doesn't get deployed — secrets must be set directly in the cluster.

**Resolution:**
```bash
kubectl create secret generic lawyergpt-secrets \
  -n lawyergpt \
  --from-literal=OPENAI_API_KEY="sk-proj-actual-key" \
  --from-literal=ANTHROPIC_API_KEY="sk-ant-actual-key" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl rollout restart deployment/lawyergpt-backend -n lawyergpt
```

**Key Takeaway:** Secrets are never committed to git. They are applied directly to the cluster via `kubectl` and persist there independently of the CD pipeline.

---

### Issue 5: ChromaDB — Unable to Open Database File

**Error (in browser):**
```
error returned from database: (code: 14) unable to open database file
```

**Cause:** The PersistentVolumeClaims (PVCs) were mounted with `root` ownership, but the container runs as `appuser` (UID 1001, GID 1001). ChromaDB could not create its SQLite database file inside `/app/chroma_db` due to insufficient permissions.

**Resolution:** Added `fsGroup: 1001` to the pod security context in `k8s/backend-deployment.yaml`:

```yaml
spec:
  securityContext:
    fsGroup: 1001
  containers:
    ...
```

This tells Kubernetes to set the group ownership of all PVC-mounted files to GID 1001 (`appgroup`), making them writable by `appuser`.

Also added `DATABASE_URL` to `k8s/configmap.yaml` to ensure the SQLite conversation database writes to the PVC mount:
```yaml
DATABASE_URL: "sqlite+aiosqlite:////app/data/lawyergpt.db"
```

Applied and restarted:
```bash
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl rollout restart deployment/lawyergpt-backend -n lawyergpt
```

---

### Issue 6: ChromaDB Collection Does Not Exist

**Error (in browser):**
```
Collection [legal_documents] does not exist
```

**Cause:** This is **not an error** — it simply means no documents have been uploaded yet to the AKS deployment. The ChromaDB `legal_documents` collection is created automatically when the first PDF is ingested.

**Resolution:** Uploaded a legal PDF document via the browser (paperclip icon in the chat input) or via curl:
```bash
curl -X POST http://<EXTERNAL-IP>/api/v1/documents/upload \
  -F "file=@/path/to/legal-document.pdf"
```

After uploading, the collection was created and legal questions returned answers with source citations.

---

## Cost Management

### AKS Cluster Cost

| Resource | Spec | Cost (East US) |
|----------|------|----------------|
| Node VM | Standard_D2s_v3 (2 vCPU, 8 GB RAM) | ~$0.096/hr |
| 1 node × 24hrs × 30 days | Monthly estimate | **~$70/month** |
| AKS control plane | Free tier | $0 |
| ACR (Basic) | 10 GB storage | ~$5/month |
| Load Balancer | Public IP + rules | ~$18/month |
| PVC Disks | 8 GB total (managed disks) | ~$1/month |
| **Total estimate** | | **~$94/month** |

### Stop Cluster (Pause Costs)

Stops all nodes and control plane — **$0 compute** while stopped. Data (PVCs, secrets) is preserved.

```bash
az aks stop --name lawyergpt-aks --resource-group rg-lawyergpt
```

Resume later:
```bash
az aks start --name lawyergpt-aks --resource-group rg-lawyergpt
```

### Delete Everything (Zero Cost, Nothing Preserved)

```bash
az group delete --name rg-lawyergpt --yes --no-wait
```

> **Warning:** This deletes AKS, ACR, disks, load balancer — everything. Takes 5-10 minutes. You'll need to redo the full setup to redeploy.

---

## Rollback

### Rollback to Previous Deployment

If a new deployment breaks the app, roll back instantly:

```bash
# Rollback backend to previous version
kubectl rollout undo deployment/lawyergpt-backend -n lawyergpt

# Rollback frontend to previous version
kubectl rollout undo deployment/lawyergpt-frontend -n lawyergpt
```

### Rollback to a Specific Image Version

Each image is tagged with the git SHA. To deploy a specific version:

```bash
# Find available tags in ACR
az acr repository show-tags --name lawyergptacr --repository lawyergpt-backend --output table

# Deploy a specific version
kubectl set image deployment/lawyergpt-backend \
  backend=lawyergptacr.azurecr.io/lawyergpt-backend:<git-sha> \
  -n lawyergpt
```

### Check Rollout History

```bash
kubectl rollout history deployment/lawyergpt-backend -n lawyergpt
```

---

## Scaling

### Scale Pods (Horizontal)

```bash
# Scale backend to 2 replicas
kubectl scale deployment/lawyergpt-backend --replicas=2 -n lawyergpt

# Scale frontend to 2 replicas
kubectl scale deployment/lawyergpt-frontend --replicas=2 -n lawyergpt
```

> **Note:** Backend uses `ReadWriteOnce` PVCs (Azure Disk), which can only attach to one node. To run multiple backend replicas across nodes, switch PVCs to Azure Files (`ReadWriteMany`).

### Scale Nodes (Vertical)

```bash
# Add more nodes to the cluster
az aks scale --name lawyergpt-aks --resource-group rg-lawyergpt --node-count 2
```

---

## Useful Commands

### Check Deployment Status
```bash
kubectl get pods -n lawyergpt
kubectl get svc -n lawyergpt
```

### View Logs
```bash
kubectl logs -n lawyergpt deployment/lawyergpt-backend --tail=50
kubectl logs -n lawyergpt deployment/lawyergpt-frontend --tail=50
```

### Describe Pod (Detailed Events & Errors)
```bash
kubectl describe pod -n lawyergpt -l app.kubernetes.io/name=backend
```

### Check Secrets & ConfigMaps
```bash
kubectl get secrets,configmaps -n lawyergpt
kubectl get secret lawyergpt-secrets -n lawyergpt -o jsonpath='{.data.OPENAI_API_KEY}' | base64 -d
```

### Monitor CD Pipeline
```bash
# List recent runs
gh run list --workflow=cd.yml --limit 5

# Watch a running pipeline in real-time
gh run watch

# View logs for the latest run
gh run view --log --workflow=cd.yml
```

### Restart Pods After Config Changes
```bash
kubectl rollout restart deployment/lawyergpt-backend -n lawyergpt
kubectl rollout restart deployment/lawyergpt-frontend -n lawyergpt
```

### Get External IP
```bash
kubectl get svc lawyergpt-frontend -n lawyergpt -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

### Exec Into a Running Pod (Debugging)
```bash
kubectl exec -it deployment/lawyergpt-backend -n lawyergpt -- /bin/bash
```

---

## Quick-Start Checklist

For re-deploying from scratch (e.g., after deleting the resource group):

- [ ] **1. Azure Infra** — `az group create` → `az acr create` → `az aks create`
- [ ] **2. AKS Credentials** — `az aks get-credentials`
- [ ] **3. K8s Namespace** — `kubectl apply -f k8s/namespace.yaml`
- [ ] **4. Secrets** — Edit `k8s/secrets.yaml` with real API keys → `kubectl apply`
- [ ] **5. ConfigMap** — `kubectl apply -f k8s/configmap.yaml`
- [ ] **6. Storage** — `kubectl apply -f k8s/pvc.yaml`
- [ ] **7. Backend** — `kubectl apply -f k8s/backend-deployment.yaml` → `backend-service.yaml`
- [ ] **8. Frontend** — `kubectl apply -f k8s/frontend-deployment.yaml` → `frontend-service.yaml`
- [ ] **9. GitHub Secret** — Create Service Principal → add `AZURE_CREDENTIALS` to GitHub
- [ ] **10. Verify** — `kubectl get svc -n lawyergpt` → open external IP in browser
- [ ] **11. Upload PDF** — Upload a legal document via the UI to populate ChromaDB
- [ ] **12. Test** — Ask a legal question and verify streaming + citations

---

## Application URL

```
http://<EXTERNAL-IP>
```

Get the current IP:
```bash
kubectl get svc lawyergpt-frontend -n lawyergpt -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

> **Note:** This IP is assigned by Azure LoadBalancer and may change if the service is deleted and recreated. For a stable URL, configure a custom domain with Azure DNS.

---

## Deep Dive: Request Flow Through the Cluster

### What Happens When a User Hits `http://<EXTERNAL-IP>/`

```
┌──────────────────────────────────────────────────────────────────────┐
│  USER'S BROWSER                                                      │
│  http://48.206.251.197                                               │
└───────────────┬──────────────────────────────────────────────────────┘
                │
                │ ① HTTP request (port 80)
                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  AZURE LOAD BALANCER (Layer 4 — TCP level)                           │
│                                                                       │
│  Public IP: 48.206.251.197                                           │
│  Rule: port 80 → NodePort 30142 on any healthy node                 │
│                                                                       │
│  - Receives traffic from the internet                                │
│  - Health-checks AKS nodes (are they alive?)                         │
│  - Forwards TCP packets to a healthy node on NodePort 30142          │
│  - Does NOT inspect HTTP content — just forwards raw TCP             │
│  - Created automatically when service type is LoadBalancer           │
└───────────────┬──────────────────────────────────────────────────────┘
                │
                │ ② Forwarded to NodePort 30142
                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  AKS NODE (Azure VM — Standard_D2s_v3)                               │
│                                                                       │
│  A real virtual machine running Linux in Azure.                      │
│  IP: 10.224.0.x (private, inside Azure VNet)                         │
│                                                                       │
│  Components running on every node:                                   │
│  ┌────────────────────────────────────────────────────────────┐      │
│  │  kubelet      — Agent that manages pods on this node      │      │
│  │  kube-proxy   — Sets up networking rules (iptables)       │      │
│  │  containerd   — Container runtime (runs Docker images)    │      │
│  └────────────────────────────────────────────────────────────┘      │
└───────────────┬──────────────────────────────────────────────────────┘
                │
                │ ③ kube-proxy iptables rules
                │   NodePort 30142 → ClusterIP 10.0.114.89 → Pod IP
                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  KUBE-PROXY (iptables / IPVS rules)                                  │
│                                                                       │
│  - Maintains networking rules on the node                            │
│  - Maps: NodePort 30142 → frontend Service → frontend Pod           │
│  - Translates Service ClusterIP (10.0.114.89) to actual Pod IP      │
│  - If multiple replicas exist, load-balances across them             │
│  - NOT a separate process — iptables rules in the Linux kernel       │
│    Zero extra latency.                                                │
└───────────────┬──────────────────────────────────────────────────────┘
                │
                │ ④ Routed to Pod IP (10.244.0.x:8080)
                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  FRONTEND POD (Nginx container)                                      │
│                                                                       │
│  Pod IP: 10.244.0.12 | Listening on: port 8080                      │
│                                                                       │
│  Two paths:                                                           │
│  ┌─────────────────────────────────────────────────────────┐        │
│  │  GET /  (or /assets/*, /index.html)                      │        │
│  │  → Serves static React files from /usr/share/nginx/html  │        │
│  │  → Response sent back through the same chain              │        │
│  └─────────────────────────────────────────────────────────┘        │
│  ┌─────────────────────────────────────────────────────────┐        │
│  │  ANY /api/*                                              │        │
│  │  → Nginx reverse proxies to backend service ─────────┐   │        │
│  └──────────────────────────────────────────────────────┼───┘        │
└──────────────────────────────────────────────────────────┼───────────┘
                                                           │
                ⑤ Nginx proxies /api/* to                  │
                   lawyergpt-backend.lawyergpt.             │
                   svc.cluster.local:8000                   │
                                                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│  KUBERNETES DNS (CoreDNS)                                            │
│                                                                       │
│  Nginx asks: "Where is lawyergpt-backend.lawyergpt.svc...?"         │
│  CoreDNS answers: "10.0.56.112" (the backend Service ClusterIP)     │
│                                                                       │
│  CoreDNS runs as pods inside kube-system namespace.                  │
│  Every pod in the cluster uses it for service discovery.             │
└───────────────┬──────────────────────────────────────────────────────┘
                │
                │ ⑥ Resolved → kube-proxy routes to backend Pod IP
                ▼
┌──────────────────────────────────────────────────────────────────────┐
│  BACKEND POD (FastAPI / Uvicorn)                                     │
│                                                                       │
│  Pod IP: 10.244.0.15 | Listening on: port 8000                      │
│  Processes the request → returns response                            │
└──────────────────────────────────────────────────────────────────────┘
```

### Response Path (Reversed)

```
Backend Pod → kube-proxy → Frontend Pod (Nginx) → kube-proxy → AKS Node → Azure Load Balancer → Browser
```

### Request Flow Summary

| Step | Component | Layer | What It Does |
|------|-----------|-------|-------------|
| ① | **Azure Load Balancer** | Azure cloud | Receives public traffic, forwards to a healthy node |
| ② | **NodePort (30142)** | Kubernetes | Opens a port on the node VM to receive external traffic |
| ③ | **kube-proxy (iptables)** | Linux kernel | Routes NodePort → Service → Pod using kernel-level rules |
| ④ | **Frontend Pod (Nginx)** | Container | Serves static files OR proxies `/api/*` to backend |
| ⑤ | **CoreDNS** | Kubernetes | Translates service names to ClusterIP addresses |
| ⑥ | **Backend Pod (FastAPI)** | Container | Processes the actual API request |

### Four Types of IPs in Play

| IP Type | Example | Scope |
|---------|---------|-------|
| **Public IP** | `48.206.251.197` | Internet-facing, assigned by Azure to LoadBalancer |
| **Node IP** | `10.224.0.4` | Private, inside Azure VNet, the VM's real IP |
| **Pod IP** | `10.244.0.12` | Virtual, inside Kubernetes overlay network, per-container |
| **ClusterIP** | `10.0.56.112` | Virtual, stable IP for a Service, only reachable inside cluster |

Users only see the Public IP. Everything else is internal.

---

## Deep Dive: How Frontend and Backend Pods Communicate

Frontend and backend run in **different pods** with different IPs, but they communicate through **Kubernetes internal networking** — every pod can reach every other pod on the same flat virtual network.

### The Problem: Pod IPs Are Unstable

Every time a pod restarts (crash, deployment update, node failure), it gets a **new IP**:

```
Before restart:  Backend Pod IP = 10.244.0.15
After restart:   Backend Pod IP = 10.244.0.23   ← changed!
```

If Nginx had `proxy_pass http://10.244.0.15:8000` hardcoded, it would **break** on every restart.

### The Solution: Service = Stable DNS Name

The `backend-service.yaml` gives the backend a **permanent name** and **stable ClusterIP**:

```
Service Name:  lawyergpt-backend
ClusterIP:     10.0.56.112        ← never changes
DNS:           lawyergpt-backend.lawyergpt.svc.cluster.local
```

Kubernetes automatically tracks which pod IP backs this service:

```
┌───────────────────────┐         ┌──────────────────────┐
│  Service              │         │  Pod (before restart) │
│  10.0.56.112:8000     │────────▶│  10.244.0.15:8000    │
└───────────────────────┘         └──────────────────────┘

      Pod restarts... new IP assigned

┌───────────────────────┐         ┌──────────────────────┐
│  Service              │         │  Pod (after restart)  │
│  10.0.56.112:8000     │────────▶│  10.244.0.23:8000    │
└───────────────────────┘         └──────────────────────┘

Nginx doesn't notice. It still talks to the same Service name.
```

### Full Inter-Pod Communication Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  AKS CLUSTER (one flat virtual network)                         │
│                                                                  │
│  Every pod gets its own IP on the same virtual network.          │
│  Any pod can talk to any other pod directly — no NAT,           │
│  no port mapping, no firewall. Like devices on the same WiFi.   │
│                                                                  │
│  ┌──────────────────────┐       ┌──────────────────────┐        │
│  │  Frontend Pod         │       │  Backend Pod          │        │
│  │  IP: 10.244.0.12     │       │  IP: 10.244.0.15     │        │
│  │  Port: 8080           │       │  Port: 8000           │        │
│  │                       │       │                       │        │
│  │  Nginx config says:   │       │  FastAPI listening    │        │
│  │  proxy_pass http://   │──────▶│  on 0.0.0.0:8000     │        │
│  │  lawyergpt-backend.   │       │                       │        │
│  │  lawyergpt.svc.       │       │                       │        │
│  │  cluster.local:8000   │       │                       │        │
│  └──────────────────────┘       └──────────────────────┘        │
│            │                              ▲                      │
│            │         ┌────────────────────┘                      │
│            ▼         │                                           │
│  ┌──────────────────────────────────────┐                       │
│  │  Backend SERVICE (ClusterIP)         │                       │
│  │  Name: lawyergpt-backend             │                       │
│  │  ClusterIP: 10.0.56.112             │                       │
│  │  Port: 8000                          │                       │
│  │                                      │                       │
│  │  Acts as a stable "phone number"     │                       │
│  │  that always routes to the           │                       │
│  │  correct backend pod, even if        │                       │
│  │  the pod restarts and gets a new IP  │                       │
│  └──────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

### Step-by-Step: Frontend → Backend Request

```
1. User sends "What is Criminal Law" in browser
         │
2. Browser hits http://48.206.251.197/api/v1/chat/123
         │
3. Azure LB → Node → Frontend Pod (Nginx)
         │
4. Nginx sees /api/* → checks nginx.conf:
   proxy_pass http://lawyergpt-backend.lawyergpt.svc.cluster.local:8000
         │
5. Nginx asks CoreDNS: "What IP is lawyergpt-backend.lawyergpt.svc...?"
   CoreDNS responds: "10.0.56.112"
         │
6. Nginx sends request to 10.0.56.112:8000
         │
7. kube-proxy (iptables) intercepts:
   "10.0.56.112 is a Service, the real pod is at 10.244.0.23"
         │
8. Request arrives at Backend Pod (FastAPI)
         │
9. Response flows back: Backend Pod → Nginx → Azure LB → Browser
```

### Analogy: Hotel Front Desk

| K8s Concept | Hotel Analogy |
|-------------|---------------|
| **Pod** | A guest (can check out; a new guest checks into a different room) |
| **Pod IP** | Room number (changes when a new guest arrives) |
| **Service** | Front desk phone number (always the same: "Call 100 for room service") |
| **CoreDNS** | Hotel operator ("Let me connect you to room service → room 315") |
| **kube-proxy** | Internal phone wiring (routes the call to the right room) |

You never call a guest's room directly — you call the front desk, and they connect you. Same with Kubernetes Services.
