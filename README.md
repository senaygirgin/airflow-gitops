# Airflow 3.4.0 Installation on OpenShift Using Argo CD

## 1. Document Purpose

This document describes the step-by-step installation of Apache Airflow 3.4.0 on OpenShift using Argo CD in an air-gapped environment.

The deployment uses the following architecture:

| Component | Configuration |
|---|---|
| Airflow | 3.4.0 |
| Airflow Helm Chart | 1.22.0 |
| Deployment | OpenShift + Argo CD |
| Executor | CeleryExecutor |
| Metadata Database | External PostgreSQL |
| Message Broker | External RabbitMQ |
| DAG Deployment | Git-Sync |

**Deployment flow:**

1. Download Helm charts and images into the internal registry.
4. Prepare PostgreSQL, RabbitMQ and OpenShift resources.
5. Create GitOps and DAG repositories.
6. Configure Argo CD RBAC, AppProject and Application.
7. Deploy and validate Airflow.

## 2. Download Helm Charts and Container Images

### 2.1. Version Requirements

| Component | Version |
|---|---|
| Apache Airflow | 3.4.0 |
| Airflow Helm Chart | 1.22.0 |
| Helm | 3.19.0 or later |


> Check the OpenShift Kubernetes version against the Helm Chart requirements before installation. Chart 1.22.0 requires Kubernetes 1.30.13 or later.

### 2.2. Download Airflow Helm Chart

```bash

helm repo add apache-airflow https://airflow.apache.org
helm repo update

helm pull apache-airflow/airflow \
  --version 1.22.0 \
  --destination ./charts
```

Expected file:

```text
charts/airflow-1.22.0.tgz
```


### 2.3. Download Images

Main images:

| Component | Image |
|---|---|
| Airflow components | apache/airflow:3.4.0 |
| PGBounder | apache/airflow:airflow-pgbouncer-2026.04.17-1.23.1 |
| PGBounder Exporter | apache/airflow:airflow-pgbouncer-exporter-2026.04.17-0.18.0 |
| Git-Sync | registry.k8s.io/git-sync/git-sync:v4.4.2 |
| StatsD Exporter | quay.io/prometheus/statsd-exporter:v0.31.0 |
| OTel Connector | otel/opentelemetry-collector-contrib:0.70.0 |

Additional images may be required if optional components enabled.

## 3. PostgreSQL Requirements

PostgreSQL is used as the Airflow metadata database.

Prepare the following information before installation:

| Parameter | Example |
|---|---|
| Host | 10.0.0.140 |
| Port | 5432 |
| Database | airflow_db |
| Username | airflow_user |
| Password | `<POSTGRES_PASSWORD>` |
| Schema | airflow_metadata (If a dedicated schema is required) |


Allow connections from OpenShift worker/node egress addresses in `pg_hba.conf`.

```text
hostssl <airflow_db> <airflow_user> <OCP_EGRESS_CIDR> scram-sha-256
```

Reload PostgreSQL configuration:

```sql
SELECT pg_reload_conf();
```

Test the connection from an OpenShift pod:

```bash
psql -h <host> \
  -p <5432> \
  -U <airflow_user> \
  -d <airflow_db>
```

**Example PostgreSQL Connection String**

```text
postgresql://airflow_user:<URL_ENCODED_PASSWORD>@10.0.0.140:5432/airflow_db
```

## 4. RabbitMQ Requirements

RabbitMQ is used as the Celery message broker.

Prepare the following information:

| Parameter | Example |
|---|---|
| Host | <10.0.0.140> |
| Port | 5672 |
| Username | username |
| Password | `<RABBITMQ_PASSWORD>` |
| Virtual Host | vhost |

** Example RabbitMQ Connection String**

```text
amqp://airflow:<URL_ENCODED_PASSWORD>@10.0.0.140:5672/airflow
```

Test TCP connectivity from OpenShift:

```bash
timeout 5 bash -c '</dev/tcp/<host>/5672' \
  && echo "RabbitMQ connection OK" \
  || echo "RabbitMQ connection FAILED"
```

## 5. Firewall Requirements

The following firewall permissions must be reviewed before installation.

| Source | Destination | Port | Protocol | Purpose |
|---|---|---:|---|---|
| OpenShift nodes / pod egress | PostgreSQL | 5432 | TCP | Metadata database |
| OpenShift nodes / pod egress | RabbitMQ | 5672 | TCP | Celery broker |
| OpenShift nodes / pod egress | Internal Git server | 443 | TCP | Git-Sync |


## 6. OpenShift Preparation

### 6.1. Create Namespaces

```bash
oc new-project airflow
```

### 6.2. Create Image Pull Secret

If the internal registry requires authentication:

```bash
oc create secret docker-registry internal-registry-secret \
  --docker-server=registry.internal.example.com \
  --docker-username='<REGISTRY_USER>' \
  --docker-password='<REGISTRY_PASSWORD>' \
  -n airflow
```

Configure the Airflow Helm Chart to use this secret:

```yaml
registry:
  secretName: internal-registry-secret
```

### 6.3. Create PostgreSQL Secret

The Airflow Helm Chart expects the metadata connection Secret to contain a key named `connection`.

```bash
export POSTGRES_CONN='postgresql://airflow_user:<URL_ENCODED_PASSWORD>@10.0.0.140:5432/airflow_db'

oc create secret generic airflow-metadata-secret \
  --from-literal=connection="${POSTGRES_CONN}" \
  -n airflow
```

### 6.4. Create LDAP Secret

```bash
oc create secret generic airflow-ldap-secret \
  -n airflow \
  --from-literal=bind-user='cn=ldap-bind-user,dc=lab,dc=local' \
  --from-literal=bind-password='eD9NNtKC2ImrJPw9gitNHA=='
```

### 6.5. Create Git Repository Credentials Secret

For a private HTTPS Git repository:

```bash
oc create secret generic airflow-dags-git-secret \
  --from-literal=GIT_SYNC_USERNAME='<GIT_USERNAME>' \
  --from-literal=GITSYNC_USERNAME='<GIT_USERNAME>' \
  --from-literal=GIT_SYNC_PASSWORD='<GIT_ACCESS_TOKEN>' \
  --from-literal=GITSYNC_PASSWORD='<GIT_ACCESS_TOKEN>' \
  -n airflow
```

Use a read-only Git access token.

## 7. Git Repository Structure

Two separate Git repositories are recommended.

### 7.1. GitOps Repository

Example structure:

```text
airflow-gitops/
├── argocd/
│   ├── appproject.yaml
│   └── application.yaml
│
├── environments/
│   ├── nonprod/
│   │   └── values.yaml
│   └── prod/
│       └── values.yaml
│
└── README.md
```

The repository contains:

- Argo CD AppProject definition
- Argo CD Application definition
- Helm values files
- Environment-specific deployment configuration

### 7.2. DAG Repository

Example structure:

```text
airflow-dags/
├── dags/
│   ├── example_dag.py
│   └── sample_workflow.py
│
├── plugins/
│
├── requirements.txt
│
└── README.md
```

The DAG repository is read by Git-Sync. DAG changes are automatically synchronized into Airflow.

## 8. Airflow Helm Values

Create the following file in the GitOps repository:

```text
environments/dev/values.yaml
```

Consider below values;
- images.airflow.repository
- images.airflow.gitSync
- images.airflow.statsd
- images.airflow.otelCollector
- dags.gitSync.repo

Example configuration will be shared separately.

**Important configuration notes:**

- The Airflow image and `airflowVersion` are both explicitly set to 3.4.0.
- PostgreSQL and Redis subcharts are disabled because external services are used.
- The RabbitMQ connection is supplied through `airflow-broker-secret`.
- Git-Sync uses a separate DAG repository.
- Review the final chart values and rendered manifests before synchronization.
- If the internal Git server uses a private CA, configure the Git-Sync container to trust that CA.

## 9. Argo CD RBAC Configuration

Argo CD Application Controller needs permission to manage Airflow resources in the `airflow` namespace.

Create a namespace-scoped RoleBinding.

The following yaml grants the Argo CD application-controller ServiceAccount the required role within the Airflow namespace. Change ServiceAccount name if required:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: argocd-application-controller
  namespace: airflow
rules:
  - apiGroups:
      - ""
    resources:
      - pods
      - pods/exec
      - services
      - endpoints
      - configmaps
      - secrets
      - serviceaccounts
      - persistentvolumeclaims
      - limitranges
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - apps
    resources:
      - deployments
      - statefulsets
      - daemonsets
      - replicasets
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - batch
    resources:
      - jobs
      - cronjobs
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - networking.k8s.io
    resources:
      - ingresses
      - networkpolicies
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - autoscaling
    resources:
      - horizontalpodautoscalers
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - policy
    resources:
      - poddisruptionbudgets
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - networking.k8s.io
    resources:
      - ingresses/status
    verbs:
      - get
      - update
      - patch
  - apiGroups:
      - whereabouts.cni.cncf.io
    resources:
      - overlappingrangeipreservations
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - "*"
    resources:
      - "*"
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - rbac.authorization.k8s.io
    resources:
      - roles
      - rolebindings
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  - apiGroups:
      - rbac.authorization.k8s.io
    resources:
      - roles
    resourceNames:
      - airflow-pod-launcher-role
      - airflow-pod-log-reader-role
    verbs:
      - escalate
      - bind
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-application-controller
  namespace: airflow
subjects:
  - kind: ServiceAccount
    name: eda-argocd-argocd-application-controller
    namespace: eda-gitops
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: argocd-application-controller
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: argocd-bind-airflow-scc
rules:
  - apiGroups:
      - rbac.authorization.k8s.io
    resources:
      - clusterroles
    resourceNames:
      - system:openshift:scc:anyuid
    verbs:
      - bind
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: argocd-bind-airflow-scc
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: argocd-bind-airflow-scc
subjects:
  - kind: ServiceAccount
    name: eda-argocd-argocd-application-controller
    namespace: eda-gitops
```

Verify:

```bash
oc auth can-i create deployments \
  -n airflow \
  --as=system:serviceaccount:eda-gitops:eda-argocd-argocd-application-controller

oc auth can-i create jobs \
  -n airflow \
  --as=system:serviceaccount:eda-gitops:eda-argocd-argocd-application-controller

oc auth can-i create rolebindings \
  -n airflow \
  --as=system:serviceaccount:eda-gitops:eda-argocd-argocd-application-controller
```

Expected result:

```text
yes
```

Check the binding:

```bash
oc get rolebindings -n airflow
```

## 10. Create Argo CD AppProject

Apply below yaml. Edit namespaces and source repos in advance

```text
argocd/appproject.yaml
```

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: airflow-argocd
  namespace: <ns>
spec:
  description: Airflow deployment project

  sourceRepos:
    - https://airflow.apache.org
    - https://git.example.com/platform/airflow-gitops.git

  destinations:
    - namespace: <airflow-ns>
      server: https://kubernetes.default.svc
```

Apply:

```bash
oc apply -f argocd/appproject.yaml
```

Verify:

```bash
oc get appproject airflow-argocd -n <ns>
```

## 11. Create Argo CD Application

Apply below yaml. Edit `valueFiles`, `repoUrl`, `targetRevision` and namespaces in advance.

```text
argocd/application.yaml
```

Example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: airflow
  namespace: <ns>

spec:
  project: airflow-argocd

  sources:
    # Official Airflow Helm Chart
    - repoURL: https://airflow.apache.org
      chart: airflow
      targetRevision: 1.22.0

      helm:
        releaseName: airflow
        valueFiles:
          - $values/environments/lab/values.yaml

    # GitOps repository
    - repoURL: https://git.example.com/platform/airflow-gitops.git
      targetRevision: main
      ref: values

  destination:
    server: https://kubernetes.default.svc
    namespace: airflow

  syncPolicy:
    automated:
      prune: true
      selfHeal: true

    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
```

Apply:

```bash
oc apply -f argocd/application.yaml
```

Check the Application:

```bash
oc get applications -n eda-gitops
```

Check the synchronization status:

```bash
argocd app get airflow
```

If required, trigger synchronization:

```bash
argocd app sync airflow
```


## 12. Deployment Validation

### 12.1. Check Airflow Pods

```bash
oc get all -n airflow
```

Check migration Job & create User Job logs:

```bash
oc logs job/airflow-run-airflow-migrations -n airflow
oc logs job/airflow-create-user -n airflow
```

The migration Job & create user Job must complete successfully.

### 12.3. Check Airflow Configuration

```bash
oc exec -it <AIRFLOW_SCHEDULER_POD> -n airflow -- airflow version
```

Expected:

```text
3.4.0
```

Check the executor:

```bash
oc exec -it <AIRFLOW_SCHEDULER_POD> -n airflow -- \
  airflow config get-value core executor
```

Expected:

```text
CeleryExecutor
```

### 12.5. Check Git-Sync

```bash
oc get pods -n airflow
```

Inspect Git-Sync logs:

```bash
oc logs <DAG_PROCESSOR_POD> \
  -n airflow \
  -c git-sync
```

Verify that DAG files are synchronized and visible in the Airflow UI.

### 12.7. Check Argo CD

```bash
argocd app get airflow
```

Expected:

```text
Sync Status: Synced
Health Status: Healthy
```
### 12.8. Airflow UI

```bash
oc create route edge airflow-ui --hostname=<airflow-ui-url> --service=airflow-api-server --port=api-server -n <airflow-ns>
```

## 14. Official Documentation

- Apache Airflow 3.4.0: https://airflow.apache.org/docs/apache-airflow/3.4.0/
- Airflow Helm Chart: https://airflow.apache.org/docs/helm-chart/stable/
- Helm Chart Parameters: https://airflow.apache.org/docs/helm-chart/stable/parameters-ref.html
- Airflow Git-Sync: https://airflow.apache.org/docs/helm-chart/stable/manage-dag-files.html
