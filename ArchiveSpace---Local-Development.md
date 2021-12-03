First, you will need to download a copy of ArchiveSpace to test with.  There are a few options for installation:

1. Local: Cloning their code, running a development instance.
1. Docker: Cloning their code, containerizing all processes.

## Installing ArchiveSpace With Git

```
git clone https://github.com/archivesspace/archivesspace.git
cd archivespace
```

## Installing Sourcery ArchiveSpace Plugin

The [repository](https://github.com/GreenhouseStudios/sourcery-for-archivesspace) can provide comprehensive instructions, but in general: 

```
cd plugins
git clone https://github.com/GreenhouseStudios/sourcery-for-archivesspace
mv sourcery-for-archivesspace/sourcery sourcery
rm -r sourcery-for-archivesspace
```

## Example: Running Development ArchiveSpace

The ArchiveSpace team has [documentation](https://archivesspace.github.io/tech-docs/development/dev.html) on running ArchiveSpace locally.  You can run your own SQL and edit the `common/config/config.rb` file to include your database string, but the block below describes the commands I used to run a database via docker, as well as the order of operations to be fully up and running.  

1. Add a `common/config/config.rb` file, with at least the values [in this Gist](https://gist.github.com/briankelleher/1dc760336f46e3de23d49fc03258d3e4).  If you are running your own database, you will need to add values for that as well.

```
# This runs SQL/SOLR, not necessary if you run your own SQL database
docker-compose -f docker-compose-dev.yml build
docker-compose -f docker-compose-dev.yml up --detach

# Bootstraps your local machine with Java/Ruby/Gems
build/run bootstrap

# Run this to seed the database/migrate changes.
build/run db:migrate

## Each process needs to run in a separate terminal.  See below for combined run.
build/run backend:devserver
build/run frontend:devserver
build/run public:devserver
build/run indexer

## These are the links now available.
http://localhost:3000/ -- Staff
    admin:admin
http://localhost:3001/ -- Public
```

If changes are made to the Sourcery plugin, depending on the changes made, you might need to restart one or multiple components running in terminals (public | backend | frontend).  Usually when making ERB changes or `config.rb `changes, you will need to restart `public:devserver`.


## Example: Start Release Version with Docker

If you want a full docker solution:

* Replacing the `docker-compose-release.yml` file with a slightly modified version, that mounts a config file and plugin directory for you.  You can find a copy of this file [on this Gist](https://gist.github.com/briankelleher/86780421cb5105a226d53994b36eb49a).
* Adding a `config/config.rb` file to your project, so it is prepared to run Sourcery as a plugin.  You can find a copy of this file [on this Gist](https://gist.github.com/briankelleher/1dc760336f46e3de23d49fc03258d3e4).
* Installing the Sourcery for ArchiveSpace plugin to your install, either via Git or export.  In the `sourcery` directory of the installed repository lies the plugin, that should be placed in the `plugins` directory.

```
config/        <-- New
|---config.rb  <-- New
plugins/
|---sourcery/  <-- New
docker-compose-release.yml  <-- Modified
```

```
docker-compose -f docker-compose-release.yml up
# Will become available on http://localhost, http://localhost/staff
```

When changes to sourcery plugin are made, the entire instance needs to be restarted (not destroyed).