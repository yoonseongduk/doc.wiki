    [root@redhat73 ~]# cat mount_iso.sh

    #!/bin/bash
    
    mkdir -p /mnt/iso
    mount -o loop /root/iso/rhel-server-7.3-x86_64-dvd.iso /mnt/iso
    df -h

    ## /etc/yum.repo.d/local.repo 
    [InstallMedia-BaseOS]
    name=Red Hat Enterprise Linux 8.0.0 - BaseOS
    metadata_expire=-1
    gpgcheck=1
    enabled=1
    baseurl=file:///mnt/iso/BaseOS/
    gpgkey=file:///mnt/iso/RPM-GPG-KEY-redhat-release
    #
    [InstallMedia-RAppStream]
    name=Red Hat Enterprise Linux 8.0.0 - AppStream
    metadata_expire=-1
    gpgcheck=1
    enabled=1
    baseurl=file:///mnt/iso/AppStream/
    gpgkey=file:///mnt/iso/RPM-GPG-KEY-redhat-release
    [root@redhat80 yum.repos.d]# ls
    local.repo  media.repo
    ##---------------------------------------
    
    ## /etc/yum/pluginconf.d/subscription-manager.conf
    [main]
    enabled=0  ## subscription check skip ##
    
    ### dnf ##
    dnf repolist
    subscription-manager config --rhsm.auto_enable_yum_plugins=0 ##

    ### 참조 :https://dl.fedoraproject.org/pub/epel/ ###
    ### === 1. EPEL Repository === ###
    #err# yum install epel-release  ## v8 not actived yet : 2019.08.09 ##
    #err# subscription-manager repos --enable "rhel-*-optional-rpms" --enable "rhel-*-extras-rpms"

    ### === 2. REMI Repository === ###
    ---------------- CentOS/RHEL 8 ---------------- 
    #err# yum install epel-release
    # ok# wget https://rpms.remirepo.net/enterprise/remi-release-8.rpm
    # ok# rpm -Uvh remi-release-8.rpm
    #err# subscription-manager repos --enable=rhel-8-server-optional-rpms  [On RHEL only]
    #err# => epel v8 dependency #
    # subscription-manager repos --list
    ---------------- CentOS/RHEL 7 ---------------- 
    # yum install epel-release
    # wget https://rpms.remirepo.net/enterprise/remi-release-7.rpm
    # rpm -Uvh remi-release-7.rpm
    # subscription-manager repos --enable=rhel-7-server-optional-rpms  [On RHEL only]
    ---------------- CentOS/RHEL 6 ----------------
    # yum install epel-release
    # wget https://rpms.remirepo.net/enterprise/remi-release-6.rpm
    # rpm -Uvh remi-release-6.rpm
    # rhn-channel --add --channel=rhel-$(uname -i)-server-optional-6   [On RHEL only]

    ### === 3. RPMFusion Repository === ###
      ---------------- CentOS/RHEL 8 ---------------- 
    # yum install epel-release
    #yet# yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm
    # yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-8.noarch.rpm
      ---------------- CentOS/RHEL 7 ---------------- 
    # yum install epel-release
    # yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm 
    # yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-7.noarch.rpm
    ---------------- CentOS/RHEL 6 ----------------
    # yum install epel-release
    # yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-6.noarch.rpm 
    # yum localinstall --nogpgcheck https://download1.rpmfusion.org/nonfree/el/rpmfusion-nonfree-release-6.noarch.rpm  
    
    ### === 4. ELRepo Repository === ###
    ### For CentOS/RHEL 8 ###
    # ok# rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    # ok# rpm -Uvh https://www.elrepo.org/elrepo-release-8.0-2.el8.elrepo.noarch.rpm
    ---------------- CentOS/RHEL 7 ---------------- 
    # rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    # rpm -Uvh https://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm
    ---------------- CentOS/RHEL 6 ----------------
    # rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    # rpm -Uvh https://www.elrepo.org/elrepo-release-6-8.el6.elrepo.noarch.rpm    

    ### === 5. NUX-dextop Repository === ###
    ---------------- CentOS/RHEL 8 ---------------- 
    # yum -y install epel-release
    #yet# rpm -Uvh http://li.nux.ro/download/nux/dextop/el8/x86_64/nux-dextop-release-0-5.el8.nux.noarch.rpm
    ---------------- CentOS/RHEL 7 ---------------- 
    # yum -y install epel-release
    # rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
    ---------------- CentOS/RHEL 6 ----------------
    # yum -y install epel-release 
    # rpm -Uvh http://li.nux.ro/download/nux/dextop/el6/x86_64/nux-dextop-release-0-2.el6.nux.noarch.rpm

    ### === 6. GhettoForge Repository === ###
    ---------------- CentOS/RHEL 8 ---------------- 
    #yet# rpm -Uvh http://mirror.ghettoforge.org/distributions/gf/gf-release-latest.gf.el8.noarch.rpm
    ---------------- CentOS/RHEL 7 ---------------- 
    # rpm -Uvh http://mirror.ghettoforge.org/distributions/gf/gf-release-latest.gf.el7.noarch.rpm
    ---------------- CentOS/RHEL 6 ----------------
    # rpm -Uvh http://mirror.ghettoforge.org/distributions/gf/gf-release-latest.gf.el6.noarch.rpm

    ### === 7. Psychotic Ninja Repository === ###
    ---------------- CentOS/RHEL 6,7 yet:8 ----------------
    # rpm --import http://wiki.psychotic.ninja/RPM-GPG-KEY-psychotic
    # rpm -ivh http://packages.psychotic.ninja/6/base/i386/RPMS/psychotic-release-1.0.0-1.el6.psychotic.noarch.rpm 

    ### === 8. IUS Community Repository === ###
    ---------------- CentOS/RHEL 8 ---------------- 
    # yum -y install epel-release
    #yet# rpm -Uvh https://centos8.iuscommunity.org/ius-release.rpm
    ---------------- CentOS/RHEL 7 ---------------- 
    # yum -y install epel-release
    # rpm -Uvh https://centos7.iuscommunity.org/ius-release.rpm
    ---------------- CentOS/RHEL 6 ---------------- 
    # yum -y install epel-release
    # rpm -Uvh  https://centos6.iuscommunity.org/ius-release.rpm

   
    ### For CentOS/RHEL 7 ###
    #yet# sudo yum localinstall --nogpgcheck http://repo.webtatic.com/yum/el8/webtatic-release.rpm
    # sudo yum localinstall --nogpgcheck http://repo.webtatic.com/yum/el7/webtatic-release.rpm
    # sudo yum localinstall --nogpgcheck http://repo.webtatic.com/yum/el6/webtatic-release.rpm
    

    ###     ### rpmforge-release ##
    # wget http://server.opendocs.co.kr/RPM-GPG-KEY.rpmforge.txt
    # rpm --import http://server.opendocs.co.kr/RPM-GPG-KEY.rpmforge.txt
    # wget http://server.opendocs.co.kr/rpmforge-release-0.5.3-1.el7.rf.x86_64.rpm
    # rpm -K rpmforge-release-0.5.3-1.el7.rf.x86_64.rpm  ## verify ##
    # yum install ./rpmforge-release-0.5.3-1.el7.rf.x86_64.rpm
