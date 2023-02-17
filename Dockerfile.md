### APT instructions
est un outil en ligne de commande pour gérer les paquets. Il fournit des commandes pour chercher et gérer autant que pour rechercher des informations à propos des paquets.

- `apt update ` : maj la liste des paquets disponibles
`-y` flag : Automatic yes to prompts. Assume "yes" as answer to all prompts and run non-interactively.

- `apt clean` : Clears out the local repository of retrieved package files. It removes everything but the lock file from /var/cache/apt/archives/ and /var/cache/apt/archives/partial/. 

### Various commands

Commandes executées pendant le build
-  `FROM` qui vous permet de définir l'image source ;
- `RUN` qui vous permet d’exécuter des commandes dans votre conteneur ;
- `ADD` qui vous permet d'ajouter des fichiers dans votre conteneur ;
- `WORKDIR` qui vous permet de définir votre répertoire de travail ;
- `EXPOSE` qui permet de définir les ports d'écoute par défaut ;
- `VOLUME` qui permet de définir les volumes utilisables ;
Commandes executées pendant le run
- `CMD` / `ENTRYPOINT` : qui permet de définir la commande par défaut lors de l’exécution de vos conteneurs Docker.

### CMD vs ENTRYPOINT
- difference between `CMD` and `ENTRYPOINT` : https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile
The ENTRYPOINT specifies a command that will always be executed when the container starts. The CMD specifies arguments that will be fed to the ENTRYPOINT. If you want to make an image dedicated to a specific command you will use ENTRYPOINT ["/path/dedicated_command"]

Otherwise, if you want to make an image for general purpose, you can leave ENTRYPOINT unspecified and use CMD ["/path/dedicated_command"] as you will be able to override the setting by supplying arguments to docker run.



### Docker errors
`COPY failed: forbidden path outside the build context:` 
- Dockerfile: Will only see files under its own relative path
- Context: a place in "space" where the files you want to share and your Dockerfile will be copied to