After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

## Master node
1. Install docker used version:
    sudo apt-get remove docker docker-engine docker.io
    sudo apt-cache policy docker-ce
    sudo apt-get install docker-ce=18.6.1~ce-0~ubuntu

1. Install the kubernetes used version:
`sudo apt-get install -qy kubeadm=1.11.0-00 kubectl=1.11.0-00 kubelet=1.11.0-00`  

1. Start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

    `$ sudo kubeadm init --config kubeadm_config.yaml`

2. Execute the suggested commands of the previous output, but save the join command for later. The commands to be run will be simillar to:

    `$ rm -r $HOME/.kube`

    `$ mkdir -p $HOME/.kube`

    `$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

    `$ sudo chown $(id -u):$(id -g) $HOME/.kube/config`

    `$ sudo sed -i "s/--kubeconfig=\/etc\/kubernetes\/kubelet.conf\"/--kubeconfig=\/etc\/kubernetes\/kubelet.conf --cgroup-driver=cgroupfs\"/" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`

    `$ sudo sed -i "s/\$KUBELET_NETWORK_ARGS //" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`
	
    `$ sudo systemctl daemon-reload`

    `$ sudo systemctl restart docker`


3. Apply the network file (we will use weave network here):

    `$ kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"`

4. To make the proxy service on 192.168.0.30 available even in cause of shutdown, run:

    `$ nohup kubectl proxy --address="192.168.0.30" &`

5. Edit the kube-proxy daemonset file, adding the `nodeSelector` with the amd64 arch after `hostNetwork` tag:

    `$ kubectl edit daemonset kube-proxy -n kube-system`

```
     nodeSelector:

        beta.kubernetes.io/arch: amd64
```

6. Then apply the file [daemonset-arm.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/daemonset-arm.yaml): 

    `$ kubectl apply -f daemonset-arm.yaml`

## Regular nodes
1. Download docker and kubernetes: 


    `sudo apt-get install -qy kubeadm=1.11.0-00 kubectl=1.11.0-00 kubelet=1.11.0-00` 

1. Run: 

    `$ sudo sed -i "s/--kubeconfig=\/etc\/kubernetes\/kubelet.conf\"/--kubeconfig=\/etc\/kubernetes\/kubelet.conf --cgroup-driver=cgroupfs\"/" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`

    `$ sudo sed -i "s/\$KUBELET_NETWORK_ARGS //" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`
	
    `$ systemctl daemon-reload`

    `$ systemctl restart docker`

2. After this step you can run the nodes join command given at the first command output at each node of your network that you should have saved. Something like:

    `$ sudo kubeadm join 192.168.0.30:6443 --token vjh4y9.op30xyp02k0eji1i --discovery-token-ca-cert-hash sha256:598513723f2868b84e80c084cdbd2fcdd3130cd9200fe08296baff5408b4c78c`

_Bonus:_

If you want to remove a node from the network you can run on it: 

`$ sudo kubeadm reset`

And on the master node:

`$ kubectl drain $NODENAME`

This will gracefully remove the node from the network relocating its pods to other nodes if necessary.

To remove completly kubernetes:

`kubeadm reset`

`sudo apt-get purge kubeadm kubectl kubelet kubernetes-cni kube*`

`sudo apt-get autoremove`

`sudo rm -rf ~/.kube`

`reboot`