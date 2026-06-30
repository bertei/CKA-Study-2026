# Teoría — Miércoles 24/06: ConfigMaps + Secrets

Tiempo objetivo: 15 minutos. Leer antes del lab.

---

## ConfigMap

Almacena configuración no sensible como pares key-value. El objetivo es separar la configuración del código/imagen.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_MODE: prod
  LOG_LEVEL: info
  DB_HOST: postgres.svc.cluster.local
```

### Crear imperativo

```bash
# una key
k create cm app-config --from-literal=APP_MODE=prod

# múltiples keys
k create cm app-config --from-literal=APP_MODE=prod --from-literal=LOG_LEVEL=info

# desde archivo
k create cm app-config --from-file=config.properties
```

---

## Secret

Igual que un ConfigMap pero para datos sensibles. Los valores se almacenan en **base64**, no encriptados.

> **Gotcha crítico del examen:** base64 NO es encriptación. Cualquiera con acceso al cluster puede decodificar un Secret con `echo <valor> | base64 -d`. En producción se usa encriptación en reposo (`EncryptionConfiguration`) o soluciones externas (Vault, AWS Secrets Manager), pero eso está fuera del scope del CKA.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_PASSWORD: c3VwZXJzZWNyZXQ=   # base64 de "supersecret"
```

### Crear imperativo

```bash
# Kubernetes codifica en base64 automáticamente
k create secret generic db-secret --from-literal=DB_PASSWORD=supersecret

# docker-registry (para pull de registries privados)
k create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=user \
  --docker-password=pass
```

Con el comando imperativo no necesitás codificar a mano — Kubernetes lo hace solo.

---

## Tres formas de consumir un ConfigMap o Secret

### 1. `env` — inyectar una variable puntual

Usás una key específica y la exponés como variable de entorno. Podés renombrarla.

```yaml
env:
- name: MODE          # nombre de la variable dentro del contenedor
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: APP_MODE   # key del ConfigMap
```

Para un Secret es igual, cambia el ref:

```yaml
env:
- name: PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-secret
      key: DB_PASSWORD
```

### 2. `envFrom` — inyectar todas las keys de una

Todas las keys del ConfigMap/Secret pasan a ser variables de entorno con el mismo nombre.

```yaml
envFrom:
- configMapRef:
    name: app-config
- secretRef:
    name: db-secret
```

Si el ConfigMap tiene `APP_MODE=prod` y `LOG_LEVEL=info`, el contenedor va a tener ambas variables disponibles directamente.

**Diferencia clave con `env`:**

| | `env` | `envFrom` |
|---|---|---|
| Granularidad | una key por entrada | todas las keys |
| Renombrar | sí, con `name:` | no, el nombre es la key |
| Cuándo usarlo | si necesitás pocas keys o renombrar | si querés pasar todo el CM/Secret |

### 3. `volumeMounts` — montar como archivo

El ConfigMap o Secret se monta como un directorio. Cada key se convierte en un archivo con el nombre de la key y el valor como contenido.

```yaml
volumes:
- name: secret-vol
  secret:
    secretName: db-secret

containers:
- name: app
  volumeMounts:
  - name: secret-vol
    mountPath: /etc/secrets
```

Dentro del contenedor, `/etc/secrets/DB_PASSWORD` contiene el string `supersecret`.

---

## Diferencia importante: actualización dinámica

| Método | Se actualiza si cambio el CM/Secret? |
|---|---|
| `env` / `envFrom` | **No.** El Pod tiene que recrearse. |
| `volumeMount` | **Sí**, con un delay de ~1 minuto (kubelet sincroniza). |

Esto importa en el examen si te piden "actualizar la configuración sin reiniciar el pod" — solo funciona con volumen.

---

## Estructura YAML de un Deployment completo con CM y Secret

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      volumes:
      - name: secret-vol
        secret:
          secretName: db-secret
      containers:
      - name: api
        image: nginx
        env:
        - name: MODE
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_MODE
        envFrom:
        - configMapRef:
            name: app-config
        volumeMounts:
        - name: secret-vol
          mountPath: /etc/secrets
```

---

## Comandos de validación

```bash
k get cm,secret                               # listar ambos
k describe cm app-config                      # ver keys y valores
k describe secret db-secret                   # ver keys (valores ocultos)
k exec <pod> -- env | grep APP_MODE           # variable llegó?
k exec <pod> -- env                           # todas las variables
k exec <pod> -- ls /etc/secrets               # archivos del mount
k exec <pod> -- cat /etc/secrets/DB_PASSWORD  # contenido del archivo
```

Para decodificar un Secret desde fuera del Pod:

```bash
k get secret db-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

---

## Gotchas del examen

- **`env` y `envFrom` pueden coexistir** en el mismo container. Si una key aparece en ambos, `env` gana (tiene precedencia).
- **El Secret no existe → Pod queda en `CreateContainerConfigError`.** Si referenciás un CM o Secret que no existe, el Pod no arranca. `k describe pod` muestra el error exacto.
- **El nombre del archivo en el volumen = nombre de la key.** Si la key es `DB_PASSWORD`, el archivo se llama `DB_PASSWORD`, no `db_password`.
- **`type: Opaque`** es el tipo por defecto de Secret. Otros tipos (`kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`) tienen validaciones adicionales.
- **Nunca escribas el valor base64 a mano** en el examen — usá el comando imperativo o `echo -n "valor" | base64` y pegalo en el YAML.
