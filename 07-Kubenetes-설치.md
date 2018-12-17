# Kubenetes 설치 

주의 : 반드시 swap disalbe 할것 !!!! 

swapoff -a
/etc/fstab  <== swap volume disalbe ... 





## 1 Docker 설치

참조URL: https://hiseon.me/2018/02/19/install-docker/


### docker 설치 in ubuntu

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
         apt-get install docker-ce                         ## docker version 18.09 는 kubenetes install fail ##
         apt-get install docker-ce=18.06.1~ce~3-0~ubuntu   ## kubenetes v1.13.1 ##


         o Install docker-ce special version 

          apt-cache madison docker-ce
          ==> docker-ce |  5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.06.1~ce~3-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.06.0~ce~3-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
          ==> docker-ce | 18.03.1~ce-0~ubuntu   | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages

          apt-get install docker-ce=18.03.1~ce-0~ubuntu 


o Verify that Docker CE is installed correctly by running the hello-world image

          docker run hello-world

          Unable to find image 'hello-world:latest' locally
          latest: Pulling from library/hello-world
          d1725b59e92d: Pull complete
          Digest: sha256:0add3ace90ecb4adbf7777e9aacf18357296e799f81cabc9fde470971e499788
          Status: Downloaded newer image for hello-world:latest
          ....
          

o docker group 에 사용자 추가 

         usermod -aG docker xadmop01 

 
         

## 2 kubenetes 설치 

참조URL: https://hiseon.me/2018/08/23/ubuntu-kubernetes-install/
 

### kubenetes 설치 in ubuntu

o  사전작업 - apt key add and repository add

     apt install apt-transport-https
     curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add

     lsb_release -cs
     add-apt-repository "deb http://apt.kubernetes.io/ kubernetes-$(lsb_release -cs) main"


o kubenetes 설치

    apt-get update
    apt-get install kubelet kubeadm kubectl kubernetes-cni


o master node 초기화 

    url참조: https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/#pod-network

    o iptables enable ...
    sysctl net.bridge.bridge-nf-call-iptables = 1

    o Master node 초기화 
    kubeadm init --pod-network-cidr=100.100.0.0/16 

    [bootstraptoken] creating the "cluster-info" ConfigMap in the "kube-public" namespace
    [addons] Applied essential addon: CoreDNS
    [addons] Applied essential addon: kube-proxy
    Your Kubernetes master has initialized successfully!
    To start using your cluster, you need to run the following as a regular user:
    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config
    You should now deploy a pod network to the cluster.
    Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
    https://kubernetes.io/docs/concepts/cluster-administration/addons/
    You can now join any number of machines by running the following on each node
    as root:
    kubeadm join 192.168.200.177:6443 --token i1gu7b.v40cnx9to1oo3fb1 --discovery-token-ca-cert-hash sha256:e4d3d9daa791a220384a1a8c234518e1f49dc415ea9da69eefb237f499fdf963


o 이후작업 step01

    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config


o 이후작업 step02

    export KUBECONFIG=/etc/kubernetes/admin.conf
    ## JOIN command ##
    ## kubeadm join 192.168.200.177:6443 --token i1gu7b.v40cnx9to1oo3fb1 --discovery-token-ca-cert-hash 
 sha256:e4d3d9daa791a220384a1a8c234518e1f49dc415ea9da69eefb237f499fdf963

    o Pod Network 추가 ( Calico / Canal /Cilium / **Flannel** / Kube-router / Romana / Weave Net / JuniperContrail )
    ## https://raw.githubusercontent.com/coreos/flannel/bc79dd1505b0c8681ece4de4c0d86c5cd2643275/Documentation/kube-flannel.yml

    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.10.0/Documentation/kube-flannel.yml
    ==> clusterrole.rbac.authorization.k8s.io/flannel created
        clusterrolebinding.rbac.authorization.k8s.io/flannel created
        serviceaccount/flannel created
        configmap/kube-flannel-cfg created
        daemonset.extensions/kube-flannel-ds created
