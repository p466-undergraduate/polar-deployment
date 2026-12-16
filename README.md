Polar Deployment

Everything needed to run the Polar Bookshop system. The application code is in the
catalog-service and edge-service repositories.

(Path | Contents)
docker/docker-compose.yml |  Catalog Service, PostgreSQL, Redis and Keycloak in Docker |

keycloak/realm-config.json |  The PolarBookshop realm: users, roles, clients |

kubernetes/platform/development/services |  PostgreSQL, Redis and Keycloak on Kubernetes |

docs | [Containers](docs/containers.md), [Kubernetes](docs/kubernetes.md), [demo](docs/demo.md)

All passwords and secrets here are for local development only. One-time setup
Keycloak must have the same name everywhere, because that name is part of every token:
echo "127.0.0.1 polar-keycloak" | sudo tee -a /etc/hosts

Docker Compose

(cd ../catalog-service && ./gradlew bootBuildImage)
cd docker
docker compose up -d
http :9001/books
docker compose down

To develop Edge Service, run docker compose up -d and then ./gradlew bootRun in edge-service.

Kubernetes

Run docker compose down first: both setups use the same ports.

```
minikube start --cpus 4 --memory 6g --driver docker --profile polar

kubectl create configmap keycloak-realm-config \
  --from-file=realm-config.json=keycloak/realm-config.json
kubectl apply -f kubernetes/platform/development/services
kubectl get pods --watch
```

When the three platform Pods are running, build and deploy the services:

```
cd ../catalog-service
./gradlew bootBuildImage
minikube image load catalog-service --profile polar
kubectl apply -f k8s

cd ../edge-service
./gradlew bootBuildImage
minikube image load edge-service --profile polar
kubectl apply -f k8s
```

Edge Service reads Keycloak's configuration when it starts, so it may restart a few times if
Keycloak is not ready yet. Forward the ports, each in its own terminal:

```
kubectl port-forward service/polar-keycloak 8080:8080
kubectl port-forward service/edge-service 9000:80
kubectl port-forward service/catalog-service 9001:80
```

Or let Tilt build, deploy and forward. Each repository needs its own dashboard port

```
cd ../catalog-service && tilt up
cd ../edge-service && tilt up --port 10351
```

Stop the cluster with minikube stop --profile polar, or remove it with
minikube delete --profile polar.
