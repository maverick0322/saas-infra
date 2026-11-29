# INFRA-CLINICAL-01

## Objective

Deploy the initial Clinical technical baseline into the existing
K3s laboratory using declarative manifests and Argo CD.

## References

- Clinical repository: maverick0322/saas-clinical.
- Main: 19cc427e2b6646971a6055dc5f160fc6b612e3ba.
- Develop: b9bcc4521c6931071715cc596e6aa416356a142a.
- Publication workflow: 45971341481.
- Infrastructure baseline: 0166fc8b8550ce36b537a70ebd8a06b119d3181f.
- GHCR image:
  ghcr.io/maverick0322/saas-clinical@sha256:72f953c939ce732c7b827d1aa1775f947af56f00deaba76f645102c64bf63866.
- Observed CRI image ID:
  sha256:41d1fec6db85eecac4f05263e313980ff50fcdccc124b70b38615ece99f8654c.

## Design

- Existing namespace: saas-vital.
- Deployment: saas-clinical, one replica.
- Service: ClusterIP, TCP 8080.
- Immutable image digest, imagePullPolicy Always.
- CPU requests/limits: 50m/500m.
- Memory requests/limits: 128Mi/256Mi.
- Liveness: /health/live.
- Readiness: /health/ready.
- Non-root UID 1654.
- RuntimeDefault seccomp.
- No privilege escalation; drop all Linux capabilities.
- ServiceAccount token automount disabled.
- No database connections, credentials or persistent volumes.
- No Ingress, NodePort or LoadBalancer.

## GitOps

- Application: argocd/saas-clinical.
- Source: saas-infra, main, k8s/apps/clinical.
- Destination: existing saas-vital namespace.
- Auto-Sync enabled.
- Prune and selfHeal disabled.
- Application bootstrap performed manually after merge.
- Deployment and Service created exclusively by Argo CD.

## Preflight evidence

- Clinical publication workflow verified successfully.
- Anonymous image pull by digest succeeded in K3s.
- Node saas-k3s-server Ready, amd64.
- CPU: 360m (1%).
- Kubernetes memory: 2037Mi (26%).
- Linux available memory: 4.0Gi; swap used: 0B.
- Platform available 1/1.
- Existing Argo CD Applications Synced/Healthy.
- No existing Clinical resource collisions.
- PLAT-05B tenant, operation, Cluster, PVC and databases preserved.
- Platform provisioning Worker stopped at 0/0.

## Acceptance criteria

1. Immutable GHCR image pull.
2. Deployment available and Pod Ready.
3. Internal ClusterIP Service and ready EndpointSlice.
4. DNS and HTTP 200 health endpoints from another Pod.
5. Effective non-root UID 1654.
6. Argo CD Synced/Healthy.
7. Git revision, declared image and runtime identity correlation.
8. PLAT-05B state preserved.
9. No public exposure or mounted credentials.

## Scope limitations

Health checks represent process-only readiness.

This increment does not validate clinical workflows, authentication,
database connectivity, tenant clinical readiness or multi-tenant
authorization.

Resource settings are initial laboratory values, not load-tested
capacity guarantees.

No additional operators or Helm charts are introduced.
LAB-10 remains postponed.

## Status

PREFLIGHT_PASS.
Integration results pending.
