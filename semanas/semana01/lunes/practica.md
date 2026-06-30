# Práctica — Lunes 22/06

Namespace de trabajo: `cka-w1`  
Tiempo objetivo: 70 minutos  
Reglas: sin AI, sin soluciones, cronometrar cada ejercicio.

---

## Pre-flight (antes de arrancar)

```bash
docker ps
k config current-context          # debe decir: kind-kind-cka
k get nodes                       # 3 nodos Ready?
k create ns cka-w1
kns cka-w1
```

Aliases de la sesión (recrearlos de memoria):

```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
export dr='--dry-run=client -o yaml'
```

---

## Ejercicio 1 — Generar YAML de Pod con dry-run

Crear un Pod llamado `nginx` con imagen `nginx` usando el flujo dry-run: generar el YAML, guardarlo a `pod.yaml`, y aplicarlo. No usar `kubectl run nginx --image=nginx` directo.

**Validar:**
```bash
k get pod nginx -o wide
k describe pod nginx
```

¿Está en estado `Running`? ¿En qué nodo scheduléo?

**Resultado:**

Corrió en `kind-cka-worker2`, IP `10.244.2.2`.

```
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE
nginx   1/1     Running   0          32s   10.244.2.2   kind-cka-worker2
```

> **Nota:** usaste `k logs pod/nginx` para verificar — bien hecho. Los logs de nginx al arrancar no muestran errores, confirman que el proceso levantó. En el examen no hace falta leer los logs del nginx, alcanza con ver `1/1 Running`. Guardá `k logs` para cuando algo **no** arranca.

---

## Ejercicio 2 — Generar YAML de Deployment con dry-run

Crear un Deployment llamado `web` con imagen `nginx` y 3 réplicas. Mismo flujo: dry-run → archivo `deploy.yaml` → apply.

**Validar:**
```bash
k get deploy web
k get rs
k get pod -o wide
```

¿Cuántos Pods hay? ¿Cómo se llama el ReplicaSet? ¿Qué patrón de nombre tienen los Pods?

**Resultado:**

3 Pods. El ReplicaSet tiene un solo hash (el pod-template-hash).

> **Corrección de nombre:** el patrón real es:
>
> ```
> Deployment:  nginx
> ReplicaSet:  nginx-<pod-template-hash>          ej: nginx-5869d7778c
> Pod:         nginx-<pod-template-hash>-<hash>   ej: nginx-5869d7778c-fjpwc
> ```
>
> El RS tiene **un** hash, no dos. Los Pods tienen **dos** (el del RS + uno propio). Podés confirmarlo en el output del ejercicio 8: `nginx-5869d7778c` es el RS, `nginx-5869d7778c-fjpwc` es el Pod.
>
> Sobre el hash: no es para identificar rollbacks — es el hash del pod template spec. Si cambiás la imagen, el template cambia, entonces el hash cambia y se crea un RS nuevo. El RS viejo queda con 0 réplicas como historial de rollback.

---

## Ejercicio 3 — Inspeccionar la cadena completa

Sin crear nada nuevo, recorrer la cadena Deployment → ReplicaSet → Pods y responder:

```bash
k get deploy,rs,pod -o wide
k describe deploy web
k describe rs <nombre-rs>
k describe pod <nombre-pod>
```

Buscar en el output de `describe` el campo `Controlled By:` en el ReplicaSet y en los Pods.

**Resultado:**

- Revisiones del Deployment: 1 (la inicial, sin updates todavía).
- Owner del ReplicaSet: `deployment/nginx`.
- Owner de cada Pod: el ReplicaSet.
- Cadena: `deploy > replicaset > pod`. ✓

---

## Ejercicio 4 — Escalar a 5 réplicas con `kubectl scale`

Escalar el Deployment `web` de 3 a 5 réplicas usando `kubectl scale`.

**Validar:**
```bash
k get deploy web
k get pod -o wide
```

¿Cuántos Pods hay ahora? ¿El ReplicaSet cambió de nombre?

**Resultado:**

5 Pods. El RS mantuvo el mismo hash.

> **Correcto.** El RS no cambia de nombre porque el pod template no cambió — solo cambió la cantidad de réplicas. El mismo RS simplemente levantó 2 Pods más.

---

## Ejercicio 5 — Escalar a 2 réplicas con `kubectl patch`

Escalar el mismo Deployment a 2 réplicas usando `kubectl patch` (sin abrir el editor).

**Validar:**
```bash
k get deploy web
k get pod -o wide
```

¿Qué Pods terminaron? ¿Cuánto tardaron en desaparecer?

**Resultado:**

Bajó de 5 a 2. Mantuvo los 2 Pods del `kind-cka-worker` y terminó los 3 de `kind-cka-worker2`.

```
# Previo
nginx-5869d7778c-7zwb8   worker2
nginx-5869d7778c-cxjxp   worker2
nginx-5869d7778c-fjpwc   worker
nginx-5869d7778c-n5zhb   worker
nginx-5869d7778c-z6v7m   worker2

# Posterior
nginx-5869d7778c-fjpwc   worker
nginx-5869d7778c-n5zhb   worker
```

Comando usado: `kubectl patch -f nginx-deploy.yaml -p '{"spec":{"replicas":2}}'`

> **Funciona, pero hay una forma más directa.** Pasar el archivo con `-f` es válido, pero en el examen no siempre vas a tener el YAML a mano. La forma idiomática es apuntar al recurso directamente:
>
> ```bash
> k patch deploy/nginx -p '{"spec":{"replicas":2}}'
> ```
>
> Más corto, no depende de un archivo, y funciona igual. Preferí esta forma.
>
> **Sobre cuáles Pods terminaron:** Kubernetes elige qué Pods bajar al escalar según distribución de nodos. No es random ni es configurable simplemente — usa un algoritmo que favorece dejar réplicas en nodos distintos. En este caso dejó 1 por nodo (worker y worker2) y mató los extras de worker2 porque ya tenía 3 ahí.

---

## Ejercicio 6 — Volver a 3 réplicas (cualquier método)

Dejar el Deployment en 3 réplicas. Elegir el método que prefieras.

**Validar:**
```bash
k get deploy web
k get pod -o wide
```

**Resultado:**

```bash
k scale deploy/nginx --replicas=3
```

```
nginx-5869d7778c-fjpwc   Running    worker
nginx-5869d7778c-n5zhb   Running    worker
nginx-5869d7778c-p59vq   ContainerCreating   worker2
```

> **Correcto, y buena observación:** `kubectl scale` es el comando más rápido para escalar en el examen cuando solo piden cambiar réplicas. `kubectl patch` queda para cuando la pregunta pide modificar un campo específico del spec.

---

## Ejercicio 7 — Borrar un Pod y observar la reconciliación

Identificar el nombre de uno de los Pods del Deployment `web`. Abrir un watch en otra terminal y luego borrarlo.

```bash
# Terminal 1
k get pod --watch

# Terminal 2
k delete pod <nombre-pod>
```

**Resultado:**

- El Pod borrado pasa a estado `Terminating` (no "deleted" — sigue apareciendo brevemente mientras finaliza).
- El reemplazo aparece en segundos en `ContainerCreating` → `Running`.
- El nombre del Pod nuevo tiene el mismo pod-template-hash pero distinto sufijo final.

> **Corrección de estado:** el Pod no desaparece instantáneamente — pasa por `Terminating` primero. Kubernetes envía SIGTERM al proceso, espera el `terminationGracePeriodSeconds` (default 30s), y recién entonces lo borra. En nginx, como no tiene workload activo, termina casi instantáneamente. Con apps reales el `Terminating` puede durar varios segundos.
>
> **Sobre el nombre del Pod nuevo:** sí, el pod-template-hash no cambia (el template es el mismo), pero el sufijo final sí cambia — es un hash nuevo generado para ese Pod específico. Es el comportamiento esperado.

---

## Ejercicio 8 — Validación final del estado

Sin mirar lo que hiciste antes, describir con un solo comando el estado completo: Deployments, ReplicaSets y Pods del namespace.

```bash
k get deploy,rs,pod -o wide
```

**Resultado:**

```
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx   3/3     3            3           27m

NAME                               DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-5869d7778c   3         3         3       27m

NAME                         READY   STATUS    RESTARTS   AGE   IP           NODE
pod/nginx-5869d7778c-d2262   1/1     Running   0          80s   10.244.2.7   kind-cka-worker2
pod/nginx-5869d7778c-fjpwc   1/1     Running   0          27m   10.244.1.2   kind-cka-worker
pod/nginx-5869d7778c-n5zhb   1/1     Running   0          27m   10.244.1.3   kind-cka-worker
```

> **Falta el Pod `nginx` suelto del Ejercicio 1.** El checklist esperaba 4 recursos: el Deployment con sus 3 Pods + 1 Pod standalone llamado `nginx`. No aparece en el output final — o fue borrado en algún punto o el ejercicio 1 no se hizo en el mismo namespace. En el examen, si creás un recurso en el namespace equivocado no va a aparecer en las validaciones. Checkeo recomendado si esto pasa: `k get pod -A | grep nginx`.

---

## Postmortem (20 min)

```
# CKA daily log — 2026-06-22

Tiempo estudiado: 40-45 minutos
Tema: setup + kubectl básico
Que resolví: pods, replicaset, deployment, observabilidad con k get/logs/describe
Que me trabó: nada
Que repito mañana: (completar antes de cerrar la sesión)
```

Si algo falló o tardó más de lo esperado → volcar a `../mistakes/` con el formato:
`Error / Síntoma / Diagnóstico / Causa / Fix / Validación`.
