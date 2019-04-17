After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

## Master node
1. Install docker used version:

```
    $ sudo apt-get remove docker docker-engine docker.io

    $ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

    $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

    $ sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"

    $ sudo apt-get update
```
     If the version docker-ce=18.06.1~ce~3-0~ubuntu appears with the command:

        `$ apt-cache madison docker-ce`


     Run:

        `$ sudo apt-get install docker-ce=18.06.1~ce~3-0~ubuntu`

     Check if the docker was installed running:

        `$ docker version`

2. Install kubeadm in the used version (v1.11.0)

    `$ sudo apt-get update && sudo apt-get install -y apt-transport-https`

    `$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`

    `$ echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list`

    `$ sudo apt-get update && sudo apt-get install -qy kubeadm=1.11.0-00 kubectl=1.11.0-00 kubelet=1.11.0-00 kubernetes-cni=0.6.0-00`


     Check if kubernetes is installed in the correct version:
     
         `$ kubeadm version`

3. Start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

    `$ sudo kubeadm init --config kubeadm_config.yaml`

4. Execute the suggested commands of the previous output, but save the join command for later. The commands to be run will be simillar to:

    `$ rm -r $HOME/.kube`

    `$ mkdir -p $HOME/.kube`

    `$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

    `$ sudo chown $(id -u):$(id -g) $HOME/.kube/config`

    `$ sudo sed -i "s/--kubeconfig=\/etc\/kubernetes\/kubelet.conf\"/--kubeconfig=\/etc\/kubernetes\/kubelet.conf --cgroup-driver=cgroupfs\"/" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`

    `$ sudo sed -i "s/\$KUBELET_NETWORK_ARGS //" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`
	
    `$ sudo systemctl daemon-reload`

    `$ sudo systemctl restart docker`


5. Apply the network file (we will use weave network here):

    `$ kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"`

6. To make the proxy service on 192.168.0.30 available even in cause of shutdown, run:

    `$ nohup kubectl proxy --address="192.168.0.30" &`

7. Edit the kube-proxy daemonset file, adding the `nodeSelector` with the amd64 arch after `hostNetwork` tag:

    `$ kubectl edit daemonset kube-proxy -n kube-system`

```
     nodeSelector:

        beta.kubernetes.io/arch: amd64
```

8. Then apply the file [daemonset-arm.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/daemonset-arm.yaml): 

    `$ kubectl apply -f daemonset-arm.yaml`

## Regular nodes
1. Run steps 1 and 2 from the master node. 

2. Run: 

    `$ sudo sed -i "s/--kubeconfig=\/etc\/kubernetes\/kubelet.conf\"/--kubeconfig=\/etc\/kubernetes\/kubelet.conf --cgroup-driver=cgroupfs\"/" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`

    `$ sudo systemctl daemon-reload`

    `$ sudo systemctl restart docker`

3. After this step you can run the nodes join command given at the first command output at each node of your network that you should have saved. Something like:

    `$ sudo kubeadm join 192.168.0.30:6443 --token vjh4y9.op30xyp02k0eji1i --discovery-token-ca-cert-hash sha256:598513723f2868b84e80c084cdbd2fcdd3130cd9200fe08296baff5408b4c78c`


***


_Bonus:_

If you want to remove a node from the network you can run on it: 

`$ sudo kubeadm reset`

And on the master node:

`$ kubectl drain <node name> --delete-local-data --force --ignore-daemonsets`
`$ kubectl delete <node name>`

This will gracefully remove the node from the network relocating its pods to other nodes if necessary.

To remove completly kubernetes:

`kubeadm reset`

`sudo apt-get purge kubeadm kubectl kubelet kubernetes-cni kube*`

`sudo apt-get autoremove`

`sudo rm -rf ~/.kube`

`reboot`