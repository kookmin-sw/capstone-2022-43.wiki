# Summary

Here, we explain how to deploy a baetaverse server 
The following commands must be executed on the computer that will be used as the server.

* [Using Docker](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Using-Docker)

* [Install and Run on Local machine](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Install-and-Run-server-on-Local-machine)

* [Build and Run Server](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Build-and-Run-Server)

# Using Docker

Docker install guide [(link)](https://docs.docker.com/engine/install/)

## Download Dockerfile

Download Dockerfile from [here](https://github.com/kookmin-sw/capstone-2022-43/blob/master/Dockerfile)

or

Clone BAETAVERSE project
```sh
# In your work directory
git clone https://github.com/kookmin-sw/capstone-2022-43.git
cd ./capstone-2022-43
```

## Build Dockerfile to docker image

```sh
# In Dockerfile path
# Should needs sudo option

docker build -t <your docker image name> .
```

## Run docker image

```sh
docker images
docker run -dit \
           -p <YOUR ACCESS SERVER PORT NUMBER>:<YOUR SERVER PORT NUMBER IN CONTAINER> \
           --name <YOUR DOCKER CONTAINER NAME> \
           <YOUR DOCKER IMAGE NAME>
```

## Execute docker container

```sh
docker ps
docker exec -it <YOUR DOCKER CONTAINER NAME OR ID> bash
```

```sh
# Print simple server guide
cat README.txt
```

## Configure .env file

```sh
vi .env
```

```
PORT=_your_port_number_
JWT_OWNER_SECRET=_your_jwt_owner_secret_key_
JWT_FORWARDER_SECRET=_your_jwt_forwarder_secret_key_
HSCODE_SERVER_HOST=_your_hscode_server_host_url_
MYSQL_SERVER_HOST=_your_database_server_host_
MYSQL_SERVER_PORT=_your_database_server_port_numaber_
MYSQL_SERVER_USER=_your_database_access_user_name_
MYSQL_SERVER_PASSWORD=_your_database_access_user_password_
MYSQL_SERVER_DATABASE=_your_database_name_
```


If you done previous processes

Go on [Build and Run Server](https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Build-and-Run-Server)


# Install and Run server on Local machine

## Install node.js


### Windows
Go to the [Node.js](https://nodejs.dev/download) Website and Download current Windows version.


### macOS
```sh    
brew install node
```

### Linux
```sh
sudo apt-get update
sudo apt-get install -y build-essential
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_17.x | sudo -E bash --
sudo apt-get install -y nodejs
```


### Check the npm (Node Package Manager) and node.js version
```sh
npm -v  //8.5.5
node -v  //v17.8.0
```

## Install BAETAVERSE project

```sh
# In your work directory

git clone https://github.com/kookmin-sw/capstone-2022-43.git
cd ./capstone-2022-43/server
```


## Add .env file 

Add your application configuration to your .env file in the capstone-2022-43/server

```
PORT=_your_port_number_
JWT_OWNER_SECRET=_your_jwt_owner_secret_key_
JWT_FORWARDER_SECRET=_your_jwt_forwarder_secret_key_
HSCODE_SERVER_HOST=_your_hscode_server_host_url_
MYSQL_SERVER_HOST=_your_database_server_host_
MYSQL_SERVER_PORT=_your_database_server_port_numaber_
MYSQL_SERVER_USER=_your_database_access_user_name_
MYSQL_SERVER_PASSWORD=_your_database_access_user_password_
MYSQL_SERVER_DATABASE=_your_database_name_
```


# Build and Run server

## Build the Server source codes

- Install node package Dependency

```sh
# For local machine
# Unnecessary process If you use docker image

npm install
```

- Build source files
```sh
# Build typescript files using tsx
# Create javascript files in 'dist' directory

npm run build
```

## Execute Server

- Start with standard node command (_Not recommended_)

```sh
npm start

Ctrl+C # Stop server
```


- Start with nodemon package (_For development_)

```sh
# Unnecessary build process
# Run directly with typescript files

npm run dev

Ctrl+C # Stop server
```


- Start with PM2 (_Recommended_)
```sh
# For local machine
# Unnecessary process If you use docker image

npm install -g pm2
```

```sh
npm run deploy

pm2 stop server # Stop server
```


## Monitoring server log

Server logs save in _**logs**_ directory as a file about one day

If you want to know server logs about real time

We recommend to use PM2

```sh
# See logs in terminal
pm2 log
```

example image
<img width="1388" alt="image" src="https://user-images.githubusercontent.com/31983961/169698634-935318fe-59ae-456f-aa3c-f9bef6cd680e.png">


<br><br>


```sh
# Trace logs with process information (ex. Memory usage, Heap size etc)
pm2 monit
```

example image
<img width="1093" alt="image" src="https://user-images.githubusercontent.com/31983961/169698765-f217c93b-ad30-46c1-87fb-81cb5f8cd9a1.png">

<br>

PM2 also offer real time server logs on their websites

You can see about PM2 on [pm2.io](https://pm2.io/docs/plus/overview/)

