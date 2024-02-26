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
* To access the server console, first type `docker ps` to get the container name
![image](https://github.com/SleepyDream/Tech-Journal-4/assets/89803158/20278c18-f02a-4819-a596-971f0c8458b4)
* For this instance, it is called minecraft-mc-1, so we can do `docker attach minecraft-mc-1` to access the console
* For security, the first command to run is `/whitelist on` to make sure that no one besides who we want can join the server\
* After that, running `/op [username]` sets a user to have operator rank, which is important for in-game moderation and management
* To escape the console and return to the command line, enter ctrl + p quickly followed by ctrl + q
* If you want access to the files, there is a directory called data in the directory we made, so it would be in /minecraft/data
* Editing the `server.properties` file with the text editor of your choice allows you to edit some important variables
* [This page](https://minecraft.wiki/w/Server.properties) on the minecraft wiki details all the variables listed in the file
* (Optional Goodies) When someone queries your server, they see the server message of the day and an image
![image](https://github.com/SleepyDream/Tech-Journal-4/assets/89803158/46bf41ba-1817-44f0-b3a4-aa21467073cc)
* To change the message of the day, change the `motd=` variable in `server.properties`
* To add an image, place a 64x64 png labeled `server-icon.png` in the data directory
* After configuring the server to your liking, make sure to restart the server in the console with `/stop` and then running `docker compose up -d` once more to restart it with the changes to made
* In order to connect to the server, make sure you know the IP address of the server, and that if you are connecting from outside the network, the router is port forwarded for port 25565
* After that, the client just needs to go to the Multiplayer tab, then Add Server, and enter the IP with the port on the end
![image](https://github.com/SleepyDream/Tech-Journal-4/assets/89803158/7373f311-b176-48a9-9020-29792658cfb4)
* Save it and then click Join Server
* Congrats, you have a functioning server!
* For more documentation on the image used, the documentation is at [this site.](https://docker-minecraft-server.readthedocs.io/en/latest/)


