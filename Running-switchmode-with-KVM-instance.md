Create KVM instance and boot-up the instance.

Connect to inside of instance. And turn on eth0.
```bash
sudo ifconfig eth0 up
```

Assign IP address. I"m going to use IP address range 192.168.4.0/24 for the overlay address range.
```bash
sudo ifconfig eth0 192.168.4.3
```

Add default Gateway. Note that the default GW address should be the bridge address of which the instance attached to. 
```bash
sudo route add default gw 192.168.4.1 eth0 
```
Create and turn on bridge.
```bash
sudo ifconfig br1 up
```

Assign IP address of bridge. Note that this address should be the same as the default gateway address of KVM instance. 
```bash
sudo ifconfig br1 192.168.4.1 
```

Don't forget to add "switchmode": 1 in the config file
```bash
{ 
   ...
   "switchmode": 1
   ...
}
```

Add ipop tap to the br1
```
$ sudo brctl addif br1 ipop
$ brctl show
bridge name	bridge id		STP enabled	interfaces
br1		8000.1ae372335c37	no		ipop
							tap0
virbr0		8000.000000000000	yes		
$
```

