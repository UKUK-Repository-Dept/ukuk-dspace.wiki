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
[oficial](https://github.com/DSpace-Labs/DSpace-Docker-Images/blob/master/documentation/run.DSpace7.md)

### Testing

```
cd git/DSpace-Docker-Images/docker-compose-files/dspace-compose/
docker-compose -p d7 -f docker-compose.yml -f d7.override.yml up -d
```
- [http://localhost:8080/spring-rest](http://localhost:8080/spring-rest)
- [http://localhost:3000](http://localhost:3000)


### Migration

[export AIP](https://wiki.duraspace.org/display/DSDOC5x/AIP+Backup+and+Restore)
* export all on gull `/opt/dspace/bin/dspace packager -d -a -t AIP -e jitkaucw@gmail.com -i 123456789/0  sitewide-aip.zip` [slepá cesta](http://dspace.2283337.n4.nabble.com/Is-Bitstream-sequence-id-supposed-to-be-unique-per-Bundle-or-per-Item-tt3937626.html)
* export all on dodo `/opt/dspace/bin/dspace packager -d -a -t AIP -e jitka.novotna@ruk.cuni.cz -i 20.500.11956/0  sitewide-aip.zip`
* look to datebase `psql -d dspace -U dspace`

* export each [comunities](https://gull.is.cuni.cz/rest/communities)
```
python3 source/digitoolTOdspace.py dspace listCommunities
MORE= ...
for HANDLE in $MORE;  do  /opt/dspace/bin/dspace packager -d -a -t AIP -e jitkaucw@gmail.com -i ${HANDLE}  ${HANDLE}-aip.zip ; done
```

