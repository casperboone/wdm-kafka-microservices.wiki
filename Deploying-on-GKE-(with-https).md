- Enable Kubernetes Engine
- Create a new cluster, the default one is good enough. Don't make it too small kafka needs quite some resources
- Fix https by following https://cloud.google.com/kubernetes-engine/docs/how-to/managed-certs, to get it to work without modification call your certificate `wdmk-certificate` and your ip `wdmk2`.
- Using the gcloud console apply `k8s/development` and `k8s/production`

```bash
gcloud container clusters get-credentials <your cluster> --zone <your zone> --project <your project>
# From the root of the repo
kubectl apply -f k8s/development
kubectl apply -f k8s/production
```