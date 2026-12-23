# Kubernetes StatefulSet, Headless Service, ConfigMap & Secret Lab

A hands-on DevOps project demonstrating how to run a stateful **PostgreSQL** database on a local `kind` Kubernetes cluster using a **StatefulSet**, **Headless Service**, **ConfigMap**, **Secret**, and dedicated **PersistentVolumeClaims (PVCs)**.

---

## Architecture & Components

Unlike stateless Deployments (which use random pod names and ephemeral storage), a **StatefulSet** guarantees:
1. **Stable, predictable Pod names** (`postgres-0`, `postgres-1`) created in sequential order.
2. **Stable network identities (DNS)** via a **Headless Service** (`clusterIP: None`).
3. **Dedicated persistent storage** for each Pod via `volumeClaimTemplates`.

```text
                    ┌──────────────────────────────────────────┐
                    │         Namespace: mysql-ns              │
                    │                                          │
                    │  ┌──────────────┐      ┌──────────────┐  │
                    │  │  ConfigMap   │      │    Secret    │  │
                    │  │(DB, PGDATA)  │      │(User, Pass)  │  │
                    │  └──────┬───────┘      └──────┬───────┘  │
                    │         └──────────┬──────────┘          │
                    │                    ▼ (envFrom)           │
                    │         ┌─────────────────────┐          │
                    │         │  Headless Service   │          │
                    │         │  (clusterIP: None)  │          │
                    │         └────┬───────────┬────┘          │
                    │              │           │               │
                    │              ▼           ▼               │
                    │      ┌────────────┐ ┌────────────┐       │
                    │      │ postgres-0 │ │ postgres-1 │       │
                    │      └─────┬──────┘ └─────┬──────┘       │
                    │            │              │              │
                    │            ▼              ▼              │
                    │      ┌────────────┐ ┌────────────┐       │
                    │      │   PVC-0    │ │   PVC-1    │       │
                    │      │   (1Gi)    │ │   (1Gi)    │       │
                    │      └────────────┘ └────────────┘       │
                    └──────────────────────────────────────────┘
```

### Component Breakdown
* **ConfigMap (`postgres-config`):** Stores non-sensitive configuration (`POSTGRES_DB`, `PGDATA`).
* **Secret (`postgres-secret`):** Stores sensitive credentials (`POSTGRES_USER`, `POSTGRES_PASSWORD`).
* **Headless Service (`postgres-headless`):** Sets `clusterIP: None` so DNS resolves directly to individual Pod IPs instead of load balancing behind a single virtual IP.
* **StatefulSet (`postgres`):** Manages ordered pod creation/scaling and binds each replica to its own PVC.

---

## Prerequisites

* A running local `kind` cluster
* `kubectl` configured to connect to your cluster

---

## Step-by-Step Setup

### 1. Create the Namespace
```bash
kubectl create namespace mysql-ns
```

### 2. Create ConfigMap & Secret (`config-secret.yaml`)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  namespace: mysql-ns
data:
  POSTGRES_DB: devops_lab
  PGDATA: /var/lib/postgresql/data/pgdata
---
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  namespace: mysql-ns
type: Opaque
stringData:
  POSTGRES_USER: admin
  POSTGRES_PASSWORD: SuperSecretPassword123
```

### 3. Create the Headless Service (`headless-svc.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: mysql-ns
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

### 4. Create the StatefulSet (`statefulset.yaml`)
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: mysql-ns
spec:
  serviceName: postgres-headless
  replicas: 2
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
              name: postgres
          envFrom:
            - configMapRef:
                name: postgres-config
            - secretRef:
                name: postgres-secret
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

### 5. Apply All Manifests & Verify
```bash
kubectl apply -f config-secret.yaml
kubectl apply -f headless-svc.yaml
kubectl apply -f statefulset.yaml

# Watch pods come up in order (postgres-0 first, then postgres-1)
kubectl get pods,svc,pvc,cm,secret -n mysql-ns
```

---

## Verification & Hands-On Tests

### Test 1: Headless Service DNS Resolution
Verify that the Headless Service returns individual Pod IPs and predictable Pod DNS names:
```bash
# Lookup all pod IPs behind the headless service
kubectl run dns-test --rm -it --image=busybox:1.36 -n mysql-ns -- nslookup postgres-headless

# Lookup a specific pod's stable DNS record
kubectl run dns-test --rm -it --image=busybox:1.36 -n mysql-ns -- nslookup postgres-0.postgres-headless.mysql-ns.svc.cluster.local
```

### Test 2: Data Persistence Across Pod Deletion
1. **Insert data into `postgres-0`:**
   ```bash
   kubectl exec -it postgres-0 -n mysql-ns -- psql -U admin -d devops_lab -c "CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT); INSERT INTO users (name) VALUES ('Mustaqueem'), ('DevOps');"
   ```
2. **Delete `postgres-0` to simulate a pod crash:**
   ```bash
   kubectl delete pod postgres-0 -n mysql-ns
   kubectl get pods -n mysql-ns -w
   ```
3. **Verify the data survived on the recreated `postgres-0`:**
   ```bash
   kubectl exec -it postgres-0 -n mysql-ns -- psql -U admin -d devops_lab -c "SELECT * FROM users;"
   ```

### Test 3: Verify Storage Isolation Between Replicas
Querying `postgres-1` confirms it has its own independent PVC and does not share `postgres-0`'s disk:
```bash
kubectl exec -it postgres-1 -n mysql-ns -- psql -U admin -d devops_lab -c "SELECT * FROM users;"
# Expected: ERROR: relation "users" does not exist
```

### Test 4: Verify ConfigMap & Secret Injection
```bash
kubectl describe pod postgres-0 -n mysql-ns | grep -A 5 "Environment Variables from"
```

---

## Key Takeaways & Troubleshooting Notes

* **Namespace Alignment:** `ConfigMap`, `Secret`, `Service`, and `StatefulSet` must all live in the **same namespace** (`mysql-ns`). Applying a Secret to `default` while running the StatefulSet in `mysql-ns` causes container startup failures (`POSTGRES_PASSWORD is not specified`).
* **Avoid Hardcoding Secrets:** While inline `env:` works for quick local testing, always use `ConfigMap` and `Secret` (`envFrom`) in real projects so credentials are never committed to Git.
* **PVC Lifecycle:** Deleting a `StatefulSet` does **not** automatically delete its PVCs (this is a safety feature to prevent accidental data loss).

---

## Cleanup

Delete the resources and manually remove the PVCs (or delete the entire namespace):
```bash
kubectl delete -f statefulset.yaml
kubectl delete -f headless-svc.yaml
kubectl delete -f config-secret.yaml
kubectl delete pvc -l app=postgres -n mysql-ns

# Or simply delete the entire namespace:
# kubectl delete namespace mysql-ns
```