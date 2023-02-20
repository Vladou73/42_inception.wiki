### la ou j'en suis
- https://docs.docker.com/get-started/05_persisting_data/
- https://stackoverflow.com/questions/35841241/docker-compose-named-mounted-volume

Autres : 
- Read about how daemons work and whether it’s a good idea to use them or not.
- Read about PID 1 and the best practices for writing Dockerfiles.
- Comprendre ce qu'est docker-network

### redirections http / https et ssl
- https://phil.writesthisblog.com/redirection-http-https/

### :latest tag
concernant l'interdiction du tag latest. il suffit de rajouter un tag sur la ligne image dans docker-compose.yml
image:my_nginx:v01

 quand il build les images il rajoute un tag latest si on ne lui a pas spécifié 