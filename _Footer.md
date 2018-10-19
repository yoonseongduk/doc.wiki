### 2 Tier MSA Application의 내부 DNS 를 통한 서비스 Resolution   Dynamic Binding
nano rsvp.py
  client = MongoClient('mongodb.default.svc.cluster.local', 27017) ===>  로 변경

docker build -t gcr.io/uengine-istio-test/rsvp:v3 .
docker push gcr.io/uengine-istio-test/rsvp:v3
kubectl set image deploy/rsvp rsvp=gcr.io/uengine-istio-test/rsvp:v3 

 --> 다시 접속. 정상 작동 확인.

kubectl get svc 
  --> cluster ip 확인

kubectl get svc mongdb -o yaml > mongodb.yaml
kubectl delete svc mongdb
kubectl create -f mongdb.yaml

kubectl get svc 
  --> 변경된 cluster ip 확인

 --> 다시 RSVP 서비스 접속. 그래도 정상 작동 확인.