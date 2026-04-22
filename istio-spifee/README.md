
## Complete Apply Order

Order matters — namespace and Istio policies before app resources:

```bash
# 1. Namespace first — must exist before anything else
kubectl apply -f namespace.yaml

# 2. ServiceAccounts
kubectl apply -f app/serviceaccount.yaml
kubectl apply -f client/serviceaccount.yaml

# 3. App
kubectl apply -f app/deployment.yaml
kubectl apply -f app/service.yaml

# 4. Client
kubectl apply -f client/deployment.yaml

# 5. Istio policies last — mesh must see the pods first
kubectl apply -f istio/peerauthentication.yaml
kubectl apply -f istio/gateway.yaml
kubectl apply -f istio/virtualservice.yaml
kubectl apply -f istio/authorizationpolicy.yaml
```

---

## Verify It Works

**Step 1 — Check sidecars were injected:**
```bash
kubectl get pods -n grade-demo
# You should see 2/2 READY for each pod — app container + Envoy sidecar
```

**Step 2 — Test allowed request (should succeed):**
```bash
kubectl exec -n grade-demo deployment/grade-client -- \
  curl -s http://grade-app-service/grades
# Expected: 200 response from your API
```

**Step 3 — Prove denial works (the important test):**
```bash
# Run a pod WITHOUT grade-client-sa
kubectl run unauthorized \
  --image=curlimages/curl:8.5.0 \
  --namespace=grade-demo \
  --rm -it \
  --restart=Never \
  -- curl -s http://grade-app-service/grades
# Expected: RBAC: access denied
```

This is the test that proves your `AuthorizationPolicy` is actually enforcing identity — not just routing traffic.

---

## What You Replaced — Side by Side

| Original | Istio |
|---|---|
| kube-rbac-proxy sidecar | Envoy sidecar (automatic) |
| `grade-service-proxy` SA + ClusterRole | Gone entirely |
| TokenReview + SubjectAccessReview | mTLS certificate identity |
| Manual token in Secret | Automatic SPIFFE cert |
| `cluster-admin` binding | Scoped AuthorizationPolicy |
| NodePort:31000 | Gateway + VirtualService |
| TLS via proxy | mTLS via Envoy mesh |

---
