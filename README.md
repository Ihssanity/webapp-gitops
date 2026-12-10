# webapp-gitops

GitOps deployment repository for the MLOps MENA Kubernetes Mastery Course — Task 5: Probes, Rolling Updates, PodDisruptionBudget & Argo CD.

## Overview

Argo CD manages the FastAPI guestbook and replicated MySQL stack using a Helm chart and environment-specific values. The `main` branch is the source of truth for the development environment, with automated synchronization, pruning and self-healing enabled.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`charts/webapp-stack/`](charts/webapp-stack/) | Helm chart for the application, database, storage, networking and disruption budget |
| [`environments/dev/values.yaml`](environments/dev/values.yaml) | Development image version and readiness endpoint |
| [`argocd/application.yaml`](argocd/application.yaml) | Argo CD Application definition |

## Deployment configuration

| Component | Configuration |
| --- | --- |
| Application | `webapp-api:task5`, 2 replicas |
| MySQL writer | `webapp-mysql:task3`, 1 replica |
| MySQL readers | `webapp-mysql:task3`, 2 replicas |
| Namespace | `webapp-stack` |
| Storage | 2 GiB PV/PVC, `Retain`, node-local hostPath on `mlops-task3-m02` |
| Networking | NGINX Ingress, Calico NetworkPolicy, separate read/write Services |
| Argo CD | Application `webapp`, branch `main`, automated sync, prune and self-heal |

### Availability controls

| Setting | Value |
| --- | --- |
| Startup probe | `/health`, every 2 seconds |
| Liveness probe | `/health`, every 10 seconds |
| Readiness probe | `/ready`, every 5 seconds |
| Rolling update | `maxSurge: 1`, `maxUnavailable: 0` |
| Graceful shutdown | `preStop: sleep 5`, 30-second termination grace period |
| PodDisruptionBudget | `minAvailable: 1` for `webapp-api` |

The readiness endpoint checks database connectivity before the application receives traffic. The original `task3` release used `/health` for readiness; the `task5` release introduced `/ready`.

## Release history and validation

| Git revision | Outcome |
| --- | --- |
| [`4f03763`](https://github.com/Ihssanity/webapp-gitops/commit/4f0376309d381f8345a4256ee99a1fb33818006f) | Initial Task 5 release; worker resource contention interrupted the availability test |
| [`d5596d4`](https://github.com/Ihssanity/webapp-gitops/commit/d5596d4383646b4f0d4d1f2100aa2005e95695dc) | Git revert restored `task3` and its original readiness endpoint |
| [`7cc97a4`](https://github.com/Ihssanity/webapp-gitops/commit/7cc97a443dc5d0c45c43677843f492257e8ba4d7) | Task 5 released again after worker resource limits were increased |

The successful release attempt recorded **205 successful requests and zero failed requests**. Argo CD self-healing restored the application from three manually configured replicas to the two declared in Git. The node-drain demonstration and final health verification are documented in the companion course repository under `Task-5/README.md`, together with assessment screenshots.

## Credentials and deployment scope

The existing `mysql-secret` is managed outside Git in the `webapp-stack` namespace. The chart references its keys without storing database credentials in repository values. The database image, node-local storage and original writer data were retained during the migration from Helm to Argo CD.

This configuration targets a local three-node Minikube environment with preloaded application and MySQL images. The PDB protects API replicas during voluntary disruptions; it does not provide database failover if the storage worker becomes unavailable.
