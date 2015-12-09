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

You may not want above DHCP procedure everytime you boot. Then you should add below line at /etc/network/interfaces. [1]
```bash
auto nat-br
allow-ovs nat-br
iface nat-br inet dhcp
ovs_type OVSBridge
ovs_ports eth0

allow-nat-br eth0
iface eth0 inet manual
ovs_bridge nat-br
ovs_type OVSPort
```

Configure controller to OVS
```bash
sudo ovs-vsctl set-controller nat-br tcp:127.0.0.1:6633
```

[1] https://github.com/openvswitch/ovs/blob/master/debian/openvswitch-switch.README.Debian
