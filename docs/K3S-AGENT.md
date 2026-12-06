# Incorporación del segundo nodo K3s

El Surface ejecutará un agente Ubuntu 24.04 con systemd. EVICTUS conserva el único servidor K3s, el catálogo, el estado de Kubernetes y los volúmenes actuales. La incorporación permite distribuir cargas entre dos equipos y el plano de control conserva su punto único de fallo.

## Antes de la incorporación

1. Confirma el acceso SSH desde el controlador de Ansible al Surface y la ruta desde el Surface hacia el supervisor de EVICTUS en TCP 6443. Usa una dirección o nombre estable y alcanzable desde la red privada, incluido en los SAN del servidor.
2. Confirma el backend del CNI. Para Flannel VXLAN, verifica UDP 8472 entre ambos nodos exclusivamente en la LAN privada. El preflight verifica TCP 6443. La conectividad entre Pods se comprueba después.
3. Comprueba en el servidor con `sudo k3s --version` que coincide con `ansible/vars/k3s.yml`. Identifica la interfaz LAN del Surface y su IPv4 alcanzable entre equipos.
4. Copia el inventario que ya funciona a `ansible/inventories/local/` y agrega al grupo `k3s_agents` el agente. Conserva la entrada real del servidor.

~~~ini
[k3s_agents]
saas-k3s-surface ansible_host=192.0.2.12 ansible_user=labadmin k3s_node_name=saas-k3s-surface k3s_network_iface=eth0 k3s_agent_server_url=https://k3s-server.example.test:6443
~~~

Sustituye la dirección, nombre e interfaz de ejemplo por los valores reales verificados. Ejecuta primero el preflight sin token.

~~~bash
ansible-playbook -i ansible/inventories/local/dual-node.ini \
  ansible/playbooks/install-k3s-agent.yml --tags preflight
~~~

## Incorporación autorizada y verificación

Guarda `k3s_agent_token` en un archivo de variables cifrado con Ansible Vault bajo `ansible/inventories/local/`. Usa un token de agente en formato seguro con huella de CA y, si está autorizado, preferiblemente un token bootstrap temporal. El servidor escribe su token de agente en `/var/lib/rancher/k3s/server/agent-token`. Cuando no se configura un token de agente separado, ese archivo apunta al token del servidor.

~~~bash
ansible-playbook -i ansible/inventories/local/dual-node.ini \
  ansible/playbooks/install-k3s-agent.yml \
  --ask-vault-pass -e @ansible/inventories/local/k3s-agent.vault.yml

ansible-playbook -i ansible/inventories/local/dual-node.ini \
  ansible/playbooks/verify-k3s-agent.yml
~~~

El instalador crea el servicio del agente con la versión fijada y la identidad declarada. Repetir con la misma configuración conserva el token y el nodo. Si una instalación previa usa otra configuración o versión, el playbook se detiene para preservarla. La verificación exige que el agente esté Ready, tenga la versión fijada y anuncie su IPv4 de LAN como InternalIP.

Completa la evidencia operativa comprobando tráfico HTTPS entre cargas sintéticas en nodos distintos y resolución de un Service por DNS desde ambos nodos. Registra nodos, IP internas, ubicación de Pods y volúmenes y capacidad disponible. Para volver a un nodo, acuerda primero dónde quedan las cargas y datos persistentes y verifica que el agente pueda retirarse sin interrumpirlos.

Referencias oficiales de K3s sobre [opciones del agente](https://docs.k3s.io/cli/agent), [tokens de incorporación](https://docs.k3s.io/cli/token) y [requisitos de red](https://docs.k3s.io/installation/requirements).
