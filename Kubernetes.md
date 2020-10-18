```sh
kubectl get all   # shows all objects
```

**Node** (Minion) - a physical or virtual machine.
```sh
kubectl get nodes
```

**Cluster** - a set of nodes grouped together.

**Pod** - a basic kind of k8s objects, a group of containers (typically of different kind).

## Pods
```sh
kubectl get pods   # lists pods
kubectl run mypod --image=myimage   # runs myimage docker container as a pod
kubectl get pods mypod   # shows info about the pod
kubectl describe pod mypod   # describes the pod
kubectl edit pod mypod   # edit currently running config
```

```yaml
# pod-definition.yml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  labels:
    app: myapp
    type: back-end
spec:
  containers:
  - name: myimage-container
    image: myimage
    env:
    - name: MY_VAR
      value: test123
```
```sh
kubectl create -f pod-definition.yml
kubectl delete pod mypod
```

## ReplicaSets 
A new recommended alternative to Replication Controllers.

```yaml
# replicaset.yml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myreplica
spec:
  selector:
    machLabels:
      app: myapp
  replicas: 3
  template:
    metadata:
      name: mypod
      labels:
        app: myapp
    spec:
      containers:
      - name: myimage-container
        image: myimage
```
```sh
kubectl create -f replicaset.yml
kubectl get replicaset   # shows the set
kubectl describe replicaset myreplica
kubectl get pods   # shows three pods
kubectl edit replicaset myreplica   # edit currently running config
kubectl scale replicaset --replicas=5 myreplica   # scales the replicaset
```

## Deployments
Seamlesly deploys k8s objects.

```yaml
# deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydeployment
spec:
  selector:
    machLabels:
      app: myapp
  replicas: 3
  template:
    metadata:
      name: mypod
      labels:
        app: myapp
    spec:
      containers:
      - name: myimage-container
        image: myimage
```
```sh
kubectl create -f deployment.yml
kubectl get deployments
kubectl scale deployment --replicas=3 mydeployment
```

### Update and Rollout
Rolling update is the default deployment strategy.

```sh
kubectl rollout status deployment/mydeployment   # status log
kubectl apply -f deployment.yml   # updates deployment
kubectl rollout history deployment/mydeployment   # shows revisions
kubectl rollout undo deployment/mydeployment   # rollbacks changes
kubectl delete  deployment mydeployment   # deletes deployment
```

## Networking
IP address is assigned to a Pod.

## Services
Are access points for users.

```yaml
# service.yml
apiVersion: v1
kind: Service
metadata:
  name: myservice
spec:
  type: NodePort
  ports:
  - targetPort: 80
    port: 80
    nodePort: 30008
  selector:
    app: myapp
```

## Application Stack
With Docker:
```sh
docker run -d --name=redis redis
docker run -d --name=db postgress
docker run -d --name=vote -p 5000:80 --link redis:redis voting-app
docker run -d --name=result -p 5001:80 --link db:db result-app
docker run -d --name=worker worker --link db:db --link redis:redis
```

With k8s:
```yaml
# redis-service.yml
apiVersion: v1
kind: Service
metadata: 
  labels: 
    app: redis
  name: redis
spec: 
  clusterIP: None
  ports:
  - name: redis-service
    port: 6379
    targetPort: 6379
  selector: 
    app: redis

# redis-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:alpine
        ports:
        - containerPort: 6379
          name: redis

# db-service.yml
apiVersion: v1
kind: Service
metadata: 
  labels: 
    app: db
  name: db
spec: 
  clusterIP: None
  ports: 
  - name: db
    port: 5432
    targetPort: 5432
  selector: 
    app: db

# db-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  labels:
    app: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: db
        image: postgres:9.4
        env:
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        - name: POSTGRES_USER
          value: postgres
        - name: POSTGRES_PASSWORD
          value: postgres
        ports:
        - containerPort: 5432
          name: db
        volumeMounts:
        - name: db-data
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: db-data
        persistentVolumeClaim:
          claimName: postgres-pv-claim

# db-storage.yml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pv-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

# vote-service.yml
apiVersion: v1
kind: Service
metadata:
  name: vote
  labels:
    apps: vote
spec:
  type: LoadBalancer
  ports:
    - port: 5000
      targetPort: 80
      name: vote-service
  selector:
    app: vote

# vote-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vote
  labels:
    app: vote
spec:
  replicas: 2
  selector:
    matchLabels:
      app: vote
  template:
    metadata:
      labels:
        app: vote
    spec:
      containers:
      - name: vote
        image: voting-app
        ports:
        - containerPort: 80
          name: vote

# result-service.yml
apiVersion: v1
kind: Service
metadata:
  name: result
  labels:
    app: result
spec:
  type: LoadBalancer
  ports:
  - port: 5001
    targetPort: 80
    name: result-service
  selector:
    app: result

# result-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: result
  labels:
    app: result
spec:
  replicas: 1
  selector:
    matchLabels:
      app: result
  template:
    metadata:
      labels:
        app: result
    spec:
      containers:
      - name: result
        image: result-app
        ports:
        - containerPort: 80
          name: result

# worker-service.yml
apiVersion: v1
kind: Service
metadata: 
  labels: 
    apps: worker
  name: worker
spec: 
  clusterIP: None
  selector: 
    app: worker

# worker-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata: 
  labels: 
    app: worker
  name: worker
spec: 
  replicas: 1
  selector:
    matchLabels:
      app: worker
  template: 
    metadata: 
      labels: 
        app: worker
    spec: 
      containers: 
      - image: worker
        name: worker
```