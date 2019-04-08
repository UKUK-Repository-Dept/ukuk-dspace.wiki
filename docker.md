# Preparation

```
sudo dnf update
sudo dnf install docker docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
```
When I see trouble with usermod, [clearing sssd cache](https://www.rootusers.com/how-to-clear-the-sssd-cache-in-linux/) helps.

# Tutorials & links
* Oficial:
[tutorial](https://duraspace.zoom.us/recording/play/SNJbrocxfH8CjHjAAxRufBztIVNUR7jG_AmwR6Box0ErrK7cr6BXyWNLz3nfpijy?continueMode=true)
[git](https://github.com/DSpace-Labs/DSpace-Docker-Images)
[slack](https://dspace-org.slack.com/?redir=%2Fmessages%2FC9YD42PV3)
* Docker:
[docker tutorial](https://docs.docker.com/get-started/)
[add user alpine](https://github.com/figaw/alpine-git-clone/blob/master/Dockerfile)
[general Dockerfile doc](https://docs.docker.com/engine/reference/builder/)
[copy vs mount](https://forums.docker.com/t/best-practices-for-getting-code-into-a-container-git-clone-vs-copy-vs-data-container/4077/2)
[wait-healthcheck](https://docs.docker.com/compose/compose-file/#/healthcheck)
[networks](https://docs.docker.com/compose/networking/)
[wait-for-potstgre](https://docs.docker.com/compose/startup-order/)
[volume](https://www.ionos.com/community/server-cloud-infrastructure/docker/understanding-and-managing-docker-container-volumes/)


* Podman:
[istalation on centOS](https://developers.redhat.com/blog/2018/08/29/intro-to-podman/)

* Dspace dockers: 
[dspace 6 - oficial](https://github.com/DSpace/DSpace/blob/master/Dockerfile.jdk8)
[dspace 6 - simle blog](https://wiki.duraspace.org/display/~terrywbrady/Building+and+Running+DSpace+in+Docker)
[dspace 6 -dev](https://github.com/DSpace-Labs/dspace-dev-docker)
* Extra:
[solr](https://wiki.duraspace.org/display/DSPACE/Solr) 
[maven](https://github.com/carlossg/docker-maven/blob/05f4802aa5c253dcf75fe967c6f45b3fb1e2f26e/jdk-7-alpine/Dockerfile)
[ant](https://wiki.duraspace.org/display/DSDOC5x/Ant+targets+and+options)

## TODO: 
* [fix building](https://github.com/DSpace/DSpace/tree/dspace-5_x/dspace-xmlui-mirage2)
* zdrojaky strčit do source složky a věci pro docker mít bokem

# Start 
old:
```
docker-compose up -d
docker run ukuk-dspace_dspace-dev
docker build . --tag=dspace -f Dockerfile && docker run -p 4000:80 dspace
docker exec -i -t ukuk-dspace_dspace_1 /bin/bash
```
new:
```
docker build . --tag=dspace -f Dockerfile 
docker run -it --name dspace e18e0bcbda6b bash #id je na konci buildu
docker run -e HUI=tralala -it 8de73f44baaf  bash  #předání systémové proměné
docker run -v /opt/dspace/assetstore:/opt/dspace/assetstore -it 8de73f44baaf  bash #nasdílení adresáře
docker run --name dbpostgres -e POSTGRES_USER=dspace -e  POSTGRES_PASSWORD=dspace -e POSTGRES_DB=dspace postgres

podman build . --tag=dspace_a -f Dockerfile --name=dspace_a
podman container ls -a
```
clear file
`docker image prune -a`

test database connected:
```
netstat -plunt |grep postmaster
```