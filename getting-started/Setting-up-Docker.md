---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


> Docker is a containerization platform that allows you to run applications in a sandboxed environment. You can install Docker on your local machine or on a server. For more information, see the [Docker documentation](https://docs.docker.com/).

# Get Docker and Docker Composer

Download docker from here: [Get Docker](https://docs.docker.com/get-docker/).

## For Mac

I used to have an older Mac, and had problems running Docker Desktop.  Instead, I use a tool called [colima](https://github.com/abiosoft/colima/blob/main/README.md).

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
