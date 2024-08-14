1.First created the linked in account with my personal id.
<img width="953" alt="image" src="https://github.com/user-attachments/assets/68707390-0f62-49e8-afa7-c3f76ec5f3a5">

2.Next created the github account with personal id.
![image](https://github.com/user-attachments/assets/5414ed00-fe99-4f50-84f9-d200e66f2e3b)

3.Created a repository with the name - [7376222AD193_22AM0XG]
![image](https://github.com/user-attachments/assets/3a40849b-3fde-4327-aaa9-9afd62125faa)

4.Then created a account in Docker hub.
![image](https://github.com/user-attachments/assets/46241a09-3040-4308-9274-52d288835941)

##Docker CLI Commands

# Docker General Commands

1.docker info
![image](https://github.com/user-attachments/assets/798b88d6-d4f3-454c-902b-bf2b00fd5272)

docker system info
![image](https://github.com/user-attachments/assets/0473d086-7de1-499e-b68f-9155968a2d7a)

2.docker version
![image](https://github.com/user-attachments/assets/f71f09ef-7ffc-41cf-9cb6-f2a5ad1b8841)

3.docker --help
![image](https://github.com/user-attachments/assets/38926600-e3ff-4def-96ad-38497bdfcfbd)


# Docker registry

4.docker login

![image](https://github.com/user-attachments/assets/cb7f15cb-afa9-4d57-aa10-19efb9cef0fa)

5.docker logout
![image](https://github.com/user-attachments/assets/8c990582-2a73-4450-b44f-94cc7802fd41)

6.docker search nginx
![image](https://github.com/user-attachments/assets/ebc75728-52b5-47d3-9a1d-f9f773da7d5a)


# Docker images

7.docker images
![image](https://github.com/user-attachments/assets/2210a42b-dfa8-4e8d-88eb-ae0f5a4271f1)

8.docker pull
![image](https://github.com/user-attachments/assets/976eda80-37ab-4011-9128-15c310399d3e)

9.docker rmi <image name>
![image](https://github.com/user-attachments/assets/69a24a54-37d1-46c3-97cf-718924ce3654)

10.docker ps
![image](https://github.com/user-attachments/assets/01c5b653-f4bb-47a5-b317-2bfb480cd3b1)

11.docker ps -a
![image](https://github.com/user-attachments/assets/a45c201e-d312-47bd-ab28-c632c5a0c4aa)

12.docker rm <container_id>

![image](https://github.com/user-attachments/assets/d37fa640-ef32-45c6-ab57-46d5d016d691)


# Docker cleanup

13.docker system prune
![image](https://github.com/user-attachments/assets/fdf41ac7-b10f-477a-8acf-c493cda9a24e)

docker pull nginx
![image](https://github.com/user-attachments/assets/58c6268a-9cd7-440e-badb-9cad81bcce99)

docker images
![image](https://github.com/user-attachments/assets/5ed9ee4d-fdc9-4eef-b8b9-62216578aa1b)

14.docker run -itd nginx
![image](https://github.com/user-attachments/assets/cbf0a734-0d93-4361-a845-2186ea5508dc)

-i  (interactive)

-t  (TTY-teletypewriter)

-d  (detached)


15.  -it  (interactive and TTY mode) - run the container in foreground
![image](https://github.com/user-attachments/assets/f22daaf4-447a-4ed2-9cf3-6b8f58ed589c)

16.  -d  (detached) - runs the container in the background
![image](https://github.com/user-attachments/assets/724341a6-d624-419c-9704-0e779186db95)

docker ps
![image](https://github.com/user-attachments/assets/dd508eb3-5d69-4fc9-a2d3-33f19025eeb7)


# Docker container

17.docker stop <container id>

![image](https://github.com/user-attachments/assets/7187db1e-db25-4c87-967f-8ac6f6a80fa0)

18.docker restart <container id>

![image](https://github.com/user-attachments/assets/b2d5f60b-f46a-4fc5-8826-1ded7336658d)

19.docker start <container id>
![image](https://github.com/user-attachments/assets/350aa6a0-644d-4d69-83cf-5fdcf739d9bf)

20.dockers logs <container id>
![image](https://github.com/user-attachments/assets/00b6c24d-fa30-4003-8ffb-86b4b4a0e32f)

21.docker run -itd -p 7777:80 nginx
![image](https://github.com/user-attachments/assets/036af20e-2c50-4e3c-9577-199d649d9b28)


22.docker inspect <image name>
![image](https://github.com/user-attachments/assets/9ea26067-c381-4a75-9610-41675fd4de43)

23.docker save -o <image name>.tar image name
![image](https://github.com/user-attachments/assets/c0f2db9f-0832-46f8-80d0-5bf00c41bacd)

24.docker load -i <imagename>.tar

![image](https://github.com/user-attachments/assets/57f2178d-d50e-44a6-88e6-d639d4aa9a12)


25.docker inspect --type=container container <container_id>
![image](https://github.com/user-attachments/assets/572c5ee1-7efc-4856-b616-df24e97cbf19)

26.docker exec -it <container_name> /bin/bash
![image](https://github.com/user-attachments/assets/24625f17-d268-4d71-a15a-afc539e075b7)

27.docker exec -it <container_id> /bin/bash 
![image](https://github.com/user-attachments/assets/298c3bbf-0eb9-4dab-a90b-93abf86b529a)

28.docker rename <container_name> <new_container_name>
![image](https://github.com/user-attachments/assets/cb6f7d2b-0283-419e-af81-59919210ed93)

29.docker system prune
![image](https://github.com/user-attachments/assets/ed800419-cbf1-4d05-b256-b0e1ee83b036)

30.docker history <image_name>
![image](https://github.com/user-attachments/assets/ac57c5e4-d172-4459-8de2-f3172b957b84)


##docker compose

1.docker compose up
2.docker compose up -d
![image](https://github.com/user-attachments/assets/b93e9eff-829e-4d15-ab1e-cba1967c5bcb)

3.docker compose ps
![image](https://github.com/user-attachments/assets/7c1f7896-2d4a-41c6-8f79-e378949d19d0)

4.docker compose restart
5.docker compose down
6.docker compose logs
7.docker compose version
![image](https://github.com/user-attachments/assets/0e9f1978-e188-4344-b931-6d448bd4fe12)

8.docker compose stop


docker pull friends image
docker images
docker run -itd -p 7878:friends port number
local host:7878/getdetails


## Machine learning model

Successfully run a machine learning model Python code in VS Code and then dockerize the application and push it to Docker Hub.

![image](https://github.com/user-attachments/assets/90da896f-0f59-4580-bc31-ca481f29ab8a)
![image](https://github.com/user-attachments/assets/72dc29df-43c6-4d8f-9656-f59afb392924)
![image](https://github.com/user-attachments/assets/f6e52b12-0c28-44f8-875f-551de534f9e9)
![image](https://github.com/user-attachments/assets/77f55780-6722-49ce-bf0d-3701f4660397)
![image](https://github.com/user-attachments/assets/acb279e1-7f7c-4609-8012-8f9bceca9965)








