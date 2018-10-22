### kubectl test-case01
01) kubectl run myweb --image=ngnix <br>
=>  kubectl get pod -n default  ## myweb 확인 ## <br>
=>  kubectl exec -it myweb-999d5fcbc-mqfrd /bin/bash ## myweb connect ## <br>

