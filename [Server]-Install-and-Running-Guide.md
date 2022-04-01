# Installation of Server

Here, we explain how to deploy a baetaverse server 
The following commands must be executed on the computer that will be used as the server.

## Install Node.js


### Windows
Go to the [Node.js](https://nodejs.dev/download) Website and Download current Windows version.


### macOS
    
    brew install node

### Linux
```
sudo apt-get update
sudo apt-get install -y build-essential
sudo apt-get install curl
curl -sL https://deb.nodesource.com/setup_17.x | sudo -E bash --
sudo apt-get install -y nodejs
```


Check the version
----------
```java
npm -v  //8.5.5
node -v  //v17.8.0
```

## Execute the Server

```
git clone -b server-candidate https://github.com/kookmin-sw/capstone-2022-43.git
cd capstone-2022-43/server
```
```
npm i
```
```
npm run build
```
```
npm start
```


