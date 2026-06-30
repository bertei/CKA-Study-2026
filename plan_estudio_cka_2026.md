# Plan de estudio CKA 2026

## Objetivo

**Rendir CKA el jueves 19/11/2026**, idealmente por la manana.

Este plan esta armado para:

- Aprobar la CKA.
- Recuperar ritmo de estudio.
- Volver a operar Kubernetes sin depender de AI/MCP.
- Priorizar **80% practica / 20% teoria**.
- Llegar a noviembre con margen para Killer.sh y posible retake.

---

## Fecha objetivo y reserva

- **Fecha recomendada de examen:** jueves 19/11/2026.
- **Primera fecha para intentar reservar:** viernes 21/08/2026.
- **Deadline de elegibilidad:** 01/12/2026.
- **Ventana ideal de retake, si hiciera falta:** 24/11 al 27/11.

Regla de decision:

> No rendir el primer intento en la ultima semana de noviembre. Dejar margen real para resultado, correccion y retake.

---

## Enfoque general

La preparacion se basa en:

- **20% teoria:** notas propias, documentacion oficial, explicaciones puntuales.
- **80% practica:** labs, terminal, mocks, troubleshooting y escenarios cronometrados.

Regla central:

> No estudio para mirar videos. Estudio para resolver tareas en terminal.

Durante los labs:

- Sin AI/MCP.
- Usar documentacion oficial.
- Cronometrar.
- Validar.
- Registrar errores.

Despues del lab:

- Usar AI si hace falta para entender errores.
- Mejorar notas.
- Convertir errores en checklist.

---

## Horario semanal base

| Dia | Horario | Tipo |
|---|---:|---|
| Lunes a viernes | 07:30-09:15 | Bloque principal |
| Sabado | Libre | Descanso / vida |
| Domingo | 17:00-20:00 | Lab largo / mini mock |

---

## Bloque diario de lunes a viernes

Duracion total: **105 minutos**.

| Tiempo | Actividad |
|---:|---|
| 15 min | Teoria puntual |
| 70 min | Practica en terminal |
| 20 min | Postmortem / errores / comandos |

Estructura:

1. Repasar tema del dia.
2. Ejecutar lab sin AI.
3. Validar resultado.
4. Anotar errores.
5. Repetir lo que salio mal.

---

## Entornos de practica

No depender de un solo entorno.

| Entorno | Uso | Cuando |
|---|---|---|
| kind/minikube local | Musculo diario kubectl/YAML | Desde semana 1 |
| Killercoda | Escenarios browser rapidos | Desde semana 1 |
| EC2 kubeadm | kubeadm, CNI, etcd, kubelet, control plane | Desde agosto/septiembre |
| KodeKloud | Labs + mocks con validacion | Agosto/septiembre |
| Prepium.sh | Opcional, mas escenarios con scoring | Octubre/noviembre |
| Killer.sh | Simulacro final | Noviembre |

Distribucion recomendada:

- **70%** plataformas con escenarios ya armados.
- **20%** cluster propio kubeadm.
- **10%** local kind/minikube para practica diaria.

---

## Reglas de practica

Cada ejercicio tiene que terminar con estas validaciones:

```text
1. El recurso existe?
2. Esta en el namespace correcto?
3. Esta Running/Ready/Bound/Available?
4. Probe el comportamiento pedido?
```

Comandos base de validacion:

```bash
k get all -n <namespace>
k describe pod <pod> -n <namespace>
k get events -n <namespace> --sort-by=.lastTimestamp
k logs <pod> -n <namespace>
```

---

## Formato de archivo de errores

Crear un archivo por dia o un unico log acumulativo en `mistakes/`.

```md
# Error
PVC queda Pending.

# Sintoma
Pod no arranca porque el volumen no esta bound.

# Diagnostico
kubectl describe pvc
kubectl describe pod
kubectl get sc,pv,pvc

# Causa
storageClassName no matchea con el PV.

# Fix
Corregir storageClassName o crear PV compatible.

# Validacion
PVC Bound + Pod Running.
```

---

## Aliases minimos

Usar pocos aliases, faciles de recrear en cada sesion.

```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
alias kpo='kubectl get pods -o wide --show-labels'
alias kao='kubectl get all -o wide'
export dr='--dry-run=client -o yaml'
```

Opcionales para mas adelante:

```bash
alias ktp='kubectl run temp --image=busybox:1.36 --rm -it --restart=Never --'
alias kds='kubectl rollout status deployment'
alias kdh='kubectl rollout history deployment'
```

---

## Vim minimo para examen

No hace falta ser experto, pero si estar comodo con edicion rapida.

```text
i       insertar
Esc     salir de insert
:wq     guardar y salir
:q!     salir sin guardar
dd      borrar linea
yy      copiar linea
p       pegar
u       undo
/search buscar
n       siguiente resultado
:%s/old/new/g reemplazar
```

Estrategia preferida:

> Generar YAML con `--dry-run=client -o yaml` y editar lo minimo posible.

---

# Fases del plan

## Fase 1 - 22/06 al 19/07

### Objetivo

Recuperar velocidad con `kubectl`.

### Prioridad

Workloads basicos, services, namespaces, configmaps, secrets, rollouts y troubleshooting simple.

### Temas

- Pods
- Deployments
- ReplicaSets
- Services
- Namespaces
- Labels/selectors
- ConfigMaps
- Secrets
- Rollouts/rollback
- Logs/events/describe
- Multi-container pods
- Init containers

### Labs obligatorios

1. Crear pod con `kubectl run`.
2. Crear deployment imperativo.
3. Generar YAML con `--dry-run=client -o yaml`.
4. Exponer deployment con ClusterIP.
5. Exponer deployment con NodePort.
6. Romper selector de Service y arreglar endpoints.
7. Crear ConfigMap y montarlo como env.
8. Crear Secret y montarlo como volumen.
9. Rolling update + rollback.
10. Pod multi-container con `emptyDir`.

### Criterio de salida

Al 19/07 deberias poder hacer esto sin mirar solucion:

```bash
k create deploy web --image=nginx --replicas=3
k expose deploy web --port=80 --target-port=80
k set image deploy/web nginx=nginx:1.27
k rollout undo deploy/web
k create cm app-config --from-literal=MODE=prod
k create secret generic db-secret --from-literal=password=secret
```

---

## Fase 2 - 20/07 al 09/08

### Objetivo

Scheduling + resources + RBAC basico.

### Temas

- Taints/tolerations
- Node selectors
- Node affinity
- Resource requests/limits
- LimitRange
- ResourceQuota
- RBAC
- Role/RoleBinding
- ClusterRole/ClusterRoleBinding
- ServiceAccounts
- SecurityContext
- ImagePullSecrets

### Labs obligatorios

1. Taint a node + pod con toleration.
2. Pod que solo schedulea con `nodeSelector`.
3. Pod que usa `nodeAffinity`.
4. Deployment con requests demasiado altos; diagnosticar Pending.
5. Ajustar requests para que entren 3 replicas.
6. Crear Role para leer pods.
7. Crear RoleBinding a ServiceAccount.
8. Probar permisos con `kubectl auth can-i`.
9. Crear docker-registry secret.
10. Aplicar SecurityContext a pod/container.

### Criterio de salida

Podes resolver un pod Pending mirando:

```bash
k describe pod
k get events
k describe node
k get pod -o wide
```

---

## Fase 3 - 10/08 al 30/08

### Objetivo

Storage + workloads modernos.

### Temas

- PV
- PVC
- StorageClass
- `WaitForFirstConsumer`
- Volume mounts
- Jobs
- CronJobs
- StatefulSets
- HPA
- PriorityClass
- `kubectl patch`

### Labs obligatorios

1. Crear PV hostPath.
2. Crear PVC que quede Bound.
3. Montar PVC en un pod.
4. Crear StorageClass con `WaitForFirstConsumer`.
5. Observar PVC Pending hasta crear pod consumidor.
6. Deployment tipo MariaDB con PVC.
7. Crear Job.
8. Crear CronJob.
9. Crear StatefulSet con headless service.
10. HPA con `behavior.scaleDown.stabilizationWindowSeconds: 30`.
11. Crear PriorityClass `999999`.
12. Agregar `priorityClassName` a deployment usando solo `kubectl patch`.

### Criterio de salida

Podes diagnosticar storage y autoscaling con:

```bash
k get pv,pvc,sc
k describe pvc
k describe pod
k get hpa
k describe hpa
```

---

## Fase 4 - 31/08 al 20/09

### Objetivo

Networking fuerte.

### Temas

- Services
- Endpoints
- CoreDNS
- NetworkPolicy
- Ingress
- Gateway API
- HTTPRoute
- TLS Secret
- CNI basico
- Calico/Tigera install

### Labs obligatorios

1. Service sin endpoints por selector roto.
2. ClusterIP entre frontend/backend.
3. NodePort.
4. NetworkPolicy frontend -> backend.
5. NetworkPolicy que bloquea trafico no deseado.
6. Ingress con host/path.
7. Ingress con rewrite.
8. Gateway + HTTPRoute.
9. Migrar Ingress -> Gateway/HTTPRoute.
10. TLS Secret para Gateway.
11. Revisar CoreDNS.
12. Instalar Calico/Tigera en escenario guiado.

### Criterio de salida

Podes resolver conectividad con este flujo:

```bash
k get svc,endpoints
k get pod --show-labels
k describe netpol
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- sh
nslookup service-name
wget -qO- service-name:port
```

---

## Fase 5 - 21/09 al 08/10

### Objetivo

Cluster admin real.

Esta es una fase critica por venir de EKS managed, donde kubeadm, control plane, etcd, CNI y kubelet suelen quedar abstraidos.

### Temas

- kubeadm init/join
- containerd / CRI
- cri-dockerd
- kubelet
- static pods
- `/etc/kubernetes/manifests`
- etcd backup/restore
- certificates
- kubeconfig
- upgrades
- drain/cordon/uncordon
- broken control plane

### Labs obligatorios

1. Levantar cluster kubeadm 1 control-plane + 1 worker en EC2.
2. Instalar CNI.
3. Romper CNI y arreglar.
4. Romper endpoint de etcd en kube-apiserver.
5. Arreglar manifest en `/etc/kubernetes/manifests`.
6. Revisar logs con `journalctl -u kubelet`.
7. Usar `crictl ps/logs`.
8. Backup etcd.
9. Restore etcd.
10. Upgrade control-plane.
11. Upgrade worker.
12. Drain/cordon/uncordon.
13. Kubeconfig roto: server/cert/user incorrecto.
14. Certs: inspeccion con `openssl`.

### Criterio de salida

Podes entrar a un nodo y usar:

```bash
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml
sudo journalctl -u kubelet -n 100 --no-pager
sudo crictl ps -a
sudo crictl logs <container-id>
openssl x509 -in /etc/kubernetes/pki/ca.crt -text -noout
```

---

## Fase 6 - 09/10 al 31/10

### Objetivo

No perder continuidad durante el viaje.

### Rutina minima

3 veces por semana, 15-20 minutos:

- Leer errores propios.
- Repasar cheatsheet.
- Revisar comandos de kubeadm/etcd.
- Mirar un YAML de Gateway/HTTPRoute.
- Leer una solucion de Killer/KodeKloud vieja.

Regla:

> Durante el viaje no se busca avanzar fuerte. Se busca no cortar la continuidad mental.

---

## Fase 7 - 01/11 al 18/11

### Objetivo

Modo examen.

### Plan

| Fecha | Actividad |
|---|---|
| 01/11 | Warmup: kubectl + docs + aliases |
| 02/11 | Mini mock 90 min |
| 03/11 | Killer.sh intento 1 |
| 04-07/11 | Correccion brutal de Killer.sh |
| 08/11 | KodeKloud mock |
| 09-11/11 | Reforzar errores |
| 12/11 | Prepium opcional o mock propio |
| 13/11 | Killer.sh intento 2 |
| 14-16/11 | Corregir Killer.sh 2 |
| 17/11 | Repaso liviano |
| 18/11 | Descanso activo + system check |
| 19/11 | Examen |

---

# Semana 1 detallada - 22/06 al 28/06

Esta semana no busca profundidad. Busca arrancar, instalar rutina y recuperar dedos.

---

## Lunes 22/06 - setup + kubectl basico

### Teoria - 15 min

Repasar:

- Pods.
- YAML basico.
- Deployments.
- `dry-run`.

### Practica - 70 min

Crear namespace:

```bash
k create ns cka-w1
kns cka-w1
```

Crear pod:

```bash
k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
k apply -f pod.yaml
k get pod -o wide
k describe pod nginx
```

Crear deployment:

```bash
k create deploy web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
k apply -f deploy.yaml
k get deploy,rs,pod -o wide
```

### Postmortem - 20 min

Anotar:

- Comandos usados.
- Que parte del YAML editaste.
- Errores.
- Que repetirias mas rapido manana.

---

## Martes 23/06 - services + endpoints

### Teoria - 15 min

Repasar:

- Service ClusterIP.
- NodePort.
- Selectors.
- Endpoints.

### Practica - 70 min

```bash
k expose deploy web --port=80 --target-port=80 --name=web-svc
k get svc,endpoints
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- web-svc
```

Romper selector del Service y arreglarlo.

Ideas:

```bash
k edit svc web-svc
k get pod --show-labels
k get endpoints web-svc
```

### Postmortem

Anotar diagnostico de Service sin endpoints.

---

## Miercoles 24/06 - ConfigMaps + Secrets

### Teoria - 15 min

Repasar:

- ConfigMaps.
- Secrets.
- `env`.
- `envFrom`.
- Volumes.

### Practica - 70 min

```bash
k create cm app-config --from-literal=APP_MODE=prod
k create secret generic db-secret --from-literal=DB_PASSWORD=supersecret
```

Crear un deployment que use:

- ConfigMap como env.
- Secret como env.
- Secret como volumen.

### Postmortem

Anotar diferencia entre:

- `env`
- `envFrom`
- `volumeMounts`

---

## Jueves 25/06 - rollouts + debugging app

### Teoria - 15 min

Repasar:

- Rolling update.
- Rollback.
- Deployment revisions.

### Practica - 70 min

```bash
k set image deploy/web nginx=nginx:1.27
k rollout status deploy/web
k rollout history deploy/web
k rollout undo deploy/web
```

Crear fallas:

- Imagen inexistente.
- Command incorrecto.
- Env faltante.
- Selector incorrecto.

Diagnosticar con:

```bash
k describe pod
k logs
k get events --sort-by=.lastTimestamp
```

---

## Viernes 26/06 - multi-container pod

### Teoria - 15 min

Repasar:

- Sidecar.
- InitContainers.
- Volumen compartido.
- `emptyDir`.

### Practica - 70 min

Crear pod con:

- Container 1 escribe logs a `/var/log/shared/date.log`.
- Container 2 hace `tail -f`.
- Volumen `emptyDir`.

Validar:

```bash
k logs <pod> -c <container-tail>
```

---

## Domingo 28/06 - mini mock 1

### Duracion

90 minutos de resolucion + 60 minutos de correccion.

### Resolver sin AI

1. Crear namespace `mock1`.
2. Crear deployment nginx 3 replicas.
3. Exponer con ClusterIP.
4. Crear ConfigMap y usarlo en el deployment.
5. Crear Secret y montarlo como volumen.
6. Hacer rolling update.
7. Romper imagen y diagnosticar.
8. Crear pod multi-container con `emptyDir`.
9. Crear NodePort.
10. Guardar todos los recursos en YAML.

### Correccion

Para cada tarea:

```text
Lo hice?
Lo valide?
Cuanto tarde?
Que comando busque?
Que haria mas rapido la proxima vez?
```

---

# Backlog de escenarios CKA

## Workloads

- Deployment + rollout + rollback.
- ConfigMap/Secret.
- Sidecar con volumen compartido.
- InitContainer.
- Job/CronJob.
- StatefulSet.
- HPA behavior.
- PriorityClass + patch.

## Storage

- PV/PVC.
- StorageClass.
- WaitForFirstConsumer.
- PVC Pending.
- PVC en Deployment tipo MariaDB.

## Networking

- Service sin endpoints.
- NodePort.
- Ingress.
- Gateway/HTTPRoute.
- TLS Secret.
- NetworkPolicy.
- CoreDNS.
- CNI install/fix.

## Cluster admin

- kubeadm init/join.
- container runtime.
- cri-dockerd.
- kubelet logs.
- static pods.
- etcd endpoint roto.
- etcd backup/restore.
- kubeconfig roto.
- certs.
- upgrade.
- drain/cordon/uncordon.

## Tooling moderno

- Helm template.
- Helm install/upgrade.
- Helm `--skip-crds`.
- Kustomize build.
- Kustomize patches.
- CRDs.
- ArgoCD como Helm/chart/rendering, no como deep dive.

---

# Criterios de avance

## Fin de julio

Tenes que poder resolver rapido:

- Pod/deployment/service.
- Configmap/secret.
- Rollout/rollback.
- Sidecar basico.
- Errores de pod.
- Service sin endpoints.

## Fin de agosto

Tenes que poder resolver:

- PV/PVC/SC.
- HPA.
- PriorityClass.
- RBAC.
- Scheduling.
- NetworkPolicy basica.
- Ingress basico.

## 08 de octubre, antes del viaje

Tenes que haber hecho:

- Al menos 2 mocks parciales.
- Al menos 1 cluster kubeadm propio.
- Al menos 1 lab de etcd/control plane roto.
- Al menos 1 lab Gateway/HTTPRoute.
- Lista de tus 20 errores mas comunes.

## 18 de noviembre

Estas listo si:

- Hiciste los 2 Killer.sh.
- Corregiste ambos.
- Podes resolver 15-20 tareas en 2 horas.
- No dependes de AI para diagnosticar.
- Sabes navegar docs rapido.
- Tus errores ya son de detalle, no de concepto.

---

# Rutina de cierre diario

Cada dia terminar con estas 5 lineas:

```md
# CKA daily log - YYYY-MM-DD

Tiempo estudiado:
Tema:
Que resolvi:
Que me trabo:
Que repito manana:
```

---

# Checklist operativo para el examen

```text
1. Verificar contexto y namespace antes de tocar algo.
2. Leer si la pregunta pide SSH a un nodo especifico.
3. Usar sudo para /etc/kubernetes/manifests y systemctl/journalctl.
4. Si hay link de docs en la pregunta, usar ese link primero.
5. No pelear 15 minutos una pregunta: flaggear y volver.
6. Validar siempre: get/describe/logs/events/curl.
7. En troubleshooting, mirar eventos antes de editar YAML al azar.
8. En networking, revisar labels/selectors/endpoints.
9. En storage, revisar storageClassName/accessModes/capacity/nodeAffinity.
10. En control plane, revisar static pods y kubelet logs.
```

---

# Principio final

No necesitamos perfeccion. Necesitamos continuidad.

El primer objetivo es recuperar ritmo.

El segundo objetivo es recuperar velocidad.

El tercer objetivo es estar comodo cuando algo esta roto.

> Rapido en lo comun, competente en lo raro, calmo cuando algo falla.
