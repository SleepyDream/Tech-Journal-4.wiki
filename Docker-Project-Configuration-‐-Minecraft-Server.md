* To start, make sure you have the latest version of docker and docker compose
* First, run `sudo apt update` and `sudo apt upgrade` to make sure everything is up to date
* Then, create a new directory for the container: 
`mkdir minecraft`
`cd minecraft`
* Then, create a new docker-compose.yml file:
`nano docker-compose.yml`
* From there, copy and paste the following to set up the container to grab the latest version of the minecraft server and assign it to run on port 25565:
```
version: "3.8"  
  
services:  
  mc:  
    image: itzg/minecraft-server  
    tty: true  
    stdin_open: true  
    ports:  
      - "25565:25565"  
    environment:  
      EULA: "TRUE"  
    volumes:  
      - ./data:/data  
```
* Save it and then run `docker compose up -d` to start the server

