# Install DSpace on Fedora

based on [install guide](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-InstallationInstructions)

### Install dependences 
```
sudo dnf update
sudo dnf in maven ant postgresql-server tomcat
```


### DSpace user
Create dspace user
```
sudo useradd -m -d /opt/dspace dspace -K UMASK=0022 -G tomcat
sudo chown dspace:tomcat /opt/dspace
```
To allow dspace restart tomcat add row to end of `visudo`.
```
dspace ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart tomcat
```


### Sources
As dspace create new key `ssh-keygen` and add it to your github account.

TODO chci aby user mohl editovat ty soubory

As root:
```
mkdir /opt/dspace.build
cd /opt/dspace.build
git init .
git remote add origin git@github.com:jitka/ukuk-dspace.git
git pull origin develop
chown dspace:tomcat -R /opt/dspace.build/
```

Copy **private** config file from server.
```
scp [user]@[server]:[dspace_source]/dspace.cfg [dspace]/dspace.build
```

TODO dočistit: 
```
mkdir /opt/dspace.build/
chown dspace:tomcat /opt/dspace
chown dspace:tomcat /opt/dspace.build/
```


## Database

Add `host dspace dspace 127.0.0.1 255.255.255.255 md5` to `/var/lib/pgsql/data/pg_hba.conf` before `all`

Uncomment `listen_addresses = 'localhost'` in `/var/lib/pgsql/data/postgresql.conf`.

```
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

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

As user dspace on localhost:
```
psql --set ON_ERROR_STOP=on dspace < /tmp/dump
```

## Deploy

Set tomcat user:
```
export TOMCAT_USER=dspace
echo TOMCAT_USER=dspace | sudo tee -a /etc/environment
```

To `/etc/tomcat/tomcat.conf` add row `JAVA_OPTS="-Xmx512M -Xms64M -Dfile.encoding=UTF-8`

```
sudo scp novotj@gull.is.cuni.cz:/etc/tomcat/Catalina/localhost/* /etc/tomcat/Catalina/localhost
```
