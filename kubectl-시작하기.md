01) kubectl run myweb --image=ngnix
=>  kubectl get pod -n default  ## myweb 확인 ##
=>  kubectl exec -it myweb-999d5fcbc-mqfrd /bin/bash ## myweb connect ##

