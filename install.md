# Install DSpace on Fedora

based on [install guide](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-InstallationInstructions)
[tomcat tutorial](https://ask.fedoraproject.org/en/question/72710/how-to-install-start-apache-tomcat-on-fedora-22and-also-how-to-run-jsp-program/)
[xmlui-mirage2](https://github.com/DSpace/DSpace/tree/dspace-5_x/dspace-xmlui-mirage2)

### Install dependences 
```
sudo dnf update
sudo dnf in maven ant postgresql-server tomcat
```
put `/xmlui` to dspace.cfg 


### DSpace user
Create dspace user
```
sudo useradd -m -d /opt/dspace dspace -K UMASK=0022 -G tomcat
sudo chmod -R g=u /opt/dspace/
sudo chown dspace:tomcat /opt/dspace
sudo mkdir -m 777 /var/lib/dspace # for lock
sudo chown dspace /var/lib/dspace
```
To allow dspace restart tomcat add row to end of `visudo`.
```
dspace ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart tomcat
```


### Sources
As dspace create new key `ssh-keygen` and add it to your github account.

```
sudo mkdir /opt/dspace.build/
cd git
git clone git@github.com:jitka/ukuk-dspace.git
sudo cp -r ukuk-dspace/* ukuk-dspace/.git* /opt/dspace.build/
sudo chown dspace:tomcat -R /opt/dspace.build/
```

Copy **private** config file from server.

OLD
```
scp novotj@gull.is.cuni.cz:/opt/dspace.build/dspace.cfg /opt/dspace.build
```
set `dspace.url = localhost:8080/xmlui`

NEW
```
scp novotj@gull.is.cuni.cz:/opt/dspace.build/build-localhost.properties /opt/dspace.build/build-`uname -n`.properties
```

## XMLUI


## Database

```
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```
Add `host dspace dspace 127.0.0.1 255.255.255.255 md5` to `/var/lib/pgsql/data/pg_hba.conf` before `all`

Uncomment `listen_addresses = 'localhost'` in `/var/lib/pgsql/data/postgresql.conf`.

#### Create user:
```
sudo -u postgres psql
CREATE USER dspace WITH PASSWORD 'secret';
ALTER ROLE dspace superuser; # to be able read dump
```
password is writen in `dspace.cfg`.

#### Create database:
```
sudo su postgres
createdb --username=postgres --owner=dspace --encoding=UNICODE dspace
```

#### Copy database:
User dspase on gull.is.cuni.cz:
```
pg_dump dspace > /tmp/dump
```

As user on localhost:
```
scp novotj@gull.is.cuni.cz:/tmp/dump /tmp/dump
```

#### Delete database:
```
sudo systemctl stop tomcat
sudo -u postgres psql
DROP DATABASE dspace;
```

#### Import database:
As user dspace on localhost:
```
psql --set ON_ERROR_STOP=on dspace < /tmp/dump
```

## Tomcat

```
export TOMCAT_USER=dspace
echo TOMCAT_USER=dspace | sudo tee -a /etc/environment
sudo scp novotj@gull.is.cuni.cz:/etc/tomcat/Catalina/localhost/* /etc/tomcat/Catalina/localhost
sudo cp /etc/tomcat/Catalina/localhost/ROOT.xml /etc/tomcat/Catalina/localhost/xmlui.xml
sudo chown dspace:dspace  /etc/tomcat/Catalina/localhost/*
```

```
sudo systemctl start tomcat
sudo systemctl enable tomcat
```

## Build

as dspace user:
```
cd /opt/dspace.build/
./build.sh
```

In your browser check [http://localhost:8080/xmlui/](http://localhost:8080/xmlui/).

