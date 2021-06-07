The application can be installed locally from source, or with the Docker images.

# Local

You'll need to install all the dependencies of the application, including:
- `python3`, with `venv` or `virtualenv` package if possible
- `npm` or `yarn`
- the `arangodb3` database

Follow the instructions [here](https://github.com/Dadard29/PassiveDNS/wiki/Local-installation)

# Docker

For each component of the application, a Docker image exists. They are available on the [Docker Hub](https://hub.docker.com/):
- the database: https://hub.docker.com/_/arangodb
- the API: https://hub.docker.com/repository/docker/dadard29/passive-dns-api
- the scheduler: https://hub.docker.com/repository/docker/dadard29/passive-dns-scheduler

Follow the instructions [here](https://github.com/Dadard29/PassiveDNS/wiki/Docker-Installation)