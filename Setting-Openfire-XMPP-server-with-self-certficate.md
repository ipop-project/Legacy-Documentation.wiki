Prepare a server instance. In this exmaple I used Ubuntu 14.04 on chameleon cloud virtual machine. 

Installing openfire. 

```
sudo apt-get update
sudo apt-get install default-jre
```

Go to openfire web page(http://www.igniterealtime.org/downloads/index.jsp) and download openfire deb file. 
```
wget -O openfire.deb http://www.igniterealtime.org/downloadServlet?filename=openfire/openfire_3.10.0_all.deb
sudo dpkg -i openfire.deb
```

After installation, you should be able to access openfire configuration page with browser(http://<IP address>:9090/)

![openfire landing page](http://www.acis.ufl.edu/~xetron/www/images/xmpp-openfire/openfire00.png)

I simply click "continue" all the way until finishing setup. 

Now we create certificate. I refered this site[2] about creating certificate. 
Creating certificate procedures is like this.
one. create root pair(private key and public certificate)
two. create intermediate certificate with using root certificate
three. create server certificate and client certificate. 

create root pair 

For the ease of running command. Become root user. 
```
sudo passwd
su
```

```
mkdir /root/ca
cd /root/ca
mkdir certs crl newcerts private
chmod 700 private
touch index.txt
echo 1000 > serial
```

References

[1] https://www.digitalocean.com/community/tutorials/how-to-install-openfire-xmpp-server-on-a-debian-or-ubuntu-vps

[2] https://jamielinux.com/docs/openssl-certificate-authority/index.html#
