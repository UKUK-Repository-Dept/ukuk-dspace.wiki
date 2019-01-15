# Preparation

```
sudo dnf udpate
sudo dnf install docker docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
```
When I see trouble with usermod, [clearing sssd cache](https://www.rootusers.com/how-to-clear-the-sssd-cache-in-linux/) helps.

# Tutorials & TODO
* [dspace 6 -dev](https://github.com/DSpace-Labs/dspace-dev-docker)
* [fix building](https://github.com/DSpace/DSpace/tree/dspace-5_x/dspace-xmlui-mirage2)
* [Search engine - solr](https://wiki.duraspace.org/display/DSPACE/Solr)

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