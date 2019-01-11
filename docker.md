# Preparation

```
sudo dnf udpate
sudo dnf install docker docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
```

# Tutorials 
* [dspace 6 -dev](https://github.com/DSpace-Labs/dspace-dev-docker)

# Problem
```
$ docker-compose up -d
ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.
```
hack
```
$ sudo docker-compose up -d
Starting ukuk-dspace_dspace-dev_1 ... done
```