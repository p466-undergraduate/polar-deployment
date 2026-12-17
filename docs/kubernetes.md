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

I deleted the pod ending in 5w4kh. Kubernetes immediately created a new one, rw9nw, because the
Deployment asks for two Pods and only one was running.
The new pod was Running after 1 second but showed 0/1, because the app was still starting. It
changed to 1/1 after 12 seconds, when its readiness probe passed. Until then, the other Pod,
djhsb, handled the requests. The deleted Pod took about 6 seconds to stop: a 5-second wait, then the app shut down. It shows Error
only because Java exits with a non-zero code when it is told to stop. Nothing crashed.

E1: Readiness versus liveness

Test 1: database check in readiness

$ kubectl scale deployment/catalog-service --replicas=2
$ kubectl scale deployment/polar-postgres --replicas=0
$ kubectl get pods -l app=catalog-service
$ kubectl get endpoints catalog-service
$ http :9000/books

While the database was down:

```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS    RESTARTS   AGE
catalog-service-6c47478f55-clsnd   0/1     Running   0          72s
catalog-service-6c47478f55-zkdpv   0/1     Running   0          83s

$ kubectl get endpoints catalog-service
NAME              ENDPOINTS   AGE
catalog-service               37m

$ curl -i http://localhost:9000/books
HTTP/1.1 200 OK
X-RateLimit-Remaining: 19
X-RateLimit-Requested-Tokens: 1
X-RateLimit-Burst-Capacity: 20
X-RateLimit-Replenish-Rate: 10
Content-Type: text/plain;charset=UTF-8
Content-Length: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Referrer-Policy: no-referrer

```

$ kubectl scale deployment/polar-postgres --replicas=1

After the database came back:

```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS    RESTARTS   AGE
catalog-service-6c47478f55-clsnd   1/1     Running   0          95s
catalog-service-6c47478f55-zkdpv   1/1     Running   0          106s

$ kubectl get endpoints catalog-service
NAME              ENDPOINTS                           AGE
catalog-service   10.244.0.12:9001,10.244.0.13:9001   37m

$ curl -i http://localhost:9000/books
HTTP/1.1 500 Internal Server Error
transfer-encoding: chunked
X-RateLimit-Remaining: 19
X-RateLimit-Requested-Tokens: 1
X-RateLimit-Burst-Capacity: 20
X-RateLimit-Replenish-Rate: 10
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
Content-Type: application/json
Date: Wed, 16 Dec 2026 23:58:50 GMT
Referrer-Policy: no-referrer

{"timestamp":"2026-12-16T23:58:50.922+00:00","status":500,"error":"Internal Server Error","path":"/books"}
Both Pods were ready again 21 seconds after the database came back.
```

The database has no permanent storage, so it comes back empty. Catalog Service has to restart once to
create the book table again:

$ kubectl rollout restart deployment/catalog-service

Test 2: database check in liveness

$ kubectl set env deployment/catalog-service MANAGEMENT_ENDPOINT_HEALTH_GROUP_READINESS_INCLUDE=readinessState MANAGEMENT_ENDPOINT_HEALTH_GROUP_LIVENESS_INCLUDE=livenessState,db

I turned the database off and on again in the same way.

While the database was down:

```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS             RESTARTS      AGE
catalog-service-6644f56f79-d5tc9   0/1     CrashLoopBackOff   4 (40s ago)   2m43s
catalog-service-6644f56f79-p9l7q   0/1     CrashLoopBackOff   4 (34s ago)   2m32s

$ kubectl get endpoints catalog-service
NAME              ENDPOINTS   AGE
catalog-service               40m

$ curl -i http://localhost:9000/books
HTTP/1.1 200 OK
X-RateLimit-Remaining: 19
X-RateLimit-Requested-Tokens: 1
X-RateLimit-Burst-Capacity: 20
X-RateLimit-Replenish-Rate: 10
Content-Type: text/plain;charset=UTF-8
Content-Length: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Referrer-Policy: no-referrer
```

After the database came back:

```
$ kubectl get pods -l app=catalog-service
NAME                               READY   STATUS             RESTARTS      AGE
catalog-service-6644f56f79-d5tc9   0/1     Running            5 (62s ago)   3m5s
catalog-service-6644f56f79-p9l7q   0/1     CrashLoopBackOff   4 (56s ago)   2m54s

$ kubectl get endpoints catalog-service
NAME              ENDPOINTS   AGE
catalog-service               40m

$ curl -i http://localhost:9000/books
HTTP/1.1 200 OK
X-RateLimit-Remaining: 19
X-RateLimit-Requested-Tokens: 1
X-RateLimit-Burst-Capacity: 20
X-RateLimit-Replenish-Rate: 10
Content-Type: text/plain;charset=UTF-8
Content-Length: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0
Referrer-Policy: no-referrer


```

Why liveness is worse

When readiness fails, Kubernetes only stops sending requests to the Pod. The app keeps running, and
it gets requests again as soon as the check passes.

When liveness fails, Kubernetes restarts the Pod. That doesn't help, because the problem is the
database and not the app. Both copies fail at the same time, so both restart. They also can't start
without the database, so they keep crashing, and Kubernetes waits longer before each new try. Even
after the database is back, the app stays down until the next try. Liveness should only check for
problems that a restart can fix.
