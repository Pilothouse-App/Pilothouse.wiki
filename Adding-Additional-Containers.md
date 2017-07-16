If you wish to add additional containers to the stack, create a new file in the DockerBox directory named `docker-compose.custom.yml`.

Anything you add to this file will extend the core docker-compose.yml file. You can use any of the [docker-compose configuration directives](https://docs.docker.com/compose/compose-file/), and you should familiarize yourself with [the way docker-compose configuration sharing works](https://docs.docker.com/compose/extends/).

The only thing required in the file is the config version, which in this case is 2: (note that this version number has to match the version in the main `docker-compose.yml` file)

```
version: '2'
```

After the version, add any additional container or configuration directives you need.

For example, let's add an ElasticSearch service to our stack. Here is what your docker-compose.custom.yml file would look like:

```
version: '2'
services:
  elasticsearch:
    image: "elasticsearch:5.3-alpine"
```

This tells Docker to add a new container to the stack based on the ElasticSearch 5 Alpine image. You can then access the ElasticSearch service from any of the other containers by the service name you used in the configuration file, which in this example is simply `elasticsearch`.