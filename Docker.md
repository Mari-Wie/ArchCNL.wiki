## Build docker image

### Open a terminal console
Open terminal window (example in Unix, how to work with Docker in Windows you can find here: [Docker in Windows](https://docs.docker.com/desktop/windows/install/)):
```
<strg>+<alt>+<t>
```

### Optional: Login to Docker repository (dockerhub, pls use mariwie repo)
```
docker login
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

### Run new image local
```
docker run -it -p 8081:8080 <HASH_OF_IMAGE>
```

### Tag and push new image to docker hub (**push operation isn't necessary**)
```
docker tag <HASH_OF_IMAGE> mariwie/archcnl:0.0.1-SNAPSHOT
docker push mariwie/archcnl:0.0.1-SNAPSHOT
```

## Run full app with Stardog as docker-compose
You should be in *web-ui/docker* directory

### Run the command to start
```
docker-compose -f docker-compose.yml up
```

### Run the command to stop
```
docker-compose -f docker-compose.yml down
```

<br />

## Run browser inside docker-compose network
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

### Run the command to stop
```
docker-compose -f docker-compose-browser.yml down
```

### Troubleshooting
If you see this error message, you forgot to run "xhost local:root" (See above):
```
cannot open display: unix:0
```