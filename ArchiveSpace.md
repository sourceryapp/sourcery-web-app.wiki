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

### Local Development: Installing the Sourcery Plugin to ArchiveSpace

If you have used docker to set up ArchiveSpace, these instructions are for you.  The principles can be applied to a manual install, though.

The most efficient local development environment required a few things:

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


The docker-compose instance will need to be paused if you make changes to the plugin, so that when you restart it with `docker-compose -f docker-compose-release.yml up`, the changes will be reflected in the application.