Deploying on a local Kubernetes cluster. Based on installing on a Kubernetes cluster in Docker for windows, should be the same on other bare metal installations.

Install [Helm](https://helm.sh/) and init it with `helm init` and wait for tiller to start. A Helm installation is on your computer, but when you reset your cluster you need to run `helm init` again so that your new cluster also understands Helm.

Install [`nginx-ingress`](https://kubernetes.github.io/ingress-nginx/), other ones probably work too. If your environment already has an ingress controller this step is not needed (like GKE).

```bash
helm install stable/nginx-ingress --name my-nginx
```

Apply kafka and zookeeper
```bash
kubectl apply -f k8s/development
```

Apply the services
```bash
kubectl apply -f k8s/production
```

Check if everything is running
```bash
kubectl get pods
```

Annotate the ingress to allow non-https requests.
```bash
kubectl annotate -f k8s/production/ingress.yml nginx.ingress.kubernetes.io/ssl-redirect=false
```

## Troubleshooting
```bash
# Getting specific info about a specific pod (pod name from kubectl get pods)
kubectl describe pods/<pod-name>

# Reading the logs of a specific pod
kubectl logs pods/<pod-name>

# List everything that is running
kubectl get all

# List everything that is running including system resources
kubectl get all --all-namespaces
```
