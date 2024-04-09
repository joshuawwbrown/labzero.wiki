# MONGO-DOCKER

## A start/run bash script

This little bash script will start up a docker running the latest production version of Mongo, with a persistent data directory in your home directory. It will create the data directory if it does not exist.


``` bash
#!/bin/bash

# Directory where your persistent data will be stored
DATA_DIRECTORY="~/mongodata"

# Expand the path to the full absolute path
DATA_DIRECTORY=$(eval echo $DATA_DIRECTORY)

# Other options
CONTAINER_NAME="mongo-dev"
MONGO_IMAGE="mongo:latest"
MONGO_PORT="27017:27017"

# Ensure the data directory exists, is a directory, and is writable
if [ ! -d "$DATA_DIRECTORY" ]; then
    echo "Data directory $DATA_DIRECTORY does not exist. Attempting to create it..."
    mkdir -p "$DATA_DIRECTORY"
    if [ $? -ne 0 ]; then
        echo "Failed to create data directory. Please check your permissions."
        exit 1
    fi
fi

if [ ! -w "$DATA_DIRECTORY" ]; then
    echo "Data directory $DATA_DIRECTORY is not writable. Please check your directory permissions."
    exit 1
fi

echo "Data directory $DATA_DIRECTORY is ready."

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