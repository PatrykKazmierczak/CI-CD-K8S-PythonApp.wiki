# Sending Docker Images to Docker Hub

## Overview

This guide explains how to send Docker images with specific tags (`0.0.1`, `0.0.2`, and `0.0.3`) for the repository `patronix9345/web-app` to Docker Hub. Follow these steps to share your Docker images with others using Docker Hub.

## Prerequisites

- Docker installed on your local machine.
- A Docker Hub account. If you don't have one, you can create it at [Docker Hub](https://hub.docker.com/).

## Steps

1. **Log in to Docker Hub**

   Before you can push images to Docker Hub, make sure you are logged in to your Docker Hub account using the following command. You will be prompted to enter your Docker Hub username and password:


2. **Push the Images**

To push each of your tagged images to Docker Hub, you can use the `docker push` command. Replace `your-docker-hub-username` with your actual Docker Hub username.

- For `0.0.1`:

  ```
  docker push patronix9345/web-app:0.0.1
  ```

- For `0.0.2`:

  ```
  docker push patronix9345/web-app:0.0.2
  ```

- For `0.0.3`:

  ```
  docker push patronix9345/web-app:0.0.3
  ```

3. **Wait for the Push to Complete**

The `docker push` command will upload each image to Docker Hub. Depending on the size of the image and your internet connection, this may take some time. Once the push is complete for each image, you'll see a message indicating that the image has been pushed successfully.

4. **Verify on Docker Hub**

You can visit Docker Hub in your web browser and navigate to your Docker Hub account to verify that the images with the tags `0.0.1`, `0.0.2`, and `0.0.3` are available in the `patronix9345/web-app` repository.

![image](https://github.com/PatrykKazmierczak/Monitoring-and-Continuous-Integration-with-Kubernetes/assets/46955522/9d5d90e4-0472-4ed9-8d4a-3e74770664c9)


5. **Tag image and push to Docker Hub using Windows CMD:**

![image](https://github.com/PatrykKazmierczak/Monitoring-and-Continuous-Integration-with-Kubernetes/assets/46955522/181b9cef-1642-4da4-a228-d275f414b872)

