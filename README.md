# Polar Deployment

Everything needed to run the Polar Bookshop system. The application code is in the
`catalog-service` and `edge-service` repositories.

All passwords and secrets here are for local development only.

## Docker Compose

```
(cd ../catalog-service && ./gradlew bootBuildImage)
cd docker
docker compose up -d
http :9001/books
docker compose down
```
