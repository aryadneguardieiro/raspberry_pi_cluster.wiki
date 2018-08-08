After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

First, start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

`sudo kubeadm init --config kubeadm_config.yaml`

Then, apply the network file (we'll use weave network here):

