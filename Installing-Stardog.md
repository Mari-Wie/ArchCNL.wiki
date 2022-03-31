ArchCNL stores its results (code and architecture model as well as architecture violations) in a Stardog database. The easiest way to deploy one is by deploying a Docker container. The database can be browsed with Stardog Studio.

## Deploying a Stardog Docker Container

1. If you have not installed docker already, download [Docker for desktop](https://www.docker.com/products/docker-desktop). Make sure that you select the version matching your operating system. Execute the installer and follow the instructions.
2. Visit the [Stardog website](https://www.stardog.com/get-started/) and select *Docker*. Use the displayed commands to download and start a Stardog docker container. More detailed information on 
3. Stardog requires a license. Students can acquire an academic license by registering with their university e-mail address (Xsurname@informatik... or name.surname@studium... for UHH informatics students). Follow the Stardog website's instructions for obtaining the license.
4. When the container is running, type the following into a terminal:
 
```bash
docker ps
```

This will display all running containers. Identify your Stardog container and remember its name. You can stop and (re)-start it with

```bash
# stopping the container
docker stop <your-container-name>
# (re)-starting
docker start <your-container-name>
```

If you need more information, view the [Stardog documentation](https://docs.stardog.com/get-started/install-stardog/).

## Common Issues

- Stardog license: When you start the stardog container (`docker -it -p ...`), special handling of the `-v <path>:/var/opt/stardog` part. `<path>` must be the path your license file. On Linux, this path must begin with `~`. On Windows, the path must be an absolute path. 

## Stardog Studio

Stardog Studio allows to explore the Stardog database and to execute SPARQL queries (example queries are provided in the repository). It is browser-based. Its usage is documented [here](https://docs.stardog.com/stardog-applications/studio/). 

## Stardog Explorer

Stardog Explorer allows to explore the Stardog database by easily examining the relations of concepts to other concepts. It is browser-based. A short guide to use it is documented [here](https://github.com/Mari-Wie/ArchCNL/wiki/Exploring-the-Ontology). 
