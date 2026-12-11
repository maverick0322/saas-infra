# Agenda, Billing, Documents y Prescription en el laboratorio

Los cuatro servicios se preparan como aplicaciones de sincronización manual en Argo CD. Las imágenes provienen de GHCR y están fijadas por digest. Cada Pod usa UID 1654, raíz de solo lectura, todas las capacidades retiradas y ningún token de Kubernetes.

| Service en `saas-vital` | API privada para Gateway | HTTPS para BI | gRPC TLS | Secret de conexiones |
|---|---:|---:|---:|---|
| `saas-agenda` | 8080 | 8443 | 8094, Worker y Clinical | `agenda-connections` |
| `saas-billing` | 8080 | 8443 | 8095, Worker | `billing-connections` |
| `saas-documents` | 8080 | 8443 | 8096, Worker | `documents-connections` |
| `saas-prescription` | 8080 | Fuera del conjunto de BI | 8097, Worker | `prescription-connections` |

Los proveedores de métricas sirven HTTPS en 8443 con el certificado del Service. Las políticas de red limitan el acceso a cada puerto por consumidor. Billing y Agenda consultan el directorio de Identity por gRPC. Prescription consulta su autoridad profesional por la misma frontera, con una credencial propia. Los cuatro consultan Platform y Clinical. Documents conserva los PDF en su PostgreSQL privado junto a sus metadatos.

## Material que se prepara antes de sincronizar

| Recurso en `saas-vital` | Contenido requerido |
|---|---|
| `vital-jwt-public`, ConfigMap | `public.pem` de Identity, exclusivamente la clave pública RS256 |
| `vital-grpc-ca`, ConfigMap | `ca.crt` de la CA que valida los canales gRPC y los certificados de los agregados HTTPS |
| `vital-postgresql-ca`, ConfigMap | `ca.crt` de PostgreSQL. Las conexiones privadas usan `VerifyFull` y el nombre del Service de CNPG validado en su certificado |
| `saas-<servicio>-tls`, Secret | `tls.crt` y `tls.key` del servicio correspondiente. El SAN debe cubrir `saas-<servicio>.saas-vital.svc` |
| `saas-<servicio>-grpc-keys`, Secret | Un archivo por relación. Los nombres quedan detallados debajo |
| `<servicio>-connections`, Secret | Objeto Opaque previo. Platform agrega una entrada `<tenant-id>.connection` por tenant según el contrato de distribución |

Los cuatro Secrets gRPC tienen `from-platform-worker`, `to-platform` y `to-clinical`. Agenda, Billing y Prescription tienen además `to-identity`. Agenda recibe `from-clinical` para la consulta factual de citas. Cada archivo se coordina únicamente con el extremo de su relación. Las credenciales de preparación del Worker, de autorización y de directorio son distintas.

El cambio de conexiones se inicializa con `k8s/bootstrap/provider-distribution-secrets.yaml`. Contiene los nombres y etiquetas que Platform verifica. Durante la integración autorizada, revisa los objetos existentes y crea solo los que falten. El Worker pasa a escribir sus entradas. El archivo queda fuera de las aplicaciones Argo CD para preservar los datos ya distribuidos.

## Coordinación con Platform, Clinical, Identity y BI

- El Worker coordinado debe usar la etiqueta de Pod `app.kubernetes.io/name: saas-platform-worker` en `saas-vital`. El manifiesto histórico del laboratorio conserva su namespace, etiquetas y escala.
- En Platform, configurar `CloudNativePg__ServiceDatabases__PreparationProviders__<servicio>__GrpcAddress` como `https://saas-<servicio>.saas-vital.svc:<puerto-gRPC>`. Configurar la CA, el archivo de credencial del par y el `DistributionSecret` de la tabla. Los nombres de las claves de preparación se obtienen del contrato de Platform.
- Actualizar los Services internos de Platform, Identity y Clinical para exponer sus puertos gRPC previstos. Sus certificados deben cubrir los FQDN declarados en los workloads. Clinical consulta Agenda en `https://saas-agenda.saas-vital.svc:8094`.
- La variante `k8s/staged/bi-integrated` fija el digest de BI, habilita los dashboards y configura seis URLs HTTPS con `Providers__<Proveedor>__BaseUrl`. Comparte la clave pública de Identity y confía en la CA interna mediante `SSL_CERT_FILE`. Su NetworkPolicy admite llamadas de Gateway y restringe la salida a los seis proveedores en 8443 y DNS. Los agregados conservan JWT y las rutas del Gateway siguen excluyéndolos.
- Crear y verificar los seis destinos por tenant sigue siendo requisito para habilitar el Worker y activar clínicas. Este grupo puede prepararse en forma independiente. La disponibilidad de procesos o de los Secrets vacíos no acredita un tenant listo.

La aplicación existente de BI conserva su configuración base y su ruta actual. Cuando los seis proveedores respondan por HTTPS, actualiza la ruta de esa misma Application a `k8s/staged/bi-integrated` en la ventana autorizada de GitOps. Conserva el mismo Deployment y Service. Revisa la diferencia declarativa antes de sincronizar y verifica ambos dashboards con los proveedores efectivos.

~~~powershell
kubectl kustomize saas-infra/k8s/apps/bi
kubectl kustomize saas-infra/k8s/staged/bi-integrated
~~~

## Verificación después de sincronizar

Verifica digests, salud, DNS, validación de CA y SAN para HTTPS y gRPC, y que cada puerto solo reciba sus consumidores declarados. Antes de activar el Worker coordinado, confirma la configuración de los seis proveedores, el respaldo de la clave clínica y el estado del catálogo. Después ejecuta una operación sintética, coteja la evidencia durable y prueba los recorridos que usan estos servicios desde Vital. Preserva las conexiones previas y los objetos persistentes al revertir digests.
