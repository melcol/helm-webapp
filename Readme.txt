https://github.com/devopsjourney1/helm-webapp/tree/main/templates-original

https://www.youtube.com/watch?v=jUYNS90nq8U



helm create webapp1
helm install mywebapp-release webapp1/ --values webapp1/values.yaml
helm upgrade mywebapp-release webapp1/ --values mywebapp/values.yaml
minikube tunnel
k create namespace dev
k create namespace prod
helm install mywebapp-release-dev webapp1/ --values webapp1/values.yaml -f webapp1/values-dev.yaml -n dev
helm install mywebapp-release-prod webapp1/ --values webapp1/values.yaml -f webapp1/values-prod.yaml -n prod
helm ls --all-namespaces


helm install webapp-release webapp1/
Error: INSTALLATION FAILED: Kubernetes cluster unreachable: Get "https://127.0.0.1:54830/version": dial tcp 127.0.0.1:54830: connectex: No connection could be made because the target machine actively refused it

minikube status
kubectl config current-context
minikube start
kubectl config use-context docker-desktop
kubectl config get-contexts

kubectl get nodes
helm install webapp-release webapp1/

kubectl get pods
kubectl get services

helm list
kubectl get all