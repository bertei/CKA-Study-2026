# Práctica — Martes 23/06: Services + Endpoints

Namespace de trabajo: `cka-w1`  
Tiempo objetivo: 70 minutos  
Reglas: sin AI, sin soluciones, cronometrar cada ejercicio.

---

## Pre-flight

```bash
docker ps
k config current-context          # kind-kind-cka
k get nodes                       # 3 nodos Ready?
kns cka-w1
k get deploy,pod                  # el Deployment web del lunes tiene que estar corriendo
```

Aliases de la sesión:

```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
export dr='--dry-run=client -o yaml'
```

Si el Deployment `web` no existe, recrearlo antes de empezar:

```bash
k create deploy web --image=nginx --replicas=3
```

---

## Ejercicio 1 — Crear Service ClusterIP

Exponer el Deployment `web` con un Service ClusterIP llamado `web-svc` en el puerto 80, usando el comando imperativo.

**Validar:**

```bash
k get svc web-svc
k get endpoints web-svc
```

¿Cuántas IPs aparecen en los endpoints? ¿Coincide con el número de Pods del Deployment?

**Resultado:**

3 endpoints, coincide con los 3 Pods. Duda: "si no configuré targetPort, ¿los Pods reciben requests?"

```
NAME    READY   STATUS    RESTARTS   AGE   IP
nginx   1/1     Running   0          32s   10.244.2.2   kind-cka-worker2

Containers:
  nginx:
    Port:      <none>
    Host Port: <none>
```

> **Sí reciben requests. Dos cosas para aclarar:**
>
> **1. `targetPort` por defecto:** cuando usás `k expose deploy web --port=80` sin `--target-port`, Kubernetes asume `targetPort=80`. Es un default conveniente. El comando equivalente completo sería `--port=80 --target-port=80`.
>
> **2. `Port: <none>` en el pod no significa que no escucha.** El campo `containerPort` en el spec del pod es puramente informacional — solo documenta en qué puerto escucha el contenedor, pero Kubernetes no lo usa para enrutar tráfico. El routing real lo hace el `targetPort` del Service. Nginx escucha en el 80 por defecto aunque el pod diga `Port: <none>`. Podés confirmarlo: `k exec <pod> -- ss -tlnp` mostraría que el proceso escucha en :80.

---

## Ejercicio 2 — Verificar DNS desde Pod temporal

Desde un Pod temporal con `busybox`, resolver el nombre del Service por DNS y verificar que responde.

```bash
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- sh
```

Dentro del Pod:

```sh
nslookup web-svc
wget -qO- web-svc
exit
```

**Resultado:**

```
/ # nslookup web-svc
Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find web-svc.cluster.local: NXDOMAIN

Name:   web-svc.cka-w1.svc.cluster.local
Address: 10.96.140.24

** server can't find web-svc.svc.cluster.local: NXDOMAIN
```

```
/ # wget -qO- web-svc
<!DOCTYPE html>
<html>
<head><title>Welcome to nginx!</title>
...
```

Duda: "resuelve 10.96.140.24, ¿es la IP del nodo?"

> **No. Es la ClusterIP del Service — no tiene nada que ver con las IPs de los nodos.**
>
> **De dónde sale esa IP:** cuando Kubernetes crea un Service, le asigna una IP del rango `serviceSubnet` del cluster (en kind, el default es `10.96.0.0/12`). Esa IP es **virtual** — no existe en ningún nodo. El control plane la registra en `kube-proxy` y en CoreDNS. Cuando un Pod hace `wget web-svc`, CoreDNS resuelve el nombre a esa ClusterIP, y `kube-proxy` (corriendo en cada nodo) redirige el tráfico al endpoint real (IP del Pod).
>
> Confirmación: `k get svc web-svc` → columna `CLUSTER-IP` → `10.96.140.24`. Es la IP del Service, no del nodo.
>
> **Sobre los NXDOMAIN en nslookup:** es comportamiento normal de busybox. `nslookup` prueba múltiples sufijos de búsqueda (`cluster.local`, `svc.cluster.local`, etc.) hasta que uno resuelve. Los NXDOMAIN son intentos fallidos, no errores reales. La resolución correcta es `web-svc.cka-w1.svc.cluster.local → 10.96.140.24`.
>
> **Sobre `10.96.0.10`:** ese es CoreDNS (el DNS interno del cluster). Es el servidor que resuelve nombres de Services dentro del cluster.

---

## Ejercicio 3 — Romper el selector del Service

Editar el Service `web-svc` y cambiar el selector para que no matchee ningún Pod.

```bash
k edit svc web-svc
```

**Resultado:**

```
NAME      ENDPOINTS   AGE
web-svc   <none>      6m15s
```

```
/ # wget -qO- web-svc
wget: can't connect to remote host (10.96.140.24): Connection refused
```

Duda: "la IP que resuelve web-svc cambió a la de la última vez, sigo sin entender quién asigna esa IP al svc"

> **La ClusterIP NO cambió.** Sigue siendo `10.96.140.24` — igual que antes de romper el selector. DNS también sigue resolviendo a la misma IP. Lo que cambió es que esa IP ya no tiene endpoints detrás.
>
> El error cambió de comportamiento, no de IP: antes con endpoints recibía la página de nginx. Ahora con endpoints vacíos, la conexión se rechaza en el nivel de red (`Connection refused`). DNS funciona perfecto; el problema está después del DNS.
>
> **Flujo completo del error:**
> ```
> wget web-svc
>   → DNS: web-svc → 10.96.140.24   ← funciona
>   → TCP connect a 10.96.140.24:80  ← kube-proxy busca endpoints
>   → endpoints vacíos               ← connection refused
> ```
>
> La ClusterIP es inmutable después de creado el Service. Para cambiarla habría que borrar y recrear el Service.

---

## Ejercicio 4 — Diagnosticar y arreglar el Service

Con el selector roto, diagnosticar la causa con:

```bash
k get svc,endpoints web-svc
k get pod --show-labels
k describe svc web-svc
```

**Resultado:**

```
NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/web-svc   ClusterIP   10.96.140.24   <none>        80/TCP    11m

NAME                ENDPOINTS   AGE
endpoints/web-svc   <none>      11m
```

```
NAME                   READY   STATUS    RESTARTS   AGE   LABELS
web-65d846d465-2dvwx   1/1     Running   0          13m   app=web,pod-template-hash=65d846d465
web-65d846d465-g4chb   1/1     Running   0          13m   app=web,pod-template-hash=65d846d465
web-65d846d465-ljb56   1/1     Running   0          13m   app=web,pod-template-hash=65d846d465
```

```
Selector:   app=web-roto
```

Diagnóstico: `Selector: app=web-roto` vs pods con label `app=web` → no matchean.

Fix con `k edit svc/web-svc` → corrección del selector.

```
NAME                ENDPOINTS                                    AGE
endpoints/web-svc   10.244.1.8:80,10.244.1.9:80,10.244.2.10:80   11m
```

> **Correcto. Este es el flujo de diagnóstico que tenés que tener automatizado para el examen:**
>
> ```
> endpoints vacíos → describe svc (campo Selector) → get pod --show-labels → comparar → edit svc
> ```
>
> Tarda menos de 2 minutos si lo hacés sin dudar.

---

## Ejercicio 5 — Crear Service NodePort

```bash
k expose deploy web --port=80 --target-port=80 --name=web-np --type=NodePort
```

**Resultado:**

```
NAME              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
service/web-np    NodePort    10.96.9.255    <none>        80:32428/TCP   4m29s
service/web-svc   ClusterIP   10.96.140.24   <none>        80/TCP         19m

NAME                ENDPOINTS                                    AGE
endpoints/web-np    10.244.1.8:80,10.244.1.9:80,10.244.2.10:80   4m29s
endpoints/web-svc   10.244.1.8:80,10.244.1.9:80,10.244.2.10:80   19m
```

Observación: "Solo varía la ClusterIP, los endpoints son los mismos."

> **Correcto.** NodePort asignado: `32428`. El formato `80:32428/TCP` significa: puerto del Service `80` → nodePort `32428` en todos los nodos.
>
> Los endpoints son idénticos porque ambos Services apuntan al mismo Deployment con el mismo selector. Dos Services, mismos Pods detrás.
>
> `nslookup web-np` resuelve a `10.96.9.255` (la ClusterIP del NodePort, distinta a la del ClusterIP Service) — correcto, cada Service tiene su propia ClusterIP.

---

## Ejercicio 6 — Entender port vs targetPort

Crear un Service ClusterIP donde el cliente usa el puerto 8080 y el contenedor escucha en el 80.

```bash
k expose deploy web --port=8080 --target-port=80 --name=web-8080
```

**Resultado:**

```
service/web-8080   ClusterIP   10.96.245.232   <none>        80/TCP   14m
endpoints/web-8080   10.244.1.8:8080,...
```

```
/ # wget -qO- web-8080
wget: can't connect to remote host (10.96.245.232): Connection refused
/ # wget -qO- web-8080:8080
wget: can't connect to remote host (10.96.245.232): Connection refused
```

Explicación intentada: "No funciona porque el pod escucha en 80 y el targetPort es 8080."

> **El Service se creó al revés de lo que pedía el ejercicio.** El output muestra `80/TCP` en la columna `PORT(S)` del Service y `:8080` en los endpoints. Eso significa que el Service fue creado con `port=80, targetPort=8080` — el opuesto al comando del ejercicio.
>
> El comando correcto `--port=8080 --target-port=80` habría creado:
> ```
> PORT(S): 8080/TCP
> endpoints: 10.244.x.x:80
> ```
> Y `wget web-8080:8080` **habría funcionado**: cliente conecta al Service en 8080 → Service redirige al contenedor en 80 → nginx responde.
>
> Lo que se creó en cambio: `port=80, targetPort=8080`. Los endpoints muestran `:8080` porque el Service intenta llegar al contenedor en el 8080. Nginx no escucha en 8080 → connection refused. Ambos wget fallan por razones distintas: el primero porque nginx no escucha en 8080 (targetPort roto), el segundo porque el Service no escucha en 8080 (conectás al puerto del Service incorrecto).
>
> **Regla para memorizar la dirección:**
> ```
> cliente → port (del Service) → targetPort (del contenedor)
> ```
> `port` es lo que ve el cliente. `targetPort` es lo que ve el pod.

---

## Ejercicio 7 — Service que apunta a Pods en Pending

```bash
k scale deploy web --replicas=0
k get svc,endpoints
```

```
NAME                 ENDPOINTS   AGE
endpoints/web-8080   <none>      14m
endpoints/web-np     <none>      28m
endpoints/web-svc    <none>      42m
```

```bash
k scale deploy web --replicas=3
k get svc,endpoints
```

```
NAME                 ENDPOINTS                                            AGE
endpoints/web-8080   10.244.1.10:8080,10.244.2.15:8080,10.244.2.16:8080   14m
endpoints/web-np     10.244.1.10:80,10.244.2.15:80,10.244.2.16:80         28m
endpoints/web-svc    10.244.1.10:80,10.244.2.15:80,10.244.2.16:80         43m
```

> **Correcto.** Los endpoints se vaciaron al escalar a 0 y se recuperaron solos al volver a 3 — sin tocar los Services. Esto confirma que los Endpoints son dinámicos: reflejan el estado actual de los Pods Ready que matchean el selector.
>
> Notá que los Pods nuevos tienen IPs distintas a los de antes (los viejos eran `10.244.1.8/9` y `10.244.2.10`, los nuevos son `10.244.1.10` y `10.244.2.15/16`). Los Services no se enteran del cambio de IP — los Endpoints se actualizaron automáticamente.

---

## Ejercicio 8 — Validación final

Hecho en el ejercicio anterior. Estado final correcto: 3 Services, 3 conjuntos de endpoints recuperados.

---

## Postmortem (20 min)

```
# CKA daily log — 2026-06-23

Tiempo estudiado:
Tema: Services + Endpoints
Que resolví:
Que me trabó:
Que repito mañana:
```

**Volcar a `../mistakes/`** el diagnóstico de "Service sin endpoints":

```
# Error
Service sin endpoints / wget falla con Connection refused

# Síntoma
k get endpoints <svc> → <none> o lista vacía

# Diagnóstico
k get pod --show-labels
k describe svc <svc>        # ver campo Selector

# Causa
selector del Service no matchea los labels de los Pods

# Fix
k edit svc <svc> → corregir selector

# Validación
k get endpoints <svc>       # IPs deben aparecer
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- <svc>
```
