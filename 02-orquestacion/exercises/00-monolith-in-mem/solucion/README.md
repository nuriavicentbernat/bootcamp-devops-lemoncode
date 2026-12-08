# Ejercicio 1 — Monolito en memoria

Desplegar en Kubernetes (minikube) la aplicación TODO con persistencia **en memoria**:

1. Un `Deployment` para `todo-app`, con la imagen `lemoncodersbc/lc-todo-monolith:v5-2024`.
2. Un `Service` de tipo `LoadBalancer` para acceder desde fuera del clúster.

Ficheros:

```
solucion/
├─ 01-namespace.yaml
├─ 02-deployment.yaml
├─ 03-service_loadbalancer.yaml
└─ imagenes/
```

---

## Paso 1. Namespace y Deployment

### Comandos

```bash
# Crear el namespace
kubectl apply -f 01-namespace.yaml

# Validar el Deployment sin crearlo
kubectl apply -f 02-deployment.yaml --dry-run=server

# Crear el Deployment
kubectl apply -f 02-deployment.yaml

# Comprobar que el pod está Running y en qué puerto escucha la app
kubectl get pods
kubectl logs <pod>
```

![Namespace, apply del Deployment y pod en Running](imagenes/02-deployment-apply.png)

![Logs del pod: servidor escuchando en el puerto 3000](imagenes/02-logs.png)

### Notas

- **Variables de entorno:** `NODE_ENV=production` (vale cualquier valor distinto de `test`) y `PORT=3000`. Van entre comillas porque en `env` los valores son cadenas. `PORT` coincide con `containerPort` y con lo que dicen los logs.
- **`resources`:** lo quité porque el ejercicio no lo pide. Sin `requests` ni `limits` el pod es de clase QoS BestEffort (el primero en desalojarse si el nodo va justo). En producción pondría `requests` y un `limit` de memoria.
- **`replicas`:** se queda en 1 (el valor por defecto). La app guarda los datos en memoria, así que con varias réplicas cada pod tendría su propia lista.

---

## Paso 2. Service LoadBalancer

### Comandos

```bash
# Crear el Service
kubectl apply -f 03-service_loadbalancer.yaml

# Ver el Service (EXTERNAL-IP aparece en <pending>)
kubectl get svc

# En otra terminal, dejar abierto el túnel de minikube
minikube tunnel

# Ahora EXTERNAL-IP tiene valor
kubectl get svc
```

Antes del túnel:

![Service en pending](imagenes/03-service-pending.png)

Con el túnel abierto:

![Service con EXTERNAL-IP 127.0.0.1](imagenes/03-service-tunnel.png)

### Notas

- **Los puertos:** entro por el 8080 y el Service lo reenvía al 3000, que es donde escucha la app.
- **Por qué hace falta `minikube tunnel`:** minikube no tiene un proveedor de nube que asigne la IP externa, y con el driver Docker su red interna (`192.168.49.2`) no se ve desde el PC. El túnel hace de balanceador y expone el Service en `127.0.0.1`. Ojo: usa el `port` del Service, así que el 8080 del PC tiene que estar libre.

---

## Paso 3. Acceso desde el navegador

Se abre `http://localhost:8080`:

![Aplicación cargando en localhost:8080](imagenes/04-navegador-vacia.png)

---

## Prueba: datos en memoria

### Comandos

```bash
# Ver el pod actual
kubectl get pods

# Borrarlo
kubectl delete pod <pod>

# Ver cómo se crea el nuevo y recargar el navegador
kubectl get pods -w

# Comprobar la jerarquía Deployment → ReplicaSet → Pod
kubectl get deploy,rs,pods
```

Antes de borrar el pod:

![Tareas antes de borrar el pod](imagenes/05-antes-de-borrar.png)

Borrado del pod:

![kubectl delete pod](imagenes/05-delete-pod.png)

Después, tras recargar:

![Tareas después de borrar el pod](imagenes/05-despues-de-borrar.png)

Jerarquía tras el borrado (mismo ReplicaSet, pod nuevo):

![kubectl get deploy,rs,pods](imagenes/05-deploy-rs-pods.png)

### Notas

- **Qué pasó con las tareas y por qué:** al borrar el pod las 4 tareas desaparecieron. El pod nuevo lo crea el ReplicaSet (mismo hash en el nombre, sufijo distinto), pero empieza con la memoria vacía: el ReplicaSet repone el pod, no sus datos. Por eso una app con estado en memoria no sirve tal cual para producción, y por eso en el siguiente ejercicio se añade una base de datos con almacenamiento persistente.


---

## Problemas encontrados

- **Puerto 3000 ocupado al probar la imagen con Docker.** `docker run -p 3000:3000` falló con `port is already allocated`: el frontend del lemoncode-challenge seguía en marcha en ese puerto. Lo vi con `docker ps` y lo resolví publicando en otro puerto del PC (`-p 3001:3000`), sin tocar el puerto de la app.
- **`type: LoadBalancer` mal colocado en el Service.** Lo había escrito al nivel de `kind` y tiene que ir dentro de `spec`. Ya con él dentro, el Service se creó sin problemas.
- **`EXTERNAL-IP` en `<pending>`.** Es normal en minikube: no hay proveedor de nube que asigne la IP. Se resuelve con `minikube tunnel` en otra terminal, que debe quedarse abierta; con el driver Docker es lo que hace accesible el Service desde el PC.

---

## Limpieza

```bash
kubectl delete ns todo-app
```
