### Repository for Assignment-05: K8s - Deployment, Service, ConfigMap, Secret

#### K8s  files 
* mongo-config.yaml
* mongo.yaml
* webapp.yaml
* webapp-lb.yaml

#### K8s commands

##### start AKS cluster
    az aks get-credentials --resource-group myAKSResourceGroup --name myAKSCluster

    kubectl get nodes

##### get basic info about k8s components
    kubectl get node
    kubectl get pod
    kubectl get svc
    kubectl get all

##### get extended info about components
    kubectl get pod -o wide
    kubectl get node -o wide

##### get detailed info about a specific component
    kubectl describe svc {svc-name}
    kubectl describe pod {pod-name}

##### get application logs
    kubectl logs {pod-name}
    

##### delete k8s components
    kubectl delete -f {file-name}

### How to test
1. Create an mongo-secret.yaml file with base64 encoded username and password for MongoDB.
   Example:
   ```
   apiVersion: v1
   kind: Secret
   metadata:
     name: mongo-secret
   type: Opaque
   data:
     mongo-user: bW9uZ291c2Vy  # base64 encoded 'your-username'
     mongo-password: bW9uZ28tcGFzc3dvcmQ=  # base64 encoded 'your-password'
   ```

1. Deploy all k8s components using the provided yaml files.
    ##### Apply ConfigMap
    kubectl apply -f mongo-config.yaml

    ##### Apply Secret (local file)
    kubectl apply -f mongo-secret.yaml

    ##### Deploy MongoDB
    kubectl apply -f mongo.yaml

    ##### Deploy Web Application
    kubectl apply -f webapp.yaml

    ##### Deploy LoadBalancer Service
    kubectl apply -f webapp-lb.yaml

2. Get the external IP of the webapp service using:

    kubectl get svc webapp-loadbalancer

3. Access the web application in your browser using the external IP.
    Example: http://<external-ip>

