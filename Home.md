* [continous integration](CI)
* [localhost install](install)
* [docker](docker)

### hotfix
comment second saumya plugin in `dspace/modules/xmlui-mirage2/pom.xml`

### Engines
* [localhost](http://localhost:8080/xmlui/)
`sudo -u dspace -s <<< "cd /opt/dspace.build && ./build.sh"`
* [gull](https://gull.is.cuni.cz/)
* [dodo](https://dspace.cuni.cz/)

### Logging

Rebuild is necessary after logging preference save.

#### DEBUG logging
In file `/opt/dspace.build/dspace/config/log4j.properties` add line: 

*Shibboleth*
```
log4j.logger.org.dspace.authenticate.ShibAuthentication=DEBUG
```
*Curation task*
```
log4j.logger.org.dspace.curate=DEBUG
log4j.logger.org.dspace.ctask=DEBUG
```                           

#### localhost
```
sudo journalctl -r -u tomcat
vim -p /opt/dspace/log/*$(date +%F)*
```


#### gull
```
vi -p /var/log/tomcat-dspace/*$(date +%F)*
vi -p /opt/dspace/log/*$(date +%F)*
```

### Managing users
```
/opt/dspace/bin/dspace user --list
```
* [dspace manual](https://wiki.duraspace.org/display/DSDOC5x/Managing+User+Accounts)
* [shibboleth attributes](https://attributes.eduid.cz/)

### Couration task

[doc](https://wiki.duraspace.org/display/DSDOC5x/Curation+System#CurationSystem-Onthecommandline)
[workfrow](https://wiki.duraspace.org/display/DSDOC5x/Configurable+Workflow)

To create new curation task create file in `[dspace-source]/dspace-api/src/main/java/org/dspace/ctask/general/` and mention it in `dspace/config/modules/curate.cfg`. 

Run curration task:
```
sudo -u dspace /opt/dspace/bin/dspace curate -t extendmetadata -i all
```

Jitka's hint:
```
sudo cp ~/git/ukuk-dspace/dspace-api/src/main/java/org/dspace/ctask/general/ExtendMetadata.java /opt/dspace.build/dspace-api/src/main/java/org/dspace/ctask/general/
```
