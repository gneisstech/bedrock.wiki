1. **Sample Bedrock Demo**

TODO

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



