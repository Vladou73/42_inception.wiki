- `docker ps` : infos sur les containers actuellement en run
- `docker build -t container_name ./path/to/Dockerfile` : The docker build command uses the Dockerfile to build a new container image. Also use this command to update your image after files changes 
the `-t` flag tags your image. Think of this simply as a human-readable name for the final image.
- `docker image ls` : Connaitre les images actuelles (après un build réussi) 

- `docker run -dp 3000:3000 container_name` : Start your container and specify the name of the image you just created.
Use the `-d` flag to run the new container in “detached” mode (in the background).
Use the `-p` flag to create a mapping between the host’s port 3000 to the container’s port 3000. Without the port mapping, you wouldn’t be able to access the application.
En précisant `-it` avant le nom du container, vous accéderez directement au terminal de votre container à son lancement.
- `docker stop <the-container-id>` : stops a running container.
- `docker rm <the-container-id>` : remove a container once it is stopped. `docker rm -f <container-id>` : stops and removes a container
- `docker exec <container-id> <command to execute>` : access a container's terminal


### Networks
- `docker network ls` : check available networks
- `docker network inspect _network_name_` : check docker network created