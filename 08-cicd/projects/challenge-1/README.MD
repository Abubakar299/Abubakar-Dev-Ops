# Challenge 1 — Build and publish a Docker image with GitHub Actions

I automated publishing a Flask app to Docker Hub. Every push to `main` triggers a GitHub Actions workflow that builds the image from my existing Docker assignment and publishes it as `abubakar29/coderco-flask:latest`.

## How it works

1. GitHub Actions checks out the repository on an Ubuntu runner.
2. The runner logs in to Docker Hub using the `DOCKERHUB_TOKEN` repository secret.
3. Docker builds the image using `05-docker/projects/docker-assignment-1/` as the build context. This gives it access to both the Dockerfile and `app.py`.
4. The runner pushes the image to Docker Hub with the `latest` tag.

## Project files

- [GitHub Actions workflow](../../../.github/workflows/publish-docker.yml)
- [Flask application](../../../05-docker/projects/docker-assignment-1/app.py)
- [Dockerfile](../../../05-docker/projects/docker-assignment-1/Dockerfile)

## Verification

I pushed commit `07c48c1` to `main`, watched the build-and-publish job succeed, and verified that the `latest` tag appeared on Docker Hub.

[Published image on Docker Hub](https://hub.docker.com/r/abubakar29/coderco-flask/tags) · [Challenge screenshots](./screenshots/)