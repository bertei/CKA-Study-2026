# Teoría — Viernes 26/06: Multi-container Pods

Tiempo: 15 minutos.

---

## ¿Por qué varios containers en un Pod?

Un Pod es la unidad mínima de scheduling en Kubernetes. Cuando dos containers comparten un Pod:

- Comparten **red** (mismo localhost, mismo IP).
- Pueden compartir **volúmenes**.
- Se schedulean **juntos** en el mismo nodo.
- Se inician y terminan como unidad.

Casos de uso reales: sidecar de logs, proxy, inicialización de datos, agentes de monitoring.

---

## Patrones

### Sidecar

Container secundario que complementa al principal. Ambos corren en paralelo durante toda la vida del Pod.

```
┌─────────────────────────────────────┐
│ Pod                                 │
│  ┌────────────┐  ┌───────────────┐  │
│  │   app      │  │   sidecar     │  │
│  │ (escribe   │  │ (lee logs /   │  │
│  │  en vol)   │  │  expone       │  │
│  └────────────┘  │  métricas)    │  │
│                  └───────────────┘  │
│  ┌────────────────────────────────┐ │
│  │ volume: emptyDir               │ │
│  └────────────────────────────────┘ │
└─────────────────────────────────────┘
```

Ejemplo concreto: Nginx escribe access logs en `/var/log/shared/access.log`. Un sidecar con busybox hace `tail -f` y los expone para un sistema de log forwarding.

### Init Container

Container que corre **antes** que los containers principales. Debe completar exitosamente (exit 0) para que el Pod arranque los containers normales.

```
┌──────────────────────────────────────────────────────────┐
│ Pod lifecycle                                             │
│                                                          │
│  init-1  ──exit 0──>  init-2  ──exit 0──>  app (main)  │
│  (corre hasta        (corre hasta        (corre hasta    │
│   completar)          completar)          que pare)      │
└──────────────────────────────────────────────────────────┘
```

Usos comunes:
- Esperar a que un servicio externo esté disponible.
- Descargar configuración antes de arrancar la app.
- Inicializar permisos en un volumen.

---

## emptyDir

El tipo de volumen más simple. Kubernetes lo crea vacío cuando el Pod arranca. Vive mientras el Pod exista — si el Pod se elimina, el volumen desaparece.

Características:
- No persiste entre reinicios del Pod (sí entre reinicios de containers dentro del Pod).
- Ideal para compartir datos entre containers del mismo Pod.
- Por defecto usa disco del nodo; con `medium: Memory` usa RAM (tmpfs).

```yaml
volumes:
- name: shared-data
  emptyDir: {}
```

---

## YAML: Sidecar con emptyDir

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
spec:
  volumes:
  - name: shared-logs
    emptyDir: {}

  containers:
  - name: writer
    image: busybox
    command: ["sh", "-c", "while true; do date >> /var/log/shared/date.log; sleep 2; done"]
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/shared

  - name: reader
    image: busybox
    command: ["sh", "-c", "tail -f /var/log/shared/date.log"]
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/shared
```

Puntos clave:
- `volumes` va a nivel de `spec`, no de `containers`.
- Ambos containers referencian el mismo volumen por `name`.
- Cada container puede tener un `mountPath` diferente si hace falta.

---

## YAML: Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  volumes:
  - name: workdir
    emptyDir: {}

  initContainers:
  - name: init-setup
    image: busybox
    command: ["sh", "-c", "echo 'ready' > /work/ready.txt"]
    volumeMounts:
    - name: workdir
      mountPath: /work

  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: workdir
      mountPath: /usr/share/nginx/html
```

El init container escribe en el volumen; el container principal lee desde ahí.

---

## Comandos relevantes

```bash
# Logs de un container específico
k logs <pod> -c <container>

# Exec en un container específico
k exec <pod> -c <container> -- <comando>

# Ver todos los containers del Pod (en describe)
k describe pod <pod>

# Estado de init containers
k get pod <pod>            # columna READY muestra init completos
k describe pod <pod>       # sección Init Containers con su estado
```

---

## Tabla resumen

| Concepto | Cuándo usarlo | Lifecycle |
|---|---|---|
| Sidecar | complementar app en paralelo | mismo que el Pod |
| Init container | preparar entorno antes del arranque | termina antes de que arranque el main |
| emptyDir | compartir datos entre containers | vive con el Pod |

---

## Gotchas de examen

- Un Pod multi-container tiene un solo IP. Los containers se comunican por `localhost`.
- `k logs <pod>` sin `-c` falla si hay más de un container.
- `initContainers` es una lista separada de `containers` en el spec — no dentro.
- Si un init container falla, el Pod queda en `Init:Error` o `Init:CrashLoopBackOff` y los containers principales nunca arrancan.
- El volumen `emptyDir: {}` con llaves vacías es válido — no hace falta configuración extra.
