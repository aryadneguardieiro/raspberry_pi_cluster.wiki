The tutorial shown on this wiki page was strongly inspired by [How To Setup Prometheus Monitoring On Kubernetes Cluster](https://devopscube.com/setup-prometheus-monitoring-on-kubernetes/).

1. It will be necessary to create a Virtual Machine to be a node that will run this service. After create this virtual machine, you will need to add a label to make the prometheus service to be allocated to it when create the service:

    `$ kubectl label nodes $NODE metrica=sim`

2. Download or clone the files: [prometheus-files](https://github.com/aryadneguardieiro/raspberry_pi_cluster/tree/master/prometheus-files)

3. Go to the directory:

    `$ cd kubernetes-prometheus/`

4. Create the necessary kubernetes resources by running:

    `$ kubectl create namespace monitoring`

    `$ kubectl create -f clusterRole.yaml`

    `$ kubectl create -f config-map.yaml -n monitoring`

    `$ kubectl create  -f prometheus-deployment.yaml --namespace=monitoring`

5. If you are lucky and everything worked, you will be able to access the prometheus dashboard using the IP of the node you chose and and the NodePort given by the command:

     `$ kubectl describe service prometheus-service -n monitoring`

6. To check it out the a file where the data is stored:

    `$ kubectl exec -it --namespace=monitoring prometheus-deployment-78c47cc8d5-gp4jw cat /prometheus/wal/000001`

    Replacing "prometheus-deployment-78c47cc8d5-gp4jw" by your pod name and "000001" by the name of the file you want to see. Don't be scared if you can't see anything useful. Now, you can start to build queries, using PromQL using the graphical interface typing on the browser: 192.168.0.26:30000.

    By default, Prometheus will store 2h of monitored data per file by two weeks. More info about it at: https://prometheus.io/docs/prometheus/latest/storage/

