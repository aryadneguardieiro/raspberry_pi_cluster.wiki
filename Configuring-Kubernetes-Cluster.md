After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

First, start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

`sudo kubeadm init --config kubeadm_config.yaml`

Execute the suggested commands of the previous output, but not the join nodes command. This command will be executed later, and we suggest you to save it somewhere.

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