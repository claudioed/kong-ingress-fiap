# Criando um cluster local com Kind

## Pre-requisitos
- [Docker](https://docs.docker.com/get-docker/) instalado
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) instalado

## Criar o cluster
```shell
kind create cluster --config kind-cluster.yaml
```

Este comando criará um cluster Kubernetes local com:
- 1 nó control-plane configurado para ingress
- 2 nós workers
- Portas mapeadas: 80, 443, 8000, 8443

## Verificar o cluster
```shell
kubectl cluster-info
kubectl get nodes
```

## Deletar o cluster (quando necessário)
```shell
kind delete cluster --name kong-ingress-fiap
```

---

# Passos para instalacao do kong

## Instalando Kong via Helm
```shell
helm repo add kong https://charts.konghq.com
helm repo update
helm install kong/ingress --generate-name
```

## Checando PODs da instalacao do kong
```shell
kubectl get pods
```
![pods](/assets/pods.png)

## Checando SVC da instalacao do kong
```shell
kubectl get svc
```
![svcs](/assets/svcs.png)

## Instalacao do httpbin
```shell
kubectl apply -f ingress.yaml
```

### Testando o httpbin
```shell
curl http://<IP>/headers

```
![curl](/assets/curl.png)
