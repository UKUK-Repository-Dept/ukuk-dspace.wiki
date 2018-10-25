* [continous integration](CI)
* [localhost install](install)


### Logging

#### Shibboleth DEBUG logging
In file `/opt/dspace-build/dspace/config/log4j.properties/log4j.properties` add line: 
```
log4j.logger.org.dspace.authenticate.ShibAuthentication=DEBUG
```

#### localhost
```
sudo journalctl -r -u tomcat
vim /opt/dspace/log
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
