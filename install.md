# Fedora

basesed on [install guide](https://wiki.duraspace.org/display/DSDOC5x/Installing+DSpace#InstallingDSpace-InstallationInstructions)
* as root 
```
mkdir /opt/dspace/
mkdir /opt/dspace.bulid/
chown [user] dspace
chown [user] dspace.build/
```
* copy git data to dspace.build
* prepare config file
```
scp [user]@gull.is.cuni.cz:/opt/dspace.build/dspace.cfg /opt/dspace.buid
```
* install dependences 
```
sudo dnf in maven ant postresql-server
```

## database
* prepare database
```
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```
* add `host dspace dspace 127.0.0.1 255.255.255.255 md5` to `/var/lib/pgsql/data/pg_hba.conf` before `all`
* uncoment `listen_addresses = 'localhost'` in `/var/lib/pgsql/data/postgresql.conf`
* `sudo -u postgres psql` and then
```
createuser --username=postgres --no-superuser --pwprompt dspace
createdb --username=postgres --owner=dspace --encoding=UNICODE dspace
```

