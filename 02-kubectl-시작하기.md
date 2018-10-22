### kubernetes 참조 rul : https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/ 

### kubectl test-case01
01) kubectl run myweb --image=ngnix <br>
=>  kubectl get pod -n default  ## myweb 확인 ## <br>
=>  kubectl exec -it myweb-999d5fcbc-mqfrd /bin/bash ## myweb connect ## <br>

02) 

02) kubectl get pod/ngx-66857c67b5-gmjh7 -o yaml 
