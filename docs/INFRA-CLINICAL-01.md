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

INTEGRATION_PASS.

## Final integration evidence

**Verdict: INTEGRATION_PASS.**

### GitOps and image identity

- Infrastructure PR #18 merged.
- Audited commit: 1a1bddcd98d5943adff52779a4532b964765abbc.
- Integrated revision: abff88546ed0f4d8f75ef20ec46ddbd8d2b5f5d2.
- Clinical source: 19cc427e2b6646971a6055dc5f160fc6b612e3ba.
- Publication workflow: 45971341481, SUCCESS.
- Argo CD Application bootstrapped manually after merge.
- Automatic synchronization: Succeeded.
- Argo CD status: Synced/Healthy.
- Deployment and Service created by Argo CD.
- Declared and executed image:
  ghcr.io/maverick0322/saas-clinical@sha256:72f953c939ce732c7b827d1aa1775f947af56f00deaba76f645102c64bf63866.
- Verified CRI image configuration digest:
  sha256:41d1fec6db85eecac4f05263e313980ff50fcdccc124b70b38615ece99f8654c.

### Deployment and runtime security

- Deployment available: 1/1.
- Observed Pod: saas-clinical-6c4f445f7d-5vlqz.
- Pod Running and Ready.
- Container restarts: 0.
- Effective process UID: 1654.
- Effective Linux capabilities: 0000000000000000.
- NoNewPrivs: 1.
- Seccomp: 2.
- No mounted credentials or ServiceAccount token.
- No host networking, host PID or hostPort.
- No direct public exposure.

### Internal connectivity

- Service type: ClusterIP.
- Observed ClusterIP: 10.43.194.167.
- Observed ready endpoint: 10.42.0.85.
- Service port: TCP 8080.
- DNS: saas-clinical.saas-vital.svc.cluster.local.
- Independent diagnostic Pod verified DNS resolution.
- GET /health/live: HTTP 200, Healthy, process-only.
- GET /health/ready: HTTP 200, Healthy, process-only.
- Both responses identified service saas-clinical.
- Temporary BusyBox diagnostic Pod removed successfully.
- No permanent diagnostic infrastructure introduced.

### Preserved laboratory state

- Platform available 1/1.
- Platform provisioning Worker stopped at 0/0.
- Three PostgreSQL Clusters healthy.
- Three original PVCs preserved and Bound.
- Existing tenant, service roles and databases preserved.
- Original Identity DatabaseRole UID preserved.
- Provisioning operation unchanged.
- InfrastructureInstance and ServiceDatabases CONFIRMED.
- ClinicalPreparation and IdentityPreparation PENDING.
- AttemptCount and LeaseVersion remain 3.
- Tenant remains PENDIENTE_ADMIN.
- All three Argo CD Applications Synced/Healthy.

### Resource observations

- Node: 193m CPU, 2656Mi memory (34%).
- Clinical: 32m CPU, 20Mi memory.
- Platform: 1m CPU, 35Mi memory.

These are point-in-time observations under minimal workload.
No resource profile changes were required.

### Acceptance

All nine acceptance criteria passed.

INFRA-CLINICAL-01 validates the technical deployment baseline,
not clinical functionality or tenant readiness.

No application source changes, database connections, schema
migrations, additional operators or new persistent storage.

LAB-10 remains postponed.
