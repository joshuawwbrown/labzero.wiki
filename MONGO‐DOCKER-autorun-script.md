# MONGO-DOCKER

## A start/run bash script

Run this at the command line to create or restart a mongo docker

``` bash
#!/bin/bash

# Directory where your persistent data will be stored
DATA_DIRECTORY="/Users/joshuabrown/project1/mongodata"

# Other options
CONTAINER_NAME="mongo-dev"
MONGO_IMAGE="mongo:latest"
MONGO_PORT="27017:27017"

# Check if the container exists
container_exists=$(docker ps -a --format "{{.Names}}" | grep -w "$CONTAINER_NAME")

if [ -n "$container_exists" ]; then
    # Container exists, check if it's running
    is_running=$(docker inspect --format="{{.State.Running}}" $CONTAINER_NAME 2>/dev/null)

    if [ "$is_running" == "false" ]; then
        echo "Container exists but is not running, starting it..."
        docker start $CONTAINER_NAME
    else
        echo "Container is already running."
    fi
else
    # Container does not exist, run a new one
    echo "Container does not exist, running a new one..."
    docker run -d -p $MONGO_PORT --name $CONTAINER_NAME -v $DATA_DIRECTORY:/data/db $MONGO_IMAGE
fi
```