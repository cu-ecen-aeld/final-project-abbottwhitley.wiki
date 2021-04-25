### Buildroot Configuration
* Install timezone info
Default local time ~~> (Etc/MDT) default local time

### Setting time on RPI
```
# rm -rf /etc/localtime
# ln -s /usr/share/zoneinfo/America/Denver /etc/localtime

# date
Wed Dec 31 17:02:54 MST 1969
```