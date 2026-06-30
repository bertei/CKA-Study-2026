# Teoría — Martes 23/06: Services + Endpoints

Tiempo objetivo: 15 minutos. Leer antes del lab.

---

## Service

Un Service es una IP virtual estable que enruta tráfico a un conjunto de Pods. Los Pods mueren y se recrean con IPs distintas — el Service abstrae eso y da una dirección fija.

### Tipos relevantes para la semana

| Tipo | Acceso | Cuándo usarlo |
|---|---|---|
| ClusterIP | Solo dentro del cluster | Comunicación interna entre servicios |
| NodePort | Desde afuera, vía IP del nodo | Acceso externo básico, labs, desarrollo |
| LoadBalancer | Desde afuera, vía IP pública | Producción con cloud provider |

En el examen aparecen los tres. Esta semana: ClusterIP y NodePort.

---

## ClusterIP

Kubernetes asigna una IP interna al Service (ej: `10.96.45.12`). Esa IP no cambia mientras el Service existe.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
  - port: 80          # puerto del Service
    targetPort: 80    # puerto del contenedor
  type: ClusterIP     # default, se puede omitir
```

**DNS automático:** dentro del cluster, el Service resuelve por nombre:

```
web-svc                              # desde el mismo namespace
web-svc.cka-w1                       # nombre corto cross-namespace
web-svc.cka-w1.svc.cluster.local     # FQDN completo
```

Todos apuntan a la misma ClusterIP. En el examen podés usar el nombre corto si estás en el mismo namespace.

---

## NodePort

Abre un puerto en **todos los nodos** del cluster (rango 30000–32767) y lo redirige al Service.

```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080    # opcional, si no se pone Kubernetes asigna uno libre
```

Para acceder desde afuera: `http://<IP-del-nodo>:<nodePort>`

Con kind/minikube el nodo es `localhost` o la IP del contenedor Docker.

---

## Selector y Endpoints — el mecanismo real

El Service **no** habla directamente con los Pods. El flujo es:

```
Service (selector: app=web)
    ↓
Endpoints (lista dinámica de IPs:puerto de Pods que matchean)
    ↓
Pods con label app=web
```

El objeto `Endpoints` se actualiza automáticamente cuando:
- Un Pod con el label correcto arranca → su IP se agrega.
- Un Pod muere o deja de ser Ready → su IP se elimina.

**Si `k get endpoints <svc>` muestra `<none>` o lista vacía → el selector no matchea ningún Pod Ready.**

### Causas frecuentes de endpoints vacíos

| Causa | Cómo verlo |
|---|---|
| Selector del Service no matchea labels del Pod | `k get pod --show-labels` vs `k describe svc` |
| Pods en otro namespace | `k get pod -A --show-labels` |
| Pods en estado no-Ready (CrashLoop, Pending) | `k get pod` |
| `targetPort` incorrecto (el pod no escucha en ese puerto) | El Pod responde pero devuelve error de conexión |

---

## Flujo de diagnóstico para el examen

Ante cualquier Service que "no funciona":

```bash
k get svc,endpoints -n <ns>         # 1. ¿tiene endpoints?
k get pod --show-labels -n <ns>     # 2. ¿los labels coinciden con el selector?
k describe svc <svc> -n <ns>        # 3. ver selector exacto
k describe endpoints <svc> -n <ns>  # 4. ver IPs registradas
```

Si los endpoints están vacíos → comparar selector del Service con labels de los Pods.
Si los endpoints tienen IPs → el problema está en el targetPort o en la app dentro del Pod.

---

## Comando imperativo para crear Services

```bash
# ClusterIP
k expose deploy web --port=80 --target-port=80 --name=web-svc

# NodePort (Kubernetes asigna el nodePort)
k expose deploy web --port=80 --target-port=80 --name=web-np --type=NodePort

# Con dry-run para editar antes de aplicar
k expose deploy web --port=80 --target-port=80 --name=web-svc --dry-run=client -o yaml > svc.yaml
```

---

## Gotchas del examen

- **`port` vs `targetPort`:** `port` es el puerto del Service (lo que usan los clientes). `targetPort` es el puerto del contenedor (donde escucha la app). Se pueden diferir — un Service en puerto 80 puede apuntar a un contenedor en 8080.
- **El selector es case-sensitive:** `App: web` ≠ `app: web`.
- **NodePort en kind:** con kind, el nodo es un contenedor Docker. Para acceder al NodePort desde el host necesitás hacer port-forward o usar la IP del contenedor. En el examen (cluster real) la IP del nodo es directamente accesible.
- **`kubectl run tmp --rm`:** el Pod temporal con busybox se borra solo al salir. Si salís con Ctrl+C en lugar de `exit`, puede quedar en Terminating.
