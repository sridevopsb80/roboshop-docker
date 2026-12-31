# Roboshop-Docker

This repo: 
- creates Docker images for Roboshop components using [Docker compose](docker-compose.yaml),
- brings up Docker containers for components.

Use [docker repo](https://github.com/sridevopsb80/docker) to create a instance with docker installed.

Notes:

    1. If Docker images are not built and present locally, they will be pulled from the github repo defined in docker-compose.yaml. 
    2. Some databases (mysql for example) might take time to come up completely which might lead to database timeouts and container issues on that component. Restart the container after the db container is up and running.

### Docker Compose commands:

```yml
docker compose build                                         # build images for all components defined in docker-compose.yaml
docker-compose -f docker-compose.yml build <component>       # build image for a specific component
docker compose up -d                                         # create + start all containers, in dependency order, detached
docker compose down                                          # stop and remove all containers, networks
docekr compose stop                                          # stops the container, but does not remove it
docker compose ps                                            # list running containers
docker compose ps -a                                         # list all containers
docker compose logs -f                                       # tail logs from all services
```

