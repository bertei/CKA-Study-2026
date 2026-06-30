# Comandos a memorizar — CKA 2026

Documento vivo. Se suma al final de cada sesión práctica.

---

## Sesión (setup obligatorio al arrancar)

```bash
# Ver contexto activo
k config current-context

# Cambiar de contexto (cluster)
k config use-context <nombre-contexto>

# Ver todos los contextos disponibles
k config get-contexts

# Fijar namespace por defecto en el contexto actual
k config set-context --current --namespace=<ns>
# alias: kns <ns>

# Crear namespace
k create ns <nombre>
```

---

## Dry-run (el flujo base del examen)

```bash
# Generar YAML sin crear nada
k run <nombre> --image=<imagen> --dry-run=client -o yaml > pod.yaml
k create deploy <nombre> --image=<imagen> --replicas=3 --dry-run=client -o yaml > deploy.yaml
k expose deploy <nombre> --port=80 --target-port=80 --dry-run=client -o yaml > svc.yaml

# Shortcut con variable de entorno
export dr='--dry-run=client -o yaml'
k run nginx --image=nginx $dr > pod.yaml
```

---

## Pods

```bash
# Crear pod directo (sin dry-run)
k run <nombre> --image=<imagen>

# Crear pod en un namespace
k run <nombre> --image=<imagen> -n <namespace>

# Pod temporal interactivo (se borra al salir)
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- sh
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- <svc>

# Ver pods
k get pod
k get pod -o wide                  # con IP y nodo
k get pod --show-labels            # con labels
k get pod --watch                  # en tiempo real
k get pod -A                       # todos los namespaces

# Inspeccionar
k describe pod <nombre>
k logs <nombre>
k logs <nombre> -c <container>     # multi-container
k exec <nombre> -- <comando>
k exec <nombre> -c <container> -- <comando>
k exec -it <nombre> -- sh          # shell interactivo
```

---

## Deployments

```bash
# Crear
k create deploy <nombre> --image=<imagen> --replicas=<n>

# Escalar
k scale deploy/<nombre> --replicas=<n>

# Escalar con patch (field específico)
k patch deploy/<nombre> -p '{"spec":{"replicas":<n>}}'

# Editar (abre vim)
k edit deploy <nombre>

# Ver cadena completa
k get deploy,rs,pod -o wide

# Actualizar imagen
k set image deploy/<nombre> <container>=<imagen>:<tag>

# Estado del rollout
k rollout status deploy/<nombre>
k rollout history deploy/<nombre>
k rollout undo deploy/<nombre>
k rollout undo deploy/<nombre> --to-revision=<n>
```

---

## Services

```bash
# Exponer un Deployment existente (la forma más común)
k expose deploy <nombre> --port=80 --target-port=80 --name=<svc-name>
k expose deploy <nombre> --port=80 --target-port=80 --name=<svc-name> --type=NodePort

# Crear Service desde cero (imperativo)
k create service clusterip <nombre> --tcp=80:80
k create service nodeport <nombre> --tcp=80:80 --node-port=<puerto>

# NOTA: k expose lee el selector del Deployment automáticamente.
# k create service NO lo hace — hay que agregar el selector a mano en el YAML.
# En el examen preferí k expose cuando ya existe el Deployment.

# Ver services y endpoints juntos
k get svc,endpoints
k get svc,endpoints -o wide

# Inspeccionar
k describe svc <nombre>        # ver Selector, Port, Endpoints
k get endpoints <nombre>       # ver IPs reales detrás del service

# Diagnóstico de service sin tráfico
k get endpoints <svc>          # ¿tiene IPs?
k get pod --show-labels        # ¿los labels matchean el selector del svc?
k describe svc <svc>           # campo Selector
```

---

## ConfigMaps

```bash
# Crear imperativo
k create cm <nombre> --from-literal=KEY=valor
k create cm <nombre> --from-literal=KEY1=val1 --from-literal=KEY2=val2
k create cm <nombre> --from-file=<archivo>

# Ver
k get cm
k describe cm <nombre>
```

---

## Secrets

```bash
# Crear imperativo (Kubernetes codifica en base64 solo)
k create secret generic <nombre> --from-literal=KEY=valor

# Docker registry
k create secret docker-registry <nombre> \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass>

# Ver (valores ocultos)
k describe secret <nombre>

# Decodificar un valor
k get secret <nombre> -o jsonpath='{.data.<KEY>}' | base64 -d
```

---

## Validación general (usar siempre antes de dar por terminado un ejercicio)

```bash
k get all -n <namespace>
k describe pod <nombre>
k get events -n <namespace> --sort-by=.lastTimestamp
k logs <nombre>
```
