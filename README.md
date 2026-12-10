# webapp-gitops

Argo CD source of truth for the MLOps MENA Task 5 guestbook stack.

- `charts/webapp-stack`: Task 3 Helm chart with probes, rolling update, preStop and PodDisruptionBudget.
- `environments/dev/values.yaml`: deployment version and readiness endpoint.
- `argocd/application.yaml`: Argo CD Application with automated sync, prune and self-heal.

The initial version is `task3` with `/health` readiness. A Git commit changing the environment values to `task5` and `/ready` releases the new application. Use a Git revert commit to roll back.

Before applying the Application, replace `YOUR_GITHUB_USERNAME` in `argocd/application.yaml` with your GitHub username.

**Credentials:** `mysql-secret` is created out-of-band in the `webapp-stack` namespace from the previously deployed Task 3 database Secret. The public GitOps chart does not publish actual passwords, keys or token material. The MySQL image remains `webapp-mysql:task3`.

See the `Task-5/README.md` in the companion `Kubernetes-Course-Tasks` repository for the Windows/Minikube walkthrough and evidence requirements.
