# Kubenetes 설치 

참조URL: https://hiseon.me/2018/08/23/ubuntu-kubernetes-install/


## Docker 설치

참조URL: https://hiseon.me/2018/02/19/install-docker/


### 1. Docker 설치 in ubuntu

참조URL: https://docs.docker.com/install/linux/docker-ce/ubuntu/

o SET UP THE REPOSITORY 와 사전작업

     apt-get update
     apt-get install \
         apt-transport-https \
         ca-certificates \
         curl \
         software-properties-common


o Add Docker’s official GPG key:

         curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

         verify ... apt-key fingerprint 0EBFCD88
        

o Add Docker repository

         lsb_release -cs
         add-apt-repository \
                "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
                $(lsb_release -cs) \
                stable"
      
         cat sources.list | grep docker
         ==> deb [arch=amd64] https://download.docker.com/linux/ubuntu xenial stable


o Install docker-ce

         apt-get update
         apt-get install docker-ce


         o Install docker-ce special version 

          apt-cache madison docker-ce
          ==> docker-ce |  5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.06.1~ce~3-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.06.0~ce~3-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.03.1~ce-0~ubuntu   | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages

          apt-get install docker-ce=18.03.1~ce-0~ubuntu 