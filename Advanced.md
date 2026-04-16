# Docker
## Prerequisites
1. Docker ([Download link](https://www.docker.com/)).
1. Compatible terminal (bash/zsh/powershell).

## Acquiring an image
### DockerHub image 
Users may pull a pre-made image from [DockerHub at this link](https://hub.docker.com/repository/docker/mayne941/castanet/general). This contains version 7 of the Castanet application, all of its dependencies and a Kraken2 database for labelling Human reads. 
1. Pull container with ```$ docker pull mayne941/castanet```

### Build from source
Users may build a Docker container from source using the following instructions.
1. Ensure your system has Docker installed.
1. Navigate to the Castanet repository.
1. Build the container with ```$ docker build . --t {workspace}/castanet:v{x}.{y}```

## Executing commands from a container
### N.b. the dockerhub image does NOT have a Kraken2 database installed by default! This will cause the dep test to fail and, unless you mount a directory containing one, you will have to specify to not run the Kraken2 prefilter (-DoKrakenPrefilter parameter)
1. Run the container with ```$ docker run -d -v /path/to/data:/path/to/mount 'castanet' sleep infinity```, changing `path/to/data` to the volume you wish to mount and `path/to/mount` to where your mounted directory should live inside the container.
1. Check the container status and find the container ID with ```$ docker ps```
1. Exec into container (with bash shell) with ```$ docker exec -it XXXXXXX bash```, where `XXXXXXX` is your container ID
1. Confirm that Castanet is functional with the Castanet dependency test ```$ python3 -m app.castanet_lite_deptest```

