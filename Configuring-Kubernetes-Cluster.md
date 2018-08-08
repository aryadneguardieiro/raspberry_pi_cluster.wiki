After run the instalation script on the raspberripies ([Initial Raspberrypi Set up](https://github.com/aryadneguardieiro/raspberry_pi_cluster/wiki/Initial-raspberrypi-setup)), it is time to initiate and configure the Kubernetes cluster.

First, start the cluster using the file [kubeadm_config.yaml](https://github.com/aryadneguardieiro/raspberry_pi_cluster/blob/master/kubernetes-configuration-files/kubeadm_config.yaml): 

`sudo kubeadm init --config kubeadm_config.yaml`

Execute the suggested commands of the command output.

Apply the network file (we'll use weave network here):

 kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
 se o endereco nao responder, usar o arquivo ~/old_master/rede-weave.yaml (atualizado em 09/07/2018)


nohup kubectl proxy --address="192.168.0.30" &


edita daemonset do kube-proxy inserindo o nodeSelector com amd64:
  kubectl edit daemonset kube-proxy -n kube-system 
	inserir: 
		nodeSelector:
		   beta.kubernetes.io/arch: amd64

	após o "hostNetwork"



kubectl apply -f ~/old_master/daemonset-arm.yaml


join dos nos
