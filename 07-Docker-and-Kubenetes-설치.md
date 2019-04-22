# Docker and Kubenetes 설치 [MASTER node]

     주의 : 반드시 swap disalbe 할것 !!!! 

     swapoff -a
     /etc/fstab  <== swap volume disalbe ... 

     reboot : shutdown -r now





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

         curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
         or
         curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -

         verify ... apt-key fingerprint 0EBFCD88
        

o Add Docker repository

         lsb_release -cs
         add-apt-repository \
                "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
                $(lsb_release -cs) \
                stable"
      
         cat /etc/apt/sources.list | grep docker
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

     grep -i kube /etc/apt/source.list 
     ==> deb http://apt.kubernetes.io/ kubernetes-xenial main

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
    kubeadm join 192.168.200.177:6443 --token 6cbaed.ex4q68xrczvty28f --discovery-token-ca-cert-hash sha256:eb1b9175eaaaecf8639843bd0aceb6bd3af9e8ec862a346c166cdc8dc4551a90


o 이후작업 step01

    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config

    export KUBECONFIG=/etc/kubernetes/admin.conf


o 이후작업 step02

    o kubernetes 의 network은 반드시 다음중 하나를 선택하여야 한다.

    o Pod Network 추가 ( Calico / Canal /Cilium / **Flannel** / Kube-router / Romana / Weave Net / JuniperContrail )
    o TACO-openstack 에서는 Calico Pod-net 이 선택되었음.
    o 여기서는 Flannel Pod-net을 선택함. ## 이유 없음 : sample 이 그렇게 되어있음 ##


    export KUBECONFIG=/etc/kubernetes/admin.conf
    ## JOIN command ##
    ## kubeadm join 192.168.200.177:6443 --token 6cbaed.ex4q68xrczvty28f --discovery-token-ca-cert-hash sha256:eb1b9175eaaaecf8639843bd0aceb6bd3af9e8ec862a346c166cdc8dc4551a90

    o Pod Network 추가 ( Calico / Canal /Cilium / **Flannel** / Kube-router / Romana / Weave Net / JuniperContrail )
    ## https://raw.githubusercontent.com/coreos/flannel/bc79dd1505b0c8681ece4de4c0d86c5cd2643275/Documentation/kube-flannel.yml

    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.10.0/Documentation/kube-flannel.yml
    ==> clusterrole.rbac.authorization.k8s.io/flannel created
        clusterrolebinding.rbac.authorization.k8s.io/flannel created
        serviceaccount/flannel created
        configmap/kube-flannel-cfg created
        daemonset.extensions/kube-flannel-ds created
    
    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.10.0/Documentation/kube-flannel.yml
    => Error 발생 
    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
    => Fix ...OK ... 


o 확인 step03 : kubectl get nodes

    kubectl get nodes
    ==> NAME             STATUS     ROLES    AGE     VERSION
        ubuntu16kube01   NotReady   master   2d19h   v1.13.1

    ==> STATUS:NotReady ... 


o NotReady 해결방안 ...

    kubectl get nodes
    kubectl describe node ${node-name}
    kubectl get pods --all-namespaces
    ==> runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:docker: network plugin is not ready: cni config uninitialized
   
    ==> I was missing the loopback binary of CNI. Now everything is fine
    fix => apt install golang-go
        => vi /root/.bashrc 
           export GOPATH=${HOME}/go
           export PATH=$PATH:${GOPATH}/bin

        => cd /root/go/src/github.com/containernetworking/plugins/
        => ./build_linux.sh 
        error: flannel.go:23:2: cannot find package "context" in any of: ..vendor/context (vendor tree)
        fix -> cd /root
               docker run -v /root/go:/opt/go -it --rm golang:1.7.5 /bin/bash 
               [in_docker]
               cd /opt/go/src/github.com/containernetworking/plugins
               ./build_linux.sh
        fix => OK...
               cp /root/go/src/github.com/containernetworking/plugins/bin/* /opt/cni/bin/ 


        error: /var/log/syslog 
        [cni.go:203] Unable to update cni config: No networks found in /etc/cni/net.d
        [kubelet.go:2192] Container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:docker: network plugin is not ready: cni config uninitialized


        fix => ok
        kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

        kubectl get nodes
        ==> NAME             STATUS   ROLES    AGE    VERSION
            ubuntu16kube01   Ready    master   124m   v1.13.1

        kubectl get pods --all-namespaces 
        ==> NAMESPACE     NAME                                     READY   STATUS    RESTARTS   AGE
            kube-system   coredns-86c58d9df4-l8hrh                 1/1     Running   0          124m
            kube-system   coredns-86c58d9df4-lkkvl                 1/1     Running   0          124m
            kube-system   etcd-ubuntu16kube01                      1/1     Running   0          123m
            kube-system   kube-apiserver-ubuntu16kube01            1/1     Running   0          123m
            kube-system   kube-controller-manager-ubuntu16kube01   1/1     Running   0          123m
            kube-system   kube-flannel-ds-amd64-pbqlt              1/1     Running   0          2m18s
            kube-system   kube-flannel-ds-rl5nh                    1/1     Running   0          117s
            kube-system   kube-proxy-skb7x                         1/1     Running   0          124m
            kube-system   kube-scheduler-ubuntu16kube01            1/1     Running   0          123m







# Kubenetes 설치  [SLAVE node ]
  
    위의 MASTER node 의 kubeadm init 전까지는 모두 동일함. 

    주의 : 반드시 swap disalbe 할것 !!!! 
    swapoff -a
    /etc/fstab  <== swap volume disalbe ... 





## 1 Docker 설치

참조URL: https://hiseon.me/2018/02/19/install-docker/


### docker 설치 in ubuntu

참조URL: https://docs.docker.com/install/linux/docker-ce/ubuntu/


## 2 kubenetes 설치 

참조URL: https://hiseon.me/2018/08/23/ubuntu-kubernetes-install/
 

### kubenetes 설치 in ubuntu


o slave node 추가 

    /root/.bashrc ... add
    export GOPATH=${HOME}/go
    export PATH=$PATH:${GOPATH}/bin
    export KUBECONFIG=/etc/kubernetes/admin.conf

    source /root/.bashrc
    scp xadmop01@192.168.200.177:/opt/cni/bin/* /opt/cni/bin/
    
    vi /etc/hosts
    192.168.200.177 ubuntu16kube01
    192.168.200.178 ubuntu16kube02

    [kube01에서]
    cd /etc
    tar -cvf kubernetes.tar ./kubernetes/
    [kube02에서]
    scp xadmop01@192.168.200.177:/etc/kubernetes.tar /etc/kubernetes.tar
    cd /etc; tar -xvf kubernetes.tar
    cd /etc/kubernetes
    grep -ri '200.177'
    sed -i 's/200.177/200.178/g' /etc/kubernetes/manifests/etcd.yaml 
    sed -i 's/200.177/200.178/g' /etc/kubernetes/manifests/kube-apiserver.yaml 
    
    systemctl restart kubelet 
 

o kubernetes 의 network은 반드시 다음중 하나를 선택하여야 한다.

    o Pod Network 추가 ( Calico / Canal /Cilium / **Flannel** / Kube-router / Romana / Weave Net / JuniperContrail )
    o TACO-openstack 에서는 Calico Pod-net 이 선택되었음.
    o 여기서는 Flannel Pod-net을 선택함. ## 이유 없음 : sample 이 그렇게 되어있음 ##

 
    [flannel cni ... network]
    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

    kubeadm join 192.168.200.177:6443 --token 6cbaed.ex4q68xrczvty28f --discovery-token-ca-cert-hash sha256:eb1b9175eaaaecf8639843bd0aceb6bd3af9e8ec862a346c166cdc8dc4551a90



o node 확인 

    kubectl get nodes

    NAME             STATUS   ROLES    AGE     VERSION
    ubuntu16kube01   Ready    master   2d15h   v1.13.1
    ubuntu16kube02   Ready    <none>   2d12h   v1.13.1




# WEB UI (Dashboard)

    https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml
    
    kubectl get pods --all-namespaces
    ==> kube-system   kubernetes-dashboard-79ff88449c-xxs8b    1/1     Running

    kubectl get service -n kube-system 
    ==> kubernetes-dashboard   ClusterIP   10.108.10.172   <none>        443/TCP


    kubectl proxy --accept-hosts='^*$'   & 




## apache2 install  ... ssl enable, proxy enable ...

    apt-get install apache2 
    a2enmod ssl
    a2enmod proxy
    a2enmod proxy_html
    a2enmod proxy_http
    a2enmod rewrite

    
## /etc/apache2/sites-enabled/ssl.conf 

    <VirtualHost *:443>
      ServerName  kube01

      SSLEngine on
      ###SSLCertificateKeyFile /etc/ssl/hiseon.me/hiseon_me.key
      ###SSLCertificateFile /etc/ssl/hiseon.me/hiseon_me.crt
      ###SSLCACertificateFile /etc/ssl/hiseon.me/hiseon_me.ca-bundle
      SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
      SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
    
      ProxyPreserveHost On
      ProxyRequests Off
    
      ProxyPass / http://127.0.0.1:8001/
      ProxyPassReverse / http://127.0.0.1:8001/
    
      <Directory />
        AllowOverride All
        Options All
        Require all granted
      </Directory>
    </VirtualHost>
   

