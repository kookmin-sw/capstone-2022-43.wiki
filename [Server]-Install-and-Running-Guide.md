# Summary

Here, we explain how to deploy a baetaverse server 
The following commands must be executed on the computer that will be used as the server.

* 1. [Using Docker](!https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Using-Docker)

* 2. Install and Run on Local machine(!https://github.com/kookmin-sw/capstone-2022-43/wiki/%5BServer%5D-Install-and-Running-Guide#Install-and-Run-server-on-Local-machine)

# Using Docker

temp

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


Check the version
----------
```sh
npm -v  //8.5.5
node -v  //v17.8.0
```

## Add .env file 
Add your application configuration to your .env file in the capstone-2022-43/server
```
PUBLIC_SUPABASE_URL=YOURSUPABSEPUBLICURL
PUBLIC_SUPABASE_KEY=YOURSUPABASEPUBLICKEY
JWT_SECRET=YOURJWTSECRETKEY
PORT=YOURPORT
JWT_OWNER_SECRET=YOURJWTOWNERSECRETKEY
JWT_FORWARDER_SECRET=YOURJWTFORWARDERSECRETKEY
```

## Execute the Server
```sh
git clone -b server-candidate https://github.com/kookmin-sw/capstone-2022-43.git
cd capstone-2022-43/server
```

- Install node package Dependency
```sh
npm install
```

- Build source files
```sh
npm run build
```

- Excute Server
```sh
npm start
```


