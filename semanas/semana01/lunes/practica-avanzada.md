# Práctica avanzada — Lunes 22/06

Mismo namespace: `cka-w1`. Hacer después de completar `practica.md`.

---

## Ejercicio A — YAML editado: Deployment con resource limits y label custom

Generar el YAML de un Deployment llamado `api` con imagen `nginx` y 2 réplicas usando dry-run. **No aplicar todavía.**

Antes de aplicar, editar el archivo para agregar estos dos campos al container:

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "200m"
```

Y agregar este label al pod template (dentro de `spec.template.metadata.labels`, no en el Deployment):

```yaml
env: dev
```

Aplicar y verificar que:

1. Los Pods tienen el label `env=dev`.
2. Los recursos están presentes en el container.

```bash
k get pod --show-labels
k describe pod <nombre-pod>    # buscar "Limits" y "Requests" en el output
```

**Pregunta:** ¿Por qué el label `env: dev` tiene que ir en `spec.template.metadata.labels` y no en `metadata.labels` del Deployment?

**Respuesta:**

`metadata.labels` son labels del objeto Deployment en sí — sirven para encontrar o filtrar el Deployment.
`spec.template.metadata.labels` son los labels que heredan los Pods cuando se crean.

Si el label `env: dev` va solo en `metadata.labels`, el Deployment lo tiene pero los Pods no. Un Service con `selector: env: dev` no encontraría a los Pods.

> **Correcto.** La segunda revisión que hiciste es la respuesta precisa. El primer razonamiento (labels para conectar recursos) también es válido como contexto general, pero la pregunta apuntaba específicamente a la diferencia entre los dos niveles de `metadata.labels` en un Deployment.
>
> **Sin output de validación.** No quedó registrado el resultado de `k get pod --show-labels` ni el `k describe pod`. Para el próximo ejercicio del mismo tipo: validar y pegar el output antes de continuar — en el examen no se da el punto si no se verifica.

---

## Ejercicio B — Troubleshoot: Deployment con 0 Pods Ready

Crear el siguiente archivo `broken-deploy.yaml` y aplicarlo:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken
  namespace: cka-w1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
```

**Resultado al aplicar:**

```
The Deployment "broken" is invalid: spec.template.metadata.labels: Invalid value:
map[string]string{"app":"web"}: `selector` does not match template `labels`
```

Causa identificada: el `selector.matchLabels` tiene `app: backend` pero los labels del pod template tienen `app: web`. Kubernetes rechaza el manifiesto en el momento del apply.

Fix: cambiar el selector de `backend` a `web` (o viceversa) para que coincidan.

```
deployment.apps/broken created
broken   3/3     3            3           5s
```

> **Correcto en diagnóstico y fix.**
>
> **Dato útil:** en este caso el API server rechazó el YAML antes de crear nada — es una validación de admisión. Kubernetes nunca permitiría un Deployment donde el selector no matchea el template, porque el RS resultante nunca podría adoptar sus propios Pods. No es un error silencioso: siempre explota en el apply.
>
> En el examen podés encontrar esta situación de dos formas: el YAML ya está aplicado y los Pods no existen (alguien lo creó con una versión vieja de kubectl que no validaba), o te dan el YAML para aplicar y falla. En ambos casos el diagnóstico es el mismo: comparar `selector.matchLabels` con `spec.template.metadata.labels`.

---

## Ejercicio C — ReplicaSet sin Deployment: entender la diferencia

Crear un ReplicaSet directamente (sin Deployment) con este manifiesto:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: rs-solo
  namespace: cka-w1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: rs-solo
  template:
    metadata:
      labels:
        app: rs-solo
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

Con el RS corriendo, intentar actualizar la imagen a `nginx:1.27` con:

```bash
k set image rs/rs-solo nginx=nginx:1.27
```

Verificar qué pasó con los Pods existentes:

```bash
k get pod -o wide
k describe pod <nombre-pod>    # ¿qué imagen tiene?
```

Borrar uno de los Pods a mano y observar qué imagen tiene el Pod de reemplazo.

**Preguntas a responder:**

1. ¿Los Pods existentes cambiaron de imagen después del `set image`?

   No, no cambiaron.

2. ¿El Pod nuevo (el de reemplazo) usa la imagen vieja o la nueva?

   Sí, el Pod nuevo usó la imagen nueva (`nginx:1.27`).

3. ¿Por qué un Deployment sí actualiza los Pods al cambiar la imagen y un ReplicaSet no?

   Porque el Deployment, cuando detecta un cambio en el pod template, levanta un nuevo pod con la imagen nueva y una vez ok borra el viejo. El ReplicaSet solo maneja disponibilidad (cantidad de réplicas), ante cambios de imagen no hace nada con los Pods existentes.

> **Parcialmente correcto. El concepto general está bien, pero el mecanismo del Deployment es más preciso que eso:**
>
> Cuando cambiás la imagen en un Deployment, el pod template cambia → su hash cambia → el Deployment controller crea un **ReplicaSet nuevo** con el nuevo hash. Escala el RS nuevo de 0 a N mientras escala el RS viejo de N a 0. Eso es el rolling update. Los Pods viejos no se "modifican" — se crean Pods nuevos en un RS nuevo y los viejos se terminan.
>
> En el RS directo: `k set image rs/rs-solo nginx=nginx:1.27` actualiza el template del RS, pero el RS controller solo cuenta Pods — no compara la imagen de los Pods existentes con la del template. Los Pods existentes quedan intactos. Solo cuando se crea un Pod nuevo (por reemplazo o scale-up) se usa el template actualizado.
>
> **Resumen de la diferencia:**
> - RS controller: "¿hay N pods con mi selector? Sí → no hago nada."
> - Deployment controller: "¿cambió el pod template? Sí → creo un RS nuevo y migro réplicas."
