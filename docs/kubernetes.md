Kubernetes

Step 7.1

$ kubectl scale deployment/catalog-service --replicas=2
$ kubectl get pods -l app=catalog-service --watch  
$ kubectl delete pod <one-of-the-pods>

```
NAME                               READY   STATUS    RESTARTS   AGE
catalog-service-6794654fd7-5w4kh   1/1     Running   0          33s
catalog-service-6794654fd7-djhsb   1/1     Running   0          24s
catalog-service-6794654fd7-5w4kh   1/1     Terminating   0          92s
catalog-service-6794654fd7-5w4kh   1/1     Terminating   0          92s
catalog-service-6794654fd7-rw9nw   0/1     Pending       0          0s
catalog-service-6794654fd7-rw9nw   0/1     Pending       0          0s
catalog-service-6794654fd7-rw9nw   0/1     ContainerCreating   0          0s
catalog-service-6794654fd7-rw9nw   0/1     ContainerCreating   0          1s
catalog-service-6794654fd7-rw9nw   0/1     Running             0          1s
catalog-service-6794654fd7-5w4kh   0/1     Error               0          98s
catalog-service-6794654fd7-5w4kh   0/1     Error               0          99s
catalog-service-6794654fd7-5w4kh   0/1     Error               0          99s
catalog-service-6794654fd7-rw9nw   1/1     Running             0          12s
catalog-service-6794654fd7-rw9nw   1/1     Running             0          12s
```

I deleted the Pod ending in 5w4kh. Kubernetes immediately created a new one, rw9nw, because the
Deployment asks for two Pods and only one was left.
The new Pod was Running after 1 second but showed 0/1, because the app was still starting. It
changed to 1/1 after 12 seconds, when its readiness probe passed. Until then, the other Pod,
djhsb, handled all the requests. The deleted Pod took about 6 seconds to stop: a 5-second wait, then the app shut down. It shows Error
only because Java exits with a non-zero code when it is told to stop. Nothing crashed.
