# Working with Docker

 - [Push updated image](https://docs.docker.com/docker-cloud/builds/push-images/)

## Run docker image in interactive mode

```bash
$ docker run -it --rm leandrojdl/mumuki-sqlite-worker
```

## Build/Update docker image locally after change Dockerfile

```bash
$ cd ./mumuki-sqlite-runner/worker
$ docker build -t leandrojdl/mumuki-sqlite-worker .
```

## Push updated image

```bash
$ docker images # view local images and copy hash
$ docker tag 3bfd2c27121c leandrojdl/mumuki-sqlite-worker:2.0-alpine # set new version
$ docker tag 3bfd2c27121c leandrojdl/mumuki-sqlite-worker:latest     # set latest
$ docker push leandrojdl/mumuki-sqlite-worker # push to docker
```
