These instructions are for Ubuntu 12.04 or higher or Debian Wheezy (64-bit).
Visit the [downloads page ](https://github.com/ipop-project/downloads/releases) to get packages for additional platforms.
These instructions are for Ubuntu 12.04 or higher or Debian Wheezy (64-bit).
Visit the [downloads page ](https://github.com/ipop-project/downloads/releases) to get packages for additional platforms.
## Download and configure SocialVPN

1.  Download SocialVPN and extract for Ubuntu or CentOS

    ```bash
    wget -O controller-framework-beta-v0.3.1.tar.gz https://goo.gl/e7BSpo
    mkdir controller
    tar xvzf controller-framework-beta-v0.3.1.tar.gz -C controller
    cd controller
    ```

    ```bash
    wget -O ipop-14.07.0-x86_64_CentOS6.tar.gz http://goo.gl/3nHK7Z
    tar xvzf ipop-14.07.0-x86_64_CentOS6.tar.gz
    cd ipop-14.07.0-x86_64_CentOS6
    ```
2.  Modify module/gvpn-config.json according to the requirement. Add xmpp_username, xmpp_password and xmpp_host to the config file and ensure that the IP addresses are different for all the nodes.

    ```bash
    {
        "xmpp_username": "username@host",
        "xmpp_password": "enter-password-here",
        "ip4_mask": 24,
        "xmpp_host": "dukgo.com",
        "stat_report": true,
        "tincan_logging": 0,
        "controller_logging": "DEBUG"
    }
    ```

## Running SocialVPN

1.  First, you need to start the ipop-tincan program

    ```bash
    chmod 700 ipop-tincan-x86_64
    sudo sh -c './ipop-tincan-x86_64 1> out.log 2> err.log &'
    ```
    Note: use "ipop-tincan-x86" in place of "ipop-tincan-x86_64" for 32-bit Ubuntu machine.

2.  Second, start the SocialVPN controller with the configuration file you created:

    ```bash
    cd ..
    python -m controller.framework.CFx -c controller/modules/gvpn-config.json &> log.txt &
    ```

3.  Check on the current status of your network. This will show you the IP addresses of other nodes connected to your SocialVPN:

    ```bash
    echo -e '\x02\x01{"m":"get_state"}' | netcat -q 1 -u 127.0.0.1 5800
    ```

    By default, addresses are assigned dynamically on a round-robin fashion. Alternatively, you can assign addresses for your peers yourself through an additional configuration file. Please refer to our [[FAQs|FAQs]] for details.

4.  Check the network devices and ip address for your device

    ```bash
    ifconfig ipop
    ```
    ![ipop-device-status](https://github.com/birdyhuang/controller-framework/blob/master/ipop-device-status.png)

**Run SocialVPN on another machine using the same credentials and they will connect
with each other.**

## Stopping SocialVPN

-  Kill SocialVPN 

    ```bash
    pkill ipop-tincan-x86_64
    ps aux | grep svpn_controller.py
    kill <pid-of-svpn-controller.py>
    ```
  Note: use "ipop-tincan-x86" in place of "ipop-tincan-x86_64" for 32-bit Ubuntu machine.

***

## Running GroupVPN in Watchdog mode

It is common practice to use a watchdog process to monitor and respawn
long running processes. We have designed a simple watchdog process that
spawns ipop-tincan and respawns it up to three times if necessary.

Our watchdog process automatically starts the ipop-tincan, so that you 
do not have to run it separately. The path of the binary with the file name should be specified
in configuration file as below.

```
"tincan_path": "./ipop-tincan-x86_64"
```

If the ipop-tincan crashes or is not responding, 
the watchdog process terminates the ipop-tincan process and starts it as a 
new process.

```
sudo ./watchdog.py -c config.json
```

***

## On-demand GroupVPN Connection mode

GroupVPN has two modes on establishing the P2P connection. One create P2P connection once it starts to run, the other starts to establish connection when there appears a packet that is destined to a node without P2P connection yet. We call former as proactive mode and latter as on-demand mode. 

### Proactive Connection Mode
 Proactive connection establishes connection to all remote nodes right after it starts to run. The established connections are persistent given that the GroupVPN is running. It is the default mdoe of operation, but has a drawback of connection overhead when the node number increases. Note that when new node appears on GroupVPN, it establishes connections to all nodes in the GroupVPN network. 

### On-demand Connection Mode
 On-demand connection mode establishes P2P connection only when there is a demand on connection. Technically, when a packet that is destined to a node without P2P connection yet is captured in a tap device, it starts to establish P2P connection. This mode of connection is useful for reducing connection overhead. It also disconnects P2P connection after given threshold of period without traffic.  On-demand connection is configurable through config file. Below two fields are relevant to on-demand connection mode. 

```bash
{
    "on-demand_connection": true,
    "on-demand_inactive_timeout": 600
}
```

Set the "on-demand_connection" field to true allows on-demand connection. Omitting or setting false this field makes the GroupVPN run on default(proactive) mode. "On-demand_inactive_timeout" sets the threshold period of disconnecting P2P. 
