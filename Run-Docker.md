# To run an application in docker container you has two options:
1. Download docker image from repository and run docker-compose
2. Build image local and run docker-compose

# Prerequirements
1. You have to put our Stardog license in dir `/var/opt/stardog`
2. You have to install docker on your laptop or VM
* for Linux (recommended): [Docker in Linux](https://docs.docker.com/engine/install/ubuntu/)
* for Windows: [Docker in Windows](https://docs.docker.com/desktop/windows/install/)
* for Mac: [Docker in Mac](https://docs.docker.com/desktop/mac/install/)

# Option 1: Download docker image from repository and run docker-compose
## Preparing for image download 
### Open a terminal console
Open terminal window (example in Unix, for Windows pls use the following instractions: [Docker in Windows](https://docs.docker.com/desktop/windows/install/)):
```
<strg>+<alt>+<t>
```
### Login to Docker repository (dockerhub)
```
docker login
```
## Run full app with Stardog as docker-compose
You should be in *web-ui/docker* directory

### Run the command to start
```
docker-compose -f docker-compose.yml up
```
### Open app browser under URL
```
localhost:8081
```
### Run the command to stop
```
docker-compose -f docker-compose.yml down
```
<br />

## Run browser inside docker-compose network (optional step)
You should be in *web-ui/docker* directory

### Download security settings 
```
wget https://raw.githubusercontent.com/jfrazelle/dotfiles/master/etc/docker/seccomp/chrome.json -O ~/chrome.json
```

### Allow temporarily access to the X-session
```
xhost local:root
```

### Run the command to start
```
docker-compose -f docker-compose-browser.yml up
```
### Open app browser under URL
```
archcnl-ui.org:8080
```
### Run the command to stop
```
docker-compose -f docker-compose-browser.yml down
```

# Option 2: Build docker image local and run docker-compose
Open terminal window (example in Unix, for Windows pls use the following instractions: [Docker in Windows](https://docs.docker.com/desktop/windows/install/)):
```
<strg>+<alt>+<t>
```
### Build .jar in PROD mode
```
mvn clean package -P prod
```
### Build docker image
You should be in *web-ui* directory
```
docker build .
```
## Run full app with Stardog as docker-compose (same procedure as in Option 1)