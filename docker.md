## Preparation

```
sudo dnf update
sudo dnf install docker docker-compose
sudo groupadd docker
sudo usermod -aG docker $USER
```
When I see trouble with usermod, [clearing sssd cache](https://www.rootusers.com/how-to-clear-the-sssd-cache-in-linux/) helps.

## Tutorials & links
* Podman:
[instalation on centOS](https://developers.redhat.com/blog/2018/08/29/intro-to-podman/)

* Dspace
[oficial docker](https://github.com/DSpace-Labs/DSpace-Docker-Images/blob/master/documentation/run.DSpace7.md)
[slack](https://dspace-org.slack.com/messages/C9YD42PV3/)

* Migration
[export AIP](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore)
[use AIP](https://github.com/DSpace-Labs/DSpace-Docker-Images/blob/master/documentation/run.CommonTasks.md#create-a-dspace-instance-with-different-aip-content)


## Testing

```
sudo setenforce 0 #temporaly disable selinux
cd git/DSpace-Docker-Images/docker-compose-files/dspace-compose/
docker-compose -p d7 -f docker-compose.yml -f d7.override.yml up -d
```
- [http://localhost:8080/spring-rest](http://localhost:8080/spring-rest)
- [http://localhost:3000](http://localhost:3000)


## Migration


##### gull 
```
cd ~/jitka-testy
/opt/dspace/bin/dspace packager -d -a -t AIP -e jitkaucw@gmail.com -i 123456789/0  sitewide-aip.zip
```


##### dodo 
(dojde velikost java heap!) 
```
/opt/dspace/bin/dspace packager -d -a -t AIP -e jitka.novotna@ruk.cuni.cz -i 20.500.11956/0  sitewide-aip.zip
```

##### moshua
```
scp -r novotj@gull.is.cuni.cz:/opt/dspace/jitka-testy .
zip -r gull.zip jitka-testy/
sudo setenforce 0 #temporaly disable selinux
cd git/DSpace-Docker-Images/docker-compose-files/dspace-compose/

docker volume rm d7_assetstore d7_pgdata d7_solr_authority d7_solr_oai d7_solr_search d7_solr_statistics
export AIPZIP=~/dspace/gull.zip
! docker-compose -p d7 -f docker-compose.yml -f d7.override.yml up #TODO otestovat

docker logs -f dspace
```

TODO
```
dspace            | mkdir: cannot create directory ‘/dspace/upload’: File exists
dspace            | /tmp/aip-dir
dspace            | unzip:  cannot find or open aip.zip, aip.zip.zip or aip.zip.ZIP.
dspace            | Beginning replacement process...
```
