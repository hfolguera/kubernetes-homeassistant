# Home Assistant Container a Kubernetes

Desplegament amb una rèplica, PVC a `/config`, `configuration.yaml` en un ConfigMap
i xarxa habitual dels pods.
S’utilitzen els valors per defecte de Kubernetes: xarxa pròpia del pod i DNS `ClusterFirst`.
El namespace existent `homeassistant` es conserva. No cal Helm.

## Valors que has de revisar

| Fitxer | Valor | Què has d'adaptar |
| --- | --- | --- |
| `homeassistant-pvc.yaml` | `storageClassName` (omès) | Afegeix-lo a `spec` per escollir una StorageClass. Si el deixes omès, cal una classe per defecte o un PV compatible preparat manualment. |
| `homeassistant-pvc.yaml` | `storage: 10Gi` | Capacitat inicial de configuració i historial. |
| `homeassistant-deployment.yaml` | `image: …:latest` | Etiqueta actual amb `imagePullPolicy: Always`. Pots fixar una versió per controlar les actualitzacions; mantén alineades les imatges de l’initContainer i del contenidor principal. |
| `homeassistant-config.yaml` | `data.configuration.yaml` | Configuració declarativa de HA, sense credencials. |
| `homeassistant-deployment.yaml` | `TZ: Europe/Madrid` | Zona horària del contenidor. Revisa també la configuració d'ubicació i hora durant l'onboarding. |
| `homeassistant-deployment.yaml` | `resources` | CPU i memòria segons la càrrega; els valors inclosos són un punt de partida. |
| `homeassistant-service.yaml` | `nodePort: 30123` | Port lliure dins del rang NodePort del clúster, accessible des de la LAN. |

Consulta classes i nodes abans de triar els valors:

```sh
kubectl get storageclass
kubectl get nodes -o wide
```

Utilitza emmagatzematge amb semàntica de disc local adequada per a SQLite,
la base de dades d'historial per defecte. Evita NFS per a aquest SQLite;
si necessites NFS, planteja una base de dades externa compatible per al Recorder.
Amb un volum local, el pod queda condicionat al node i a la disponibilitat del disc.
Un volum replicat no substitueix les còpies de seguretat.

## Validar i desplegar

Executa les ordres des d'aquest directori i comprova primer el context:

```sh
cd /Users/hfolguera/Documents/Homelab/kubernetes-homeassistant
kubectl config current-context
kubectl apply -f homeassistant-namespace.yaml
kubectl apply --dry-run=client -f homeassistant-config.yaml -f homeassistant-pvc.yaml -f homeassistant-deployment.yaml -f homeassistant-service.yaml
kubectl apply -f homeassistant-config.yaml -f homeassistant-pvc.yaml -f homeassistant-deployment.yaml -f homeassistant-service.yaml
kubectl -n homeassistant rollout status deployment/homeassistant --timeout=15m
kubectl -n homeassistant get pods -o wide
kubectl -n homeassistant get pvc
kubectl -n homeassistant get service homeassistant
kubectl -n homeassistant logs deployment/homeassistant --tail=100
```

El PVC necessita un provisionador o un PV compatible. Una StorageClass amb
`WaitForFirstConsumer` pot mantenir el PVC pendent fins que es planifiqui el pod.
Si el pod queda pendent o no arrenca:

```sh
kubectl -n homeassistant describe pvc homeassistant-config
kubectl -n homeassistant describe pods -l app=homeassistant
```

## Configuració amb ConfigMap i PVC

El ConfigMap `homeassistant-configuration` proporciona només
`/config/configuration.yaml`, muntat amb `subPath` i en mode de només lectura.
La resta de `/config` continua al PVC: `.storage`, configuració de ZHA,
usuaris, historial i fitxers creats des de la interfície.

La configuració inicial carrega `default_config` i inclou `automations.yaml`,
`scripts.yaml` i `scenes.yaml`. Un initContainer crea aquests tres fitxers
amb contingut buit vàlid si no existeixen, sense sobreescriure els existents.
Aquests fitxers continuen sent editables des de HA i persisteixen al PVC.

**Si ja tens HA configurat**, fes una còpia de seguretat i trasllada la
configuració YAML existent a `data.configuration.yaml` abans d'aplicar el
Deployment. El muntatge amaga qualsevol `configuration.yaml` existent al PVC,
però no l'esborra ni en fusiona el contingut. La configuració inicial del
ConfigMap substitueix, a efectes d'execució, la que es llegia del PVC.

Edita el ConfigMap als manifests; HA no pot modificar el fitxer muntat.
No hi guardis contrasenyes ni tokens. Si necessites `!secret`, prepara un
Kubernetes Secret i munta'l com `/config/secrets.yaml`; aquesta base no crea
cap Secret.

Per actualitzar la configuració:

```sh
kubectl apply -f homeassistant-config.yaml
kubectl -n homeassistant rollout restart deployment/homeassistant
kubectl -n homeassistant rollout status deployment/homeassistant --timeout=15m
kubectl -n homeassistant logs deployment/homeassistant --tail=100
```

Els muntatges `subPath` no s'actualitzen dins dels pods existents. Cal recrear
el pod amb `rollout restart`; reiniciar només HA des de la seva interfície no
actualitza aquest muntatge. Revisa la configuració abans d'aplicar-la: una
configuració invàlida pot impedir l'arrencada normal.

## Accés i xarxa

El Service `homeassistant` de tipus NodePort publica HA a:

```text
http://IP_LAN_D_UN_NODE:30123
```

Utilitza una IP de node accessible des de la LAN i permet el port TCP 30123
al tallafoc corresponent. Amb la política per defecte `externalTrafficPolicy: Cluster`,
el node d'entrada pot reenviar el trànsit al pod encara que s'executi en un altre node.
La disponibilitat de cada IP depèn de la xarxa i de la configuració NodePort del clúster.

El mateix Service també proporciona accés intern al clúster:

```text
http://homeassistant.homeassistant.svc.cluster.local:8123
```

Aquest nom assumeix el domini de clúster per defecte `cluster.local`.
No cal afegir un segon Service de tipus ClusterIP: NodePort ja n'inclou les funcions.
El pod manté la seva pròpia xarxa, sense `hostNetwork` ni `hostPort`.
Per a aquesta publicació directa no cal Ingress ni configurar un proxy HTTP a HA.

Com a alternativa temporal per accedir des del teu ordinador:

```sh
kubectl -n homeassistant port-forward service/homeassistant 8123:8123
```

Mantén l'ordre en execució i obre `http://localhost:8123`.

Per a ZHA amb el SMLIGHT per Ethernet, configura la IP estable i el port TCP
que indiqui el coordinador. Cal que la xarxa del pod hi tingui connectivitat,
segons les rutes, tallafocs i NetworkPolicies del clúster.
No calen permisos USB ni compartir la xarxa del node per a aquesta connexió.
El descobriment automàtic mDNS/SSDP de la LAN pot no arribar als pods;
configura manualment les integracions per IP quan sigui necessari.

La base no munta USB ni D-Bus ni activa `privileged`. Les integracions que
necessitin Bluetooth o dispositius USB requereixen configuració addicional
al node i al pod. Container no inclou Supervisor ni botiga d'apps;
Mosquitto, Zigbee2MQTT o ESPHome es poden desplegar per separat.

## Actualitzacions i persistència

Fes una còpia de seguretat abans d'actualitzar. Canvia l'etiqueta de la imatge
i torna a executar `kubectl apply -f homeassistant-deployment.yaml`.
Si mantens `latest`, un `rollout restart` força un nou pod i comprova la imatge al registre;
tornar a aplicar el mateix manifest no provoca per si sol un reinici. `Recreate` atura el pod anterior abans
d'arrencar el nou durant un desplegament: hi haurà una interrupció del servei.
Mantén una sola rèplica. Això no proporciona alta disponibilitat activa-activa.

Les dades i la configuració gestionada des de la UI persisteixen al PVC.
El `configuration.yaml` actiu prové del ConfigMap. Recrear el pod no esborra el PVC.
**No eliminis el PVC ni el namespace per reiniciar:** pots perdre les dades
segons la política de retenció del volum.
Per reiniciar:

```sh
kubectl -n homeassistant rollout restart deployment/homeassistant
```

La comprovació d'arrencada permet aproximadament deu minuts fins que s'obri
el port. Les probes TCP comproven que accepti connexions, no la salut de cada
integració. El procés disposa de 60 segons per aturar-se ordenadament.

## Referències

- [Instal·lació oficial de Home Assistant Container](https://www.home-assistant.io/installation/linux/)
- [DNS dels pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Recorder i bases de dades](https://www.home-assistant.io/integrations/recorder/)

- [Services de tipus NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport)

- [ConfigMaps i muntatges subPath](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Configuració YAML de Home Assistant](https://www.home-assistant.io/docs/configuration/splitting_configuration/)

## OAuth del servidor MCP

El ConfigMap defineix `homeassistant.external_url` amb la URL HTTPS de l’Ingress
perquè HA anunciï URLs OAuth absolutes als clients MCP. Adapta aquest valor si
canvies de domini. La configuració de Codex utilitza aquesta base més `/api/mcp`.
