    [root@redhat73 ~]# cat mount_iso.sh

    #!/bin/bash
    
    mkdir -p /mnt/iso
    mount -o loop /root/iso/rhel-server-7.3-x86_64-dvd.iso /mnt/iso
    
    df -h
    
    
    ### For CentOS/RHEL 7 ###
    # sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm
    # sudo yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm
    
    
    ### For CentOS/RHEL 7 ###
    # sudo yum localinstall --nogpgcheck http://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/epel-release-7-11.noarch.rpm
    
    
    ### For CentOS/RHEL 7 ###
    # sudo yum localinstall --nogpgcheck http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
    
    
    ### For CentOS/RHEL 7 ###
    # sudo rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    # sudo rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm
    
    
    ### For CentOS/RHEL 7 ###
    # sudo yum localinstall --nogpgcheck http://repo.webtatic.com/yum/el7/webtatic-release.rpm
    