## NGINX

[Nginx](https://www.nginx.com/), prononcé comme « engine-ex », est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme [reverse proxy](https://kinsta.com/fr/blog/proxy-inverse/), cache HTTP, et load balancer.

Nginx est conçu pour offrir une faible utilisation de la mémoire et une grande simultanéité. Plutôt que de créer de nouveaux processus pour chaque requête Web, Nginx utilise une approche asynchrone et événementielle où les requêtes sont traitées dans un seul thread.

- Qu'est-ce qu'un serveur web : https://developer.mozilla.org/fr/docs/Learn/Common_questions/Web_mechanics/What_is_a_web_server

## Alpine or Debian
Alpine Linux est une distribution Linux légère, orientée sécurité, elle contient le moins de fichiers et outils possibles afin de laisser la possibilité au développeur de les installer par lui même si besoin.

Debian est le système d'exploitation universel. Les systèmes Debian utilisent actuellement le noyau Linux ou le noyau [FreeBSD](https://www.freebsd.org/fr/).

## Dockerfile

Exemples de Dockerfile pour images nginx et options possibles : https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-docker/


### Start NginX : CMD or ENTRYPOINT

- `nginx` command vs `systemctl` : https://stackoverflow.com/questions/54017277/whats-the-difference-between-starting-nginx-with-command-nginx-service-star

Running the command nginx will start the application and wait for your user action to stop it.

The systemctl or service commands are nearly the same thing and running service nginx start or systemctl start nginx will start a service in the background running the Nginx daemon.

- `["nginx", "-g", "daemon off;"]`
- comment lancer nginx avec docker : https://stackoverflow.com/questions/18861300/how-to-run-nginx-within-a-docker-container-without-halting

- pourquoi utiliser daemon off : https://stackoverflow.com/questions/25970711/what-is-the-difference-between-nginx-daemon-on-off-option

For Docker containers (or for debugging), the daemon off; directive tells Nginx to stay in the foreground. For containers this is useful as best practice is for one container = one process. One server (container) has only one service.

- `-g` sets a global configuration option

## Ports
Un port est un numéro de communication utilisé par les ordinateurs pour échanger des données sur un réseau. Chaque type de données utilise un port spécifique, afin de permettre aux ordinateurs de savoir comment traiter les données reçues.

### Ports 80 et 443
Les ports TCP 80 et 443 sont les ports standard pour Internet pour les protocoles HTTP et HTTPS (Hypertext Transfer Protocol Secure)
Le port 443 est un numéro de port logiciel utilisé pour le transport de données sécurisées sur Internet. Il est principalement utilisé pour la communication sécurisée via le protocole HTTPS (Hypertext Transfer Protocol Secure), qui permet de protéger les communications entre un ordinateur et un serveur à l'aide de technologies de chiffrement comme SSL (Secure Sockets Layer) ou TLS (Transport Layer Security).

### Change the actual port that nginx is starting up on.
https://stackoverflow.com/questions/47364019/how-to-change-the-port-of-nginx-when-using-with-docker

- in `nginx.conf` file, add a listen line : `server { listen 443;}`
By default, Nginx image (et donc aussi nginx qu'on télécharge dans notre image ?) écoute/démarre sur le port 80.
If you want to change the port nginx starts up on inside the container, you have to modify the /etc/nginx/nginx.conf file inside the container. If you don't do it, you cannot map to port 443 inside the container because there is no process that listen to this port.
- Ensuite on expose également le même port avec `EXPOSE` dans le Dockerfile





## Transport Layer Security (TLS)
is a widely adopted security protocol designed to facilitate privacy and data security for communications over the Internet. The most recent version is TLS 1.3 released in 2018.

There are three main components to what the TLS protocol accomplishes:
- Encryption: hides the data being transferred from third parties.
- Authentication: ensures that the parties exchanging information are who they claim to be.
- Integrity: verifies that the data has not been forged or tampered with.

example : encrypting the communication between web applications and servers, such as web browsers loading a website. 

TLS evolved from a previous encryption protocol called Secure Sockets Layer (SSL)

HTTPS is an implementation of TLS encryption on top of the HTTP protocol. Any website that uses HTTPS is therefore employing TLS encryption.


The server certificate is a public entity. It is sent to every client that connects to the server. The private key is a secure entity and should be stored in a file with restricted access, however, it must be readable by nginx’s master process. The private key may alternately be stored in the same file as the certificate: 


- explanations on TLS handshake : https://en.wikipedia.org/wiki/Transport_Layer_Security#TLS_handshake
- Documentation et tuto qui a l'air complète sur le sujet : https://angristan.fr/configurer-https-nginx/
### openssl-req (in Dockerfile)
The req command primarily creates and processes certificate requests in PKCS#10 format. It can additionally create self signed certificates for use as root CAs for example.

By default certificate is valid for 30 days
    
-`-nodes` : if this option is specified then if a private key is created it will not be encrypted.
- `-out et -keyout` : indique où l’on souhaite stocker le certificat et la clef de notre SSL 
- `-x509` : this option outputs a self signed certificate instead of a certificate request. This is typically used to generate a test certificate or a self signed root CA.


- example : `openssl req -x509 -nodes -days 365 -subj "/C=CA/ST=QC/O=Company, Inc./CN=mydomain.com" -addext "subjectAltName=DNS:mydomain.com" -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt;`

### Fix https / ssl errors

https://www.digitalocean.com/community/tutorials/nginx-ssl-certificate-https-redirect-errors

- “The plain HTTP request was sent to HTTPS port” Error in Nginx : https://www.tecmint.com/fix-400-bad-request-in-nginx/
- A self-signed certificate is not trusted by browsers. You have to provide a real certificate which is signed by a Certificate Authority, example with letsEncrypt

For example, if you’re using a [self-signed SSL certificate](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-22-04), this is not verified by a Certificate Authority (CA) such as with Let’s Encrypt. As a result, when you navigate to your browser at https://example.com, a message prompt will likely appear as a warning to visitors that this site is unsafe:
In this scenario, there is an error that reads Your connection is not private and has a specific error stating NET::ERR_CERT_AUTHORITY_INVALID. It is possible to surpass this despite the certificate not being secure if you press on the Advanced option:

### Look for errors

Inspecting Your Nginx Error Log : dans le container, `cat /var/log/nginx/error.log` et `cat /var/log/nginx/access.log`
