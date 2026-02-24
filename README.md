# HashiCorp Vault Setup with Kubernetes and Vault Secrets Operator

A complete guide to setting up HashiCorp Vault on Kubernetes (Minikube) with the Vault Secrets Operator for dynamic secret injection into pods.

## Prerequisites

- Minikube running
- kubectl configured
- Helm 3 installed

## Step 1: Create Helm Values File

Create `vault-prod-values.yaml`:

```yaml
# =============================================================
# HashiCorp Vault — Helm Chart values.yaml
# PoC: Raft Integrated Storage + Snapshot Agent Sidecar
# =============================================================
# Chart: https://github.com/hashicorp/vault-helm
# Snapshot Agent Image: argelbargel/vault-raft-snapshot-agent
# =============================================================

global:
  enabled: true

# -------------------------------------------------------------
# Injector — not needed for this PoC
# -------------------------------------------------------------
injector:
  enabled: false

# -------------------------------------------------------------
# Vault Server
# -------------------------------------------------------------
server:
  # Single replica is fine for a local PoC
  replicas: 1
  affinity: null

  # Resource limits (keep it light for Minikube)
  resources:
    requests:
      memory: 256Mi
      cpu: 250m
    limits:
      memory: 512Mi
      cpu: 500m

  # ----------------------------------------------------------
  # Raft Integrated Storage
  # ----------------------------------------------------------
  ha:
    enabled: true
    replicas: 1

    raft:
      enabled: true
      setNodeId: true

      config: |
        ui = true

        listener "tcp" {
          tls_disable = 1
          address     = "[::]:8200"
          cluster_address = "[::]:8201"
        }

        storage "raft" {
          path    = "/vault/data"
          node_id = "vault-0"
        }

        service_registration "kubernetes" {}

  # ----------------------------------------------------------
  # Persistent Volume for Raft data
  # ----------------------------------------------------------
  dataStorage:
    enabled: true
    size: 10Gi
    storageClass: null # use cluster default (standard on Minikube)
    accessMode: ReadWriteOnce

  # ----------------------------------------------------------
  # Service Account (needed for Kubernetes auth later)
  # ----------------------------------------------------------
  serviceAccount:
    create: true
    name: "vault"

# -------------------------------------------------------------
# UI — enable the built-in web UI
# -------------------------------------------------------------
ui:
  enabled: true
  serviceType: NodePort
```

## Step 2: Install Vault

```bash
# Add HashiCorp Helm repository
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

# Create namespace
kubectl create namespace vault

# Install Vault
helm install vault hashicorp/vault -f vault-prod-values.yaml -n vault

# Wait for pod to be running
kubectl get pods -n vault -w
```

## Step 3: Initialize and Unseal Vault

### Initialize Vault

```bash
kubectl exec -n vault vault-0 -- vault operator init
```

**Save the output!** You'll receive:

- 5 unseal keys
- 1 root token

Example output:

```
Unseal Key 1:
Unseal Key 2:
Unseal Key 3:
Unseal Key 4:
Unseal Key 5:
```

# initial Root Token:

### Unseal Vault (Use any 3 of 5 keys)

```bash
kubectl exec -n vault vault-0 -- vault operator unseal <unseal-key-1>
kubectl exec -n vault vault-0 -- vault operator unseal <unseal-key-2>
kubectl exec -n vault vault-0 -- vault operator unseal <unseal-key-3>
```

### Login to Vault

```bash
kubectl exec -n vault vault-0 -- vault login <root-token>
```

## Step 4: Install Vault Secrets Operator (VSO)

```bash
# Install Vault Secrets Operator
helm install vault-secrets-operator hashicorp/vault-secrets-operator \
  --namespace vault-secrets-operator-system \
  --create-namespace

# Wait for operator to be ready
kubectl get pods -n vault-secrets-operator-system -w
```

## Step 5: Enable and Configure Kubernetes Auth

### Enable Kubernetes Auth Method

```bash
kubectl exec -n vault vault-0 -- vault auth enable kubernetes
```

### Configure Kubernetes Auth (Basic)

```bash
kubectl exec -n vault vault-0 -- vault write auth/kubernetes/config \
  kubernetes_host="https://$KUBERNETES_PORT_443_TCP_ADDR:443"
```

### Configure Kubernetes Auth (With Service Account - Recommended)

```bash
kubectl exec -n vault vault-0 -- sh -c '
SA_JWT_TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
SA_CA_CRT=$(cat /var/run/secrets/kubernetes.io/serviceaccount/ca.crt)

vault write auth/kubernetes/config \
  token_reviewer_jwt="$SA_JWT_TOKEN" \
  kubernetes_host="https://kubernetes.default.svc:443" \
  kubernetes_ca_cert="$SA_CA_CRT" \
  disable_local_ca_jwt=false
'
```

## Step 6: Create Secrets in Vault

### Option A: Using UI (Recommended for beginners)

```bash
# Port forward to access UI
kubectl port-forward -n vault service/vault 8200:8200
```

1. Open http://localhost:8200 in your browser
2. Login with your root token
3. Enable a new secrets engine:
   - Click "Enable new engine"
   - Select "KV" (Key-Value)
   - Set path to `secrets`
   - Click "Enable Engine"
4. Create a secret:
   - Navigate to the `secrets` engine
   - Click "Create secret"
   - Path: `rakib`
   - Add secret data:
     - Key: `USER_NAME`, Value: ``
     - Key: `PASSWORD`, Value: ``
   - Click "Save"

### Option B: Using CLI

```bash
# Enable KV secrets engine
kubectl exec -n vault vault-0 -- vault secrets enable -path=secrets kv-v2

# Create a secret
kubectl exec -n vault vault-0 -- vault kv put secrets/rakib \
  USER_NAME=rakib \
  PASSWORD=12345
```

### Verify Secret

```bash
kubectl exec -n vault vault-0 -- vault kv get secrets/rakib
```

## Step 7: Create Vault Policy

```bash
kubectl exec -n vault vault-0 -- sh -c 'vault policy write nginx-policy - <<EOF
path "secrets/data/rakib" {
  capabilities = ["read"]
}
EOF'
```

## Step 8: Create Kubernetes Auth Role

```bash
kubectl exec -n vault vault-0 -- vault write auth/kubernetes/role/nginx \
  bound_service_account_names=nginx-sa \
  bound_service_account_namespaces=default \
  policies=nginx-policy \
  ttl=24h
```

## Step 9: Create Kubernetes Resources for VSO

### Create Service Account

```bash
kubectl create serviceaccount nginx-sa -n default
```

### Create VaultConnection

```bash
cat <<EOF | kubectl apply -f -
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultConnection
metadata:
  name: vault-connection
  namespace: default
spec:
  address: http://vault.vault.svc.cluster.local:8200
EOF
```

### Create VaultAuth

```bash
cat <<EOF | kubectl apply -f -
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultAuth
metadata:
  name: vault-auth
  namespace: default
spec:
  vaultConnectionRef: vault-connection
  method: kubernetes
  mount: kubernetes
  kubernetes:
    role: nginx
    serviceAccount: nginx-sa
EOF
```

### Create VaultStaticSecret

```bash
cat <<EOF | kubectl apply -f -
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultStaticSecret
metadata:
  name: nginx-vault-secret
  namespace: default
spec:
  vaultAuthRef: vault-auth
  mount: secrets
  type: kv-v2
  path: rakib
  refreshAfter: 30s
  destination:
    create: true
    name: nginx-secret
EOF
```

### Verify Kubernetes Secret Creation

```bash
# Check if secret was created
kubectl get secret nginx-secret -n default

# View secret content (base64 decoded)
kubectl get secret nginx-secret -n default -o jsonpath='{.data.USER_NAME}' | base64 -d
kubectl get secret nginx-secret -n default -o jsonpath='{.data.PASSWORD}' | base64 -d
```

## Step 10: Deploy Nginx with Vault Secrets

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      serviceAccountName: nginx-sa
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        env:
        - name: USER_NAME
          valueFrom:
            secretKeyRef:
              name: nginx-secret
              key: USER_NAME
        - name: PASSWORD
          valueFrom:
            secretKeyRef:
              name: nginx-secret
              key: PASSWORD
        volumeMounts:
        - name: secret-volume
          mountPath: /etc/nginx/secrets
          readOnly: true
      volumes:
      - name: secret-volume
        secret:
          secretName: nginx-secret
EOF
```

## Step 11: Verify Secrets in Pod

```bash
# Wait for nginx pod to be running
kubectl get pods -n default

# Get the pod name
NGINX_POD=$(kubectl get pods -n default -l app=nginx -o jsonpath='{.items[0].metadata.name}')

# Verify environment variables
kubectl exec -it $NGINX_POD -n default -- env | grep -E "USER_NAME|PASSWORD"

# Verify mounted secrets
kubectl exec -it $NGINX_POD -n default -- ls -la /etc/nginx/secrets/
kubectl exec -it $NGINX_POD -n default -- cat /etc/nginx/secrets/USER_NAME
kubectl exec -it $NGINX_POD -n default -- cat /etc/nginx/secrets/PASSWORD
```

Expected output:

```
USER_NAME=
PASSWORD=
```

## Troubleshooting

### If Kubernetes Secret Not Created

Check VaultStaticSecret status:

```bash
kubectl describe vaultstaticsecret nginx-vault-secret -n default
```

Check operator logs:

```bash
kubectl logs -n vault-secrets-operator-system deployment/vault-secrets-operator-controller-manager --tail=50
```

### Common Issues

**Permission Denied Error:**

- Reconfigure Kubernetes auth with service account token (Step 5)

**Secret Not Syncing:**

- Check VaultAuth and VaultConnection resources
- Verify policy allows reading the secret path
- Check operator logs for detailed errors

**Pod Can't Access Secrets:**

- Verify service account name matches in deployment and VaultAuth
- Check if nginx-secret exists: `kubectl get secret nginx-secret -n default`

## Recovery: Generate New Root Token

If you lose your root token:

```bash
# Start root token generation
kubectl exec -n vault vault-0 -- vault operator generate-root -init

# Save the Nonce and OTP from output

# Provide 3 unseal keys
kubectl exec -it vault-0 -n vault -- vault operator generate-root -nonce=<nonce>
# Enter unseal key when prompted (repeat 3 times)

# Decode the encoded token
kubectl exec -n vault vault-0 -- vault operator generate-root \
  -decode=<encoded-token> \
  -otp=<otp>
```

## Cleanup

```bash
# Delete nginx deployment
kubectl delete deployment nginx -n default

# Delete Vault resources
kubectl delete vaultstaticsecret nginx-vault-secret -n default
kubectl delete vaultauth vault-auth -n default
kubectl delete vaultconnection vault-connection -n default
kubectl delete serviceaccount nginx-sa -n default
kubectl delete secret nginx-secret -n default

# Uninstall Vault Secrets Operator
helm uninstall vault-secrets-operator -n vault-secrets-operator-system
kubectl delete namespace vault-secrets-operator-system

# Uninstall Vault
helm uninstall vault -n vault
kubectl delete namespace vault
```

## References

- [Vault Helm Chart](https://github.com/hashicorp/vault-helm)
- [Vault Secrets Operator Documentation](https://developer.hashicorp.com/vault/docs/platform/k8s/vso)
- [Vault Kubernetes Auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes)
