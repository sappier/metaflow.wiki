Quick start
===========

- [Create k8s cluster on local computer](#create-k8s-cluster-on-local-computer)
- [Install Argo](#install-argo)
- [Configure cluster for Metaflow](#configure-cluster-for-metaflow)
- [Run the helloworld flow](#run-the-helloworld-flow)


Create k8s cluster on local computer
------------------------------------

### MacOS

Install [Docker app for Mac](https://docs.docker.com/docker-for-mac/install/) and enable *Kubernetes* inside the app.

### Linux

One option is to [install k3d](https://k3d.io/#installation).  After that:

```
k3d cluster create argo-1
```

To get the kubeconfig:
```
k3d kubeconfig merge -d argo-1
```

Or alternatively create a separate config file:
```
k3d kubeconfig merge argo-1 -o ~/.k3d/kubeconfig-argo-1.yaml
```

Check you have an access to the cluster:
```
kubectl cluster-info
```

Install Argo
------------

Follow https://argoproj.github.io/argo-workflows/installation/ to install Argo using **standard cluster-wide installation**:
```
kubectl create ns argo
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/stable/manifests/install.yaml
```
⚠ **Note** If the installation above doesn't work (e.g. I can't access argo-server UI in v3.0.1), install previous version:
```
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo-workflows/v2.12.11/manifests/install.yaml
```

### Fix the container runtime executor

```
kubectl -n argo patch cm workflow-controller-configmap -p '{"data": {"containerRuntimeExecutor": "pns"}}'
```

Restart the `workflow-controller` deployment.
```
kubectl rollout restart deployment workflow-controller -n argo
```

### Add access rights to the `default`

```
kubectl create rolebinding metaflow-admin --clusterrole=admin --serviceaccount=default:default
```

### Test the installation

Run the *hello-world* workflow.
```
argo submit --watch https://raw.githubusercontent.com/argoproj/argo/master/examples/hello-world.yaml
argo list
argo get @latest
argo logs @latest
```

### Expose argo-server

```
kubectl patch svc argo-server -n argo -p '{"spec": {"type": "LoadBalancer"}}'
```
The server should be available on the exposed EXTERNAL-IP, port 2746: 
```
$ kubectl -n argo get svc argo-server
NAME          TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
argo-server   LoadBalancer   10.43.115.151   localhost     2746:30538/TCP   3h48m
```
Argo dashboard UI is available on the exposed address.

Configure cluster for Metaflow
------------------------------

### Configure argo-server URL

Metaflow should know the arfo-server address to run workflows.
Edit `~/.metaflowconfig/config.json` and add the URL:
```
{
    "METAFLOW_ARGO_SERVER": "http://127.0.0.1:2746",
    ...
}
```

### Create k8s secret

To access S3 bucket from pods:
```
kubectl create secret generic s3-secret --from-literal=AWS_ACCESS_KEY_ID=XXXXXXXX --from-literal=AWS_SECRET_ACCESS_KEY=YYYYYYYY
```
This way flow could reference it with:
```python
@argo_base(envFrom=[{'secretRef': {'name': 's3-secret'}}])
class MyFlow(FlowSpec):
    ...
```

Run the helloworld flow
-----------------------

See [Episode 0: Hello World](https://docs.metaflow.org/getting-started/tutorials/season-1-the-local-experience/episode00)

```
cd metaflow-tutorials
python 00-helloworld/helloworld.py argo create --env-from='[{"secretRef": {"name": "s3-secret"}}]'
python 00-helloworld/helloworld.py argo trigger
```

Can observe the status with
```
python 00-helloworld/helloworld.py argo list-runs
```

Check logs with
```
argo logs @lates
```