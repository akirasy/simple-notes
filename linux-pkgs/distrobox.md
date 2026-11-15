---
title  : distrobox
layout : default
parent : Linux Packages
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}


## Run Distrobox using Podman (instead of Docker)

To force Distrobox to use Podman when creating a container, set the `DBX_CONTAINER_MANAGER` environment variable:

```
DBX_CONTAINER_MANAGER="podman" distrobox create \
  --name debian \
  --image debian:latest \
  --home ~/Container/distrobox/debian
```

Or specify it with create option:

```
# Podman
distrobox create \
  --image debian:stable \
  --name debian-box \
  --container-manager podman

# Docker
distrobox create \
  --image debian:stable \
  --name debian-box \
  --container-manager docker
```
 
## Create an Instance with its Own Home Folder

Pass the `--home` (or `-H`) flag during creation to isolate configs, cache, and dotfiles:

```
distrobox create \
  --name <container_name> \
  --image <image_name> \
  --home ~/Path/To/Custom/Home \
  --container-manager podman
```

## View Container Initialization Logs

If `distrobox enter` hangs during the `"Installing basic packages..."` step, stream the live installation logs from a separate terminal tab:

```
podman logs -f <container_name>
```

## Removing a Distrobox

To cleanly delete a box (which stops it, removes the container instance, and cleans up integration entries), use the distrobox `rm` command:

```
# Remove box only
distrobox rm debian-stable

# Force deletion (if the container is acting up or running):
distrobox rm --force debian-stable

# Delete the custom home directory too (if you used a custom path and want to wipe it completely):
distrobox rm --rm-home debian-stable
```

## Checking Container Status

To see a quick overview of all your running or created boxes, their image sources, and status:

```
distrobox list
```
