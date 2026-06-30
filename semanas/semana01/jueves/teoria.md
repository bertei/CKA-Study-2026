# Teoría — Jueves 25/06: Rollouts + Debugging

Tiempo objetivo: 15 minutos. Leer antes del lab.

---

## Rolling Update

Cuando cambiás algo en el pod template de un Deployment (imagen, variables, volumeMounts), Kubernetes no mata todos los Pods de golpe. Los reemplaza de a poco siguiendo la estrategia `RollingUpdate`.

El comportamiento está controlado por dos parámetros en `spec.strategy.rollingUpdate`:

| Parámetro | Default | Significado |
|---|---|---|
| `maxUnavailable` | 25% | cuántos Pods pueden estar caídos durante el update |
| `maxSurge` | 25% | cuántos Pods extra puede crear por encima de las réplicas pedidas |

Con 4 réplicas y defaults: puede haber hasta 1 Pod caído y hasta 1 Pod extra simultáneamente.

### Qué pasa internamente

```
Deployment detecta cambio en pod template
  → hash del template cambia
  → crea ReplicaSet nuevo (RS-v2) con 0 réplicas
  → escala RS-v2 de 0 → N mientras escala RS-v1 de N → 0
  → respeta maxSurge y maxUnavailable en cada paso
  → al terminar: RS-v1 queda con 0 réplicas (no se borra — es el historial)
```

El RS viejo con 0 réplicas es lo que permite el rollback.

---

## Comandos de rollout

```bash
# Ver si el update terminó
k rollout status deploy/<nombre>

# Ver historial de revisiones
k rollout history deploy/<nombre>

# Ver qué cambió en una revisión específica
k rollout history deploy/<nombre> --revision=<n>

# Volver a la revisión anterior
k rollout undo deploy/<nombre>

# Volver a una revisión específica
k rollout undo deploy/<nombre> --to-revision=<n>

# Pausar un rollout en curso
k rollout pause deploy/<nombre>

# Reanudar un rollout pausado
k rollout resume deploy/<nombre>
```

### Sobre el historial

Por defecto Kubernetes guarda las últimas 10 revisiones (`revisionHistoryLimit: 10`). Cada `set image` o cambio de template genera una revisión nueva. `rollout undo` crea una revisión nueva que apunta al estado anterior — no borra el historial.

---

## Los tres errores más comunes en el examen

### ImagePullBackOff

El nodo no puede descargar la imagen.

**Causas:** imagen que no existe, tag incorrecto, registry privado sin credenciales.

```
Estado del pod: ErrImagePull → ImagePullBackOff
Events: Failed to pull image "nginx:noexiste": ... not found
```

**Fix:** corregir el nombre de la imagen con `k set image` o editar el Deployment.

---

### CrashLoopBackOff

El contenedor arranca pero el proceso principal termina (con o sin error).

```
Estado del pod: CrashLoopBackOff
Events: Back-off restarting failed container
```

Kubernetes reinicia el contenedor con delay exponencial (10s, 20s, 40s...). El pod alterna entre `Running` y `CrashLoopBackOff`.

**Diagnóstico:** `k logs <pod>` (o `k logs <pod> --previous` si ya crasheó).

**Causas frecuentes:** command/args incorrecto, la app no encuentra una variable de entorno que espera, error de configuración interna.

---

### CreateContainerConfigError

El container no puede crearse porque falta un ConfigMap o Secret referenciado.

```
Estado del pod: Pending / CreateContainerConfigError
Events: Error: secret "nombre" not found
        Error: configmap "nombre" not found
```

**Fix:** crear el objeto faltante o corregir el nombre en el spec.

Ya lo viste en el ejercicio 6 del miércoles.

---

## Flujo de troubleshooting — regla de oro

```
1. k get pod                          → ¿qué estado tiene?
2. k describe pod <nombre>            → Events al final: ¿qué dice?
3. k logs <nombre>                    → ¿qué imprimió el proceso antes de morir?
4. k get events --sort-by=.lastTimestamp  → vista global del namespace
```

**Nunca edites YAML al azar antes de leer los eventos.** Los eventos casi siempre dicen exactamente qué falló.

---

## Tabla de estados → diagnóstico rápido

| Estado del Pod | Primera acción |
|---|---|
| `ImagePullBackOff` | `k describe pod` → Events → verificar nombre de imagen |
| `CrashLoopBackOff` | `k logs <pod>` o `k logs <pod> --previous` |
| `CreateContainerConfigError` | `k describe pod` → Events → crear CM/Secret faltante |
| `Pending` (sin moverse) | `k describe pod` → Events → puede ser scheduling o config |
| `OOMKilled` | `k describe pod` → el proceso superó el memory limit |

---

## Gotchas del examen

- **`rollout history` solo muestra "CHANGE-CAUSE" si usaste `--record`** (deprecado) o anotaste manualmente. Sin eso, la columna queda vacía — no es un error.
- **`rollout undo` crea una revisión nueva.** Si estabas en revisión 3 y hacés undo, pasás a revisión 4 (que tiene el estado de la 2). El número siempre sube.
- **`k logs <pod> --previous`** muestra los logs del container anterior cuando ya crasheó y se reinició. Indispensable para `CrashLoopBackOff`.
- **Un Deployment en `ImagePullBackOff` no bloquea el rollback.** Podés hacer `rollout undo` aunque el rollout nuevo esté fallando — Kubernetes va a escalar el RS viejo de vuelta.
