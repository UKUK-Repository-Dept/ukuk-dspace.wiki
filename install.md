# Detailed istallation guide on Fedora

basesed on [install guide](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-InstallationInstructions)
### prepare folders
As root: 
```
mkdir /opt/dspace/
mkdir /opt/dspace.bulid/
chown [user] dspace
chown [user] dspace.build/
```
### Sources
Copy git data to `dspace.build` and config file:
```
scp [user]@gull.is.cuni.cz:/opt/dspace.build/dspace.cfg /opt/dspace.build
```

### Install dependences 
```
sudo dnf in maven ant postresql-server tomcat
```

## Database

Add `host dspace dspace 127.0.0.1 255.255.255.255 md5` to `/var/lib/pgsql/data/pg_hba.conf` before `all`

Uncomment `listen_addresses = 'localhost'` in `/var/lib/pgsql/data/postgresql.conf`.

```
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

## Create user:
```
sudo -u postgres psql
CREATE USER dspace WITH PASSWORD 'secret';
```
password is writen in `dspace.cfn`.

## Create database:
```
sudo su postgres
createdb --username=postgres --owner=dspace --encoding=UNICODE dspace
```

TODO copy data from gull

### tomcat
