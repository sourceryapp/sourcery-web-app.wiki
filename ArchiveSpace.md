Sourcery application has an ArchiveSpace integration, that allows documents to be directly requested from an ArchiveSpace instance.

This documentation will cover setting up a local ArchiveSpace testing instance, where to find information on the Sourcery ArchiveSpace integration itself, and how to test.

[Information on ArchiveSpace](https://archivesspace.org/).

## Sourcery Plugin for ArchiveSpace

You can read more about how to install this plugin on the official [GitHub repository](https://github.com/GreenhouseStudios/sourcery-for-archivesspace.git).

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

### Installing the Sourcery Plugin to ArchiveSpace

If you have used docker to set up ArchiveSpace, these instructions are for you.  Manual installations can use these as a reference but obviously will not have the same paths and commands.

**Installing Nano, to change config file**

While the docker containers are running, in that project directory, run the following commands to log into the application as root and install Nano.

```
docker-compose -f docker-compose-release.yml exec -u 0 app bash
apt-get update && apt-get install -y nano
```

**Change ArchiveSpace Config to include Sourcery Plugin**

While logged in as root with the above `docker-compose` command, edit the file with nano:
```
nano /archivesspace/config/config.rb
```

Find the line AppConfig[:plugins], and change it to the following two lines:
```
AppConfig[:plugins] = ['local', 'lcnaf', 'sourcery']
AppConfig[:orgId] = '6MzXvi9PQEQ3FiOVx25d'
```

You are all set with root access now.  Save and exit the file.

**Install Sourcery ArchiveSpace Plugin**

You will need access to the private repository for this to work, in some fashion.  Generally, this would be having a 'personal use token' on your account ready.

Log into the application as the archivesspace user, and grab the plugin from GitHub:

```
docker-compose -f docker-compose-release.yml exec app bash
cd /archivessspace/plugins
git clone https://github.com/GreenhouseStudios/sourcery-for-archivesspace.git
mv sourcery-for-archivesspace/sourcery/ sourcery
rm -rf sourcery-for-archivesspace
```

Restart the docker instances, and archivessspace should be using Sourcery plugin now.