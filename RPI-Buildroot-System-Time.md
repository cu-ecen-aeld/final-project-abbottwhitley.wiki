### Buildroot Configuration
* Install timezone info
Default local time ~~> (Etc/MDT) default local time

### Setting time on RPI
```
# rm -rf /etc/localtime
# ln -s /usr/share/zoneinfo/America/Denver /etc/localtime
```