# INFRA-BI-01 — Despliegue GitOps de `saas-business-intelligence`

Manifiestos K3s y ArgoCD para el microservicio stateless `saas-business-intelligence` en el namespace `saas-vital`.

## Artefactos incluidos

- `k8s/apps/bi/deployment.yaml`: Deployment endurecido (`runAsNonRoot: true`, `runAsUser: 1654`, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, `automountServiceAccountToken: false`), sondas `/health/live` y `/health/ready` en el puerto `8080`.
- `k8s/apps/bi/service.yaml`: Service `ClusterIP` en `saas-vital:8080`.
- `k8s/argocd/apps/bi.yaml`: Aplicación ArgoCD (`targetRevision: main`, `path: k8s/apps/bi`, `automated.enabled: true`, `prune: false`, `selfHeal: false`).

## Postura por defecto y habilitación en runtime

1. **Imagen GHCR:** Antes de sincronizar en el clúster, fijar `image:` en `k8s/apps/bi/deployment.yaml` al digest inmutable `@sha256:<digest>` publicado por CI en `ghcr.io/maverick0322/saas-business-intelligence`.
2. **Modo fail-closed por defecto:** El manifiesto base fija `BiApi__Enabled=false` para permitir despliegue y validación de salud de proceso sin exponer endpoints BI sin configuración criptográfica.
3. **Para habilitar `BiApi__Enabled=true` en ambiente integrado:**
   - Montar la clave pública RSA de `saas-identity` (`Jwt__PublicKeyPemPath` o `Jwt__PublicKeyPem`).
   - Configurar los 6 orígenes HTTPS obligatorios de proveedores:
     - `Providers__IdentityBaseUrl`
     - `Providers__PlatformBaseUrl`
     - `Providers__AgendaBaseUrl`
     - `Providers__DocumentsBaseUrl`
     - `Providers__ClinicalBaseUrl`
     - `Providers__BillingBaseUrl`
   - En `saas-gateway`, configurar `Gateway__Upstreams__bi=http://saas-business-intelligence.saas-vital.svc.cluster.local:8080`.
