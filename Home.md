1.First created the linked in account with my personal id.

<img width="953" alt="image" src="https://github.com/user-attachments/assets/68707390-0f62-49e8-afa7-c3f76ec5f3a5">



2.Next created the github account with personal id.

![image](https://github.com/user-attachments/assets/5414ed00-fe99-4f50-84f9-d200e66f2e3b)



3.Created a repository with the name - [7376222AD193_22AM0XG]

![image](https://github.com/user-attachments/assets/3a40849b-3fde-4327-aaa9-9afd62125faa)



4.Then created a account in Docker hub.

![image](https://github.com/user-attachments/assets/46241a09-3040-4308-9274-52d288835941)



5.Install VSCode and Python and Checked the version of Python

![image](https://github.com/user-attachments/assets/8196af80-c93d-4983-be79-d47d431d83fc)

![image](https://github.com/user-attachments/assets/d1b5d1a6-a92d-4b09-81e2-48e70b31efdf)


# Docker CLI Commands

## Docker System Information

1.docker info - To Display detailed information about the Docker and its environment.
![image](https://github.com/user-attachments/assets/798b88d6-d4f3-454c-902b-bf2b00fd5272)

2.docker system info  -  Similar to docker info, but provides more system-level details.
![image](https://github.com/user-attachments/assets/0473d086-7de1-499e-b68f-9155968a2d7a)


## Docker Version

3.docker version - To Show the Docker versions.
![image](https://github.com/user-attachments/assets/f71f09ef-7ffc-41cf-9cb6-f2a5ad1b8841)

4.docker --help  -  To Display help information about the Docker command-line interface (CLI).
![image](https://github.com/user-attachments/assets/38926600-e3ff-4def-96ad-38497bdfcfbd)


## Docker registry

5.docker login - To Login into a Docker registry (like Docker Hub) to push or pull images.

![image](https://github.com/user-attachments/assets/cb7f15cb-afa9-4d57-aa10-19efb9cef0fa)

6.docker logout  -  To Logout of the current Docker registry.
![image](https://github.com/user-attachments/assets/8c990582-2a73-4450-b44f-94cc7802fd41)

7.docker search nginx  -  To Searches the Docker Hub registry for images containing the keyword "nginx".
![image](https://github.com/user-attachments/assets/ebc75728-52b5-47d3-9a1d-f9f773da7d5a)


## Docker images

8.docker images  -   To Lists all locally stored Docker images.
![image](https://github.com/user-attachments/assets/2210a42b-dfa8-4e8d-88eb-ae0f5a4271f1)

9.docker pull   -  To Download a Docker image from a registry.
![image](https://github.com/user-attachments/assets/976eda80-37ab-4011-9128-15c310399d3e)

10.docker rmi <image name> -  To Remove a Docker image.
![image](https://github.com/user-attachments/assets/69a24a54-37d1-46c3-97cf-718924ce3654)


## Docker containers

11.docker ps  -  To List running Docker containers.
![image](https://github.com/user-attachments/assets/01c5b653-f4bb-47a5-b317-2bfb480cd3b1)

12.docker ps -a   -  To List all Docker containers, including stopped ones.
![image](https://github.com/user-attachments/assets/a45c201e-d312-47bd-ab28-c632c5a0c4aa)

13.docker rm <container_id>    -  To Remove a stopped Docker container.

![image](https://github.com/user-attachments/assets/d37fa640-ef32-45c6-ab57-46d5d016d691)


## Running a Docker Container

14.docker pull nginx - To Download the Nginx image from Docker Hub.
![image](https://github.com/user-attachments/assets/58c6268a-9cd7-440e-badb-9cad81bcce99)

docker images - To List the downloaded Nginx image.
![image](https://github.com/user-attachments/assets/5ed9ee4d-fdc9-4eef-b8b9-62216578aa1b)

15.docker run -itd nginx   -  To Run the Nginx image as a container in detached mode with interactive and TTY support.
![image](https://github.com/user-attachments/assets/cbf0a734-0d93-4361-a845-2186ea5508dc)

-i  (interactive)

-t  (TTY-teletypewriter)

-d  (detached)


16.  -it  (interactive and TTY mode) - run the container in foreground
![image](https://github.com/user-attachments/assets/f22daaf4-447a-4ed2-9cf3-6b8f58ed589c)

17.  -d  (detached) - runs the container in the background
![image](https://github.com/user-attachments/assets/724341a6-d624-419c-9704-0e779186db95)

docker ps  -  To List the running Nginx container.
![image](https://github.com/user-attachments/assets/dd508eb3-5d69-4fc9-a2d3-33f19025eeb7)


## Docker Container Management

18.docker stop <container id>  -  To Stop a running Docker container.

![image](https://github.com/user-attachments/assets/7187db1e-db25-4c87-967f-8ac6f6a80fa0)

19.docker restart <container id>  -  To Restart a stopped Docker container.

![image](https://github.com/user-attachments/assets/b2d5f60b-f46a-4fc5-8826-1ded7336658d)

20.docker start <container id>   -  To Start a stopped Docker container.
![image](https://github.com/user-attachments/assets/350aa6a0-644d-4d69-83cf-5fdcf739d9bf)

21.dockers logs <container id>  -  To  Show the logs of a container.
![image](https://github.com/user-attachments/assets/00b6c24d-fa30-4003-8ffb-86b4b4a0e32f)

22.docker run -itd -p 7777:80 nginx  - To Run Nginx in detached mode, mapping port 80 inside the container to port 7777 on the host.
![image](https://github.com/user-attachments/assets/036af20e-2c50-4e3c-9577-199d649d9b28)


23.docker inspect <image name>  -  To Show detailed information about a Docker image.
![image](https://github.com/user-attachments/assets/9ea26067-c381-4a75-9610-41675fd4de43)

24.docker save -o <image name>.tar image name  -  To Save an image as a tar archive.
![image](https://github.com/user-attachments/assets/c0f2db9f-0832-46f8-80d0-5bf00c41bacd)

25.docker load -i <imagename>.tar  -  To Loads an image from a tar archive.

![image](https://github.com/user-attachments/assets/57f2178d-d50e-44a6-88e6-d639d4aa9a12)

26.docker inspect --type=container container <container_id>  -  To Show detailed information about a container.
![image](https://github.com/user-attachments/assets/572c5ee1-7efc-4856-b616-df24e97cbf19)

27.docker exec -it <container_name> /bin/bash  -  To Execute a command (in this case, bash) inside a running container.
![image](https://github.com/user-attachments/assets/24625f17-d268-4d71-a15a-afc539e075b7)

28.docker rename <container_name> <new_container_name>  -  To Rename a Docker container.
![image](https://github.com/user-attachments/assets/cb6f7d2b-0283-419e-af81-59919210ed93)

29.docker history <image_name>  -  To Show the history of an image, including layers and commands used to build it.
![image](https://github.com/user-attachments/assets/ac57c5e4-d172-4459-8de2-f3172b957b84)


## Docker Cleanup

30.docker system prune  - To  Remove unused data like images, containers, networks, and volumes.
![image](https://github.com/user-attachments/assets/ed800419-cbf1-4d05-b256-b0e1ee83b036)


# Docker compose

1.docker compose up - To Start the services.
![Screenshot 2024-08-14 223547](https://github.com/user-attachments/assets/f6a0c815-b1e3-498e-9a92-e7837a811e00)

2.docker compose up -d   -  To Start the services in detached mode.
![image](https://github.com/user-attachments/assets/5f8f687b-5cf1-487d-8fa2-e956acf85ff2)

3.docker compose ps   -  To list all running containers started by Docker Compose.
![image](https://github.com/user-attachments/assets/48459ba4-2d41-4037-b57b-e5718934a464)

4.docker compose restart  -  To restart all services.
![image](https://github.com/user-attachments/assets/cc92f7a0-23c9-4480-a793-23c65e663679)

5.docker compose down  -  To stop and remove all the containers, networks, and volumes defined in your docker-"compose.yml".
![image](https://github.com/user-attachments/assets/668a650d-fde4-4010-bcc8-d99e92424e6d)

6.docker compose logs - To view the logs for all the services.
![image](https://github.com/user-attachments/assets/9ec2f4c5-37f3-4d00-8626-6f39f7beb729)

7.docker compose version - To check the version of Docker Compose installed on my system.
![image](https://github.com/user-attachments/assets/72e2cba2-fb2d-4241-9aaf-8436f8768f56)

8.docker compose stop - To stop the running containers without removing them.
![image](https://github.com/user-attachments/assets/ca1fe734-cc6f-414e-a681-b57f1ea54b66)

# Flask app
 Created a sample flask app and edit the same to showcase my college information(Name, Register_number,etc)
![image](https://github.com/user-attachments/assets/34639c24-c924-4b62-ae7a-c51839b28285)

![image](https://github.com/user-attachments/assets/ddf0255b-bce6-4f9a-88d7-1aef4b4da4af)
![image](https://github.com/user-attachments/assets/06f7f133-f8e7-42cf-8983-08241d905700)
![image](https://github.com/user-attachments/assets/db24ee76-6a5b-4aa2-9f2b-2a04a6c8d7ed)
![image](https://github.com/user-attachments/assets/30d5fc2a-3504-49a9-9195-706686dd6b47)


![image](https://github.com/user-attachments/assets/b76b5711-b5e0-4b11-8531-1bd193560ed6)
![image](https://github.com/user-attachments/assets/569d7ca7-1210-4efe-a422-e5a02a0d3d5f)
![image](https://github.com/user-attachments/assets/30d5fc2a-3504-49a9-9195-706686dd6b47)



docker pull friends image
docker images
docker run -itd -p 7878:friends port number
local host:7878/getdetails


# Machine learning model

Successfully run a machine learning model Python code in VS Code and then dockerize the application and push it to Docker Hub.

![image](https://github.com/user-attachments/assets/90da896f-0f59-4580-bc31-ca481f29ab8a)
![image](https://github.com/user-attachments/assets/72dc29df-43c6-4d8f-9656-f59afb392924)
![image](https://github.com/user-attachments/assets/f6e52b12-0c28-44f8-875f-551de534f9e9)
![image](https://github.com/user-attachments/assets/77f55780-6722-49ce-bf0d-3701f4660397)
![image](https://github.com/user-attachments/assets/acb279e1-7f7c-4609-8012-8f9bceca9965)








