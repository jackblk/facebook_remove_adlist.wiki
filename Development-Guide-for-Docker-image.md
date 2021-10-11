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

## Test

```bash
docker run --rm -it \
    --env "FB_EMAIL=abc" \
    --env "FB_APP_PASSWORD=def" \
    ghcr.io/jackblk/fb-adlist-remover:latest del-ad -c 10

docker run --rm -it \
    --env "FB_EMAIL=abc" \
    --env "FB_APP_PASSWORD=def" \
    ghcr.io/jackblk/fb-adlist-remover:latest all
```


## Push

```bash
docker push ghcr.io/jackblk/fb-adlist-remover:latest
docker push jackblk/fb-adlist-remover:latest
```

## Build & Push for multiple platforms

```bash
docker buildx build --rm \
    --platform linux/amd64,linux/arm64,linux/arm/v7,linux/arm/v6,linux/ppc64le,linux/s390x,linux/386 \
    --push \
    -t ghcr.io/jackblk/fb-adlist-remover:latest \
    -t jackblk/fb-adlist-remover:latest \
    .
```