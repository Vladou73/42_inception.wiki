## Generic rules
- **This project need to be done on a Virtual Machine**
- All the files required for the configuration of your project must be placed in a srcs folder.

## Makefile
a Makefile is required at the root of your directory. 
- It must set up your entire application (i.e., it has to build the Docker images using
docker-compose.yml).

## Generic Docker rules
- the containers must be built either from the penultimate (avant dernière) stable version of Alpine or Debian. The choice is yours.
- Each Docker image must have the same name as its corresponding service. you have to build yourself the Docker images of your project.
- Each service has to run in a dedicated container.
- you also have to write your own Dockerfiles, one per service. The Dockerfiles must be called in your docker-compose.yml by your Makefile.
- Your containers have to restart in case of a crash.
- The ":latest" tag is prohibited.

## Forbidden
- network: host or --link or links: is forbidden : The network line must be present in your docker-compose.yml file.
- Your containers musn’t be started with a command running an infinite
loop. Thus, this also applies to any command used as entrypoint, or
used in entrypoint scripts. The following are a few prohibited hacky
patches: tail -f, bash, sleep infinity, while true.

## Specifications on containers
- A Docker container that contains NGINX with TLSv1.2 or TLSv1.3 only.
Your NGINX container must be the only entrypoint into your
infrastructure via the port 443 only, using the TLSv1.2 or TLSv1.3
protocol.

- A Docker container that contains WordPress + php-fpm (it must be installed and
configured) only without nginx.
- A Docker container that contains MariaDB only without nginx.

## Specifications on volumes
Your volumes will be available in the /home/vnafissi/data folder of the
host machine using Docker.
- A volume that contains your WordPress database.
- A second volume that contains your WordPress website files.
- A docker-network that establishes the connection between your containers.

## Database
In your WordPress database, there must be two users, one of them being the ad-
ministrator. The administrator’s username can’t contain admin/Admin or admin-
istrator/Administrator

## Domain
- To make things simpler, you have to configure your domain name so it points to your
local IP address.
- This domain name must be vnafissi.42.fr. vnafissi.42.fr will redirect to the IP address pointing to
vnafissi’s website.

## Environment variables
- No password must be present in your Dockerfiles.
- It is mandatory to use environment variables.
- it is recommended to use a .env file to store environment variables, it should be located at the root
of the srcs directory.
