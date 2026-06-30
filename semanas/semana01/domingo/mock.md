# Mini-mock 1 — Domingo 28/06

Duración: 90 minutos resolución + 60 minutos corrección.  
Namespace de trabajo: `mock1`  
Reglas: sin AI, sin apuntes propios, documentación oficial permitida.

Cronometrar cada tarea. Anotar tiempo real al lado del número.

---

## Setup inicial (no cuenta en el tiempo)

```bash
k create ns mock1
kns mock1
```

---

## Tareas

### Tarea 1 — Deployment básico

Crear un Deployment llamado `frontend` con imagen `nginx:1.25` y 3 réplicas en el namespace `mock1`.

Validar que los 3 Pods estén `Running`.

Tiempo: 19-20 seg

```bash
k create deploy frontend --image=nginx:1.25 --replicas=3 --namespace=mock1
k get pod
```

```
NAME                        READY   STATUS    RESTARTS   AGE
frontend-76598bfbdf-nvrbm   1/1     Running   0          3s
frontend-76598bfbdf-q8vlq   1/1     Running   0          3s
frontend-76598bfbdf-s8zrl   1/1     Running   0          3s
```

> **Correcto.** ✓ 19 segundos es excelente para la T1.
>
> Nota menor: usaste `--namespace=mock1` aunque el contexto ya estaba seteado a `mock1`. En el examen el contexto se setea antes de cada tarea — confiar en él evita flags de más. Pero es correcto igual.

---

### Tarea 2 — Exponer con ClusterIP

Exponer el Deployment `frontend` con un Service ClusterIP llamado `frontend-svc` en el puerto 80.

Verificar que el Service tiene endpoints.

Tiempo: 52-54 seg

```bash
k expose deploy frontend --name=frontend-svc --type=ClusterIp --port=80   # error
k expose deploy frontend --name=frontend-svc --type=ClusterIP --port=80
k get svc,endpoints
```

```
NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
service/frontend-svc   ClusterIP   10.96.84.185   <none>        80/TCP    6s

NAME                     ENDPOINTS                                   AGE
endpoints/frontend-svc   10.244.1.3:80,10.244.1.4:80,10.244.2.4:80   6s
```

> **Correcto.** ✓ Endpoints con 3 IPs = selector matchea los 3 Pods.
>
> El typo `ClusterIp` es muy común — Kubernetes es case-sensitive en los tipos de Service. Para evitarlo en el examen: `ClusterIP` es todo en mayúsculas excepto la `P`. O directamente omitir `--type` ya que ClusterIP es el default: `k expose deploy frontend --name=frontend-svc --port=80`.

---

### Tarea 3 — Exponer con NodePort

Crear un Service NodePort llamado `frontend-np` que apunte al mismo Deployment `frontend` en el puerto 30080.

Validar acceso desde fuera del cluster (o describir el Service).

Tiempo: ~1 min (tiempo borrado accidentalmente)

```bash
k describe svc/frontend-np
```

```
Type:      NodePort
Port:      <unset>  30080/TCP
TargetPort: 30080/TCP
NodePort:  <unset>  30329/TCP
Endpoints: 10.244.2.4:30080,10.244.1.3:30080,10.244.1.4:30080
```

"Aun así no estoy seguro de haberlo hecho bien."

> **Parcialmente correcto — dos problemas.**
>
> **Problema 1 — nodePort asignado aleatoriamente:** La tarea pedía el puerto externo en `30080`, pero el NodePort quedó en `30329` (asignado al azar). Para fijarlo hay que especificarlo en YAML o usar `--node-port`:
> ```bash
> k expose deploy frontend --name=frontend-np --type=NodePort --port=80 --target-port=80 --node-port=30080
> ```
> O en YAML agregar `nodePort: 30080` bajo el `port`.
>
> **Problema 2 — targetPort incorrecto:** nginx escucha en el puerto **80**, no en el 30080. El `TargetPort: 30080/TCP` que muestra el describe significa que kube-proxy intenta conectar al Pod en el puerto 30080, que no existe en nginx. El tráfico llegaría al NodePort pero no pasaría al container.
>
> El comando correcto:
> ```bash
> k expose deploy frontend --name=frontend-np --type=NodePort --port=80 --target-port=80 --node-port=30080
> ```
> Esto da: `Port=80, TargetPort=80, NodePort=30080`.

---

### Tarea 4 — ConfigMap como variable de entorno

Crear un ConfigMap llamado `app-env` con las keys `APP_ENV=production` y `LOG_LEVEL=warn`.

Crear un Deployment `api` con imagen `nginx` que inyecte **solo** `APP_ENV` como variable de entorno `ENV`.

Verificar con `k exec` que `ENV=production` dentro del Pod.

Tiempo: 6:45 min

```bash
cat api.yaml
```

```yaml
spec:
  containers:
  - image: nginx
    name: nginx
    env:
    - name: ENV
      valueFrom:
       configMapKeyRef:
        name: app-env
        key: APP_ENV
```

```bash
k get pods       # api-9b9b98559-rgt5q  1/1  Running
k exec pod/api-9b9b98559-rgt5q -- printenv ENV
```

```
production
```

> **Correcto.** ✓ El resultado es exacto — `ENV=production` inyectado desde el CM.
>
> El tiempo (6:45) fue alto por los errores de indentación YAML. Es el área a mejorar para la semana 2 — el bloque `configMapKeyRef` es uno de los que más se escribe en el CKA. Memorizá la estructura de memoria:
> ```yaml
> env:
> - name: NOMBRE_VAR
>   valueFrom:
>     configMapKeyRef:
>       name: nombre-cm
>       key: nombre-key
> ```
> El `printenv ENV` es la validación perfecta — más rápido que `env | grep ENV`.

---

### Tarea 5 — Secret como volumen

Crear un Secret llamado `db-creds` con la key `PASSWORD=supersecret`.

Crear un Pod standalone `db-client` con imagen `busybox` que monte `db-creds` en `/etc/creds`.

Verificar que `/etc/creds/PASSWORD` contiene `supersecret`.

Tiempo: 8:37 min (con docs, sin AI)

```bash
k exec pod/pod -- ls /etc/creds
k exec pod/pod -- cat /etc/creds/PASSWORD
```

```
PASSWORD
supersecret%
```

```yaml
# db-client.yaml (relevante)
spec:
  volumes:
  - name: db-vol
    secret:
     secretName: db-creds
  containers:
  - args:
    - db-client
    image: busybox
    name: pod
    volumeMounts:
    - name: db-vol
      mountPath: /etc/creds
    command: ["sh", "-c", "sleep 3600"]
```

> **Correcto en resultado.** ✓ El Secret está montado y el archivo contiene el valor correcto.
>
> Dos notas:
>
> **1. Nombre del Pod:** la tarea pedía `db-client` pero el Pod se llama `pod`. En el examen, si piden un nombre específico, es parte del criterio de corrección — puntaje parcial o sin puntaje dependiendo del evaluador.
>
> **2. `args: - db-client` en el YAML:** esta línea quedó del template del dry-run y no tiene efecto (el `command` la ignora), pero es YAML de más. Limpiar los artefactos del dry-run antes de aplicar es un hábito a desarrollar.

---

### Tarea 6 — Rolling update

Actualizar el Deployment `frontend` a `nginx:1.27` con un solo comando.

Verificar que el rollout completó y que los Pods usan la imagen nueva.

Tiempo: 1:10 min

```bash
k set image deploy/frontend nginx=nginx:1.27
k get pod
k describe pod/frontend-7bd544d499-jfwtw   # Image: nginx:1.27
k rollout history deploy/frontend          # REVISION 1 y 2
```

> **Correcto.** ✓ Sintaxis perfecta, validación con describe, historial revisado. 1:10 es un buen tiempo.

---

### Tarea 7 — Rollback

Volver el Deployment `frontend` a `nginx:1.25` usando el historial.

Verificar imagen actual de los Pods.

Tiempo: 38 seg

```bash
k rollout undo deploy/frontend
k rollout history deploy/frontend   # REVISION 2 y 3
k get pod
k describe pod/frontend-76598bfbdf-rjb2c   # Image: nginx:1.25
```

```
Image: nginx:1.25
```

> **Correcto.** ✓ 38 segundos. El describe confirma la imagen. Notaste que el Pod anterior (`jfwtw`) ya no existía — eso es esperado, el RS viejo lo terminó.

---

### Tarea 8 — Diagnosticar Pod roto

Diagnosticar el error de un Pod con secretKeyRef a un Secret inexistente.

Tiempo: no registrado

```
k run broken --image=nginx --env=PASSWORD --dry-run=client -o yaml | kubectl apply -f -
error: invalid env: PASSWORD
```

"Lo que me pasaste está mal. Pero hago: k get pod → reviso el estado, luego k describe pod/pod-name. Probablemente da CreateContainerConfigError. Eso marca que CM o Secret están mal, puede ser que no estén creados o mal referenciados."

> **El razonamiento es correcto, el ejercicio tenía un error de diseño.**
>
> El comando de ejemplo (`k run --env=PASSWORD`) estaba roto — `--env` requiere formato `KEY=VALUE`, no solo `KEY`. El error lo generó el ejemplo, no vos.
>
> La YAML correcta estaba en el ejercicio y había que aplicarla directamente:
> ```bash
> k apply -f broken.yaml
> k get pod broken          → CreateContainerConfigError
> k describe pod broken     → Events: secret "no-existe" not found
> ```
>
> El flujo de diagnóstico que describiste es exactamente correcto:
> 1. `k get pod` → `CreateContainerConfigError`
> 2. `k describe pod` → Events: `secret "no-existe" not found`
> 3. Fix: crear el Secret o corregir el nombre en el YAML

---

### Tarea 9 — Pod multi-container

Crear un Pod `logger` con `writer` (escribe fecha cada 2s) y `tail` (tail -f), volumen emptyDir compartido.

Tiempo: no registrado

```bash
k get pods/logger   # 2/2 Running
k logs logger -c tail
```

```
Tue Jun 30 00:41:47 UTC 2026
Tue Jun 30 00:41:49 UTC 2026
...
```

```yaml
# logger.yaml (relevante)
spec:
  volumes:
  - name: shared-vol
    emptyDir: {}
  containers:
  - name: writer
    image: busybox
    volumeMounts:
    - name: shared-vol
      mountPath: /data/
    command: ["sh", "-c", "while true; do date >> /data/date.log; sleep 2; done"]
  - name: tail
    image: busybox
    volumeMounts:
    - name: shared-vol
      mountPath: /data/
    command: ["sh", "-c", "tail -f /data/date.log"]
```

> **Correcto.** ✓ YAML limpio, validación correcta. La sintaxis del loop (`while true; do ... done`) sólida.
>
> Nota: el label del Pod quedó `run: pod` (del dry-run template). No afecta el funcionamiento pero es un artefacto a limpiar antes de aplicar.

---

### Tarea 10 — Guardar en YAML

Exportar Deployment `frontend` y Service `frontend-svc` a `resources.yaml`.

Tiempo: 8:10 min

Sin resultado registrado en el archivo.

> **Sin validación.** El tiempo registrado (8:10) está en el archivo pero el output del comando no aparece.
>
> El comando para hacerlo:
> ```bash
> k get deploy frontend -o yaml > resources.yaml
> k get svc frontend-svc -o yaml >> resources.yaml
> ```
> O con un separador YAML entre recursos:
> ```bash
> { k get deploy frontend -o yaml; echo "---"; k get svc frontend-svc -o yaml; } > resources.yaml
> ```

---

## Corrección

```
[✓] Tarea 1  — Hecho / Validado / 19-20 seg
[✓] Tarea 2  — Hecho / Validado / 52-54 seg (typo en ClusterIp)
[~] Tarea 3  — Hecho / Parcial / ~1 min (nodePort aleatorio, targetPort incorrecto)
[✓] Tarea 4  — Hecho / Validado / 6:45 min (lento por indentación)
[✓] Tarea 5  — Hecho / Validado / 8:37 min (nombre pod incorrecto)
[✓] Tarea 6  — Hecho / Validado / 1:10 min
[✓] Tarea 7  — Hecho / Validado / 38 seg
[~] Tarea 8  — Razonamiento correcto / No aplicado (ejercicio roto)
[✓] Tarea 9  — Hecho / Validado / no registrado
[?] Tarea 10 — No registrado
```

### Resultado: 7/10 completas + 2 parciales

### Qué busqué / me trabó:

```
- Indentación YAML en configMapKeyRef (T4) → consulté Claude
- T3 NodePort: no entendía cómo fijar el nodePort
- T5: docs para el volumen Secret
```

### Qué haría más rápido la próxima vez:

```
- Memorizar el bloque configMapKeyRef de memoria (no buscar en docs)
- Para NodePort con puerto fijo: --node-port=XXXXX
- Limpiar artefactos del dry-run (args, labels extra) antes de aplicar
- Registrar el tiempo de todas las tareas
```

### Errores a agregar al log:

```
- ClusterIp (minúscula p) → siempre ClusterIP
- NodePort: port ≠ targetPort ≠ nodePort son tres cosas distintas
  port = lo que expone el Service
  targetPort = puerto donde escucha el container (nginx = 80)
  nodePort = puerto externo en el nodo (30000-32767)
- $ENV sin comillas simples lo expande el shell local, no el container
```

---

## Criterio de aprobación

| Resultado | Lectura |
|---|---|
| 10/10 en < 60 min | Listo para avanzar a Semana 2 |
| 10/10 en 60-90 min | Bien, pero velocidad a mejorar |
| 8-9/10 | Repasar los que fallaron antes de la Semana 2 |
| < 8/10 | Repetir los temas flojos antes de avanzar |
