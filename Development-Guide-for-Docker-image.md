# Links

[GithubPackage](https://github.com/jackblk/facebook_remove_adlist/pkgs/container/fb-adlist-remover)

[DockerHub](https://hub.docker.com/r/jackblk/fb-adlist-remover)

# Docker development

## Build

```bash
docker build --rm \
    -t ghcr.io/jackblk/fb-adlist-remover:latest \
    -t jackblk/fb-adlist-remover:latest \
    .
```

## Push

```bash
docker push ghcr.io/jackblk/fb-adlist-remover:latest
docker push jackblk/fb-adlist-remover:latest
```

## Build & Push for multiple platforms

```bash
docker buildx build --rm \
    --platform linux/386,linux/amd64,linux/arm64,linux/ppc64le,linux/s390x,linux/arm/v7,linux/arm/v6 \
    --push \
    -t ghcr.io/jackblk/fb-adlist-remover:latest \
    -t jackblk/fb-adlist-remover:latest \
    .
```