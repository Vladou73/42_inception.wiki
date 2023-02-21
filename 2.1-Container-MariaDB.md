[MariaDB](https://mariadb.org/) is an open-source database management system (DBMS), commonly used as an alternative for the MySQL portion of the popular [LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mariadb-php-lamp-stack-debian10) (Linux, Apache, MySQL, PHP/Python/Perl) stack. It’s intended to be a drop-in replacement for MySQL and Debian now only ships with MariaDB packages. If you attempt to install MySQL server-related packages, you’ll receive the compatible MariaDB replacement versions instead.

## mysql_secure_installation
Est-ce qu'on a besoin de run ce script ?
- https://mariadb.com/kb/en/mysql_secure_installation/
- https://opensharing.fr/commandes-linux-mysql_secure_installation

## Configuration file
- https://mariadb.com/kb/en/configuring-mariadb-with-option-files/

### [remote client access and bind-address](https://mariadb.com/kb/en/server-system-variables/#bind_address)
A given server usually has at least two networking interfaces (although this is not required) and can easily have more. The two most common are a Loopback network device and a physical Network Interface Card (NIC) which allows you to communicate with the network. MariaDB is bound to the loopback interface by default because **it makes it impossible to connect to the TCP port on the server from a remote host** (the bind-address must refer to a local IP address, or you will receive a fatal error and MariaDB will not start). **This of course is not desirable if you want to use the TCP port from a remote host, so you must remove this bind-address directive** (MariaDB only supports one bind-address, but binds to 0.0.0.0, or :: (every IP) if the bind-address directive is left out).

- https://serverfault.com/questions/139323/how-to-bind-mysql-server-to-more-than-one-ip-address

If [bind-address](https://mariadb.com/kb/en/server-system-variables/#bind_address) is bound to 127.0.0.1 (localhost), one can't connect to the MariaDB server from other hosts or from the same host over TCP/IP on a different interface than the loopback (127.0.0.1).


## Bash script to execute
- mariadb-client exists. It allows scripts. Est-ce qu'on en a besoin ? https://mariadb.com/docs/skysql/connect/clients/mariadb-client/

- mariaDB CLI : https://mariadb.com/kb/en/mysql-command-line-client/


mysql (from [MariaDB 10.4.6](https://mariadb.com/kb/en/mariadb-1046-release-notes/), [also called mariadb](https://mariadb.com/kb/en/mariadb-command-line-client/)) is a simple SQL shell

### USER CREATION
- https://serverfault.com/questions/149319/mysql-command-appends-localhost-to-username