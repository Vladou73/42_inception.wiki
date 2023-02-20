### images
- `docker build -t container_name ./path/to/Dockerfile` : The docker build command uses the Dockerfile to build a new container image. Also use this command to update your image after files changes 
the `-t` flag tags your image. Think of this simply as a human-readable name for the final image.
- `docker image ls` : Connaitre les images actuelles (après un build réussi) 

- `docker image rm [OPTIONS] IMAGE [IMAGE...]` : Remove one or more images
- `docker image prune [OPTIONS]` : Remove unused images

### containers

- `docker ps` : infos sur les containers actuellement en run

- `docker run -dp 8080:80 -it container_name` : Start your container and specify the name of the image you just created.
Use the `-d` flag to run the new container in “detached” mode (in the background).
Use the `-p` flag to create a mapping between the host’s port 8080 to the container’s port 80 : transférer le trafic du port 8080 vers le port 80 du conteneur. Without the port mapping, you wouldn’t be able to access the application.
Ainsi, en vous rendant sur l'adresse  http://127.0.0.1:8080 on accès à l'application


`-it` avant le nom du container, vous accéderez directement au terminal de votre container à son lancement.

- `docker exec <container-id> <command to execute>` : access a container's terminal . `docker exec -it <mycontainer> bash` : ouvre un bash dans le container



### Différences entre docker start, run, create

- `create` : creates a fresh new container from a docker image. However, it doesn’t run it immediately.
- `start` : will start any stopped container (with `stop`). If you used docker create command to create a container, you can start it with this command.
- `run` : is a combination of create and start as it creates a new container and starts it immediately. In fact, the [docker run command](https://linuxhandbook.com/run-docker-container/) can even pull an image from Docker Hub if it doesn’t find the mentioned image on your system.

### Stop and remove containers, volumes, images
- `docker stop <the-container-id>` : stops a running container.
- `docker rm <the-container-id>` : remove a container once it is stopped. `docker rm -f <container-id>` : stops and removes a container
- `docker image prune` : remove docker images
- `docker system prune` : cleans up any resources — images, containers, volumes, and networks — that are dangling (not tagged or associated with a container)
- `docker system prune -a` : remove any stopped containers and all unused images (not just dangling images)

### Networks
- `docker network ls` : check available networks
- `docker network inspect _network_name_` : check docker network created


### Inspection

    - Statistiques : `docker stats`
    - Logs : `docker logs <nomducontainer>`
    - Ports ouverts : `docker port <nomducontainer>`
    - Processus : `docker top <nomducontainer>`
    - Différences appliquées : `docker diff <nomducontainer>`
