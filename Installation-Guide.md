This page is for folks who don't want to use the hosted Quepid at http://www.quepid.com/.   

_This page is a work in progress, so please provide your details on how you run Quepid locally!  This is prelease until Quepid 6.0.3 is released_

**Tech stack:**

- **Ruby on Rails** powers the REST API and other web pages
- **Angular 1** is for the dynamic parts of the interface

# Docker Compose based Install

Quepid can be deployed as several Docker containers. You can therefore deploy it on any Linux distribution that supports Docker. The target host requires Docker and Docker Compose to be installed.

### Software

The following table lists the software versions that must be installed on the target host.

|Software|Version|Description|
|---|---|---|
|Docker engine|version 17.06.0-ce+ or higher|For installation instructions, see [docker engine doc](https://docs.docker.com/engine/installation/)|
|Docker Compose|version 1.18.0 or higher|For installation instructions, see [docker compose doc](https://docs.docker.com/compose/install/)|

### Network ports

Quepid requires that the following ports be open on the target host.

|Port|Protocol|Description|
|---|---|---|
|80|HTTP|Quepid app and core API accept HTTP requests on this port. You can change this port in the `docker-compose.yml` file.|

## Installation Procedure

The installation procedure involves the following steps:

1. Download the production `docker-compose.prod.yml` template file via `wget https://raw.githubusercontent.com/o19s/quepid/master/docker-compose.prod.yml -O docker-compose.yml`
2. Configure the **docker-compose.yml** file to customize the settings for your production environment.
3. Run `docker-compose pull` to download all images required.
3. Run `docker-compose up -d redis mysql` to start the dependencies.  Count to 10 to give them a chance to fire up!
3. Run `docker-compose run --rm app bin/rake db:setup` to setup an empty database with the schema.
3. Run `docker-compose up -d` to start Quepid app.
3. Browse to your server, i.e http://yourserver/ and after around 30 seconds on the first request you will be taken to the login screen.

## Managing Quepid Lifecycle

You can use `docker-compose` to manage the lifecycle of Quepid. Some useful commands are listed below. You must run the commands in the same directory as `docker-compose.prod.yml`.

### Stop Quepid:

``` sh
$ docker-compose stop
Stopping quepid_prod_app   ... done
Stopping quepid_prod_db    ... done
Stopping quepid_prod_redis ... done
```

### Restart Quepid after Stopping:

``` sh
$ docker-compose start
Starting mysql ... done
Starting redis ... done
Starting app   ... done
```

### Updating Quepid

To update Quepid, stop the existing Quepid instance and review the current `docker-compose.prod.yml` file in Github compared to your local `docker-compose.yml`. Then run some database migration tasks:

``` sh
$ docker-compose down
$ vim docker-compose.yml
$ docker-compose run --rm app bin/rake db:migrate
$ docker-compose up -d
```
### Quepid using WSL and Docker on Windows 10

It is possible to run this setup, but it is important to shutdown docker properly before exiting WSl shell using:

``` sh
$ docker-compose down
```
In case you forgot to shutdown properly, the Quepid DB has been deleted. To reinstall the DB run:

``` sh
$ docker-compose run --rm app bin/rake db:setup
$ docker-compose up -d
```

### Other Commands

Stop Quepid AND remove Quepid's database files on the file system:

``` sh
$ docker-compose down
$ rm -r ./volumes/mysql_data
```
** Warning you will lose your data!!! **



