1. In order to get the ingress controller up and running, do the following:
* Navigate to the raspberry_pi_cluster/video-dash-files/loadbalancer

2. Then execute these commands:

 `$ kubectl apply -f common/ns-and-sa.yaml`

 This will create the namespace nginx-ingress as well as the Service Account nginx-ingress

3. Then execute this, in order to create an auto-signed certificate to the controller

 `$ kubectl apply -f common/default-server-secret.yaml`

4. Then, execute these:

 `$ kubectl apply -f common/nginx-config.yaml`

 `$ kubectl apply -f rbac/rbac.yaml`

 `$ kubectl apply -f deployment/nginx-ingress.yaml`

5. By this time, you should see a pod running in nginx-ingress namespace:

 `$ kubectl get pods -n nginx-ingress`

 This should return something like this:
```
 NAME                             READY     STATUS    RESTARTS   AGE

 nginx-ingress-78bc7fdbcc-v6sgd   1/1       Running   0          3d
```
6. Then we need to expose this ingress-controller as a node-port service:

 `$ kubectl apply -f service/nodeport.yaml`

7. And we should see the service, and its port when running the following:

 `$ kubectl get services -n nginx-ingress`

 This should return something like this:
```
 NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE

 nginx-ingress   NodePort   192.168.2.152   <none>        80:30976/TCP,443:32560/TCP   3d
```
 Here, 30976 is the port we'd use to access via http, and 32560 is the port we'd use to access via https
