Docker Compose va vous permettre d'orchestrer vos conteneurs, et ainsi de simplifier vos déploiements sur de multiples environnements. Docker Compose est un outil écrit en Python qui permet de décrire, dans un fichier YAML, plusieurs conteneurs comme un ensemble de services. 

## Ecrire un fichier docker-compose
instructions a mettre dans un fichier `docker-compose.yml`


run `docker-compose config` : check la syntaxe du fichier

## CLI
- `docker-compose up` : Lancer la création de l'ensemble des conteneurs presents dans le fichier docker compose
- `docker-compose ps` : voir l'état des conteneurs
- `docker-compose logs -f --tail 5` : voir l'ensemble des logs sur les différents conteneurs de façon continue, tout en limitant l'affichage aux 5 premières lignes.
- `docker-compose stop` : Pour arrêter une stack Docker Compose. Cependant, celle-ci ne supprimera pas les différentes ressources créées par votre stack.
- `docker-compose down` qui détruira l'ensemble des ressources créées.


Nous appelons stack un ensemble de conteneurs Docker lancés via un seul et unique fichier Docker Compose.