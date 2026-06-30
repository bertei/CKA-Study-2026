# Práctica — Miércoles 24/06: ConfigMaps + Secrets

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

## Ejercicio 1 — Crear ConfigMap imperativo

Crear un ConfigMap llamado `app-config` con dos keys en una sola línea.

**Comandos:**

```bash
k create cm app-config --from-literal=APP_MODE=prod --from-literal=LOG_LEVEL=info
k describe cm app-config
```

**Resultado:**

```
Data
====
LOG_LEVEL:
----
info

APP_MODE:
----
prod
```

> **Correcto.** ✓ Las dos keys aparecen en `Data`.

---

## Ejercicio 2 — Crear Secret imperativo

Crear un Secret llamado `db-secret` con la key `DB_PASSWORD=supersecret`.

**Comandos:**

```bash
k create secret generic db-secret --from-literal=DB_PASSWORD=supersecret
k describe secret db-secret
k get secret db-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

**Resultado:** "Muestra el valor codificado en base64."

> **Corrección parcial.** `k describe secret` **no** muestra el valor en base64 — muestra el nombre de la key y el tamaño en bytes:
>
> ```
> Data
> ====
> DB_PASSWORD:  11 bytes
> ```
>
> El valor en base64 solo aparece con `k get secret db-secret -o yaml`. El jsonpath + `base64 -d` que usaste es la forma correcta de ver el valor real desde fuera del Pod.

---

## Ejercicio 3 — Deployment con ConfigMap como `env` (una key)

Deployment `api` inyectando solo `APP_MODE` como variable `MODE`.

**Comandos:**

```bash
k create deploy api --image=nginx --dry-run=client -o yaml > api.yaml
# editar api.yaml agregando el bloque env
k apply -f api.yaml
k exec deploy/api -- env | grep MODE
k exec deploy/api -- env | grep LOG
```

**YAML aplicado:**

```yaml
containers:
- image: nginx
  name: nginx
  resources: {}
  env:
  - name: MODE
    valueFrom:
     configMapKeyRef:
      name: app-config
      key: APP_MODE
```

**Resultado:**

```
MODE=prod
(LOG no aparece — línea vacía)
```

> **Correcto.** ✓ Solo `MODE=prod`, `LOG_LEVEL` no aparece porque solo inyectaste una key.
>
> **Nota de indentación:** el YAML funcionó, pero la convención es 2 espacios por nivel. Lo que escribiste usa 1 espacio en algunos lugares. YAML acepta cualquier cantidad siempre que sea consistente, pero en el examen la indentación irregular es fuente de errores difíciles de ver. Forma canónica:
>
> ```yaml
> env:
> - name: MODE
>   valueFrom:
>     configMapKeyRef:
>       name: app-config
>       key: APP_MODE
> ```

---

## Ejercicio 4 — Mismo Deployment con `envFrom`

Agregar `envFrom` al Deployment `api` apuntando al ConfigMap completo.

**Comandos:**

```bash
k edit deploy/api
# agregar bloque envFrom manteniendo el env anterior
k exec deploy/api -- env | grep MODE
```

**YAML resultante (fragmento):**

```yaml
env:
- name: MODE
  valueFrom:
   configMapKeyRef:
    name: app-config
    key: APP_MODE
envFrom:
- configMapRef:
   name: app-config
```

**Resultado:**

```
APP_MODE=prod
MODE=prod
```

**Pregunta:** ¿qué diferencia hay entre `MODE` y `APP_MODE`?

"La variable `MODE` fue creada a través de `env` — tomamos el value del CM pero reemplazamos el nombre de la key. `APP_MODE` viene de `envFrom` que toma el key-value tal como está definido en el ConfigMap."

> **Correcto.** ✓
>
> El ejercicio pedía *reemplazar* `env` por `envFrom`, pero mantuviste ambos. El resultado muestra que coexisten sin problema — `env` no pisa `envFrom`. Solo tenerlo claro: en el examen si piden específicamente uno, no dejar el otro también.

---

## Ejercicio 5 — Montar Secret como volumen

Montar `db-secret` como volumen en `/etc/secrets` dentro del Deployment `api`.

**Comandos:**

```bash
# editar api.yaml agregando volumes y volumeMounts
k apply -f api.yaml
k exec deploy/api -- ls /etc/secrets/
k exec deploy/api -- cat /etc/secrets/DB_PASSWORD
```

**YAML resultante (fragmento):**

```yaml
spec:
  volumes:
  - name: secret-vol
    secret:
     secretName: db-secret
  containers:
  - image: nginx
    name: nginx
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secrets
```

**Resultado:**

```
ls /etc/secrets/ → DB_PASSWORD
cat /etc/secrets/DB_PASSWORD → supersecret%
```

"Se creó un volumen de tipo secret referenciando el Secret existente. En el container se monta con `volumeMounts` apuntando al volumen por nombre. El archivo resultante tiene como nombre la key y como contenido el valor."

> **Correcto, y la mejor explicación del día.** ✓ El `%` al final es el símbolo del prompt de zsh indicando que el archivo no termina con newline — no es parte del valor.

---

## Ejercicio 6 — Pod que referencia un Secret inexistente

Crear un Pod con una referencia a un Secret que no existe y diagnosticar el error.

**Comandos:**

```bash
k run broken --image=nginx --dry-run=client -o yaml > broken-pod.yaml
vim broken-pod.yaml   # agregar env con secretKeyRef a secret inexistente
k apply -f broken-pod.yaml
k get pod broken
k describe pod/broken
```

**YAML aplicado:**

```yaml
spec:
  containers:
  - image: nginx
    name: broken
    env:
    - name: FAKE
      valueFrom:
       secretKeyRef:
        name: secret-que-no-existe
        key: key-que-no-existe
```

**Resultado:**

```
NAME     READY   STATUS                       RESTARTS
broken   0/1     CreateContainerConfigError   0

Events:
  Warning  Failed  Error: secret "secret-que-no-existe" not found
```

> **Correcto.** ✓ Este es el estado y evento exacto que vas a ver en el examen. El Pod scheduléo y descargó la imagen correctamente — el error ocurre al intentar crear el container. Flujo de diagnóstico:
>
> ```
> k get pod → CreateContainerConfigError
> k describe pod → Events: secret "X" not found
> Fix: crear el Secret faltante o corregir el nombre en el YAML
> ```

---

## Ejercicio 7 — Montar ConfigMap como volumen

Crear un Pod que monte el ConfigMap `nginx-conf` como volumen en `/etc/config`.

**Comandos:**

```bash
k create cm nginx-conf --from-literal=server.conf="listen 8080;"
k run cm-test --image=nginx --dry-run=client -o yaml > cm-test.yaml
vim cm-test.yaml   # agregar volumes y volumeMounts
k apply -f cm-test.yaml
k exec pod/cm-test -- cat /etc/config/server.conf
```

**YAML aplicado:**

```yaml
spec:
  volumes:
  - name: config-as-vol
    configMap:
     name: nginx-conf
  containers:
  - image: nginx
    name: cm-test
    volumeMounts:
    - name: config-as-vol
      mountPath: /etc/config
```

**Resultado:**

```
cat /etc/config/server.conf → listen 8080;%
```

> **Correcto.** ✓ El YAML está limpio y sin `items` — la forma simple que necesitás para el examen. La estructura es idéntica al Secret del ejercicio 5: solo cambia `secret.secretName` por `configMap.name`.

---

## Ejercicio 8 — Validación final

No completado.

```bash
k get cm,secret
k describe pod $(k get pod -l app=api -o name | head -1 | cut -d/ -f2)
```

---

## Postmortem (20 min)

```
# CKA daily log — 2026-06-24

Tiempo estudiado:
Tema: ConfigMaps + Secrets
Que resolví:
Que me trabó:
Que repito mañana:
```

| Método | Objeto | Resultado en el Pod | Se actualiza sin recrear? |
|---|---|---|---|
| `env` + `valueFrom` | CM o Secret | variable puntual, renombrable | No |
| `envFrom` | CM o Secret | todas las keys como variables | No |
| `volumeMount` | CM o Secret | un archivo por key | Sí (~1 min delay) |
