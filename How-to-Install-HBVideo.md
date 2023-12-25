## Kamailio 5.7.1 Installation Steps
```
wget https://www.kamailio.org/pub/kamailio/latest/src/kamailio-5.7.0_src.tar.gz 
tar -xf kamailio-5.7.0_src.tar.gz 
cd kamailio-5.7.0 
apt install libunistring-dev bison flex 
make PREFIX="/opt/kamailio" include_modules="db_mysql tls websocket" cfg 
make Q=0 all 
Make install 
cp pkg/kamailio/deb/debian/kamailio.service /etc/systemd/system/ 
cp pkg/kamailio/deb/debian/kamailio.default /etc/default/kamailio 
mkdir -p /opt/kamailio/var/run/kamailio/ 
sed -i 's#/etc/kamailio/kamailio.cfg#/opt/kamailio/etc/kamailio/kamailio.cfg#1' /etc/systemd/system/kamailio.service 
sed -i 's#/usr/sbin/kamailio#/opt/kamailio/sbin/kamailio#1' /etc/systemd/system/kamailio.service 
sed -i 's#/run/kamailio/kamailio.pid#/opt/kamailio/var/run/kamailio/kamailio.pid#1' /etc/systemd/system/kamailio.service 
useradd -M kamailio 
chown -R kamailio:kamailio /opt/kamailio 
systemctl daemon-reload 
systemctl start kamailio 
systemctl status kamailio 
```
## Create Database
Uncmooent MySQL components in the following file
```
vim /opt/kamailio/etc/kamailio/kamctlrc 
```
Execute the following command to create the Database
```
/opt/kamailio/sbin/kamdbctl create
```

## Deploy HBVidieo Configuration

```
git clone https://github.com/hamidrhashmi/HBvideo 
cd HBvideo/ 
cp * -r /opt/kamailio/etc/kamailio/ 
cd /opt/kamailio/etc/kamailio/ 
sed -i 's/192.168.0.132/PUBLIC-IP/g' kamailio.cfg && sed -i 's/192.168.0.132/PUBLIC-IP/g' tls.cfg
sed -i 's/kamailio.hbvoice.local/DOMAIN/g' kamailio.cfg
grep "ALTER TABLE" kamailio.cfg > update.sql
mysql -u kamailio -p kamailio < update.sql
systemctl restart kamailio
```

Add New SIP User
```
/opt/kamailio/sbin/kamctl add 12345@DOMAIN 1234543210
```

Debugging Step
```
/opt/kamailio/sbin/kamailio -f /opt/kamailio/etc/kamailio/kamailio.cfg -D -d 2 -E
```
In case it needs to be compiled a module use the following command 
```
make install-modules modules=modules/http_client
```
Enjoy :)