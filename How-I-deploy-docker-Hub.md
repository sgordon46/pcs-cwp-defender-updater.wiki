I've authenticated with Docker Hub for ease of deployment and testing

Command to authenticate

`docker login -u sgordon46`

Build the Image with the linux/amd64 platform, since I'm building on a MAC

`docker build --platform=linux/amd64 -t sgordon46/pcs-cwp-defender-updater:latest .`

Push the image to dockerHub

`docker push sgordon46/pcs-cwp-defender-updater:latest`

[Link to the DockerHub](https://hub.docker.com/repository/docker/sgordon46/pcs-cwp-defender-updater/general)