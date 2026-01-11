## Задание 5. Управление трафиком внутри кластера Kubertnetes
```bash
kubectl create namespace task5

kubectl run front-end-app -n task5 --image=nginx --labels role=front-end --expose --port 80
kubectl run back-end-app -n task5 --image=nginx --labels role=back-end --expose --port 80
kubectl run admin-front-end-app -n task5 --image=nginx --labels role=admin-front-end --expose --port 80
kubectl run admin-back-end-app -n task5 --image=nginx --labels role=admin-back-end --expose --port 80

kubectl config set-context --current --namespace=task5
kubectl apply -f non-admin-api-allow.yaml
```