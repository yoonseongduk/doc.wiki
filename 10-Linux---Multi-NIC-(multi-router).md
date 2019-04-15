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
