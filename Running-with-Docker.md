# Introduction
This page describes how to obtain and run MutEnricher as a Docker image. **Note that Docker installation on your system is assumed.**

### Contents
* [Pulling from Docker Hub](https://github.com/asoltis/MutEnricher/wiki/Running-with-Docker#pulling-from-docker-hub)
* [Building locally with Docker](https://github.com/asoltis/MutEnricher/wiki/Running-with-Docker#building-locally-with-docker)
* [Running Docker image](https://github.com/asoltis/MutEnricher/wiki/Running-with-Docker#running-docker-image)

### Pulling from Docker Hub
To pull a pre-built MutEnricher image from Docker hub, run:

```docker pull asoltis/mutenricher```

Upon completion, you should see the MutEnricher image in your list of container images (```docker images```).

Running a very basic command will display the top-level MutEnricher help page:

```docker run -it asoltis/mutenricher```

### Building locally with Docker
Alternatively, users can build their own Docker image. 

First, download the MutEnricher Dockerfile either by downloading/cloning the code repository or by downloading the Dockerfile itself. 

Next, from the same working directory in which you saved the Dockerfile, build the image:

```docker build -t mutenricher .```

This will execute the build commands and create an image called "mutenricher" in your list of Docker images. You can test this run as before:

```docker run -it mutenricher```

### Running Docker image

