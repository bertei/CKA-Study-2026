# Teoría — Domingo 28/06: Repaso pre-mock Semana 1

Tiempo: 15 minutos. Leer rápido, no estudiar. Si algo se siente shaky, revisar el archivo de teoría del día correspondiente.

---

## Pods y Deployments

```
k run <pod> --image=<img>                         # pod standalone
k create deploy <name> --image=<img> --replicas=N # deployment
k get deploy,rs,pod -o wide                        # ver la cadena completa
k scale deploy/<name> --replicas=N                 # escalar
```

RS name: `<deploy>-<hash>`  
Pod name: `<deploy>-<hash>-<hash>`

---

## Services

```
k expose deploy <name> --port=80 --target-port=80 --name=<svc>
k get svc,endpoints
k get pod --show-labels
```

| Tipo | Acceso |
|---|---|
| ClusterIP | solo dentro del cluster |
| NodePort | desde fuera, puerto 30000-32767 en el nodo |

DNS dentro del cluster: `<svc>` (mismo namespace) o `<svc>.<ns>.svc.cluster.local`

Service sin endpoints = selector no matchea los labels de los Pods.

---

## ConfigMaps y Secrets

```
k create cm <name> --from-literal=K=V
k create secret generic <name> --from-literal=K=V
k get secret <name> -o yaml          # ver base64
k describe secret <name>             # solo muestra bytes, NO el valor
```

| Método | YAML |
|---|---|
| `env` puntual | `env[].valueFrom.configMapKeyRef` |
| todas las keys | `envFrom[].configMapRef` |
| como archivo | `volumes[].configMap.name` + `volumeMounts` |

Secret = mismo patrón, `secretKeyRef` / `secretName`.

No se actualizan sin recrear el Pod si se inyectan como env. Sí si son volumen (~1 min).

---

## Rollouts

```
k set image deploy/<name> <container>=<img>:<tag>
k rollout status deploy/<name>
k rollout history deploy/<name>
k rollout history deploy/<name> --revision=N
k rollout undo deploy/<name>
k rollout undo deploy/<name> --to-revision=N
```

- `rollout undo` siempre crea revisión nueva — el número nunca baja.
- `maxUnavailable=25%` con 3 réplicas = 0 pods caen si el nuevo RS falla.
- El RS viejo queda con 0 réplicas (no se borra — permite rollback).

---

## Debugging de Pods

| Estado | Causa | Diagnóstico |
|---|---|---|
| `ImagePullBackOff` | imagen/tag incorrecto | `k describe pod` → Events |
| `CrashLoopBackOff` | proceso termina con error | `k describe pod` → Exit Code; `k logs --previous` |
| `CreateContainerConfigError` | CM o Secret referenciado no existe | `k describe pod` → Events |
| `Init:Error` | init container falló | `k describe pod` → Init Containers |
| `Pending` | no schedulea (recursos, taints) | `k describe pod` → Events |

Flujo siempre igual: `k get pod` → ver estado → `k describe pod` → leer Events.

`k logs <pod> --previous` = logs del container anterior (mismo Pod, que crasheó y se reinició). NO es para pods eliminados.

---

## Multi-container Pods

```
k logs <pod> -c <container>
k exec <pod> -c <container> -- <cmd>
k describe pod <pod>                 # ver estado de cada container e init
```

```yaml
spec:
  volumes:
  - name: shared
    emptyDir: {}

  initContainers:            # corren antes, deben terminar con exit 0
  - name: init-1
    ...

  containers:                # arrancan cuando todos los init terminan
  - name: app
    volumeMounts:
    - name: shared
      mountPath: /data
  - name: sidecar
    volumeMounts:
    - name: shared
      mountPath: /data
```

`emptyDir` vive con el Pod. Desaparece si el Pod se elimina.  
`initContainers` es una lista separada de `containers`.

---

## Dry-run + flujo de examen

```bash
# Generar YAML base
k run <pod> --image=<img> --dry-run=client -o yaml > pod.yaml
k create deploy <name> --image=<img> --dry-run=client -o yaml > deploy.yaml

# Editar mínimo posible, aplicar, validar
vim pod.yaml
k apply -f pod.yaml
k get pod
k describe pod <pod>
```

---

## Checklist antes de empezar el mock

```
[ ] k config current-context  → contexto correcto
[ ] k create ns mock1
[ ] kns mock1
[ ] alias k=kubectl configurado
[ ] export dr='--dry-run=client -o yaml' configurado
```

Después de cada tarea del mock: validar antes de pasar a la siguiente.
