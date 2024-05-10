# Couchdb

## Parte 1 Instalación de couchdb en base al tutorial de DevOps Tutorials:

https://vegastack.com/tutorials/how-to-install-couchdb-on-ubuntu-22-04/

### Comando empleados para couchbd local

* Estado de couchdb:
sudo service couchdb status
* Encender el motor la base de datos:
sudo service couchdb start
* Apagar el motor la base de datos:
sudo service couchdb stop
Al ejecutar el comando si no te muestra nada se ejecuto bien

## Parte 2 Instalación de Docker para ejecutar couchdb en base al tutoría de DigitalOcean:

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04

### Comando empleados para docker-compose con couchdb

* Estado de docker:
docker-compose status
* Desplegar docker-compose:
docker-compose up -d
* Encender el motor la base de datos docker:
docker-compose start:
* Apagar el motor la base de datos con docker:
docker-compose stop