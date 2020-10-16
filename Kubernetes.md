**Node** (Minion) - a physical or virtual machine.
```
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
kubectl scale replicaset myreplica --replicas=5   # scales the replicaset
```