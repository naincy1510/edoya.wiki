Commands: 

kubectl apply -f .
kubectl get pods
kubectl get services
curl <public-ip>:<node-port>/voting
curl <public-ip>:<node-port>/results
kubectl delete pod voting
kubectl delete pod worker
kubectl delete pod db
kubectl apply -f db-pv.yaml
kubectl apply -f db-pvc.yaml


Snapshot of logs : 

Code snippet
# voting pod
Error: connect ECONNREFUSED 127.0.0.1:5432

 # worker pod
Error: connect ECONNREFUSED 127.0.0.1:5432

# db pod
Starting postgres 9.6.12 on db
Use code with caution. Learn more
Comment on why result app stopped working after db pod stop

The result app stopped working after the db pod was stopped because the db pod was not available to provide the data that the result app needed to function.

 How you made the result pod work

Result pod work by creating a persistent volume claim (PVC) for the db pod and then applying the PVC to the db pod. This ensures that the db pod always has access to the data that it needs to function.