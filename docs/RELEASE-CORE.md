# Platform, Identity y Clinical en el laboratorio

Platform y Clinical tienen variantes integradas bajo `k8s/staged/`. Ambas conservan los nombres de Deployment y Service de sus aplicaciones actuales. Sus rutas base siguen apuntando a sus imágenes anteriores. Identity es una aplicación nueva de sincronización manual en `k8s/argocd/apps/identity.yaml`. Los tres ejecutan las imágenes de GHCR por digest, con UID 1654, raíz de solo lectura, sin capacidades Linux y sin token de Kubernetes.

| Service en `saas-vital` | HTTP para Gateway | HTTPS interno | gRPC TLS |
|---|---:|---:|---:|
| `saas-platform` | 8080 | 8443, BI | 8092, clientes de estado del tenant |
| `saas-identity` | 8080 | 8443, Platform y BI | 8082, preparación y directorio |
| `saas-clinical` | 8080 | 8443, BI | 8093, preparación y acceso clínico |

Los certificados de los tres Services cubren el nombre `saas-<servicio>.saas-vital.svc`. Las llamadas entre servicios conservan CA y SAN. Platform valida el administrador efectivo contra Identity por HTTPS. Clinical llama a Platform, Identity y Agenda por gRPC TLS. Identity consulta Platform para el estado efectivo del tenant.

**Condición de promoción.** Las variantes integradas fijan los digests de Platform y BI que verifican el cambio obligatorio de contraseña del primer SuperAdmin. Conserva esas versiones o posteriores verificadas al sincronizar las variantes y habilitar el bootstrap.

## Recursos que debe suministrar el laboratorio

- `vital-jwt-public` contiene `public.pem` para quienes verifican tokens. `saas-identity-jwt` contiene `private.pem` y `refresh-hmac`, exclusivamente para Identity. Conserva el material de firma y sesión que corresponda al entorno.
- `vital-grpc-ca`, `vital-postgresql-ca` y `vital-smtp-ca` contienen el archivo público `ca.crt` de cada canal de confianza. Cada `saas-<servicio>-tls` contiene su propio `tls.crt` y `tls.key`.
- `saas-platform-catalog` aporta `connection-string` con el destino privado del catálogo, `SSL Mode=VerifyFull` y `Root Certificate=/etc/saas/postgresql-ca/ca.crt`. La API usa la cadena tal como se suministra. Verifica su política TLS y su host antes de habilitar el despliegue integrado.
- `saas-identity-global` aporta `connection-string` de la base global privada de Identity. La cadena declara `SSL Mode=VerifyFull` y omite `Root Certificate`, ya que Identity fija esa ruta desde el directorio de confianza. Identity ejecuta sus migraciones globales al arrancar. Conserva los datos, coordina la ventana y revisa respaldo y compatibilidad antes del primer arranque.
- La política de PostgreSQL de sistema selecciona Pods etiquetados por CNPG en namespaces identificados con `vital.saas/system-postgresql: "true"`. Verifica los destinos privados autorizados y revisa el ámbito de esa etiqueta antes de agregarla. Clinical e Identity acceden a las bases de tenant por 5432 en `saas-tenant-databases`.
- `identity-connections`, `clinical-connections` y `clinical-keys` se montan de solo lectura. Concilia sus nombres con los objetos históricos y las referencias del Worker para preservar las conexiones y claves originales. El código de Clinical conserva la validación de destino, TLS y las políticas de la clave por tenant.
- `saas-identity-smtp` aporta `host` y `from-address`. `saas-identity-smtp-auth` aporta `username` y `password`. Se espera un relay privado STARTTLS en el puerto 587, seleccionado por la etiqueta de Pod `app.kubernetes.io/name: saas-smtp`. El relay, su certificado y la entrega al buzón sintético requieren validación del bloque operativo.
- Para una base global nueva, el ConfigMap opcional `saas-identity-bootstrap` aporta `enabled` y `email` y el Secret del mismo nombre aporta el archivo `password`. Conserva el bootstrap deshabilitado en un entorno ya inicializado. Para un entorno nuevo habilítalo únicamente durante la creación inicial, completa el cambio obligatorio y retira el material temporal al cerrar el paso.

| Secret de gRPC | Entradas de este grupo |
|---|---|
| `saas-platform-grpc-keys` | `from-identity`, `from-clinical`, `from-agenda`, `from-billing`, `from-documents`, `from-prescription` |
| `saas-identity-grpc-keys` | `from-platform-worker` para preparación. `from-clinical`, `from-agenda`, `from-billing`, `from-prescription` para directorio. `to-platform` para estado del tenant |
| `saas-clinical-grpc-keys` | `from-platform-worker`, `from-agenda`, `from-billing`, `from-documents`, `from-prescription` y las salidas `to-platform`, `to-identity`, `to-agenda` |

Empareja la credencial de salida con la credencial de entrada del mismo canal. Las entradas de preparación del Worker de Identity y Clinical son independientes de las de directorio, autorización y catálogo. La política de red espera que el Worker tenga la etiqueta `app.kubernetes.io/name: saas-platform-worker` en `saas-vital`. Prescription dispone de credenciales y permisos de red propios para los tres proveedores.

Platform exige que cada credencial de su listener de estado de tenant se codifique en 43 caracteres base64url, sin padding ni espacios, a partir de 32 bytes aleatorios. Usa una generación independiente por consumidor.

## Secuencia operativa

1. Verifica los catálogos, sus respaldos y las conexiones existentes sin imprimir valores. El API de Platform consume un catálogo ya migrado. Completa la migración incremental compatible antes de sustituir la API. Conserva el Worker histórico detenido durante el cambio.
2. Prepara previamente CA, certificados, distribución y SMTP. Sincroniza Identity y las variantes de Platform y Clinical en la ventana autorizada, repuntando las Applications existentes a sus respectivas rutas de integración. Valida salud, DNS, TLS de bases y canales, autenticación y SMTP sintético. Confirma que las políticas de red se cumplen en el CNI real.
3. Completa la variante de BI cuando respondan sus seis fuentes HTTPS. Mantén el Worker coordinado detenido hasta acreditar catálogo, seis preparaciones, RBAC, admisión, respaldo clínico y la autorización del bloque operativo.

~~~powershell
kubectl kustomize saas-infra/k8s/staged/platform-integrated
kubectl kustomize saas-infra/k8s/staged/clinical-integrated
~~~
