With version 0.4.3, Docker is now supported for the backend of lodestone, prebuilt images are available at: `ghcr.io/lodestone-team/lodestone_core`.
If any issues arise, please create an issue in the [lodestone_core repository](https://github.com/Lodestone-Team/lodestone_core).

# Quick Start
If you just want to use the Docker image, just use these commands
```sh
$ docker volume create lodestone
```
```sh
$ docker run -d \
    --name lodestone \
    --restart unless-stopped \
    -p 16662:16662 \
    -v lodestone:/root/.lodestone \
    ghcr.io/Lodestone-Team/lodestone_core
```

# Building Your Own Image
Currently, our prebuilt images are built via pulling from the newest release.
If you wish to build your own image, the default `Dockerfile` should suffice.
```
$ docker build -t lodestone_core:latest .
```