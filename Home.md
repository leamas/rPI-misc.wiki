## Installing wireguard on rPI with latest kernel

Installing wireguard on rPI (i. e., Raspbian) is still a bit messy, although things are improving. I have been able to set it up with the latest 5.10.11 kernel with the steps described here.

My overall ideas for the setup:

  - Use the latest kernel, which contains the wireguard kernel module
  - Make a clean setup with standard Debian network settings, and without the dreaded dhcpcd server.
  - Use standard tools like ifup and ifdown rather than wg-quick.

This example is also based on a cable connection with a static IP address where the rPI is the server.


### Initial setup:

Clean up unused, large stuff to speed up updates.

     $ sudo apt remove libreoffice\* wolfram\*
          
Update to latest release

     $ sudo apt update && sudo apt upgrade
     $ reboot

Check that we have the right kernel:

     $ uname -r
     5.10.11-v7+

### Create a standard, Debian network configuration

Probably not necessary for wireguard, but this way all interfaces could be used the same way.

Disable  the dhcpcp daemon once and for all:

    $ sudo systemctl disable --now dhcpcd.service
    $ sudo systemctl mask dhcpcd.service

I am using a cable connection with a fixed IP address. For this, I first create _/etc/network/interfaces.d/eth0_ which looks like:

    auto eth0
    iface eth0 inet static
        address 192.168.50.11/24
        gateway 192.168.50.1

Of course, your own will be different. There are lot's of info out there how to write these files. I don't really use the wlan interface, it's configured in a file _/etc/network/interfaces.d/wlan0_ which looks like:

    iface wlan0 inet manual

In the end, the network setup will differ for all users. You should be able to start/stop the interfaces using for example `ifup eth0` and `ifdown eth0` when configuration is complete.



### Install wireguard user-space tools.

If there is an existing wireguard installation: drop it:

    $ sudo apt remove wireguard-dkms

Get signing keys to verify backport packages, otherwise they will not install

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 04EE7237B7D453EC 648ACFD622F3D138

Add the Buster backport repository to apt sources.list and retrieve actual catalogue:

    $ echo 'deb http://httpredir.debian.org/debian buster-backports main contrib non-free' \
          | sudo tee -a /etc/apt/sources.list.d/debian-backports.list
    $ sudo apt update

Install wireguard user-space tools

    $ sudo apt install wireguard-tools

### Configure the server side:

Create a directory with private and public keys:

    $ mkdir ~/wg && cd ~/wg
    $ wg genkey | tee privatekey | wg pubkey > publickey
    $ chmod 400 privatekey

Create a file named /etc/wireguard/wg0.conf like

    [Interface]
    ListenPort = 51820
    PrivateKey = WUseTheContentsOf-wg/privatekeyAUw=

The port is arbitrary. If running a firewall, it must be allowed to pass through (using UDP). The PrivateKey is the contents of _~/wg/privatekey_.

The bulk of the setup is in /etc/network/interfaces.d/wg0. For me, it looks like:

    auto wg0 
    iface wg0 inet static
        address 192.168.12.1/32
        pre-up ip link add $IFACE type wireguard
        pre-up wg setconf $IFACE /etc/wireguard/$IFACE.conf
        post-up ip route add 192.168.12.0/28 via 192.168.12.1
        post-down ip link del $IFACE

This means that I'm allocating the 192.168.12.0/28 network for wireguard server and clients. The /28 netmask is long enough to ensure that the routing is sane, but limits the number of available addresses for clients. YMMV...

### Add clients to server

Configuring the client is not described here. However, when the client is configured it has a public key available. This key should be added in a [Peer] section to _/etc/wireguard/wg0.conf_, which becomes 


    [Interface]
    ListenPort = 51820
    PrivateKey = WUseTheContentsOf-wg/privatekeyAUw=

    [Peer]
    PublicKey = tExr9DoNotUseThisKeyWhichIsBogusLqAmMN9DA=
    AllowedIPs = 192.168.12.2/32


AllowedIPs here reflects a single host, you might want to add a network like 192.168.12.0/24 instead. Again: YMMV. It's possible to add more [Peer] sections if there are multiple clients.


### Running and troubleshooting

The wg0 interface is brought up/down using `sudo ifup wg0` and `sudo ifdown wg0`. The logs from wireguard are minimal, and not really helpful.

The commands in _/etc/network/interfaces.d/wg0_ are useful to test things:

    
    $ sudo ip link add wg0 type wireguard
    $ sudo ip link del wg0
    $ sudo ip route add 192.168.12.0/28 via 192.168.12.1

ping is also useful; pinging the remote side triggers error messages if there are key problems. 

    $ ping 192.168.12.1
    $ ping 192.168.12.2

  
  

  


       

