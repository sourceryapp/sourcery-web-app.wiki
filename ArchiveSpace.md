Sourcery application has an ArchiveSpace integration, that allows documents to be directly requested from an ArchiveSpace instance.

This documentation will cover setting up a local ArchiveSpace testing instance, where to find information on the Sourcery ArchiveSpace integration itself, and how to test.

[Information on ArchiveSpace](https://archivesspace.org/).

## Sourcery Plugin for ArchiveSpace

You can read more about how to install this plugin on the official Github repository (TODO: Repository Link).

## ArchiveSpace Test Instance

First, you will need to download a copy of ArchiveSpace to test with.  There are a few options for installation:

1. Installer: Instructions can be found on their [documentation page](https://archivesspace.github.io/tech-docs/administration/getting_started.html)  Manual instructions can also be found on this page, if needed, but these will be specific to your machine.
1. Docker: Highly recommend this route if you don't want to wrangle all of the dependencies for the installer.  If you have docker installed, you can simply clone the [ArchiveSpace GitHub repository](https://github.com/archivesspace/archivesspace) and build their release container.  For unix based:

```
git clone https://github.com/archivesspace/archivesspace.git
cd archivespace
docker-compose -f docker-compose-release.yml up
# Will become available on http://localhost
```

This will take a while to build, but is reusable once built, and is just easier in my opinion.

## TODO: ORGANIZE SCRATCH NOTES BELOW

```
docker-compose -f docker-compose-release.yml exec -u 0 app bash
apt-get update && apt-get install -y nano


nano /archivespace/config/config.rb
AppConfig[:plugins] = ['local', 'lcnaf', 'sourcery']
AppConfig[:orgId] = '6MzXvi9PQEQ3FiOVx25d'

docker-compose -f docker-compose-release.yml exec app bash
git clone https://github.com/GreenhouseStudios/sourcery-for-archivesspace.git
mv sourcery-for-archivesspace/sourcery/ sourcery
rm -rf sourcery-for-archivesspace
```