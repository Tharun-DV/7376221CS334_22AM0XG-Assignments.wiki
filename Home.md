# Introduction to Docker

## Basic Commands :

```bash
docker version
```

<img width="1473" alt="Screenshot 2024-08-12 at 1 56 59 PM" src="https://github.com/user-attachments/assets/7f4d98b9-dd36-4a32-b08d-045d5af5318c">

```bash
docker info
```

<img width="1473" alt="Screenshot 2024-08-12 at 1 57 35 PM" src="https://github.com/user-attachments/assets/cd99ad50-4f37-43b4-8e9c-82490cf2f466">

```bash
docker --help
```
<img width="1473" alt="Screenshot 2024-08-12 at 1 58 42 PM" src="https://github.com/user-attachments/assets/ea62e101-6166-4676-ae96-601630f41b59">


```bash
docker login
```

<img width="1473" alt="Screenshot 2024-08-12 at 2 22 24 PM" src="https://github.com/user-attachments/assets/37d92a50-2c47-4cc5-979a-04dddd54e489">


```bash
docker search <image>
```
<img width="1473" alt="Screenshot 2024-08-12 at 1 59 22 PM" src="https://github.com/user-attachments/assets/67aa8499-6a6e-4ad0-baf4-dbad8951aaf0">


```bash
docker pull <images>
```
<img width="1473" alt="Screenshot 2024-08-12 at 1 59 46 PM" src="https://github.com/user-attachments/assets/e388c026-290e-449c-ae4e-20b3798846bb">


```bash
docker images
```
<img width="1473" alt="Screenshot 2024-08-12 at 2 00 22 PM" src="https://github.com/user-attachments/assets/cd1d0fff-1653-4967-9d4a-543a6e81c744">



```bash
docker rmi <image_name>
```
<img width="1473" alt="Screenshot 2024-08-12 at 2 00 45 PM" src="https://github.com/user-attachments/assets/7ad92323-0840-42af-9062-11a55f300762">

```bash
docker ps
```
<img width="1473" alt="Screenshot 2024-08-12 at 2 05 33 PM" src="https://github.com/user-attachments/assets/e47ec772-e31b-4775-a5b0-4fba6b84d194">

- Pulling nginx container

```bash
docker search nginx
docker pull nginx
```
<img width="1473" alt="Screenshot 2024-08-12 at 2 07 06 PM" src="https://github.com/user-attachments/assets/225fff31-21f2-4fd0-bd6f-2a9679df0a2a">

- Create a container from image or run a image as container

```bash
docker run -itd <image>
docker run -itd <image> --name <container_name>
```

<img width="1473" alt="Screenshot 2024-08-12 at 2 42 21 PM" src="https://github.com/user-attachments/assets/1cc49729-8312-4ef2-8b9e-9ca3f8838228">


<img width="1473" alt="Screenshot 2024-08-12 at 2 41 08 PM" src="https://github.com/user-attachments/assets/ef2a1b7d-f391-492c-8f80-279a36b526bc">


