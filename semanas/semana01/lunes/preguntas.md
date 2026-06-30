# Preguntas de teoría — Lunes 22/06

---

## Pregunta 1 — El objeto correcto

> Tenés que crear un Pod llamado `api` con imagen `python:3.11`. ¿Qué comando usás y por qué no usás `kubectl create deploy api --image=python:3.11`?

### Tu respuesta
No uso `create deploy` porque crea un Deployment, y el objetivo es solo crear un Pod. Un Pod puede crearse independientemente de un Deployment.

Comando: `kubectl run --image python:3.11 --ns cka-python`

### Corrección

**Concepto: correcto.** La distinción `run` vs `create deploy` la tenés clara.

**Comando: dos errores de sintaxis.**

1. Le falta el nombre del Pod — `kubectl run` lo requiere como primer argumento posicional.
2. El flag de namespace no es `--ns`, es `-n` (o `--namespace`).

Forma correcta:

```bash
k run api --image=python:3.11 -n cka-w1
```

Este es el tipo de error que en el examen te deja el Pod sin crear y sin error obvio. **Memorizar: `k run <nombre> --image=<imagen>`.**

---

## Pregunta 2 — El flujo dry-run

> ¿Por qué este flujo es mejor que crear el recurso directamente?
>
> ```bash
> k run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
> k apply -f pod.yaml
> ```

### Tu respuesta
El flujo genera un YAML base que podés modificar con vim antes de aplicar. Crear directo desde comando es más rápido pero perdés flexibilidad y si querés modificar algo después es más difícil.

### Corrección

**Bien.** Capturaste la ventaja principal: tener el archivo para editar.

Dos puntos que no mencionaste y son importantes para el examen:

1. **`kubectl run` tiene opciones limitadas.** Si la pregunta pide agregar un volumen, un initContainer, `resources.limits`, o cualquier campo que el comando imperativo no soporta, la única salida es generar el YAML y editarlo. Sin el archivo, estás atascado.

2. **Podés re-aplicar con `k apply -f`.** Si cometés un error y necesitás corregir, editás el archivo y re-aplicás. Sin archivo tenés que reconstruir el comando de memoria.

Regla para el examen:

> Si el recurso es simple y el comando lo soporta todo → podés aplicar directo.  
> Si necesitás cualquier campo extra → siempre pasá por `--dry-run=client -o yaml > archivo.yaml`.

---

## Pregunta 3 — La cadena

> Creaste un Deployment `web` con 3 réplicas. ¿Cómo se llama el ReplicaSet que crea? ¿Y cómo se llaman los Pods?

### Tu respuesta
Entendés que el ReplicaSet se llama igual que el Deployment. No conocés el patrón de nombres.

### Corrección

**Incorrecto.** Kubernetes agrega hashes automáticos en cada nivel. El patrón es:

```
Deployment:   web
ReplicaSet:   web-<hash-del-template>          ej: web-7d9f4b8c7
Pod:          web-<hash-del-template>-<hash>   ej: web-7d9f4b8c7-x9kp2
```

El hash del ReplicaSet viene del hash del pod template spec. Si cambiás la imagen (rolling update), se crea un **nuevo** ReplicaSet con un hash distinto — el viejo queda como historial de rollback.

**Por qué importa en la práctica:**

- Cuando hacés `k get rs`, vas a ver un nombre raro — es normal, no es un error.
- Cuando hacés rollback, el Deployment escala el RS viejo de vuelta a 3 y el nuevo a 0.
- **Nunca editás el ReplicaSet directamente.** Editás el Deployment; él regenera el RS.

Comandos para ver la cadena el lunes:

```bash
k get deploy,rs,pod -o wide
k describe deploy web        # muestra qué RS controla
k describe rs <nombre-rs>    # muestra qué Pods controla
```

---

## Pregunta 4 — El experimento del lunes

> Si borrás un Pod del Deployment, ¿qué pasa? ¿Qué componente es responsable?

### Tu respuesta
El ReplicaSet controller vuelve a crear el Pod porque vela por la alta disponibilidad y para que el estado real coincida con lo definido.

### Corrección

**Correcto en concepto.** La lógica es exactamente esa: el ReplicaSet tiene un loop de reconciliación que compara `replicas deseadas` vs `pods existentes`. Si detecta que hay menos de lo pedido, crea uno nuevo.

Un detalle de terminología: en Kubernetes se llama **reconciliation loop** o **control loop**. El componente que lo corre es el `kube-controller-manager` (que contiene, entre otros, el ReplicaSet controller).

Lo que vas a ver en el lab:

```bash
k delete pod web-7d9f4b8c7-x9kp2
k get pod --watch    # el pod anterior pasa a Terminating, uno nuevo aparece casi inmediatamente
```

---

## Pregunta 5 — Dos formas de escalar

> Tenés un Deployment `web` con 3 réplicas. Nombrá dos formas de llevarlo a 5 sin editar YAML a mano.

### Tu respuesta
1. `k run --image=nginx --replicas=5 --ns nginx`
2. `k edit --deploy/replicaset=nginx --replicas=5 --ns nginx`

### Corrección

**Ambas incorrectas.** `kubectl run` crea un Pod nuevo, no escala uno existente. `kubectl edit` abre el YAML en el editor (= editar YAML a mano).

Las dos formas correctas:

```bash
# 1. kubectl scale — el comando específico para escalar
k scale deploy/web --replicas=5

# 2. kubectl patch — modifica un campo puntual sin abrir el editor
k patch deploy/web -p '{"spec":{"replicas":5}}'
```

`kubectl scale` es el que vas a usar el 95% de las veces. `kubectl patch` es útil cuando en el examen te piden modificar un campo específico sin tocar el YAML completo (lo vas a ver en Fase 3 con PriorityClass).

**`kubectl edit`** también funciona, pero implica editar el YAML en vim — la pregunta lo excluía explícitamente.
