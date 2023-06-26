If you have Docker installed, you can build a complete environment for Lute with a single shell command from the Lute root directory.

Before building, you'll need to setup your `.env` file, using the `.env.example.docker` file as a template.  See [https://github.com/jzohrab/lute/wiki/Configuration#docker](Configuration - Docker).  Then run:

```
$ cd /path/to/your/Lute
$ docker compose build
```

# Installing Docker

## What is Docker?

Docker is a containerization platform that allows you to run applications in a sandboxed environment. You can install Docker on your local machine or on a server. For more information, see the [Docker documentation](https://docs.docker.com/).

## Get Docker and Docker Composer

Download docker from here: [Get Docker](https://docs.docker.com/get-docker/).

### For Mac

I use an older Mac, and had problems running Docker Desktop.  Instead, I use a tool called [colima](https://github.com/abiosoft/colima/blob/main/README.md).

Condensed notes from a [colima tutorial](https://smallsharpsoftwaretools.com/tutorials/use-colima-to-run-docker-containers-on-macos/):

```
brew install colima
brew install docker docker-compose
mkdir -p ~/.docker/cli-plugins
ln -sfn $(brew --prefix)/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose

# using
colima start
docker run hello-world
[ ... etc ... building images, running containers, starting/stopping, etc ]
colima stop
```
