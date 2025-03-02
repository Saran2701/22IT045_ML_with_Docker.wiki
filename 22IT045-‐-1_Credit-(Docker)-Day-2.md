**Docker contents**
* Docker
* DockerHub
* Docker components
* Docker compose
* Docker file

Docker:-
     Docker file -> Docker image -> Docker container. 

Docker Analogy. 
      1. Docker File. (Step by step how to build a image. )
      2. Dependencies 
      3. Building the image. (Docker build) 
      4. Container (Run as a container)
      5. Docker Hub.

Advantages:
   -> Consistency.
   -> Portability.
   -> Version control
   -> Scalability.
   -> Reproducability. 
   -> Isolation


**Sign in to Docker Desktop.**

   ![{F1D8C47D-0BD3-4CB8-BE4D-224F7C4E08E3}](https://github.com/user-attachments/assets/b1f0b48b-31fd-467e-8694-f51dd19b91e4)

**Docker version**
   
![{941A5A1D-B9EB-4888-B2C1-8D30A05C18C9}](https://github.com/user-attachments/assets/d1d7aaeb-d373-4338-869b-68444f715081)


**Docker image**
    
    
   ![{559B3261-E4E0-410D-908E-9CFFE2637838}](https://github.com/user-attachments/assets/eda79409-b5ca-4ece-8c3f-2c893e7689b2)


**Docker pull nginx** (Error while downloading)
     
![{43182507-2970-4BFC-905B-11F20DD179F2}](https://github.com/user-attachments/assets/34bd9cb6-97df-459d-a7f3-d1b9a7d28474)


`Docker pull nginx`

   
![{598FF118-4189-46B2-865F-83742D465264}](https://github.com/user-attachments/assets/dffbc40b-214a-4cf3-8e00-327f01424eaf)


`Docker pull hello-world.`
   
![{93FFE686-4118-4657-8393-B879BE7E8C7E}](https://github.com/user-attachments/assets/e83249be-2d19-40b9-90b5-4bbdc021c7ac)


`Docker rmi image_name`: (TO delete a image)

![{FB98E66A-69E2-4FE3-A04D-3AFD9A514D33}](https://github.com/user-attachments/assets/da8cb9ae-ac61-47ca-8bb4-aff2ebbf4fd8)

`Docker run image_name `

![{96CC0175-4834-4F9C-AEDF-C650F81A342F}](https://github.com/user-attachments/assets/0909363f-6bba-406b-baf2-a0a9ce488864)


**TO view the docker container. **
Command : `docker container ls` (or)` docker ps `

**TO view all the created container**. 
 command : `docker ps -a ` 

![{49433EA3-8531-4C72-9ED6-65A6DEC67293}](https://github.com/user-attachments/assets/8b77ba90-59d1-4523-b6c6-215c0b782a46)


To delete the container. 
command : `docker rm container_id.`

![{8EF0D988-E060-4CA5-9F69-91602D8BD7D5}](https://github.com/user-attachments/assets/b4d53a6d-6af8-47fd-87fd-18189ad784a4)


Pulled the docker/getting-started
![{891F9C61-8E68-4D5E-A235-FE2E944ACDC3}](https://github.com/user-attachments/assets/db9137c0-e82f-49b2-afb6-04982be4a5ce)

made the downloaded image to execute (Run the image).
![{66FCFF49-285D-4287-A384-3A8DB427EA32}](https://github.com/user-attachments/assets/bbd55b3b-e852-4b39-9d79-9aeda46af0a5)

Docker run -d docker/getting-started. 
command :` docker ps` (To check the container is running or not) 

![{86F4DC6F-A18A-4690-B30A-90A59104BD0B}](https://github.com/user-attachments/assets/c9e338bf-0e3b-4ff0-bd92-05f8584f6e14)

Ran the docker container in port 45:
command :` docker run -d -p 45:80 docker/getting-started `

To change the port :-p host_port : cotnainer_port 

![{DB76E9A0-D2B7-40FF-AC49-7535494062A4}](https://github.com/user-attachments/assets/3bf169d5-c26c-4a08-84a7-8be67234b2fb)

Got the output in port 45:80
![{EC96E379-30AD-436D-A1D1-70E4151113A5}](https://github.com/user-attachments/assets/5fd98ce3-1d2c-4580-9370-ece9ba985663)

Docker login :

![{18FA11F0-2731-4695-B83A-02023DE7ED39}](https://github.com/user-attachments/assets/57441585-eff5-4646-ab7c-c973eb8f9fe9)

Created the file. A simple backend with flask.

![{E97C2E7E-B831-46B6-BC1F-49514A03AC69}](https://github.com/user-attachments/assets/392f0f8c-9cfb-4d31-8096-5c865a1341e4)


The output is viewed in browser.

![{E71F4A2B-18AC-4BBD-8BE2-C079CA809ED7}](https://github.com/user-attachments/assets/d88a1c0c-2be9-4dd5-aaa6-7605f7d4af2b)
![{F32967AF-BBFF-4FA5-8B97-A464B82F5E30}](https://github.com/user-attachments/assets/aefca73f-ea78-41b1-bf59-b9ec004e0f30)





