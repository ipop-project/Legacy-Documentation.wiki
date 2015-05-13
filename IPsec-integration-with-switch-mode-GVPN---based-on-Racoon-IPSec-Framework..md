# Introduction  

This article is about deploying IPsec/Racoon with L2-IPOP switch-mode, due to the nature of L2 switching and IPsec being an IP layer application, it is not possible to make configurations with IPOP endpoints and address space. We have to manually create certificates, and configure racoon with the local routers public endpoint. This approach will not be helpful if the router keeps moving and consequently changes it's public endpoint. Additional methods introduced in the controller will determine public endoints of remote routers and deploy security policies on the local router automatically.
  
## Installation and Configuration 
Default installation of racoon puts the configuration file under '/etc/' folder. To make it work on OpenWRT we would have to install the below packages. Below commands are for openWRT.

```bash
opkg update
opkg install ipsec-tools
opkg install kmod-ipsec4
```  
A reboot will be required to insert the kernel modules. If deploying for containers in Linux environment racoon will have to be installed separately.

## racoon.conf  
```bash
path pre_shared_key "/etc/racoon/psk.txt";
path certificate "/etc/racoon/certs";

listen
{   # public IP endpoint for self.
    isakmp 192.168.2.1 [500];
    isakmp_natt 192.168.2.1 [4500];
}

remote anonymous {
        proposal {
                encryption_algorithm 3des;
                hash_algorithm sha1;
                authentication_method rsasig;
        dh_group modp1024;
        }
        certificate_type x509 "cert.pem" "key.pem";
        ca_type x509 "rootCA.pem" ;
        my_identifier asn1dn ;
        verify_identifier off;
        exchange_mode main;
        nat_traversal on;
}
sainfo anonymous {
     authentication_algorithm hmac_sha1;
     compression_algorithm deflate;
        pfs_group modp1024;
        encryption_algorithm 3des;
}
```
## Creating certificates  
Root key  

```bash
 openssl genrsa -out rootCA.key 2048
```  
Root certificate  
```bash
openssl req -x509 -new -nodes -key rootCA.key -days 1024 -out rootCA.pem
```  
Once we have rootCA and rootCA-key, we can attest certificates for peers.  
create a private key for the peer.  
```bash
openssl genrsa -out key.pem 2048
```  
create a certificate signing request.  
```bash
openssl req -new -key key.pem -out device.csr
```    
Point to be noted-- The CN (Common Name) should be your public IP endpoint, or your DNS Hostname. 
The entity owning the rootCA can than service this request and create a signed certificate  
```bash
openssl x509 -req -in device.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out cert.pem -days 500
```  
Now place the rootCA.pem, peer certificate and key in "/etc/racoon/certs", create the path if it does not exists.It must look like below.
```bash
saumitra@ipop1-ThinkPad-T520:certs$ pwd
/etc/racoon/certs
saumitra@ipop1-ThinkPad-T520:certs$ ls -ltr
total 28
-rw-r--r-- 1 root root 1675 Apr 27 13:37 rootCA.key
-rw-r--r-- 1 root root 1326 Apr 27 13:37 rootCA.pem
-rw-r--r-- 1 root root 1054 Apr 27 13:39 device.cert
-rw-r--r-- 1 root root 1679 May  4 17:18 key.pem
-rw-r--r-- 1 root root 1078 May  4 17:55 device.csr
-rw-r--r-- 1 root root   17 May  4 17:55 rootCA.srl
-rw-r--r-- 1 root root 1216 May  4 17:55 cert.pem
saumitra@ipop1-ThinkPad-T520:certs$
```  
In my case I have the rootCA.key in the same directory as I used a local rootCA.  

To do manual security-association management below script could be used.  
```bash
#! /bin/bash
setkey -c << EOF
#flush ;
#spdflush ;
spdadd 10.137.10.22/32 10.137.55.214/32 any -P out ipsec esp/transport//require ;
spdadd 10.137.55.214/32 10.137.10.22/32 any -P in  ipsec esp/transport//require ;
EOF
```
Once racoon daemon is running, you can use execute the script to add security associations. For "out" rule first field is local address range, followed by remote address range on which IPsec is to be enforced. For in the first field is remote followed by local. We use ESP-Transport mode. For Open-WRT replace "bash" by "sh" in the leading line.  

# Current Controller add-on for supporting IPsec.
## Assumptions
IPsec racoon daemon is already running, ensure that no un-wanted security associations are active. This can be done on command line by using  

Start racoon in Foreground
```bash
 /usr/sbin/racoon -F
```
OR   
Start racoon in background.
```bash
sudo /etc/init.d/racoon start
```   
To check current security associations.  
```bash
 setkey -DP
```    
Once Racoon is running, you can start IPOP in the regular manner and it will start initiating connections with remote peer and deploying policies for securing the traffic.  

##References:  
1. [Using the Racoon IKE/ISAKMP daemon](http://www.mad-hacking.net/documentation/linux/networking/ipsec/using-racoon-psk.xml)  

2. [Building a tunnelled VPN using ESP (static IPs, through NAT)](http://www.mad-hacking.net/documentation/linux/networking/ipsec/nat-vpn.xml)   
 
3. [Racoon.conf Man page](http://www.kame.net/racoon/racoon.conf.5)



