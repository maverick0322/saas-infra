# Ensayo integrado en un nodo

El ensayo se ejecuta sobre el servidor K3s existente. Usa solo datos sintéticos y conserva volúmenes, catálogos y operaciones del laboratorio. La prueba con el Surface puede realizarse después con el playbook del agente.

## Inventario reproducible

Desde la raíz del workspace, renderiza la composición local.

~~~powershell
kubectl kustomize saas-infra/k8s/staged/single-node
~~~

El render contiene los diez Deployments de aplicación, el Worker con cero réplicas, el buzón sintético, once Services ClusterIP, el ConfigMap del Caddy de demostración y las políticas de red. Este agregado sirve para revisión del conjunto. La sincronización operativa se realiza por aplicación para preservar la propiedad de los recursos y respetar las dependencias.

## Entrada local HTTPS

La variante `k8s/staged/vital-single-node` conserva el Service privado de Vital y añade TLS en 8443 al Caddy ya empaquetado. Los probes conservan HTTP en 8080. Prepara el Secret `vital-single-node-tls` con un certificado de servidor con SAN `DNS:localhost`, cadena verificable y clave privada. La CA de demostración se suministra al equipo de prueba por separado. La configuración no añade Ingress, NodePort ni LoadBalancer.

Una vez sincronizado Vital con esa ruta, abre únicamente el loopback de la estación desde la que harás la demostración.

~~~sh
kubectl --context "$VITAL_LAB_CONTEXT" -n saas-vital port-forward --address 127.0.0.1 svc/vital 8443:8443
curl --cacert "$VITAL_DEMO_CA" https://localhost:8443/login --fail --silent --show-error
~~~

Abre `https://localhost:8443/login` desde un navegador que confíe en la CA de demostración. Verifica el certificado y conserva la validación del nombre. El reenvío a Gateway y la exclusión de agregados internos permanecen detrás de Vital.

## Buzón sintético

La variante `k8s/staged/smtp-synthetic` incorpora Mailpit por digest para las credenciales de prueba que emite Identity. El SMTP privado exige STARTTLS y credenciales independientes de las del buzón. El Service ofrece 587 y envía al puerto 1025 del Pod. El buzón HTTPS queda en 8025. La política permite SMTP únicamente desde Identity y bloquea la salida del buzón. La base temporal vive en un volumen efímero acotado.

- En `saas-smtp-tls` monta `tls.crt` y `tls.key` con SAN para `saas-smtp.saas-vital.svc` y `localhost`. Identity confía en su CA mediante `vital-smtp-ca`.
- En `saas-smtp-auth` monta dos archivos de contraseñas, `smtp.htpasswd` y `mailbox.htpasswd`, con credenciales distintas. En `saas-identity-smtp` fija `host=saas-smtp.saas-vital.svc` y el remitente sintético. La identidad de envío de `saas-identity-smtp-auth` corresponde al archivo SMTP.
- Usa un segundo port-forward en la estación de ensayo para consultar el buzón y retira el Pod sintético al cerrar el ejercicio. Mantén la carpeta de credenciales fuera de Git y conserva fuera de los entregables el contenido de los mensajes.

~~~sh
kubectl --context "$VITAL_LAB_CONTEXT" -n saas-vital port-forward --address 127.0.0.1 svc/saas-smtp 8025:8025
~~~

Abre `https://localhost:8025` con la CA de demostración y las credenciales del buzón. [SMTP de Mailpit](https://mailpit.axllent.org/docs/configuration/smtp-authentication/) · [Archivos de contraseñas](https://mailpit.axllent.org/docs/configuration/passwords/)

## Orden de sincronización

1. Comprueba el contexto y que los catálogos y PVC corresponden al laboratorio. Verifica si sigue aplicada la cuota histórica `plat05a-tenant-quota`, que permite un solo Cluster y un PVC de 2 GiB. Registra cuántos recursos existentes deben conservarse y la capacidad disponible para dos clínicas sintéticas. El fixture local de doce bases lógicas no sustituye esta medición.
2. Concilia los nombres de los Secrets de distribución y recupera las CA y los certificados de los Services. Conserva credenciales, claves y conexiones existentes. Verifica SMTP privado con STARTTLS y entrega a un buzón sintético antes de usar el alta de administrador. [Catálogos y SMTP](RELEASE-CORE.md) · [Proveedores privados](RELEASE-PROVIDERS.md)
3. Con el Worker histórico detenido, verifica respaldo y migración incremental compatible de Platform. Sincroniza las API de Platform, Identity y Clinical y luego Agenda, Billing, Documents y Prescription. Verifica salud, HTTPS, SAN y los puertos gRPC. Habilita la variante de BI cuando estén sus seis proveedores HTTPS. Continúa con Gateway y Vital.
4. Mantén `worker-single-node` en cero réplicas. Su configuración prepara seis RPC de preparación y monta solo la CA y los secretos necesarios. La evidencia de restauración clínica se monta en el PVC existente `clinical-key-backup-evidence` en solo lectura. El manifiesto carece de RoleBinding y deja desactivados su token, el polling y la activación efectiva. La API de Platform no aloja al Worker.
5. Antes de autorizar una ejecución del Worker, concilia RBAC y admisión con los objetos efectivos. La política histórica `plat05a-tenant-cluster-policy` permite creación solo al ServiceAccount de `saas-platform-lab`. El ejecutor preparado usa `saas-vital`. Las reglas PLAT-05B históricas están acotadas a una clínica y dos servicios. El cambio operativo exige revisar los recursos actuales, permitir únicamente las operaciones sintéticas autorizadas, extender las comprobaciones a las seis bases y conservar la propiedad y retención. Verifica los permisos y la denegación con dry-run de servidor antes de dar un token al Pod. Mantén intactos los permisos y recursos históricos.
6. Comprueba el Worker coordinado en dos momentos. Primero verifica la preparación y la barrera de respaldo sin habilitar activación real. Después autoriza únicamente las operaciones de la demostración y verifica la evidencia `six-services-v1`, los seis destinos privados por clínica y el ciclo de clave clínica. Para usuarios existentes, usa el procedimiento de reconciliación y conserva los estados e identificadores históricos.

## Criterios para declarar el ensayo listo

- El clúster ejecuta los digests fijados y los servicios internos validan CA y SAN. Las políticas se ejercitan en el CNI real.
- Vital completa el alta desde navegador con un administrador que cambia su contraseña, y los recorridos clínicos y administrativos seleccionados con dos clínicas sintéticas.
- Se comprueban autorización, persistencia tras reemplazo de Pod, respaldo recuperable e idempotencia. El registro identifica qué recursos y pruebas fueron reales.
- Se conserva la reversión por digest y el Worker vuelve a quedar detenido al cerrar el ensayo. No se recrean catálogos, roles ni volúmenes como parte de la reversión.
