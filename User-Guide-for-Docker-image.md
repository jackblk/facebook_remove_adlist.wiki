Run using Docker:
```bash
# this will run all commands, using local env file
# image is hosted on GithubPackage
docker run --rm \
    --volume "$(pwd)/.env:/app/.env" \
    -it ghcr.io/jackblk/fb-adlist-remover:latest all

# will run `del-ad` only, with option of loading 10 lists of advertisers
# using env from CLI, image is hosted on DockerHub
docker run --rm \
    --env "FB_COOKIES=cookies_here" \
    -it jackblk/fb-adlist-remover:latest -c 10
```

ghcr.io/jackblk/fb-adlist-remover:latest
jackblk/fb-adlist-remover:latest