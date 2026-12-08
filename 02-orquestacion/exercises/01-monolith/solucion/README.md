# Ejercicio 2 — Monolito con base de datos

Desplegar en Kubernetes (minikube) la aplicaciónS guardando los datos en PostgreSQL:

1. Una capa de persistencia: `ConfigMap`, `StorageClass`, `PersistentVolume`, `PersistentVolumeClaim`, `Service` `ClusterIP` y `StatefulSet`.
2. Un `Deployment` para `todo-app`, con su `ConfigMap`.
3. Un `Service` `LoadBalancer` para acceder desde fuera del clúster.

Ficheros:

```
solucion/
├─ 01-namespace.yaml
├─ 02-storageclass.yaml
├─ 03-pv.yaml
├─ 04-pvc.yaml
├─ 05-db-configmap.yaml
├─ 06-db-service.yaml
├─ 07-db-statefulset.yaml
├─ 08-app-configmap.yaml
├─ 09-deployment.yaml
├─ 10-lb-service.yaml
└─ imagenes/
```

---

## Paso 1. Capa de persistencia

### Almacenamiento

```bash
# Crear el namespace
kubectl apply -f 01-namespace.yaml

# Crear la StorageClass y el PersistentVolume
kubectl apply -f 02-storageclass.yaml
kubectl apply -f 03-pv.yaml
kubectl get sc
kubectl get pv
```

El PV está en `Available`: todavía no lo ha pedido nadie.

![StorageClass creada y PV en Available](imagenes/01-sc-pv-available.png)

```bash
# Crear el PersistentVolumeClaim
kubectl apply -f 04-pvc.yaml
kubectl get pvc -n todo-app2
```

![PVC en Bound con el PV todo-app2-pv](imagenes/02-pvc-bound.png)

### Notas

- **`Retain`:** es una base de datos, así que si alguien borra el PVC quiero que los datos se conserven. A cambio, la limpieza del PV es manual.
- **Capacidad:** el PVC pide 4Gi y muestra 5Gi, porque se queda con el PV entero.
- **`hostPath`:** guarda los datos en `/data/todo-app2/`, una carpeta del nodo de minikube. Sirve para pruebas, no para producción.

### Configuración y Service de la base de datos

```bash
kubectl apply -f 05-db-configmap.yaml
kubectl apply -f 06-db-service.yaml
kubectl get cm,svc,endpoints -n todo-app2
```

En esta captura el Service todavía usaba el puerto 8080; después lo cambié a 5432. Los endpoints salen vacíos porque aún no hay ningún pod.

![ConfigMap y Service creados](imagenes/03-configmap-service.png)

### Notas

- **Sin `POSTGRES_DB`:** el script `todos_db.sql` de la imagen ya hace `CREATE DATABASE todos_db`. Si PostgreSQL la creara antes, ese comando fallaría.
- **Contraseña en un ConfigMap:** vale para el ejercicio porque es la de por defecto. En un caso real iría en un `Secret`, y su YAML no se subiría al repositorio.
- **`ClusterIP`:** a la base de datos solo tiene que llegar la app, desde dentro del clúster.

### StatefulSet

```bash
# Validar sin crear
kubectl apply -f 07-db-statefulset.yaml --dry-run=server

kubectl apply -f 07-db-statefulset.yaml
kubectl get statefulset -n todo-app2
kubectl get pods -n todo-app2
```

![StatefulSet y pod en Running](imagenes/04-statefulset-running.png)

```bash
kubectl logs todo-app2-statefulset-0 -n todo-app2
```

PostgreSQL inicializa la carpeta de datos y ejecuta `todos_db.sql`:

![Logs: inicialización y ejecución del script](imagenes/05-db-logs-inicio.png)

Al terminar, queda escuchando en el puerto 5432:

![Logs: base de datos lista](imagenes/05-db-logs-fin.png)

```bash
# Comprobar que las tareas de ejemplo están cargadas
kubectl exec -it todo-app2-statefulset-0 -n todo-app2 -- psql -U postgres -d todos_db -c "SELECT * FROM todos;"
```

![Las 3 tareas de ejemplo en la tabla todos](imagenes/06-db-select-todos.png)

### Notas

- **PVC existente:** el StatefulSet usa `todo-app2-pvc` con `volumes`, como pide el enunciado, en vez de `volumeClaimTemplates`.
- **`replicas: 1`:** solo hay un disco, y dos PostgreSQL no pueden escribir en la misma carpeta de datos.
- **`mountPath`:** la imagen es PostgreSQL 16, que guarda los datos en `/var/lib/postgresql/data`. La ruta cambió a partir de la versión 18.
- **Nombre del pod:** `todo-app2-statefulset-0`, sin sufijo aleatorio.

---

## Paso 2. La aplicación

```bash
# La configuración primero, porque el Deployment la necesita
kubectl apply -f 08-app-configmap.yaml
kubectl apply -f 09-deployment.yaml

kubectl get pods -n todo-app2
kubectl logs deploy/todoapp2-deployment -n todo-app2
```

## Paso 3. Acceso desde fuera del clúster

```bash
kubectl apply -f 10-lb-service.yaml
kubectl get svc -n todo-app2
```

![App desplegada, logs y Service en pending](imagenes/07-app-deploy-y-lb.png)

```bash
# En otra terminal, y dejarla abierta
minikube tunnel
```

![Túnel de minikube arrancado](imagenes/08-minikube-tunnel.png)

![Service con EXTERNAL-IP 127.0.0.1](imagenes/09-lb-external-ip.png)

En `http://localhost` salen las tareas de la base de datos y las que añadí (Learn GCP y Learn AWS):

![Aplicación con las tareas](imagenes/10-navegador-antes.png)

### Notas

- **Deployment para la app:** no guarda datos propios, así que cualquier pod nuevo sirve. El estado está en PostgreSQL, que va en el StatefulSet.
- **`DB_HOST: todo-app2-svc`:** es el nombre del Service de la base de datos, que se resuelve por el DNS del clúster.
- **Labels distintas:** la app lleva `app: todo-app2-deployment` y la base de datos `app: todo-app2`, para que cada Service entregue el tráfico solo a lo suyo.
- **Puertos:** el `LoadBalancer` escucha en el 80 y reenvía al 3000 de la app.

---

## Prueba de persistencia

```bash
# Borrar el pod de la base de datos y el de la app
kubectl delete pod todo-app2-statefulset-0 -n todo-app2
kubectl delete pod -l app=todo-app2-deployment -n todo-app2
kubectl get pods -n todo-app2
```

![Borrado de los dos pods y pods nuevos](imagenes/11-borrado-pods.png)

Al recargar el navegador, las tareas siguen:

![Tareas después de borrar los pods](imagenes/12-navegador-despues.png)

### Notas

- **Los datos no se pierden** porque están en el PV, no dentro del pod. En el ejercicio 1, con los datos en memoria, sí se perdían.
- **Nombres:** el pod del StatefulSet vuelve con el mismo nombre (`-0`) y se conecta al mismo disco. El del Deployment sale con un sufijo nuevo.

---

## Problemas encontrados

- **`mountPath` en la carpeta padre.** Puse `/var/lib/postgresql` y para PostgreSQL 16 es `/var/lib/postgresql/data`. Lo corregí antes de crear el StatefulSet consultandolo en dockerhub.
- **Campo `service` en el Deployment.** No existe. La app sabe dónde está la base de datos por la variable `DB_HOST`.
- **La misma label en la app y la base de datos.** El Service de la base de datos habría mandado conexiones también a la app. Lo corregí antes de desplegar.
- **`DB_HOST` con el nombre del contenedor.** Puse `todo-app2-db`; tiene que ser el nombre del Service.
