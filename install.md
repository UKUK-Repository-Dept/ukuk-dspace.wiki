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
* prepare database
```
sudo postgresql-setup initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql
```