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

* Dspace
[oficial docker](https://github.com/DSpace-Labs/DSpace-Docker-Images/blob/master/documentation/run.DSpace7.md)
[slack](https://dspace-org.slack.com/messages/C9YD42PV3/)

### Testing

```
sudo setenforce 0 #temporaly disable selinux
cd git/DSpace-Docker-Images/docker-compose-files/dspace-compose/
docker-compose -p d7 -f docker-compose.yml -f d7.override.yml up -d
```
- [http://localhost:8080/spring-rest](http://localhost:8080/spring-rest)
- [http://localhost:3000](http://localhost:3000)


### Migration

[export AIP](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore)
[use AIP?](https://github.com/DSpace-Labs/DSpace-Docker-Images/blob/master/documentation/run.CommonTasks.md#create-a-dspace-instance-with-different-aip-content)
##### gull 
```
cd ~/jitka-testy
/opt/dspace/bin/dspace packager -d -a -t AIP -e jitkaucw@gmail.com -i 123456789/0  sitewide-aip.zip
scp -r novotj@gull.is.cuni.cz:/opt/dspace/jitka-testy .
zip -r gull.zip jitka-testy/
sudo setenforce 0 #temporaly disable selinux
cd git/DSpace-Docker-Images/docker-compose-files/dspace-compose/

docker volume rm d7_assetstore d7_pgdata d7_solr_authority d7_solr_oai d7_solr_search d7_solr_statistics
? export SKIPAIP=~/dspace/gull.zip
? docker-compose -p d7 -f docker-compose.yml -f d7.override.yml up

docker logs -f dspace
```


##### dodo 
(dojde velikost java heap!) 
```
/opt/dspace/bin/dspace packager -d -a -t AIP -e jitka.novotna@ruk.cuni.cz -i 20.500.11956/0  sitewide-aip.zip
```

`scp -r novotj@gull.is.cuni.cz:/opt/dspace/jitka-testy .`
