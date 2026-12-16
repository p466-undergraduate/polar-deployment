Kubernetes

Step 7.1

$ kubectl scale deployment/catalog-service --replicas=2
$ kubectl get pods -l app=catalog-service --watch  
$ kubectl delete pod <one-of-the-pods>


```
PASTE OUTPUT HERE
```

The Deployment asks for two Pods. When one is deleted, the ReplicaSet sees only one and creates
another straight away. The new Pod is Running first and becomes READY 1/1 only when its
readiness probe succeeds. Until then the Service sends every request to the other Pod. The deleted
Pod stays Terminating for a few seconds: the preStop sleep, then the graceful shutdown.
