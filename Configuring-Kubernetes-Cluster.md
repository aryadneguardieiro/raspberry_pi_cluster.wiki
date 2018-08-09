After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

First, start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

`sudo kubeadm init --config kubeadm_config.yaml`

Execute the suggested commands of the previous output, but save the join command for later. The commands to be run will be simillar to:

    `rm -r $HOME/.kube`

    `mkdir -p $HOME/.kube`

    `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

    `sudo chown $(id -u):$(id -g) $HOME/.kube/config`

    `sudo sed -i "s/--kubeconfig=\/etc\/kubernetes\/kubelet.conf\"/--kubeconfig=\/etc\/kubernetes\/kubelet.conf --cgroup-driver=cgroupfs\"/" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`

    `sudo sed -i "s/\$KUBELET_NETWORK_ARGS //" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf`
	
    `systemctl daemon-reload`

    `systemctl restart docker`


Apply the network file (we will use weave network here):

`kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"`

Run:

`nohup kubectl proxy --address="192.168.0.30" &`

To make the proxy service on 192.168.0.30 avaiable even in cause of shutdown.

Edit the kube-proxy daemonset file, adding the `nodeSelector` with the amd64 arch after `hostNetwork`tag:

    `kubectl edit daemonset kube-proxy -n kube-system`

    `nodeSelector:`
        `beta.kubernetes.io/arch: amd64`

Then apply the file [daemonset-arm.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/daemonset-arm.yaml): 

    `kubectl apply -f daemonset-arm.yaml`

After this step you can run the nodes join command given at the first command output at each node of your network. 

If you want to remove a node from the network you can run on it: 

    `sudo kubeadm reset`

And on the master node:

    `kubectl drain $NODENAME`

This will gracefully remove the node from the network relocating its pods to other nodes if necessary.



