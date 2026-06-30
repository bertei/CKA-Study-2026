# Repaso — Sábado 27/06: Consolidación Semana 1

Día libre según el plan. Sin presión. Si querés tocar algo, usá este archivo.

Objetivo: identificar qué quedó sólido y qué hay que reforzar antes del mini-mock del domingo.

---

## Autoevaluación rápida

Para cada tema, marcá si podés hacerlo **de memoria** sin mirar apuntes.

| Comando / concepto | Lo hago sin mirar | Necesito repasarlo |
|---|:---:|:---:|
| `k run <pod> --image=<img>` | | |
| `k create deploy <name> --image=<img> --replicas=N` | | |
| `k expose deploy <name> --port=X --target-port=Y` | | |
| `k create svc nodeport <name> --tcp=<port>:<targetPort>` | | |
| `k set image deploy/<name> <container>=<img>:<tag>` | | |
| `k rollout undo deploy/<name>` | | |
| `k rollout undo deploy/<name> --to-revision=N` | | |
| `k rollout history deploy/<name>` | | |
| `k create cm <name> --from-literal=K=V` | | |
| `k create secret generic <name> --from-literal=K=V` | | |
| `k get secret <name> -o yaml` (ver valor base64) | | |
| Volumen `emptyDir` en YAML | | |
| `env` con `configMapKeyRef` | | |
| `env` con `secretKeyRef` | | |
| `envFrom` con `configMapRef` | | |
| `volumeMounts` para CM como archivo | | |
| `volumeMounts` para Secret como archivo | | |
| Pod multi-container con sidecar | | |
| Init container en YAML | | |
| `k logs <pod> -c <container>` | | |
| `k exec <pod> -c <container> -- <cmd>` | | |
| Diagnosticar `ImagePullBackOff` | | |
| Diagnosticar `CrashLoopBackOff` | | |
| Diagnosticar `CreateContainerConfigError` | | |
| Diagnosticar Service sin endpoints | | |

---

## Repaso express: conceptos que suelen confundir

### port vs targetPort vs containerPort

```
Cliente → Service.port → kube-proxy → Pod.targetPort
                                        ↑
                                  lo que escucha la app

containerPort = decorativo (documentación interna del YAML, no enruta nada)
```

### k expose vs k create service

```bash
k expose deploy web --port=80 --target-port=80
# Lee el selector del Deployment automáticamente ✓

k create service clusterip web --tcp=80:80
# NO lee el selector. Usa app=web por convención, puede no matchear ✗
```

### rollout undo siempre crea revisión nueva

```
undo de rev 2 → crea rev 3 (con el template de rev 1)
undo de rev 4 → crea rev 5 (con el template de rev 3)
El número nunca baja.
```

### k logs --previous

```
--previous → logs del container anterior (mismo Pod, que ya crasheó y se reinició)
NO es para pods eliminados (eso falla directamente)
```

### Estructura de volumen en YAML

```yaml
spec:
  volumes:                        # nivel spec
  - name: my-vol
    emptyDir: {}                  # o secret/configMap

  containers:
  - name: app
    volumeMounts:                 # dentro del container
    - name: my-vol                # referencia por nombre
      mountPath: /ruta
```

### initContainers vs containers

```yaml
spec:
  initContainers:    # lista separada, ANTES de containers
  - name: init-1
    ...

  containers:        # arrancan solo cuando initContainers termina
  - name: app
    ...
```

---

## Errores propios de la semana

_Completar con los errores que encontraste durante las prácticas._

| Día | Error | Causa | Fix |
|---|---|---|---|
| Lunes | | | |
| Martes | | | |
| Miércoles | | | |
| Jueves | | | |
| Viernes | | | |

---

## Checklist pre-mock: ¿estás listo para el domingo?

Antes del mini-mock del domingo, verificar que podés:

```
[ ] Crear namespace y setear contexto
[ ] Crear Deployment imperativo con N réplicas
[ ] Exponer con ClusterIP y NodePort
[ ] Crear ConfigMap y usarlo como env
[ ] Crear Secret y montarlo como volumen
[ ] Hacer rolling update con set image
[ ] Diagnosticar un Pod en error por imagen incorrecta
[ ] Diagnosticar un Service sin endpoints
[ ] Crear Pod multi-container con emptyDir
[ ] Hacer rollback a revisión anterior
```

Si hay más de 3 ítems sin marcar, repasar esos temas antes del mock.

---

## Comandos de diagnóstico — cheatsheet rápido

```bash
# Estado general
k get all -n <ns>
k get pod -o wide --show-labels

# Inspección
k describe pod <pod>
k describe deploy <deploy>
k describe svc <svc>

# Logs
k logs <pod>
k logs <pod> -c <container>
k logs <pod> --previous

# Eventos (orden cronológico)
k get events --sort-by=.lastTimestamp

# Conectividad desde adentro del cluster
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- <svc>:<port>
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- nslookup <svc>

# Endpoints (Service no enruta si esto está vacío)
k get endpoints <svc>
```

---

## Objetivo del mini-mock del domingo

Resolver las 10 tareas del mock en menos de 90 minutos, sin AI, con validación de cada una.

Ver: `semanas/semana01/domingo/mock.md`
