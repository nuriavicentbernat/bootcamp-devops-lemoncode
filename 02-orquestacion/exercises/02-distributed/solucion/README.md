# Ejercicio 3 — Aplicación distribuida con Ingress

Desplegar en Kubernetes (minikube) una aplicación separada en dos partes:

1. `todo-front`: un `Deployment` (nginx) y su `Service` `ClusterIP`.
2. `todo-api`: un `Deployment` (Node.js), su `ConfigMap` y su `Service` `ClusterIP`.
3. Un `Ingress` que envíe `/` al front y `/api` a la API.

Ficheros:

```
solucion/
├─ 01-todo-ns.yaml
├─ 02-todo-api-cf.yaml
├─ 03-todo-api-deploy.yaml
├─ 04-todo-api-svc.yaml
├─ 05-todo-front-deploy.yaml
├─ 06-todo-front-svc.yaml
├─ 07-todo-ingress.yaml
└─ imagenes/
```

---

## Despliegue

Hace falta un controlador de Ingress. En minikube:

```bash
minikube addons enable ingress
kubectl get ingressclass
```

```bash
# Los ficheros están numerados, así que se aplican en orden
kubectl apply -f .
kubectl get pods,svc,ingress -n todo-ns
```

![Creación de todos los recursos](imagenes/01-apply-y-recursos.png)

![Pods en Running e Ingress con ADDRESS](imagenes/02-pods-y-ingress.png)

---

## Acceso

```bash
# En otra terminal, y dejarla abierta
minikube tunnel
```

Se abre `http://lc-todo.edu.127-0-0-1.nip.io`:

![Front funcionando a través del Ingress](imagenes/03-navegador-front.png)

En `http://lc-todo.edu.127-0-0-1.nip.io/api/` responde la API con las mismas tareas en JSON.

---

## Notas

- **El host:** el diagrama usa `lc-todo.edu`, que no existe en internet. Con `lc-todo.edu.127-0-0-1.nip.io` el nombre resuelve a `127.0.0.1` sin tocar el fichero `hosts`.
- **Fanout:** un solo host y dos rutas. El front pide sus datos a `/api/` sin indicar servidor, y es el Ingress el que lleva esas peticiones a la API.
- **`ClusterIP`:** los dos Services solo se usan desde dentro del clúster. La única entrada es el controlador de Ingress.
- **Puertos:** el Ingress usa el `port` de cada Service: 8080 en el front (que reenvía al 80 de nginx) y 3000 en la API.
- **Labels distintas:** `front: todo-front` y `api: todo-api`, para que cada Service entregue el tráfico solo a lo suyo.
- **Datos:** la API guarda las tareas en memoria, así que se pierden si se recrea su pod.
- **`ingress-nginx`:** es el addon que usa el curso, pero el proyecto está retirado. Para producción habría que usar otro controlador o Gateway API.

---

