On ubuntu 14.04


Installing RYU Openflow controller
```bash
sudo apt-get install python-pip python-dev
sudo pip install ryu greenlet repoze.lru stevedore
```

Installing openvswitch from package
```bash
sudo apt-get install openvswitch-switch
```

Creating switch
```bash
sudo ovs-vsctl add-br nat-br
```

Attaching network interface to switch
```bash
sudo ovs-vsctl add-port nat-br eth0
```

Now you lost Internet connection. Let's DHCP again
```bash
sudo ifconfig eth0 0.0.0.0
sudo dhclient -v nat-br
```

Add this lines to 
/etc/network/interfaces
auto nat-br
iface nat-br inet dhcp
