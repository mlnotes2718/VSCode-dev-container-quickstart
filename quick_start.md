# Using VSCode with Dev Container (Quickstart Guide)  
This is a quickstart guide to develop python code in a Linux environment using development container.

## Background
This Quickstart guide was developed in order to mitigate the conda support for Intel Mac. As Anaconda stop supporting conda packages for Intel Mac, Intel Mac users need to perform their app development in a docker container.


## Preparation
### Pre-Requisite
- VSCode installed
- Docker for Desktop App installed

### Choice of Container
We can use the following container: 
- Ubuntu
- Miniconda

If we use Ubuntu image, we need to install miniconda in the container. If we use miniconda image, conda is already preinstalled.

## Step by Step Guide

### Setting up Dev Container
1. Please launch `Docker Desktop` and leave it running.

![alt text](assets/docker_desktop.png)

2. Create a folder that will hold all the repository. See example below:

![alt text](assets/make_folder.png)

3. Launch VSCode

![alt text](assets/launch_vscode.png)

4. Open the folder created.

![alt text](assets/open_folder.png)

5. Click on `Connect to...`. You can also find the symbol `><` on lower left corner of VScode.

![alt text](assets/connect_to.png)

6. Select `Add configuration to workplace`

![alt text](assets/add-config.png)

7. Select the image: either `ubuntu` or `miniconda`

![alt text](assets/select_image.png)

8. Click `ok` on the following screen:

![alt text](assets/ok1.png)

![alt text](assets/ok2.png)

9. Once the dev container setup is complete, you should see something similar:

![alt text](assets/dev_container_setup_done.png)


### Cloning Repository
Using the setup above we do not have direct access to the container volume unless we manually map it. To make it easy for the less technical user. We suggest that user do not clone the repository in the container volume.

1. Disconnect the dev container connection first.

![alt text](assets/close_remote.png)

2. Clone the necessary repository on to the folder setup earlier.

![alt text](assets/clone_to_folder.png)

3. After cloning all the necessary repository, we open the folder without connection. Then, we can click `Connect to...` and select `Reopen in Container`

![assets/reopen_in_container.png](assets/reopen_in_container.png)

4. The final screen should be as follows:

![alt text](assets/final_screen.png)


5. For the docker container, the container is setup and running. However, we cannot rename the container name.

![alt text](assets/docker_with_container.png)



## Alternatives
For those who prefer better control of the volume and container name please refer to https://github.com/mlnotes2718/VSCode-dev-container 