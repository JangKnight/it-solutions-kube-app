minikube start --driver=docker 
upon validation error:
```
minikube delete --all
rm -rf ~/.minikube
```

kubectl create deployment itsolutions-kube-app --image=anthonysjhenry633/itsolutions-kube-app:latest

docker compose build
docker compose push
kubectl rollout restart deployment itsolutions-kube-app

kubectl get services
kubectl expose deployment itsolutions-kube-app --type=LoadBalancer --port=4000
# LAN access (other machines on network):
kubectl port-forward --address 0.0.0.0 svc/itsolutions-kube-app 4000:4000
# then access from any LAN machine at http://<dev-machine-ip>:4000

# localhost-only (original):
minikube service itsolutions-kube-app


--END OF FILE--
