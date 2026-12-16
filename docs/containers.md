Containers

Building the image twice

Command:
./gradlew bootJar && docker build -t catalog-service:dockerfile .

First build:

```
 => [internal] load build definition from Dockerfile                                                                                                         0.0s
 => => transferring dockerfile: 767B                                                                                                                         0.0s
 => [internal] load metadata for docker.io/library/eclipse-temurin:21-jre                                                                                    2.3s
 => [auth] library/eclipse-temurin:pull token for registry-1.docker.io                                                                                       0.0s
 => [internal] load .dockerignore                                                                                                                            0.0s
 => => transferring context: 2B                                                                                                                              0.0s
 => [builder 1/4] FROM docker.io/library/eclipse-temurin:21-jre@sha256:29a28010cbba870b62ada5c495c258393aef8476c9ba886059de4901024bbd6b                      5.1s
 => => resolve docker.io/library/eclipse-temurin:21-jre@sha256:29a28010cbba870b62ada5c495c258393aef8476c9ba886059de4901024bbd6b                              0.0s
 => => sha256:e1f2eae4d0f1a2264ba8d84f00ce3247afd428dc564b2a8a76a185e359bfde85 2.46kB / 2.46kB                                                               0.1s
 => => sha256:61b2426cea91f10a54bf9e8da334a861d3e2a92fe7fb208b718d6f3a1f0f1541 52.41MB / 52.41MB                                                             1.9s
 => => sha256:068d49f877e013116244d1a70ca7c644d05cb8a84a602c546fe83fa504f7fe87 157B / 157B                                                                   0.3s
 => => sha256:d853b993c8bb1d90d463040221e2ea94df90354eb489ca20d3fc42d3a65a28c0 19.94MB / 19.94MB                                                             1.4s
 => => sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc 388B / 388B                                                                   0.2s
 => => sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628 41.15MB / 41.15MB                                                             2.1s
 => => extracting sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628                                                                    1.1s
 => => extracting sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc                                                                    0.0s
 => => extracting sha256:d853b993c8bb1d90d463040221e2ea94df90354eb489ca20d3fc42d3a65a28c0                                                                    0.4s
 => => extracting sha256:61b2426cea91f10a54bf9e8da334a861d3e2a92fe7fb208b718d6f3a1f0f1541                                                                    0.9s
 => => extracting sha256:068d49f877e013116244d1a70ca7c644d05cb8a84a602c546fe83fa504f7fe87                                                                    0.0s
 => => extracting sha256:e1f2eae4d0f1a2264ba8d84f00ce3247afd428dc564b2a8a76a185e359bfde85                                                                    0.0s
 => [internal] load build context                                                                                                                            0.4s
 => => transferring context: 28.03MB                                                                                                                         0.4s
 => [stage-1 2/7] RUN useradd spring                                                                                                                         0.7s
 => [builder 2/4] WORKDIR /builder                                                                                                                           0.5s
 => [builder 3/4] COPY build/libs/catalog-service-0.0.1-SNAPSHOT.jar application.jar                                                                         0.1s
 => [builder 4/4] RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted                                                     0.6s
 => [stage-1 3/7] WORKDIR /application                                                                                                                       0.0s
 => [stage-1 4/7] COPY --from=builder /builder/extracted/dependencies/ ./                                                                                    0.1s
 => [stage-1 5/7] COPY --from=builder /builder/extracted/spring-boot-loader/ ./                                                                              0.0s
 => [stage-1 6/7] COPY --from=builder /builder/extracted/snapshot-dependencies/ ./                                                                           0.0s
 => [stage-1 7/7] COPY --from=builder /builder/extracted/application/ ./                                                                                     0.0s
 => exporting to image                                                                                                                                       1.2s
 => => exporting layers                                                                                                                                      0.9s
 => => exporting manifest sha256:073756c767673e0ac8302f87d130487fece3859525320884a11167abd7fd6224                                                            0.0s
 => => exporting config sha256:f91b80c200683f382e045f79981da5cfb5b8a94843c447ef7176b39404c14fad                                                              0.0s
 => => exporting attestation manifest sha256:70e0f8e6c1fde42705ada08e912036b821bf281b56088c2d9f416b443a31745d                                                0.0s
 => => exporting manifest list sha256:c34f92886bf84c314285d9b31a2d462cce5760fa3e135e24eaca5c0a9ae1145c                                                       0.0s
 => => naming to docker.io/library/catalog-service:dockerfile                                                                                                0.0s
 => => unpacking to docker.io/library/catalog-service:dockerfile  
```

Second build, after changing System.out.println("Listing books"); line in BookController:

```
 => [internal] load build definition from Dockerfile                                                                                                         0.0s
 => => transferring dockerfile: 767B                                                                                                                         0.0s
 => [internal] load metadata for docker.io/library/eclipse-temurin:21-jre                                                                                    0.7s
 => [auth] library/eclipse-temurin:pull token for registry-1.docker.io                                                                                       0.0s
 => [internal] load .dockerignore                                                                                                                            0.0s
 => => transferring context: 2B                                                                                                                              0.0s
 => [builder 1/4] FROM docker.io/library/eclipse-temurin:21-jre@sha256:29a28010cbba870b62ada5c495c258393aef8476c9ba886059de4901024bbd6b                      0.0s
 => => resolve docker.io/library/eclipse-temurin:21-jre@sha256:29a28010cbba870b62ada5c495c258393aef8476c9ba886059de4901024bbd6b                              0.0s
 => [internal] load build context                                                                                                                            0.3s
 => => transferring context: 28.03MB                                                                                                                         0.3s
 => CACHED [builder 2/4] WORKDIR /builder                                                                                                                    0.0s
 => [builder 3/4] COPY build/libs/catalog-service-0.0.1-SNAPSHOT.jar application.jar                                                                         0.1s
 => [builder 4/4] RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted                                                     0.7s
 => CACHED [stage-1 2/7] RUN useradd spring                                                                                                                  0.0s
 => CACHED [stage-1 3/7] WORKDIR /application                                                                                                                0.0s
 => CACHED [stage-1 4/7] COPY --from=builder /builder/extracted/dependencies/ ./                                                                             0.0s
 => CACHED [stage-1 5/7] COPY --from=builder /builder/extracted/spring-boot-loader/ ./                                                                       0.0s
 => CACHED [stage-1 6/7] COPY --from=builder /builder/extracted/snapshot-dependencies/ ./                                                                    0.0s
 => [stage-1 7/7] COPY --from=builder /builder/extracted/application/ ./                                                                                     0.0s
 => exporting to image                                                                                                                                       0.1s
 => => exporting layers                                                                                                                                      0.0s
 => => exporting manifest sha256:ad095ac6e1edad336e6ac4aa01f9f6f7e68b8338af81c383da2a08aaa9d1b39a                                                            0.0s
 => => exporting config sha256:bb034c14a720da49c3074c0d5f3e61f7faf36f8035b3d9f0552c5bd9eb34c277                                                              0.0s
 => => exporting attestation manifest sha256:893f272897cd9429447fd231318aa2c03a0e1ee3c584461793f64dcc976aeb48                                                0.0s
 => => exporting manifest list sha256:d3a06ec1795cd39765988ceeb211be88adcc12de2cd9767f82f2d24f281437ab                                                       0.0s
 => => naming to docker.io/library/catalog-service:dockerfile                                                                                                0.0s
 => => unpacking to docker.io/library/catalog-service:dockerfile      
```

The second build was faster because Docker reused the layers that didn't change. Those are the ones marked CACHED. I only changed my own code, so only the last layer, which holds that code, had to be copied into the image again. The libraries stayed the same.

Not running as root

Command:
docker run --rm --entrypoint id catalog-service:dockerfile

Output:
uid=1001(spring) gid=1001(spring) groups=1001(spring)

The user is spring, not root. This is safer, because someone who broke into the app would have fewer permissions.

Why the books disappear

I added a book, then ran docker compose down and docker compose up -d. The book was gone.

This happens because docker compose down deletes the containers, and the database's data goes with them. The next up starts a new, empty database. The two sample books come back only because the app adds them every time it starts.

To keep the data, the database would need a named volume, which is storage that stays when the container is deleted.