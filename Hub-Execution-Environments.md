[Overview](./Hub-Overview) > Execution Environments

### Execution Environments

An Execution Environment is really a container.

Hub serves as a local container registry, allowing users to upload containers (these are called local EEs),
and it can also download containers from other registries (these are called remote EEs).

Adding locals can only be done using podman/docker:

|podman|docker|
|-|-|
|`podman login localhost:5001 --tls-verify=false`|`docker login localhost:5001`|
|`podman pull docker.io/library/alpine`|`docker pull alpine`|
|`podman image tag alpine localhost:5001/alpine:latest`|`docker image tag alpine localhost:5001/alpine:latest`|
|`podman push localhost:5001/alpine:latest --tls-verify=false`|`docker push localhost:5001/alpine:latest`|

on dev, this needs `/v2/` and `/extensions/v2/` proxied to oci-env.

UI for adding remotes needs a [Remote Registry](./Hub-Remote-Registries) to exist..

```
TODO 
mention library/ prefix for non-namespaced containers.
detail screens..
Signing, Use in controller, Manage Tags
Activity, Images, Image layers (by tag & digest)
multi-arch images
namespace optional - magic route suffix
```