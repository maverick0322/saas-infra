# Entrada web de Vital y Gateway

Las aplicaciones Argo CD `gateway.yaml` y `vital.yaml` preparan la entrada web en el namespace `saas-vital`. Ambas requieren sincronización manual. Los servicios son `ClusterIP` y las imágenes se seleccionan por digest.

Vital sirve la SPA y reenvía `/v1/*` a Gateway. Gateway conserva sus ocho destinos y solo permite tráfico de entrada desde el Pod de Vital. Las políticas permiten DNS hacia CoreDNS y restringen la salida de cada componente a sus destinos. La política de Vital mantiene cerrada la entrada hasta definir el controlador de ingreso del laboratorio y autorizar su origen. El ingreso HTTPS y su certificado se incorporan con ese bloque.

## Requisitos para sincronizar

- Namespace existente `saas-vital` e imágenes accesibles en GHCR.
- ConfigMap `vital-jwt-public` con la clave `public.pem`. El contenido corresponde a la clave **pública** RS256 que usan los servicios para verificar los JWT de Identity. Gateway la monta en modo de solo lectura en `/run/vital-jwt/public.pem`.
- Toda API de destino escuchando en su Service privado en el puerto 8080. Los nombres esperados son `saas-identity`, `saas-platform`, `saas-clinical`, `saas-agenda`, `saas-billing`, `saas-documents`, `saas-prescription` y `saas-business-intelligence`.
- El perfil integrado de cada servicio. Esta capa usa las APIs HTTP privadas existentes. Los listeners gRPC, los canales de BI y PostgreSQL se configuran por separado con los requisitos TLS de sus contratos.

La sincronización autorizada debe comprobar que ambos Pods arrancan sin root, con raíz de solo lectura, todas las capacidades retiradas y sin tokens de Kubernetes. Caddy usa un volumen efímero limitado en `/data` para sus archivos de ejecución. El frontend y Gateway carecen de datos persistentes.

## Verificación y reversión

Comprueba ambos digests y la salud desde la red del clúster. A través de Vital, confirma que `/login` sirve la SPA, `/v1/appointments` sin sesión devuelve 401 y `/v1/metrics/clinic/encounters` devuelve 404. Tras incorporar ingress y proveedores, repite desde navegador con el certificado confiable usando usuarios y dos clínicas sintéticos. Verifica también que un Pod ajeno a Vital carece de acceso directo a Gateway en el CNI real.

En caso de reversión, sincroniza los últimos digests compatibles que hayan aprobado el mismo contexto de seguridad. Conserva los recursos del catálogo, los volúmenes de los servicios y el estado del Worker. Los cambios de entrada web y los de aprovisionamiento se sincronizan en pasos distintos.
