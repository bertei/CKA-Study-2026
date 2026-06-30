# Práctica — Viernes 26/06: Multi-container Pods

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
```

Aliases de la sesión:

```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
export dr='--dry-run=client -o yaml'
```

---

## Ejercicio 1 — Sidecar básico con emptyDir

Crear un Pod llamado `logger` con dos containers:

- `writer`: imagen `busybox`, escribe la fecha cada 2 segundos en `/var/log/shared/date.log`.
- `reader`: imagen `busybox`, hace `tail -f /var/log/shared/date.log`.
- Volumen `emptyDir` compartido entre ambos.

Validar que `k logs logger -c reader` muestra fechas actualizándose.

**Comandos:**

```bash
k run logger --image=busybox --dry-run=client -o yaml > logger.yaml
vim logger.yaml
k apply -f logger.yaml
k get pods -o wide
k describe pod/logger
k logs pod/logger -c reader
k exec pod/logger -c writer -- cat /var/log/shared/date.log
```

**Resultado:**

```
logger   2/2     Running   0   27s   10.244.2.10   kind-cka-worker2

# reader muestra fechas:
Sat Jun 27 18:58:31 UTC 2026
Sat Jun 27 18:58:33 UTC 2026
Sat Jun 27 18:58:35 UTC 2026
Sat Jun 27 18:58:37 UTC 2026

# exec al writer confirma el archivo:
Sat Jun 27 18:58:31 UTC 2026
Sat Jun 27 18:58:33 UTC 2026
Sat Jun 27 18:58:35 UTC 2026
```

Errores en el camino:
```
k logs pod/writer          → error: pods "writer" not found  (writer es container, no pod)
k logs pod/logger -c writter → error: container writter is not valid  (typo)
```

> **Correcto.** ✓ El Pod arrancó con 2/2 Running, el volumen compartido funciona, y los logs del `reader` muestran las fechas del `writer`.
>
> Los dos errores del camino son los más comunes con multi-container: confundir el nombre del Pod con el del container, y typos en `-c`. En el examen acordate: `k logs <pod> -c <container>` — el pod es `logger`, el container es `writer` o `reader`.

---

## Ejercicio 2 — Exec en container específico

Sin recrear el Pod del ejercicio 1:

1. Verificar que el archivo `/var/log/shared/date.log` existe dentro de `writer`.
2. Ver las últimas 5 líneas desde `reader`.

**Comandos:**

```bash
k exec pod/logger -c writer -- ls /var/log/shared
k exec pod/logger -c reader -- tail 5 -f /var/log/shared/date.log
```

**Resultado:**

```
date.log

tail: can't open '5': No such file or directory
Sat Jun 27 19:03:03 UTC 2026
Sat Jun 27 19:03:05 UTC 2026
...
```

> **Casi correcto.** El archivo existe ✓ y el tail siguió mostrando líneas, pero la sintaxis está mal.
>
> `tail 5 -f archivo` → busybox interpreta `5` como un nombre de archivo (no lo encuentra) y `-f` lo aplica al archivo real. Por eso el error + igual sigue funcionando parcialmente.
>
> La sintaxis correcta:
> ```bash
> tail -n 5 -f /var/log/shared/date.log   # forma larga
> tail -5 -f /var/log/shared/date.log     # forma corta
> ```
> En el examen el `tail -f` sin `-n` es suficiente — rara vez piden exactamente las últimas N líneas con follow.

---

## Ejercicio 3 — Sidecar con ConfigMap

Crear un Pod `configed` con:

- `writer`: escribe en `/data/out.txt` el valor de la variable de entorno `MSG` cada 3 segundos.
- `reader`: hace `tail -f /data/out.txt`.
- `MSG` viene de un ConfigMap llamado `msg-config` con key `MSG=hello-from-config`.
- Volumen `emptyDir` entre ambos containers.

Validar que los logs de `reader` muestran el mensaje del ConfigMap.

**Comandos:**

```bash
k create cm msg-config --from-literal=MSG=hello-from-config
k run configed --image=busybox --dry-run=client -o yaml > configed.yaml
vim configed.yaml
k apply -f configed.yaml
k logs pod/configed -c reader
k exec pod/configed -c writer -- ls /data/
k exec pod/configed -c reader -- cat /data/out.txt
```

**YAML aplicado:**

```yaml
spec:
  volumes:
  - name: empty-dir
    emptyDir: {}
  containers:
  - image: busybox
    name: writer
    volumeMounts:
    - name: empty-dir
      mountPath: /data/
    envFrom:
    - configMapRef:
       name: msg-config
    command: ["sh", "-c", "while true; do echo $MSG >> /data/out.txt; sleep 3; done"]
  - image: busybox
    name: reader
    volumeMounts:
    - name: empty-dir
      mountPath: /data/
    envFrom:
    - configMapRef:
       name: msg-config
    command: ["sh", "-c", "tail -f /data/out.txt"]
```

**Resultado:**

```
# reader logs:
hello-from-config
hello-from-config
...

# exec confirma el archivo:
hello-from-config (x20)
```

> **Correcto.** ✓ ConfigMap inyectado correctamente, `echo $MSG` escribe el valor, `reader` lo sigue con tail.
>
> Dos notas menores:
> - El `envFrom` en `reader` es innecesario — reader solo hace `tail -f` y no usa `MSG`. Funciona igual, pero en examen es YAML de más.
> - `mountPath: /data/` con trailing slash funciona, pero la convención es sin barra final: `mountPath: /data`. No causa error, pero es prolijidad.

---

## Ejercicio 4 — Init Container básico

Crear un Pod `init-demo` con:

- Un init container `init-setup` (imagen `busybox`) que escribe `ready` en `/workdir/status.txt` y termina.
- Un container principal `app` (imagen `nginx`) que monta el mismo volumen en `/usr/share/nginx/html`.

Validar:
- El Pod arranca correctamente (`Running`).
- El archivo `/usr/share/nginx/html/status.txt` existe dentro de `app`.

**Comandos:**

```bash
vim init-setup.yaml
k apply -f init-setup.yaml
k exec pod/init-demo -c app -- ls usr/shared/nginx
k exec pod/init-demo -c app -- ls usr/shared/nginx/html
k exec pod/init-demo -c app -- cat usr/shared/nginx/html/status.txt
```

**YAML aplicado:**

```yaml
spec:
  volumes:
  - name: shared-vol
    emptyDir: {}
  initContainers:
  - image: busybox
    name: init-setup
    volumeMounts:
    - name: shared-vol
      mountPath: /workdir/
    command: ["sh", "-c", "echo 'ready' > /workdir/status.txt"]
  containers:
  - image: busybox
    name: app
    volumeMounts:
    - name: shared-vol
      mountPath: /usr/shared/nginx/html
    command: ["sh", "-c", "sleep 3600"]
```

**Resultado:**

```
ls usr/shared/nginx       → html
ls usr/shared/nginx/html  → status.txt
cat ...status.txt         → ready
```

> **Correcto en resultado.** ✓ El init container escribió el archivo, el container principal lo puede leer — el patrón funciona.
>
> Tres notas:
>
> **1. Imagen `busybox` vs `nginx`:** el ejercicio pedía `nginx` como imagen del `app`, pero usaste `busybox` con `sleep 3600`. Para validar el archivo alcanza con busybox — es válido. En el CKA si la pregunta dice `nginx`, usá `nginx`.
>
> **2. Path `/usr/shared/nginx/html` vs `/usr/share/nginx/html`:** el path real de nginx es `/usr/share/nginx/html` (sin la `d` en `share`). Como usaste busybox, el mountPath puede ser cualquier ruta — esto no importó. Con la imagen `nginx` sí importa si querés que sirva el archivo.
>
> **3. Rutas relativas en exec:** `ls usr/shared/nginx` sin `/` inicial funciona porque el cwd del container era `/`. Pero la práctica correcta es siempre rutas absolutas: `ls /usr/shared/nginx`. En el examen con rutas ambiguas, ponerle el `/` al inicio evita confusiones.

---

## Ejercicio 5 — Init Container que falla

Modificar el Pod `init-demo` para que el init container ejecute `exit 1` en lugar de escribir el archivo.

Observar el estado del Pod. Identificar el estado exacto y el evento que explica la falla.

**Comandos:**

```bash
vim init-setup.yaml   # cambiar command a exit 1
k apply -f init-setup.yaml
k get pod init-demo
k describe pod/init-demo
k logs pod/init-demo -c init-setup
```

**Resultado:**

```
NAME        READY   STATUS                  RESTARTS     AGE
init-demo   0/1     Init:CrashLoopBackOff   1 (6s ago)   9s
```

describe → Init Containers:
```
State:      Waiting - CrashLoopBackOff
Last State: Terminated - Exit Code: 2
```

describe → Containers:
```
app → State: Waiting - PodInitializing   (nunca arrancó)
```

Events:
```
Warning  BackOff  Back-off restarting failed container init-setup
```

logs init-setup:
```
sh: line 0: syntax error: unterminated quoted string
```

> **Correcto en observación, con un detalle en el YAML.**
>
> El YAML se corrompió durante la edición en vim — el command quedó como `echo 'ready''''???rompotodo > /workdir/status.txt` en lugar de `exit 1`. Por eso el exit code es `2` (error de sintaxis de shell) y no `1`.
>
> **Pero los estados observados son exactamente los que tenés que conocer para el CKA:**
> - Pod en `Init:CrashLoopBackOff` ✓
> - Container `app` en `PodInitializing` (nunca arranca si el init falla) ✓
> - Events con `BackOff restarting failed container` ✓
>
> El command correcto hubiera sido:
> ```yaml
> command: ["sh", "-c", "exit 1"]
> ```
> Tip para el examen: cuando editás un command en vim, borrá la línea completa con `dd` y reescribila en lugar de editarla inline — evita que queden caracteres colgados.

---

## Ejercicio 6 — Init Container que espera

No completado.

```bash
# Referencia para repaso:
k run waiter --image=nginx --dry-run=client -o yaml > waiter.yaml
# Agregar initContainer con:
# command: ["sh", "-c", "until nslookup web-svc; do echo waiting; sleep 2; done"]
k apply -f waiter.yaml
k get pod waiter   # → Init:0/1 mientras web-svc no existe
k get svc web-svc  # verificar si existe del martes
k get pod waiter   # → Running una vez que el Service resuelve
```

---

## Ejercicio 7 — Multi-container: troubleshooting

```
El Pod "broken-multi" is invalid: spec.containers[1].volumeMounts[1].name: Not found: "extra-vol"
```

"Armaste mal el ejercicio y el aplicar ya me dijo donde estaba el error. El error está en que el container `consumer` apunta a un volumen que no existe llamado `extra-vol`."

> **Correcto, y la observación sobre el ejercicio es válida.** ✓
>
> El error de `extra-vol` sin declarar en `volumes` es detectado por el API server en el momento del apply — la validación del spec ocurre antes de que el Pod llegue a schedulear. Por eso `k describe pod` no era necesario: el Pod nunca se creó.
>
> Hay dos capas de detección:
> - **API server validation (apply):** errores de estructura — volumen referenciado que no existe, campo inválido, tipo incorrecto. El apply falla directamente.
> - **kubelet / runtime (describe):** errores en tiempo de ejecución — imagen no encontrada, CM/Secret faltante, command inválido. El Pod se crea pero falla al arrancar.
>
> En el examen, si el `apply` falla con un error de validación, no hace falta ir al describe. Si el apply pasa pero el Pod no levanta, ahí sí.

---

## Ejercicio 8 — Validación final

No completado.

```bash
k get pod -o wide
k describe pod logger
k describe pod init-demo
k logs logger -c reader | tail -5
```

---

## Postmortem (20 min)

```
# CKA daily log — 2026-06-26

Tiempo estudiado:
Tema: Multi-container Pods
Que resolví:
Que me trabó:
Que repito mañana:
```

```
# Sidecar
Patrón:     dos containers corriendo en paralelo, comparten volumen
Volumen:    emptyDir para datos efímeros dentro del Pod
Logs:       k logs <pod> -c <container>
Exec:       k exec <pod> -c <container> -- <cmd>

# Init Container
Patrón:     corre antes del main, debe terminar con exit 0
Estado:     Init:0/1 mientras espera, Init:CrashLoopBackOff si falla
App:        queda en PodInitializing hasta que todos los init terminan
Diagnóstico: k describe pod → Init Containers + Events

# emptyDir
Scope:      vive con el Pod, no persiste si el Pod se elimina
Uso:        compartir archivos entre containers del mismo Pod
Config:     emptyDir: {} (sin campos adicionales para el caso básico)

# Errores comunes
tail 5 -f       → mal. Usar: tail -n 5 -f  o  tail -5 -f
k logs pod/writer  → mal si writer es container, no pod
mountPath: /data/  → trailing slash funciona pero no es convención
```
