1. First [Setup Docker on Raspi](Setup-Docker-on-Raspi)

2. on the Mac, patch Hypriot to work with docker-machine: 
   [001-fix](https://github.com/DieterReuter/arm-docker-fixes/tree/master/001-fix-docker-machine-1.8.0-create-for-arm): 

```bash
ssh pirate@THE-IP-ADDRESS \
  "curl -sSL https://github.com/DieterReuter/arm-docker-fixes/raw/master/001-fix-docker-machine-1.8.0-create-for-arm/apply-fix-001.sh | bash"`
```

3. tweet a a success message to @Quintus23M

4. on the Mac, connect to Raspi via docker-machine:

```bash
docker-machine create \
  --driver=generic --engine-storage-driver=overlay \
  --generic-ip-address=THE-IP-ADDRESS \
  --generic-ssh-user=pirate raspberry

docker-machine ls
```

5. direct the Docker client to the RaspberryPi and run commands:

```bash
eval $(docker-machine env raspberry)
docker images
docker ps
docker run --rm helje5/rpi-swift swift --version
```
