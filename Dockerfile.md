### APT instructions
est un outil en ligne de commande pour gérer les paquets. Il fournit des commandes pour chercher et gérer autant que pour rechercher des informations à propos des paquets.

- `apt update ` : maj la liste des paquets disponibles
`-y` flag : Automatic yes to prompts. Assume "yes" as answer to all prompts and run non-interactively.

- `apt clean` : Clears out the local repository of retrieved package files. It removes everything but the lock file from /var/cache/apt/archives/ and /var/cache/apt/archives/partial/. 

### Docker errors
`COPY failed: forbidden path outside the build context:` 
- Dockerfile: Will only see files under its own relative path
- Context: a place in "space" where the files you want to share and your Dockerfile will be copied to