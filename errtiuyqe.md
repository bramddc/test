# Traefik Installation on Kubernetes

## 1. Add Traefik Helm Repository

```bash
helm repo add traefik https://helm.traefik.io/traefik
helm repo update
```

---

## 2. Install Traefik

```bash
helm install traefik traefik/traefik --namespace traefik --create-namespace
```

---

## 3. Configure Traefik as LoadBalancer

### Get default values.yaml

```bash
helm show values traefik/traefik > traefik-values.yaml
```

### Edit traefik-values.yaml

```yaml
service:
  enabled: true
  type: LoadBalancer
  annotations: {}
  externalTrafficPolicy: Local
```

### Apply configuration

```bash
helm upgrade traefik traefik/traefik --namespace traefik -f traefik-values.yaml
```

---

## 4. Verification

### Check Traefik pods

```bash
kubectl get pods -n traefik
```

### Check Traefik service and external IP

```bash
kubectl get svc -n traefik
```

---

## Quick Install (One Command)

```bash
helm install traefik traefik/traefik \
  --namespace traefik \
  --create-namespace \
  --set service.type=LoadBalancer
```
