# Home Assistant on Kubernetes

Deploy [Home Assistant Container](https://www.home-assistant.io/installation/linux/)
on Kubernetes using plain YAML manifests. This repository provides a single-instance
setup with persistent storage and a declarative `configuration.yaml`, suitable as a
starting point for a homelab deployment.

No Helm chart or Kustomize configuration is required.

## Overview

The deployment includes:

- A dedicated `homeassistant` namespace.
- One Home Assistant replica with a `Recreate` deployment strategy.
- A 10 GiB PersistentVolumeClaim (PVC) mounted at `/config`.
- A ConfigMap providing a read-only `/config/configuration.yaml` through `subPath`.
- An init container that creates empty automation, script, and scene files on a new volume.
- A headless Service exposing port `8123` within the cluster.
- Startup, readiness, and liveness probes, plus CPU and memory requests and limits.

Home Assistant uses the pod network. The manifests do not enable `hostNetwork`,
mount USB devices, or require a privileged container.

This is Home Assistant Container: Supervisor and the app/add-on store are not
included. Services such as an MQTT broker or Zigbee2MQTT must be deployed separately
if needed. A single replica and persistent storage do not provide active-active
high availability.

## Repository layout

| Path | Purpose |
| --- | --- |
| `homeassistant-namespace.yaml` | Dedicated namespace. |
| `homeassistant-config.yaml` | ConfigMap containing `configuration.yaml`. |
| `homeassistant-pvc.yaml` | Persistent storage for configuration and runtime data. |
| `homeassistant-deployment.yaml` | Init container, Home Assistant container, mounts, resources, and probes. |
| `homeassistant-service.yaml` | Internal headless Service on TCP port `8123`. |
| `automations/` | Optional examples referencing specific devices; not deployed automatically. |

## Prerequisites

- A working Kubernetes cluster with Linux nodes and access to `ghcr.io`.
- `kubectl` configured with permission to create the objects listed above.
- A default StorageClass, an explicitly selected StorageClass, or a matching
  pre-provisioned PersistentVolume.
- Network connectivity from the Home Assistant pod to your devices and any
  required internet services.
- An ingress controller and DNS/TLS configuration only if you choose to publish
  Home Assistant through an Ingress.

Check your context, nodes, and storage before proceeding:

```sh
kubectl config current-context
kubectl get nodes -o wide
kubectl get storageclass
```

Use storage appropriate for the default SQLite history database. If you plan to
use network storage, review the [Recorder storage guidance](https://www.home-assistant.io/integrations/recorder/)
and consider a supported external database. Local volumes can tie the workload to
a particular node. Replicated storage does not replace backups.

## 1. Get the manifests

Clone this repository, then enter its directory:

```sh
git clone https://github.com/hfolguera/kubernetes-homeassistant.git
cd kubernetes-homeassistant
```

If you already have a local checkout, run the remaining commands from its root.

## 2. Customize the configuration

**Review the files before deploying.** The current ConfigMap includes an existing
installation's external URL, template sensors, and an away-mode helper. These are
examples to adapt or remove; they are not prerequisites for Home Assistant.

| File | Setting | What to change |
| --- | --- | --- |
| `homeassistant-config.yaml` | `homeassistant.external_url` | Replace the existing address with your own URL, or remove this setting until you publish the service. |
| `homeassistant-config.yaml` | `template` and `input_boolean` | Remove the example sections for a clean install, or adapt their names, entity IDs, and units to your devices. |
| `homeassistant-pvc.yaml` | `spec.resources.requests.storage` | Adjust the default `10Gi` capacity to your expected history and storage needs. |
| `homeassistant-pvc.yaml` | `spec.storageClassName` | Add a StorageClass name if you do not want to use the cluster default. |
| `homeassistant-deployment.yaml` | Both container `image` values | The manifests use `latest`. Pin both images to the same release tag or digest if you want controlled upgrades. |
| `homeassistant-deployment.yaml` | `TZ` | Replace `Europe/Madrid` with your time zone. Also set Home Assistant's location and time zone during onboarding. |
| `homeassistant-deployment.yaml` | `resources` | Adjust requests and limits for your cluster and integrations. |

For a minimal installation, replace the contents of the ConfigMap's
`data.configuration.yaml` block with:

```yaml
default_config:

automation: !include automations.yaml
script: !include scripts.yaml
scene: !include scenes.yaml
```

Keep the surrounding ConfigMap structure and indent this configuration beneath
`configuration.yaml: |` in `homeassistant-config.yaml`.

The init container creates these three included files only if they do not already
exist. Automations, scripts, and scenes remain editable through Home Assistant and
persist on the PVC. The examples in `automations/` are not Kubernetes manifests;
do not apply them with `kubectl`.

If you rename the namespace or resources, update their references consistently
across all manifests.

## 3. Create the namespace

```sh
kubectl apply -f homeassistant-namespace.yaml
```

## 4. Validate the manifests

```sh
kubectl apply --dry-run=client \
  -f homeassistant-config.yaml \
  -f homeassistant-pvc.yaml \
  -f homeassistant-service.yaml \
  -f homeassistant-deployment.yaml
```

This checks Kubernetes objects; it does not validate the embedded Home Assistant
configuration, storage provisioning, or device connectivity.

## 5. Create the configuration and persistent storage

```sh
kubectl apply -f homeassistant-config.yaml
kubectl apply -f homeassistant-pvc.yaml
```

A PVC using a StorageClass with `WaitForFirstConsumer` may remain `Pending` until
the Deployment is created and Kubernetes can select a node.

## 6. Create the Service and Deployment

```sh
kubectl apply -f homeassistant-service.yaml
kubectl apply -f homeassistant-deployment.yaml
kubectl -n homeassistant rollout status deployment/homeassistant --timeout=15m
```

Verify the resources and initial logs:

```sh
kubectl -n homeassistant get pods,pvc,service
kubectl -n homeassistant logs deployment/homeassistant --tail=100
```

The `Recreate` strategy stops the previous pod before starting its replacement
during a deployment update. Keep `replicas: 1` so multiple instances do not write
to the same configuration and database.

## 7. Open Home Assistant

For initial setup, forward the Service to your local machine:

```sh
kubectl -n homeassistant port-forward service/homeassistant 8123:8123
```

Keep the command running and open **http://localhost:8123**. Complete onboarding:
create the administrator account, set your home location and time zone, and add
your integrations. The location is used by features such as sunrise and sunset
calculations.

Port forwarding provides temporary local access. The included Service is
**headless** (`clusterIP: None`): it does not allocate a virtual ClusterIP or
publish a NodePort or external address. Other pods can reach Home Assistant at:

```text
http://homeassistant.homeassistant:8123
```

With the default Kubernetes DNS search configuration, this resolves the Service
in the `homeassistant` namespace without assuming a particular cluster domain.

### Optional: publish through an Ingress

An Ingress is not included. Create one using your controller's ingress class,
hostname, and TLS configuration. Its backend should reference Service
`homeassistant`, port `8123`, in the `homeassistant` namespace. Confirm that your
controller supports headless Services, or adapt the Service before exposing it.
Home Assistant also requires WebSocket support through the proxy.

Configure Home Assistant to accept the reverse proxy. On recent versions, these
settings are under **Settings → System → Network → HTTP server**: enable trust for
`X-Forwarded-For` and add the proxy's source IP address or CIDR to trusted proxies.
Older releases use `http.use_x_forwarded_for` and `http.trusted_proxies` in YAML;
follow the documentation for your installed version.

Use the smallest suitable trusted range that covers the proxy source addresses
as seen by Home Assistant. Set `homeassistant.external_url` to your published URL
if you keep that setting in the ConfigMap.

See the [HTTP and reverse proxy documentation](https://www.home-assistant.io/integrations/http/)
for current configuration details.

## Configuration and secrets

The ConfigMap owns only `/config/configuration.yaml`. The PVC stores the rest of
`/config`, including `.storage`, users, integration settings, history, custom
components, and the included automation, script, and scene files.

When migrating an existing installation, back up `/config` and merge your YAML
into the ConfigMap first. The `subPath` mount hides an existing
`configuration.yaml` on the PVC while the container runs; it does not merge or
delete that file. Home Assistant cannot edit the mounted configuration file.

Do not commit passwords or tokens to the ConfigMap. For `!secret` references,
provide a `secrets.yaml` through a separate Kubernetes Secret mounted into the
container, or another appropriate secret-management workflow. These manifests
do not create a Secret or that mount.

After editing the ConfigMap:

```sh
kubectl apply -f homeassistant-config.yaml
kubectl -n homeassistant rollout restart deployment/homeassistant
kubectl -n homeassistant rollout status deployment/homeassistant --timeout=15m
kubectl -n homeassistant logs deployment/homeassistant --tail=100
```

ConfigMap files mounted using `subPath` are not refreshed inside an existing pod.
A restart from the Home Assistant UI alone will not refresh this mount; recreate
the pod using the command above.

## Device connectivity

LAN discovery using mDNS or SSDP may not cross the pod network. If discovery does
not find a device, configure its IP address or hostname manually where the
integration supports it. Ensure routes, firewalls, and NetworkPolicies allow the
required connections.

An Ethernet Zigbee coordinator can be reached over the network without a USB
mount. ZHA is included with Home Assistant, but must be configured with a
compatible coordinator. USB and Bluetooth devices require additional host access
and Deployment configuration that this repository does not provide.

## Upgrades

Back up your data and review the Home Assistant release notes before upgrading.
For a controlled upgrade, update **both** image references in
`homeassistant-deployment.yaml` to the same release, then run:

```sh
kubectl apply -f homeassistant-deployment.yaml
kubectl -n homeassistant rollout status deployment/homeassistant --timeout=15m
kubectl -n homeassistant logs deployment/homeassistant --tail=100
```

If you keep `latest`, applying an unchanged manifest does not restart the pod.
Use `kubectl -n homeassistant rollout restart deployment/homeassistant` to recreate
it; `imagePullPolicy: Always` checks the registry when the container starts.
Expect downtime during restarts and upgrades. Downgrading the image alone may not
reverse database or configuration migrations; keep a restorable backup.

## Backups and recovery

Back up the full `/config` directory and retain the manifests separately. Use
Home Assistant's backup features where available, or a storage backup process
that captures consistent application data. Stop Home Assistant before taking a
raw filesystem copy of an active SQLite database. Back up an external Recorder
database separately if you use one.

Test restoring to a separate environment. Recreating a pod preserves the PVC;
deleting a PVC or namespace can remove the underlying data, depending on the
volume's reclaim policy.

## Troubleshooting

```sh
# Scheduling, storage, image pulls, and mount errors
kubectl -n homeassistant get pods -o wide
kubectl -n homeassistant describe pods -l app=homeassistant
kubectl -n homeassistant describe pvc homeassistant-config
kubectl -n homeassistant get events --sort-by=.metadata.creationTimestamp

# Application and initialization logs
kubectl -n homeassistant logs deployment/homeassistant --tail=200
kubectl -n homeassistant logs deployment/homeassistant -c initialize-config
```

| Symptom | Check |
| --- | --- |
| PVC stays `Pending` | StorageClass, provisioner, available capacity, and volume topology. `WaitForFirstConsumer` waits for scheduling. |
| Pod stays `Pending` | Resource availability, PVC events, and scheduling constraints. |
| Container repeatedly restarts | Logs, YAML syntax, file permissions, memory limits, and initialization logs. |
| ConfigMap changes are missing | Recreate the pod to refresh the `subPath` mount. |
| Reverse proxy requests are rejected | HTTP proxy settings and the actual source IP or CIDR of the ingress controller. |
| LAN devices are not discovered | Pod-to-LAN connectivity and multicast boundaries; try manual configuration. |

The TCP probes verify that port `8123` accepts connections. They do not verify the
health of individual integrations. The startup probe allows approximately ten
minutes for initialization.

## Removal

To remove the workload while retaining its data and configuration:

```sh
kubectl delete -f homeassistant-deployment.yaml -f homeassistant-service.yaml
```

Keep the namespace, ConfigMap, and PVC for redeployment. Delete them separately
only when you intend to discard the installation and have verified your backups.

## References

- [Home Assistant Container installation](https://www.home-assistant.io/installation/linux/)
- [Home Assistant YAML configuration](https://www.home-assistant.io/docs/configuration/)
- [HTTP and reverse proxies](https://www.home-assistant.io/integrations/http/)
- [Zigbee Home Automation](https://www.home-assistant.io/integrations/zha/)
- [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
