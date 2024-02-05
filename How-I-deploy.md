# Registry authentication

I've authenticated with GCP and the Artifact store us-east1-docker.pkg.dev

Command to authenticate

`gcloud auth configure-docker us-east1-docker.pkg.dev`

Build the Image with the linux/amd64 platform, since I'm building on a MAC

`docker build --platform=linux/amd64 -t us-east1-docker.pkg.dev/project1-366201/pcs-cwp-defender-updater/pcs-cwp-defender-updater:latest .`

Push the image to GCP

`docker push us-east1-docker.pkg.dev/project1-366201/pcs-cwp-defender-updater/pcs-cwp-defender-updater:latest`

[Link to the GCP Artifactory Registry](https://console.cloud.google.com/artifacts/docker/project1-366201/us-east1/pcs-cwp-defender-updater/pcs-cwp-defender-updater)

