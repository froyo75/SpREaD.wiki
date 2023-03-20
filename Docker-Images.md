# Available Docker Images

##  Evilginx2

[Evilginx2](https://github.com/kgretzky/evilginx2) - Standalone man-in-the-middle attack framework used for phishing login credentials along with session cookies, allowing for the bypass of 2-factor authentication protection.

***This container runs without any IOCs or Evilginx Eggs + custom IP blacklist to block access to vendor sandboxes (Original from [YCSM](https://github.com/infosecn1nja/ycsm/blob/master/maps/ip_blacklist.conf))***

**Evilginx2 Folders Description**

| Name               | Description                                                                                         |
| ------------------ | --------------------------------------------------------------------------------------------------- |
| app                | Contains Evilginx2 configuration files including predefined phishlets + a  custom IP blacklist file |
| clean.sh           | Remove all containers + images (clean install) for debugging purposes                               |
| docker-compose.yml | Contains the Evilginx2 container deployment configuration settings                                  |
| Dockerfile         | Contains instructions to build a new Evilginx2 container image                                      |
| startEvilGinx2.sh  | Bash script to automatically build and run new Evilginx2 container using *docker-compose* tool      |
| stopEvilGinx2.sh   | Bash script to automatically stop and remove the Evilginx2 container using *docker-compose* tool    |

**Start/Stop Evilginx2 container**
```shell
./startEvilGinx2.sh
# OR
./stopEvilGinx2.sh
```

**Get a bash shell in the container**
```shell
docker exec -it evilginx2 /bin/bash
```

**Run Evilginx2 in the running container using developer and debug mode**
```shell
bash-5.1# evilginx -p /app/phishlets/ -developer -debug
```

**Evilginx2 Config**

```shell
./app/
```

**Display Evilginx2 container logs**

```shell
docker logs evilginx2
```

## Gophish
[Gophish](https://github.com/gophish/gophish) - Gophish is an open-source phishing toolkit designed for businesses and penetration testers. It provides the ability to quickly and easily setup and execute phishing engagements and security awareness training.

***This container runs a custom version of GoPhish without any IOCs and signature + custom 404 page using a mod version of "phish.go" file (Original from [edermi-gophish_mods](https://github.com/edermi/gophish_mods/blob/master/controllers/phish.go))***

**Gophish Folders Description**
| Name               | Description                                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| app                | Contains Gophish configuration files                                                                                                                           |
| clean.sh           | Remove all containers + images (clean install) for debugging purposes                                                                                          |
| docker-compose.yml | Contains the Gophish container deployment configuration settings                                                                                               |
| Dockerfile         | Contains instructions to build a new Gophish container image                                                                                                   |
| startGoPhish.sh    | Bash script to automatically build and run new Gophish container using *docker-compose* tool                                                                   |
| stopGoPhish.sh     | Bash script to automatically stop and remove the Gophish container using *docker-compose* tool                                                                 |
| run.sh             | Bash script that will be executed inside the container to start the Gophish server with custom settings defined  in the "gophish.env" file           |
| custom             | Contains the custom Gophish config files including the 404 page + the mod version of "phish.go" file            |
| gophish.env        | Contains the environment variables that override the Gophish settings on the "config.json" file + in bonus the custom recipient parameter to track user clicks |

***"gophish.env" file***
``` 
ADMIN_LISTEN_URL=0.0.0.0:3333
ADMIN_USE_TLS=true
ADMIN_CERT_PATH=gophish_admin.crt
ADMIN_KEY_PATH=gophish_admin.key
PHISH_LISTEN_URL=0.0.0.0:8080
#PHISH_USE_TLS=example.crt
#PHISH_CERT_PATH=example.key
CONTACT_ADDRESS=rtops@example.com
DB_NAME=sqlite3
DB_FILE_PATH=data/gophish.db
MIGRATIONS_PREFIX=db/db_
LOG_FILENAME=log/gophish.log
LOG_LEVEL=debug
RECIPIENT_PARAMETER=appid
```

**Start/Stop Evilginx2 container**
```shell
./startGoPhish.sh
# OR
./stopGoPhish.sh
```

**Get a bash shell in the container**
```shell
docker exec -it gophish /bin/bash
```

**Gophish db(data) + Logs(log)**
```shell
./app/
```

**Display Gophish container logs**
```shell
docker logs gophish
```

## Mailu
[Mailu](https://mailu.io/) - Mailu is a simple yet full-featured mail server as a set of Docker images. It is free software (both as in free beer and as in free speech), open to suggestions and external contributions. The project aims at providing people with an easily setup, easily maintained and full-featured mail server while not shipping proprietary software nor unrelated features often found in popular groupware.

**Mailu Folders Description**
| Name               | Description                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| app                | Contains Mailu container's data                                                                                    |
| app/dkim           | Folder to store the Mailu DKIM key which is automatically added when using `configure_mailu` Ansible role |
| clean.sh           | Remove all containers + images (clean install) for debugging purposes                                   |
| docker-compose.yml | Contains the Mailu container deployment configuration settings                                          |
| Dockerfile         | Contains instructions to build a new Mailu container image                                              |
| startMailu.sh      | Bash script to automatically build and run new Mailu container using *docker-compose* tool              |
| stopMailu.sh       | Bash script to automatically stop and remove the Mailu container using *docker-compose* tool            |
| Ansible/roles/configure_mailu/templates/mailu.env.j2     | Mailu configuration file template which is automatically populated when using `configure_mailu` Ansible role|

**Start/Stop Mailu container**
```shell
./startMailu.sh
# OR
./stopMailu.sh
```

**Monitoring the Mailu server**
```shell
docker-compose logs
```