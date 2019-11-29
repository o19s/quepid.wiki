This page is for folks who don't want to use the hosted Quepid at http://www.quepid.com/.   

_This page is a work in progress, so please provide your details on how you run Quepid locally!_

**Tech stack:**

- **Ruby on Rails** powers the REST API and other web pages
- **Angular 1** is for the dynamic parts of the interface

**Requirements:**

- **MySQL** 5.6+
- **Redis**
- **Ruby** 2.5+
- **Node.js** 8+

# Manual Install

Ensure that you have MySQL 5.6 or better installed.

Assuming MySQL is running, run:

_ Need contributions _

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
|443|HTTPS|Quepid app and core API accept HTTPS requests on this port. You can change this port in the configuration file.|
|80|HTTP|Quepid app and core API accept HTTP requests on this port. You can change this port in the configuration file.|

_TODO: Confirm the above ports, figure out SSL????_

## Installation Procedure

The installation procedure involves the following steps:

1. Download the `docker-compose.prod.yml` file via `wget https://raw.githubusercontent.com/o19s/quepid/master/docker-compose.prod.yml`
2. Configure the **docker-compose.prod.yml** file to customize any settings.
3. Run `docker-compose -f docker-compose.prod.yml pull ` to download all images required.
3. Run `docker-compose -f docker-compose.prod.yml run -rm app bin/rake db:setup
3. Run `docker-compose -f docker-compose.prod.yml up -d ` to start Quepid.

## Managing Quepid Lifecycle

You can use `docker-compose` to manage the lifecycle of Quepid. Some useful commands are listed below. You must run the commands in the same directory as `docker-compose.prod.yml`.

### Stop Quepid:

``` sh
$ sudo docker-compose -f docker-compose.prod.yml stop
Stopping nginx              ... done
Stopping harbor-portal      ... done
Stopping harbor-jobservice  ... done
```

### Restart Quepid after Stopping:

``` sh
$ sudo docker-compose -f docker-compose.prod.yml start
Starting log         ... done
Starting registry    ... done
Starting registryctl ... done
```

### Updating Quepid

To update Quepid, stop the existing Quepid instance and update `docker-compose.prod.yml`. Then run some database migration tasks:

``` sh
$ sudo docker-compose -f docker-compose.prod.yml down
$ vim docker-compose.prod.yml.yml
$ sudo docker-compose -f docker-compose.prod.yml run --rm app bin/rake db:migrate
$ sudo docker-compose up -d
```

### Other Commands

Stop Quepid's AND remove Quepid's database files on the file system:

``` sh
$ sudo docker-compose -f docker-compose.prod.yml down -v
```
** Warning you will lose your data!!! **

Remove Quepid's database and image data for a clean re-installation:

``` sh
$ rm -r /data/database
$ rm -r /data/registry
```
_todo: if the above matters_


