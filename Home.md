Welcome to the HyperledgerVagrantBox wiki!

Kubernetes commands

kubectl describe pod nodehelloworld.example.com
kubectl create -f helloworld-nodeport-service.yml
kubectl port-forward nodehelloworld.example.com 8081:3000
curl localhost:8081
kubectl expose pod nodehelloworld.example.com --type=NodePort --name nodehelloworld-service
service/nodehelloworld-service exposed
minikube service nodehelloworld-service --url
http://172.17.0.5:31486
kubectl get service
kubectl attach nodehelloworld.example.com
#running inside container
kubectl exec nodehelloworld.example.com -- ls /app
kubectl run -i --tty busybox --image=busybox --image=busybox --restart=Never -- sh
kubectl get deployments
kubectl get rs
Sample code https://github.com/arjunachari12/kubernetes-course https://github.com/arjunachari12/argocd-example-apps

Offical links used

https://argoproj.github.io/argo-cd/getting_started/#port-forwarding https://helm.sh/