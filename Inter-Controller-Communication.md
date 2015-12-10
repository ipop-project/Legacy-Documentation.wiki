Here is simple API snippet to sends message over IPOP overlay. You need source uid(345...) and destination uid(65ac...). Run it in the directory of ipoplib.py. REplace below UID to yours. Of course, you should have receiving part in your remote controller. 

```bash
python
>>> import ipoplib
>>> import socket
>>> sock = socket.socket(socket.AF_INET6, socket.SOCK_DGRAM)
>>> sock.bind(("", 0))
>>> ipoplib.icc_sendto_control(sock, ipoplib.uid_a2b("345f9be869ab98864af8b7057fa883790a180d91"), "65acc23dc800ac025fd3e555d58d889c8f2a3249", "Hello World")
```

The code will trigger below line of codes in remote controller.
https://github.com/ipop-project/controllers/blob/devel/controller/modules/gvpn/TincanDispatcher.py#L110-L118
