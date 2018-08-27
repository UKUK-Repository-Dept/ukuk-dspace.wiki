# Fedora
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
sudo dnf in maven ant
```