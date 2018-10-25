### kubernetes 참조 rul : https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/ 

### kubectl test-case01
01) kubectl run myweb --image=ngnix 
                                   ## POD, DEPLOY 까지 만들어짐 ##

02) kubectl expose deploy/myweb --type=LoadBalancer --port=80
                                   ## SERVICE 를 만듦 ##

=>  kubectl get pod -n default     ## myweb pod 확인 ## 

=>  kubectl get deploy -n default  ## myweb deploy 확인 ## 

=>  kubectl get service -n default ## myweb service 확인 ##

=>  kubectl exec -it myweb-999d5fcbc-mqfrd /bin/bash ## myweb docker connect ## 


03) get pod,deploy,service > yaml 

=> kubectl get pod/ngx-66857c67b5-gmjh7 -o yaml > myweb_pod.yaml

=> kubectl get deploy/myweb -o yaml > myweb_deploy.yaml

=> kubectl get service/myweb -o yaml > myweb_service.yaml

