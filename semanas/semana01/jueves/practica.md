# Práctica — Jueves 25/06: Rollouts + Debugging

Namespace de trabajo: `cka-w1`  
Tiempo objetivo: 70 minutos  
Reglas: sin AI, sin soluciones, cronometrar cada ejercicio.

---

## Pre-flight

```bash
docker ps
k config current-context
k get nodes
kns cka-w1
k create deploy web --image=nginx --replicas=3
```

Aliases de la sesión:

```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
export dr='--dry-run=client -o yaml'
```

---

## Ejercicio 1 — Rolling update

Actualizar la imagen del Deployment `web` de `nginx` a `nginx:1.27` en una sola línea, sin editar YAML.

**Comandos (con errores incluidos):**

```bash
k set image deploy/web --image=nginx:1.27     # error: unknown flag --image
k set image=nginx:1.27 deploy/web             # error: unknown command
k set image deploy/web nginx=nginx:1.27       # correcto
k rollout status deploy/web
k get pod --watch
k describe pod/web-56b66dc9cf-58hvz
k get rs
```

**Resultado:**

```
deployment.apps/web image updated
deployment "web" successfully rolled out
Image: nginx:1.27
```

Watch del rolling update (de a un pod por vez):

```
web-65d846d465-svbx9   Running   → Terminating
web-56b66dc9cf-nr6q9   Pending → ContainerCreating → Running
web-65d846d465-kjv6b   Running   → Terminating
web-56b66dc9cf-nfr7v   Pending → ContainerCreating → Running
web-65d846d465-pc94b   Running   → Terminating
web-56b66dc9cf-58hvz   Pending → ContainerCreating → Running
```

> **Correcto.** ✓ La sintaxis correcta es `k set image deploy/<nombre> <container>=<imagen>:<tag>`. Los primeros dos intentos son errores comunes — memorizá la forma: objeto primero, luego `container=imagen`.
>
> El watch muestra el rolling update de a un Pod: levanta uno nuevo, espera que esté Running, recién entonces termina uno viejo. Eso es `maxUnavailable=25%` + `maxSurge=25%` en acción con 3 réplicas (1 pod a la vez).
>
> Al terminar hay 2 RS: el viejo `web-65d846d465` con 0 réplicas (historial) y el nuevo `web-56b66dc9cf` con 3.

---

## Ejercicio 2 — Historial de revisiones

**Comandos:**

```bash
k rollout history deploy/web
k rollout history deploy/web --revision=2
```

**Resultado:**

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

# Revisión 2:
Image: nginx:1.27
```

"2 revisiones. CHANGE-CAUSE: none. Revisión 2 tiene nginx:1.27."

> **Correcto.** ✓ `CHANGE-CAUSE` queda `<none>` porque no se usó `--record` (deprecado) ni se anotó manualmente. En el examen no importa — la columna importante es `REVISION` y podés ver la imagen con `--revision=N`.

---

## Ejercicio 3 — Rollback a la revisión anterior

**Comandos:**

```bash
k rollout undo deploy/web
k get pods
k rollout history deploy/web
k describe deploy/web
k get rs
k describe rs/web-65d846d465
k describe pod/web-65d846d465-dhk9q
```

**Resultado:**

```
deployment.apps/web rolled back

REVISION  CHANGE-CAUSE
2         <none>
3         <none>

# Pod después del rollback:
Image: nginx
```

Events del deploy muestran el RS viejo escalando de vuelta:
```
Scaled up replica set web-65d846d465 from 0 to 1
Scaled down replica set web-56b66dc9cf from 3 to 2
...
Scaled down replica set web-56b66dc9cf from 1 to 0
```

"Siguen habiendo 2 revisiones (2 y 3). El número subió aunque volví a la imagen anterior. No sé cómo volver a una revisión específica."

> **Correcto.** ✓ `rollout undo` siempre crea una revisión nueva — el número solo sube. Por eso ahora hay revisiones 2 y 3 (la 1 desapareció del historial porque fue "reutilizada" como revisión 3).
>
> Dos detalles del output que vale la pena leer:
> - `OldReplicaSets: web-56b66dc9cf (0/0)` → el RS de nginx:1.27 quedó con 0 réplicas.
> - `NewReplicaSet: web-65d846d465 (3/3)` → el RS original volvió a tener 3.
>
> Cómo volver a una revisión específica: `k rollout undo deploy/web --to-revision=N` → lo hacés en el ejercicio 7.

---

## Ejercicio 4 — Provocar y diagnosticar: ImagePullBackOff

**Comandos:**

```bash
k set image deploy/web nginx=nginx:no-existo
k get pod
k get events
k rollout undo deploy/web
k get pods
```

**Resultado:**

```
NAME                   READY   STATUS              AGE
web-65d846d465-dhk9q   1/1     Running             3m40s
web-65d846d465-fkqm8   1/1     Running             3m44s
web-65d846d465-gtzlq   1/1     Running             3m42s
web-75649d6cfc-qt8b7   0/1     ImagePullBackOff    14s
```

Events:
```
Warning  Failed  Error: ErrImagePull
Warning  Failed  Failed to pull image "nginx:no-existo": not found
Warning  Failed  Error: ImagePullBackOff
Normal   BackOff Back-off pulling image "nginx:no-existo"
```

"Los Pods nuevos quedan en ErrImagePull → ImagePullBackOff. Los viejos siguen corriendo por la política de rollout."

> **Correcto.** ✓ Esto es lo importante: el Deployment no mata los Pods viejos si el nuevo RS no levanta. `maxUnavailable=25%` con 3 réplicas = 0 pods pueden caer (redondea para abajo), así que los 3 viejos se mantienen mientras el nuevo falla.
>
> En el examen la secuencia de diagnóstico es exactamente la que seguiste: `k get pod` → ver que hay un pod en `ImagePullBackOff` mientras los viejos siguen `Running` → `k get events` (o `k describe pod`) → leer el error → rollback o corregir imagen.

---

## Ejercicio 5 — Provocar y diagnosticar: CrashLoopBackOff

**Comandos:**

```bash
k run crasher --image=busybox --dry-run=client -o yaml > crasher.yaml
# vim crasher.yaml → agregar command: ["sh", "-c", "exit 1"]
k apply -f crasher.yaml
k get pod crasher
k logs pod/crasher
k logs crasher --previous
k describe pod/crasher
```

**YAML aplicado:**

```yaml
containers:
- image: busybox
  name: crasher
  command: ["sh", "-c", "exit 1"]
```

**Resultado:**

```
NAME      READY   STATUS   RESTARTS      AGE
crasher   0/1     Error    2 (25s ago)   32s

k logs crasher → (vacío)
k logs crasher --previous → unable to retrieve container logs
```

Describe muestra:
```
State:      Waiting - CrashLoopBackOff
Last State: Terminated - Exit Code: 1
Restart Count: 3
Events: Warning BackOff - Back-off restarting failed container
```

"CrashLoopBackOff. `k logs` no imprime nada. `--previous` es para ver logs de un pod ya eliminado."

> **Casi correcto, pero la definición de `--previous` es imprecisa.**
>
> `--previous` no es para pods eliminados — es para ver los logs del **container anterior** dentro del mismo Pod que sigue existiendo. Cuando el container crashea y se reinicia, `k logs` muestra el container nuevo (que puede estar vacío o recién arrancar). `k logs --previous` muestra lo que imprimió la instancia que murió.
>
> En este caso `--previous` falló con "unable to retrieve" porque `exit 1` no imprime nada — no hay logs para recuperar, ni del anterior ni del actual.
>
> El diagnóstico real de CrashLoopBackOff viene del `describe`: `Last State: Terminated, Exit Code: 1`. Eso te dice que el proceso terminó con error. Para apps reales que sí imprimen logs, `--previous` es indispensable.
>
> **Regla:** `k logs <pod> --previous` → logs del container anterior (mismo pod, sigue vivo pero crasheó). Distinto de `k logs <pod-eliminado>` que directamente falla.

---

## Ejercicio 6 — Provocar y diagnosticar: CreateContainerConfigError

**Comandos:**

```bash
# reutilizó crasher.yaml agregando secretKeyRef a secret inexistente
k apply -f crasher.yaml
k get pods
k describe pod/crasher
```

**YAML aplicado:**

```yaml
env:
- name: Crasher
  valueFrom:
   secretKeyRef:
    name: no-existo
    key: no-existo-key
```

**Resultado:**

```
NAME      READY   STATUS                       RESTARTS
crasher   0/1     CreateContainerConfigError   0

Events:
Warning  Failed  Error: secret "no-existo" not found
```

> **Correcto.** ✓ Estado: `CreateContainerConfigError`. Línea del describe que da la causa: `Error: secret "no-existo" not found` en Events. Sin ambigüedad.

---

## Ejercicio 7 — Rollback a revisión específica

**Comandos:**

```bash
k rollout history deploy/web
k rollout undo deploy/web --to-revision=1   # error: revision 1 not found
k rollout undo deploy/web --to-revision=2   # correcto
k get pod
```

**Resultado:**

```
REVISION  CHANGE-CAUSE
2         <none>
4         <none>
5         <none>

error: unable to find specified revision 1 in history

deployment.apps/web rolled back  (a revisión 2 = nginx:1.27)
```

"Estaba en revisión 5, lo pasé a la 2 (nginx:1.27). La revisión 1 ya no existía en el historial."

> **Correcto en ejecución.** ✓ La revisión 1 desapareció porque el historial por defecto guarda las últimas N revisiones y los rollbacks van borrando las más viejas a medida que se crean nuevas. El error `unable to find specified revision` es exactamente lo que corresponde ver.
>
> La observación "al hacer rollout vuelvo al pod-template hash de la revisión especificada" es correcta — Kubernetes escala el RS que corresponde a esa revisión.

---

## Ejercicio 8 — Validación final

No completado.

```bash
k get deploy,rs,pod -o wide
k rollout history deploy/web
```

---

## Postmortem (20 min)

```
# CKA daily log — 2026-06-25

Tiempo estudiado:
Tema: Rollouts + Debugging
Que resolví:
Que me trabó:
Que repito mañana:
```

```
# ImagePullBackOff
Síntoma:    pod en ErrImagePull → ImagePullBackOff, pods viejos siguen Running
Diagnóstico: k get pod + k describe pod → Events: failed to pull image
Causa:      imagen o tag incorrecto / registry inaccesible
Fix:        k rollout undo deploy/<nombre>
            o k set image deploy/<nombre> <container>=<imagen-correcta>
Validación: k rollout status + k describe pod | grep Image

# CrashLoopBackOff
Síntoma:    pod alterna Running/Error/CrashLoopBackOff, RESTARTS sube
Diagnóstico: k describe pod → Last State: Terminated, Exit Code: N
             k logs <pod> --previous  (si la app imprime algo antes de morir)
Causa:      process exits (command inválido, error de app, config faltante)
Fix:        corregir command/args en el YAML, borrar y recrear el Pod
Validación: k get pod → Running, RESTARTS = 0

# CreateContainerConfigError
Síntoma:    pod en CreateContainerConfigError, RESTARTS = 0
Diagnóstico: k describe pod → Events: secret/configmap "X" not found
Causa:      CM o Secret referenciado no existe o nombre incorrecto
Fix:        crear el objeto faltante o corregir el nombre en el spec
Validación: k get pod → Running
```
