Docker Compose va vous permettre d'orchestrer vos conteneurs, et ainsi de simplifier vos déploiements sur de multiples environnements. Docker Compose est un outil écrit en Python qui permet de décrire, dans un fichier YAML, plusieurs conteneurs comme un ensemble de services. 

- https://docs.docker.com/compose/

## Ecrire un fichier docker-compose
instructions a mettre dans un fichier `docker-compose.yml`


run `docker-compose config` : check la syntaxe du fichier

## CLI
- `docker-compose up` : Lancer la création de l'ensemble des conteneurs presents dans le fichier docker compose
Lors de l'exécution de cette commande, Docker Compose commence par vérifier si nous disposons bien en local des images nécessaires au lancement des stacks. Dans le cas contraire, il les télécharge depuis une registry, ou les build via un `docker build`. Puis celui-ci lance les deux conteneurs sur votre système 

- `docker-compose ps` : voir l'état des conteneurs
- `docker-compose logs -f --tail 5` : voir l'ensemble des logs sur les différents conteneurs de façon continue, tout en limitant l'affichage aux 5 premières lignes.
- `docker-compose stop` : Pour arrêter une stack Docker Compose. Cependant, celle-ci ne supprimera pas les différentes ressources créées par votre stack.
- `docker-compose down` qui détruira l'ensemble des ressources créées.
- `docker compose convert` : check env variables replaced with real values

Nous appelons stack un ensemble de conteneurs Docker lancés via un seul et unique fichier Docker Compose.

## ARGUMENTS
- `image` qui permet de spécifier l'image source pour le conteneur
- `build` qui permet de spécifier le Dockerfile source pour créer l'image du conteneur
- `volume` qui permet de spécifier les points de montage entre le système hôte et les conteneurs
- `restart` qui permet de définir le comportement du conteneur en cas d'arrêt du processus
- `environment` qui permet de définir les variables d’environnement
- `depends_on` qui permet de dire que le conteneur dépend d'un autre conteneur
- `ports` qui permet de définir les ports disponibles entre la machine host et le conteneur

## ENV VARIABLES
https://docs.docker.com/compose/environment-variables/set-environment-variables/