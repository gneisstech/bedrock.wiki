## Applications

1. **Default application**

* Repo - [docker-http-https-echo](https://github.com/mendhak/docker-http-https-echo) is a Docker image that echoes request data as JSON

* Access - https://br-dev.bedrock.gneiss-tech.net/br-echo 

2. **Sample cloud-native application with 10 microservices showcasing Kubernetes, Istio, gRPC and OpenCensus.**

* Clone sample repository 
1. git clone https://github.com/GoogleCloudPlatform/microservices-demo.git  
1. cd microservices-demo 
* Deploy the sample app to the cluster 

kubectl apply -f ./release/kubernetes-manifests.yaml 

TODO, HELM: https://github.com/GoogleCloudPlatform/microservices-demo/issues/447

* Wait for the Pods to be ready 

kubectl get pods 

* Access the web frontend in a browser using the frontend’s EXTERNAL_IP, http://\<ip\> 

kubectl get service frontend-external | awk '{print $4}' 

EXTERNAL-IP 

\<ip\> 

* Undeploy the sample app

kubectl delete -f ./release/kubernetes-manifests.yaml 

## Helm Charts

