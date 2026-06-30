---
date: 2026-06-22
type: runbook
status: active
tags: [cka, kubernetes, estudio]
---

# Semana 1 — 22/06 al 28/06

> Esta semana no busca profundidad. Busca **arrancar, instalar rutina y recuperar dedos**.

Relacionado: [[plan_estudio_cka_2026]]

---

## Reglas de oro (leer antes de cada sesión)

1. **Sin AI/MCP durante el lab.** Solo doc oficial: https://kubernetes.io/docs/
2. **Cronometrar.** El examen es contra reloj. Mirá el reloj al empezar cada lab.
3. **Validar siempre.** Un lab no está "hecho" hasta que lo comprobás con `get/describe/logs/events`.
4. **Anotar errores.** Lo que se rompió va a `../mistakes/`. El error de hoy es el lab de mañana.
5. Recién **después** del lab podés usar AI para entender qué falló y mejorar notas.

Estructura diaria (105 min): **15 teoría → 70 práctica → 20 postmortem**.

---

## Pre-flight (correr al inicio de CADA sesión)

El reflejo que querés tener automático para el examen: saber siempre dónde estás parado.

```bash
docker ps                         # el cluster kind está arriba?
k config current-context          # debe decir: kind-kind-cka
k get nodes                       # 3 nodos Ready?
k create ns cka-w1                # namespace de trabajo de la semana (si no existe)
kns cka-w1                        # fijar namespace por defecto en el contexto
```

Si el cluster no está, levantarlo:
```bash
kind create cluster --config ~/Desktop/Personal-projects/Berna-Vault/Personal/Projects/CKA-2026/kind/cka-cluster.yaml
```

Aliases mínimos de la sesión (recrear cada vez, así te salen de memoria):
```bash
alias k=kubectl
alias kns='kubectl config set-context --current --namespace'
export dr='--dry-run=client -o yaml'   # úsalo así: k run nginx --image=nginx $dr > pod.yaml
```

---

## Lunes 22/06 — setup + kubectl básico

### Teoría (15 min)

- **Pod**: la unidad mínima que schedulea Kubernetes. No corrés contenedores sueltos, corrés Pods que contienen contenedores. → https://kubernetes.io/docs/concepts/workloads/pods/
- **Deployment**: maneja un ReplicaSet, que maneja Pods. *Gotcha*: vos editás el Deployment; nunca toques el ReplicaSet ni los Pods a mano. → https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- **`--dry-run=client -o yaml`**: genera el YAML sin crear nada. *Gotcha clave del examen*: casi nunca escribas YAML a mano, generalo con esto y editá lo mínimo. → https://kubernetes.io/docs/reference/kubectl/
- **`kubectl run` vs `kubectl create deploy`**: `run` crea un Pod; `create deploy` crea un Deployment. No los confundas.

### Práctica (70 min)

1. Crear un Pod `nginx` **generando primero el YAML** con dry-run, guardándolo a archivo, y aplicándolo (no con `run` directo).
2. Crear un Deployment `web` con imagen `nginx` y **3 réplicas**, también vía YAML generado con dry-run.
3. Inspeccionar la cadena Deployment → ReplicaSet → Pods y entender qué nombre hereda cada nivel.
4. Escalar el Deployment a 5 réplicas y volver a 3. Probá dos formas distintas de hacerlo.
5. Borrar un Pod del Deployment a mano y observar qué pasa. ¿Por qué reaparece?

**Validá:**
```bash
k get pod -o wide
k describe pod <pod>
k get deploy,rs,pod -o wide
k get pod --watch          # mirá en vivo qué pasa cuando borrás un pod (lab 5)
```

### Postmortem (20 min)

```md
# CKA daily log — 2026-06-22
Tiempo estudiado:
Tema: setup + kubectl básico
Que resolví:
Que me trabó:
Que repito mañana:
```

---

## Martes 23/06 — services + endpoints

### Teoría (15 min)

- **Service ClusterIP**: IP virtual estable interna al cluster. Resuelve por DNS (`<svc>.<ns>.svc.cluster.local`). → https://kubernetes.io/docs/concepts/services-networking/service/
- **NodePort**: abre un puerto (30000-32767) en *todos* los nodos. Para acceso externo básico.
- **Selector ↔ labels**: el Service enruta a los Pods cuyos labels matchean su `selector`. *Gotcha #1 de troubleshooting*: si los labels no matchean, el Service queda **sin endpoints** y no llega tráfico, aunque el Pod esté Running.
- **Endpoints**: la lista real de IPs:puerto detrás del Service. `k get endpoints <svc>` vacío = selector roto o Pods no Ready. → https://kubernetes.io/docs/concepts/services-networking/service/#endpoints

### Práctica (70 min)

1. Exponer el Deployment `web` con un Service ClusterIP llamado `web-svc` en el puerto 80.
2. Verificar conectividad desde un Pod temporal con `busybox` (wget al Service por nombre).
3. **Romper el selector** del Service (editarlo para que no matchee ningún Pod) y observar qué pasa con los endpoints y con el wget.
4. Diagnosticar el Service sin endpoints usando solo `get`/`describe`, y arreglarlo.
5. Exponer el mismo Deployment con un Service **NodePort** y entender qué puerto se asignó.

**Validá:**
```bash
k get svc,endpoints
k get pod --show-labels
k describe svc web-svc
k run tmp --image=busybox:1.36 --rm -it --restart=Never -- wget -qO- web-svc
```

### Postmortem (20 min)

5 líneas del daily log + volcar a `../mistakes/` el diagnóstico de "Service sin endpoints" (es de los más frecuentes en el examen).

---

## Miércoles 24/06 — ConfigMaps + Secrets

### Teoría (15 min)

- **ConfigMap**: config no sensible (key-value). **Secret**: lo mismo pero para datos sensibles; *gotcha*: NO está encriptado, solo base64 — no te confíes. → https://kubernetes.io/docs/concepts/configuration/configmap/ · https://kubernetes.io/docs/concepts/configuration/secret/
- **`env` vs `envFrom`**: `env` inyecta una variable puntual (podés renombrarla con `valueFrom`); `envFrom` inyecta *todas* las keys del CM/Secret como variables de una.
- **Como volumen vs como env**: montar un Secret como volumen crea un archivo por key. *Gotcha*: cambios en un CM/Secret montado como volumen se propagan solos (con delay); como env **no** se actualizan hasta recrear el Pod.

### Práctica (70 min)

1. Crear un ConfigMap `app-config` con `APP_MODE=prod` (imperativo, una línea).
2. Crear un Secret `db-secret` con `DB_PASSWORD=supersecret`.
3. Crear un Deployment que use el ConfigMap como variable de entorno (`env`).
4. Hacer que el mismo Deployment levante TODO el ConfigMap con `envFrom`.
5. Montar el Secret como **volumen** y verificar que aparece como archivo dentro del Pod.

**Validá:**
```bash
k get cm,secret
k describe pod <pod>
k exec <pod> -- env | grep APP_MODE         # llegó la variable?
k exec <pod> -- ls /ruta/del/mount          # el secret está como archivo?
k exec <pod> -- cat /ruta/del/mount/DB_PASSWORD
```

### Postmortem (20 min)

Daily log. Anotá la diferencia exacta entre `env`, `envFrom` y `volumeMounts` (es fácil mezclarlas bajo presión).

---

## Jueves 25/06 — rollouts + debugging de app

### Teoría (15 min)

- **Rolling update**: el Deployment reemplaza Pods de a poco (respeta `maxSurge`/`maxUnavailable`). → https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment
- **Rollback**: `rollout undo` vuelve a la revisión anterior. *Gotcha*: `rollout history` te muestra las revisiones; podés volver a una específica con `--to-revision`.
- **Síntomas comunes a diagnosticar**: `ImagePullBackOff` (imagen mal), `CrashLoopBackOff` (el proceso muere), `CreateContainerConfigError` (falta un CM/Secret referenciado).
- *Gotcha de troubleshooting*: **mirá `events` antes de editar YAML al azar.** Los eventos casi siempre te dicen la causa.

### Práctica (70 min)

1. Hacer un rolling update del Deployment `web` cambiando la imagen a `nginx:1.27`.
2. Ver el estado del rollout y el historial de revisiones.
3. Hacer rollback a la revisión anterior.
4. Provocar a propósito y diagnosticar (uno por uno, sin arreglar a ciegas):
   - imagen inexistente
   - command incorrecto que hace crashear el contenedor
   - referencia a un Secret que no existe
5. Para cada falla: identificar el estado, leer los eventos, y recién ahí arreglar.

**Validá:**
```bash
k rollout status deploy/web
k rollout history deploy/web
k get pod
k describe pod <pod>
k logs <pod>
k get events --sort-by=.lastTimestamp
```

### Postmortem (20 min)

Daily log. Por cada falla provocada, una entrada en `../mistakes/` con: síntoma → diagnóstico → causa → fix → validación.

---

## Viernes 26/06 — multi-container pod

### Teoría (15 min)

- **Multi-container pod**: varios contenedores comparten red (localhost) y pueden compartir volúmenes. → https://kubernetes.io/docs/concepts/workloads/pods/#how-pods-manage-multiple-containers
- **Sidecar**: contenedor secundario que complementa al principal (logs, proxy).
- **InitContainer**: corre y termina *antes* de los contenedores normales. *Gotcha*: si falla, el Pod no arranca; se ejecutan en orden, uno tras otro. → https://kubernetes.io/docs/concepts/workloads/pods/init-containers/
- **`emptyDir`**: volumen efímero compartido entre contenedores del mismo Pod; vive lo que vive el Pod.

### Práctica (70 min)

1. Crear un Pod con dos contenedores y un volumen `emptyDir` compartido:
   - Container 1 escribe la fecha cada pocos segundos a `/var/log/shared/date.log`.
   - Container 2 hace `tail -f` de ese mismo archivo.
2. Verificar que el container 2 ve lo que escribe el container 1 (volumen compartido funciona).
3. Agregar un **initContainer** que cree el directorio o un archivo antes de que arranquen los principales.
4. Romper el initContainer (que falle) y observar en qué estado queda el Pod y por qué.

**Validá:**
```bash
k get pod <pod>                            # cuántos contenedores READY? (ej: 2/2)
k logs <pod> -c <container-tail>
k describe pod <pod>                       # estado de los initContainers
k exec <pod> -c <container1> -- cat /var/log/shared/date.log
```

### Postmortem (20 min)

Daily log. Anotá cómo se ve un Pod trabado por un initContainer que falla (estado `Init:Error` / `Init:CrashLoopBackOff`).

---

## Sábado 27/06 — libre

Descanso. No cortes el sueño del CKA: la continuidad importa más que un día extra.

---

## Domingo 28/06 — Mini-mock 1

**90 min de resolución cronometrada + 60 min de corrección. Sin AI.**

Arrancá con el pre-flight y creá un namespace nuevo `mock1` para no mezclar con los labs de la semana.

### Tareas (resolver contra reloj)

1. Crear el namespace `mock1`.
2. Crear un Deployment `nginx` con 3 réplicas.
3. Exponerlo con un Service ClusterIP.
4. Crear un ConfigMap y usarlo en el Deployment.
5. Crear un Secret y montarlo como volumen.
6. Hacer un rolling update de la imagen.
7. Romper la imagen a propósito y diagnosticar el fallo.
8. Crear un Pod multi-container con `emptyDir`.
9. Crear un Service NodePort.
10. Guardar todos los recursos en archivos YAML.

### Corrección (60 min)

Para cada tarea, completá:

```text
¿Lo hice?
¿Lo validé?
¿Cuánto tardé?
¿Qué comando tuve que buscar en la doc?
¿Qué haría más rápido la próxima vez?
```

Los 3-5 errores más grandes del mock → a `../mistakes/`.

---

## Criterio de salida de la semana

Llegás bien si al domingo podés hacer **sin mirar nada**:

```bash
k create deploy web --image=nginx --replicas=3
k expose deploy web --port=80 --target-port=80
k set image deploy/web nginx=nginx:1.27
k rollout undo deploy/web
k create cm app-config --from-literal=MODE=prod
k create secret generic db-secret --from-literal=password=secret
```

Y diagnosticar un Service sin endpoints y un Pod que no arranca, leyendo eventos antes de tocar YAML.
