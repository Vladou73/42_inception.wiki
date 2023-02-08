## Generic rules

- This project need to be done on a Virtual Machine
- All the files required for the configuration of your project must be placed in a srcs
folder.

## Makefile
a Makefile is also required and must be located at the root of your directory. 
- It must set up your entire application (i.e., it has to build the Docker images using
docker-compose.yml).

## Docker
- Each Docker image must have the same name as its corresponding service. you have to build yourself the Docker images of your project.
- Each service has to run in a dedicated container.
- you also have to write your own Dockerfiles, one per service. The Dockerfiles must be called in your docker-compose.yml by your Makefile.
- Your containers have to restart in case of a crash.

## Specifications on containers and volumes
- A Docker container that contains NGINX with TLSv1.2 or TLSv1.3 only.
- A Docker container that contains WordPress + php-fpm (it must be installed and
configured) only without nginx.
- A Docker container that contains MariaDB only without nginx.

- A volume that contains your WordPress database.
- A second volume that contains your WordPress website files.
- A docker-network that establishes the connection between your containers.
