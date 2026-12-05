# Uploading

```
podman run --rm -v $PWD:/code:ro -v steamcmd-data:/data -v steamcmd-root:/root/.local/share/Steam -it docker.io/steamcmd/steamcmd:debian-13 \
  +login $STEAMUSER +workshop_build_item /code/steamcmd.txt +quit
```
