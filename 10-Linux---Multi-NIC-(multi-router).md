# UBUNTU 
  
    # This file describes the network interfaces available on your system
    # and how to activate them. For more information, see interfaces(5).
    
    source /etc/network/interfaces.d/*
    
    # The loopback network interface
    auto lo
    iface lo inet loopback
    
    # The primary network interface
    auto ens18
    iface ens18 inet static
            address 192.168.200.163
            netmask 255.255.255.0
            network 192.168.200.0
            broadcast 192.168.200.255
            gateway 192.168.200.1
            # dns-* options are implemented by the resolvconf package, if installed
            dns-nameservers 8.8.8.8
    
    #
    auto ens19
    iface ens19 inet static
            address 192.168.201.163
            netmask 255.255.255.0
            ### gateway 192.168.201.1 ##
            post-up ip route add 192.168.201.0/24 dev ens19 src 192.168.201.163 table 201
            post-up ip route add default via 192.168.201.1 dev ens19 table 201
            post-up ip rule add from 192.168.201.163/32 table 201
            post-up ip rule add to 192.168.201.163/32 table 201
    


# CENTOS

## /etc/sysconfig/network-scripts/ifcfg-eth0
     
     DEVICE=eth0
     TYPE=Ethernet
     IPADDR=192.168.232.15
     NETMASK=255.255.255.0
     GATEWAY=192.168.232.1
     USERCTL=no
     BOOTPROTO=static
     PEERDNS=no
     IPV4_FAILURE_FATAL=no
     ONBOOT=yes
     IPV6INT=no
     NM_CONTROLED=no

## /etc/sysconfig/network-scripts/ifcfg-eth1
     
     DEVICE=eth1
     TYPE=Ethernet
     IPADDR=192.168.233.15
     NETMASK=255.255.255.0
     ##GATEWAY=192.168.233.1 ## GATEWAY OFF ##
     USERCTL=no
     BOOTPROTO=static
     PEERDNS=no
     IPV4_FAILURE_FATAL=no
     ONBOOT=yes
     IPV6INT=no
     NM_CONTROLED=no


## /etc/sysconfig/network-scripts/route-eth0

    192.168.232.0/24 dev eth0 tab 232
    default via 192.168.232.1 dev eth0 tab 232


## /etc/sysconfig/network-scripts/route-eth1

    192.168.233.0/24 dev eth1 tab 233
    default via 192.168.233.1 dev eth1 tab 233


## /etc/sysconfig/network-scripts/rule-eth0

    from 192.168.232.15/32 tab 232 priority 100

## /etc/sysconfig/network-scripts/rule-eth1

    /etc/sysconfig/network-scripts/rule-eth1



## /etc/sysctl.conf

    net.ipv4.ip_forward = 1
    net.ipv4.conf.default.rp_filter = 2

    sysctl -p /etc/sysctl.conf    ## update 내용 반영 ##

    
## 확인 ##

    ## route, rule display ##
    ip route show tab 232
    ip rule show
