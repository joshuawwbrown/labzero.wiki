## Docker basics

List running containers:

`docker ps`

Attach to a running container:

`docker attach <name or id>`

Kill a running container:

`docker kill <name or id>`

## Docker engine full docs:

Here: [Docker Reference](https://docs.docker.com/engine/reference/run/)

## Samples

A sample [Dockerfile](https://github.com/joshuawwbrown/labzero/blob/master/Dockerfile)

A sample [dockerNignxConfig](https://github.com/joshuawwbrown/labzero/blob/master/dockerNginxConfig)

A build command (**build.sh**) - Replace **PROJECTNAME** with the app name:

```
#!/bin/bash
docker build -t PROJECTNAME .
```

A run command (**run.sh**)
 - Replace **LOCAL_APP_PATH** with your local path to the your dev repo
 - Replace **PROJECTNAME** with the app name:

```
#!/bin/bash

docker run --rm -p 8300:80 -v /LOCAL_APP_PATH:/home/zero/app -it PROJECTNAME bash
```

